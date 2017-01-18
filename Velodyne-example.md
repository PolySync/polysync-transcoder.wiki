# Velodyne HDL-32: Example of writing a new TOML data model

Aquire a Velodyne-HDL32 dataset and the programmer's manual, which in this case
is the "HDL-32E User's Manual and Programming Guide" distributed by Velodyne.
Polysync Core drops a file like `velodyne-hdl32e.1688908977975048.plog`; for
the example I have made a symbolic link to make the commands easier to read,
like
```bash
➜  ln -s velodyne-hdl32e.1688908977975048.plog velodyne.plog
```

## Initial Exploration

The first thing to try is just
```bash
➜  polysync-transcode velodyne.plog
```
... and nothing happens for a moment except the CPU meter saturates.  It is
probably a large file; to see progress, turn on the `verbose` logging level:
```bash
➜  polysync-transcode -d verbose velodyne.plog
```
and you can watch the transcoder print header information for each record.  At
the end of the run, you might see something like
```bash
ps_byte_array_msg x1725869
ps_log_record x1725869
ps_msg_header x1725869
```
Which tells you that the file has 1725869 records in it, and that three
different message types were found in the file.  In this case, each of the
types existed in each record, so the counts are all the same.  These three
messages are PolySync core types, originally described in `core.idl`.  There is
no vendor specific information because there exist yet no Velodyne data model
descriptions for this example.

Let us examine the first record more closely:
```bash
➜  polysync-transcode velodyne.plog --slice 0 dump
ps_log_record {
    index: 0
    size: 1242
    prev_size: 0
    timestamp: 1464470621706949
    ps_msg_header {
        type: 16
        timestamp: 1464470621706949
        src_guid: 0
    } 
    ps_byte_array_msg {
        dest_guid: 0
        data_type: 70
        payload: 1206
    } 
    raw: [ ff ee d1 42 0 0 17 3e 17 3 4b 1 ... d c 34 0 0 1e af 7d 41 36 37 21 ] (1206 elements)
} 
```
The argument `--slice 0` selects the first record, and the `dump` argument
switches the output plugin from the default `list` to `dump` which has the
effect of actually printing data.

Now we see the first record, verified because `ps_log_record.index = 0`,
partially decoded.  The PolySync core types are already described, and here we
see their full values printed to the console.  The interesting stuff, however,
remains undecoded in 1206 "raw" bytes.  The purpose of this tutorial is to show
how to build the data model that describes these raw bytes.

## Create new TOML file

We will be adding our new descriptions to a new file `velodyne.toml`.
```bash
➜  touch velodyne.toml
```
Let us ensure that polysync-transcode can find our new resource.  To
investigate, turn on the `debug1` log level on the `typesupport` channel:
```bash
➜  polysync-transcode -d debug1:typesupport
typesupport[debug1]: searching "/usr/local/share/polysync-transcoder"
typesupport[debug1]: loading "/usr/local/share/polysync-transcoder/mobileye.toml"
typesupport[debug1]: loading "/usr/local/share/polysync-transcoder/ibeo.toml"
typesupport[debug1]: loading "/usr/local/share/polysync-transcoder/sensor.toml"
typesupport[debug1]: loading "/usr/local/share/polysync-transcoder/core.toml"
Transcoder abort: no input file
```
which shows that the default TOML search path is
`/usr/local/share/polysync-transcoder`, where a few resources were found.  To
find our new custom resource, we need to tell the transcoder where it is:
```bash
➜  polysync-transcode -d debug1:typesupport velodyne.plog -P .
typesupport[debug1]: searching "."
typesupport[debug1]: loading "./velodyne.toml"
typesupport[debug1]: searching "/usr/local/share/polysync-transcoder"
typesupport[debug1]: loading "/usr/local/share/polysync-transcoder/mobileye.toml"
typesupport[debug1]: loading "/usr/local/share/polysync-transcoder/ibeo.toml"
typesupport[debug1]: loading "/usr/local/share/polysync-transcoder/sensor.toml"
typesupport[debug1]: loading "/usr/local/share/polysync-transcoder/core.toml"
Transcoder abort: no input file
```
where the `-P .` (or, equivalently, `--plugdir .`) has added the current
working directory to the search path, where our resource `velodyne.toml` was
found.  More detail about which descriptions are loaded from which resource may
be listed with the `debug2` loglevel:
```bash
➜  polysync-transcode -d debug2:typesupport --plugdir .
typesupport[debug1]: searching "."
typesupport[debug1]: loading "./velodyne.toml"
typesupport[debug1]: searching "/usr/local/share/polysync-transcoder"
typesupport[debug1]: loading "/usr/local/share/polysync-transcoder/mobileye.toml"
typesupport[debug1]: loading "/usr/local/share/polysync-transcoder/ibeo.toml"
typesupport[debug2]: loaded type description ibeo.scan_data
typesupport[debug2]: loaded type description ibeo.scanner_info
...
Transcoder abort: no input file
```
where the specific types loaded from each resource are enumerated.  Notice that
`velodyne.toml` was parsed but no type descriptions were loaded, as the file is
still empty.

## Detecting the Packet

The PolySync `ps_byte_array_msg` type has an important field `data_type` that
indicates which driver produced the message.  Recall:
```bash
➜  polysync-transcode -P . --slice 0 velodyne.plog dump
...
    ps_byte_array_msg {
        dest_guid: 0
        data_type: 70
        payload: 1206
    } 
    raw: [ ff ee d1 42 0 0 17 3e 17 3 4b 1 ... d c 34 0 0 1e af 7d 41 36 37 21 ] (1206 elements)
```

that shows that `ps_byte_array_msg.datatype == 70` must key the Velodyne
driver, assuming we trust that the plog record actually came from a Velodyne
given that the plog filename contains "velodyne".  Furthermore, notice that the
as yet undecoded payload is exactly 1206 bytes, which is the correct size of
the Lidar Data Payload described in the Velodyne manual on Page 20.  Finally,
notice that the first two bytes of the payload are `ff ee` which Velodyne
describes as the "Start identifier", formatted little endian.

Define the detector for a new type `velodyne.packet` in `velodyne.toml`.
```toml
[velodyne.packet]
    detector = [
        { name = "ps_byte_array_msg", data_type = "70" }
    ]
```
This statement describes the branching of `ps_byte_array_msg` -->
`velodyne.packet` that should occur when `ps_byte_array_msg.data_type == 70`.
Integers are expressed as strings in the TOML, because they are often easier to
express as hex strings, and TOML does not support hex numbers.  The transcoder
will correctly parse the quoted number as decimal, hex, or octal.
```bash
➜  polysync-transcode -P . velodyne.plog -d debug1:typesupport --slice 0 dump 
...
typesupport[debug1]: loading descriptions from "./velodyne.toml"
...
typesupport[debug1]: loading detectors from "./velodyne.toml"
Transcoder abort: requested detector lacks corresponding type description
    Module: detector
    Type: velodyne.packet
    Path: ./velodyne.toml
```
shows that `velodyne.toml` was searched for detectors, and found one for
`velodyne.packet`.  The transcoder would like to create a `velodyne.packet`
when the detector fires, but the `requested detector lacks corresponding type
description` which means that the detector looks good but we still need a
description.  Edit `velodyne.toml` with a dummy placeholder for now:
```toml
[velodyne.packet]
    description = [
        { name = "blocks", type = "uint16" }
    ]
    detector = [
        { name = "ps_byte_array_msg", data_type = "70" }
    ]
```
and run again:
```bash
➜  polysync-transcode -P . -d debug1:detector --slice 0 velodyne.plog dump 
detector[debug1]: [ ps_byte_array_msg ] (1 elements) matched from current "ps_msg_header"
detector[debug1]: [ velodyne.packet ] (1 elements) matched from current "ps_byte_array_msg"
detector[debug1]: type not detected, returning undecoded bytes
ps_log_record {
    ...
    ps_byte_array_msg {
        ...
        data_type: 70
        ...
    } 
    velodyne.packet {
        blocks: 0xeeff
    } 
    raw: [ d1 42 0 0 17 3e 17 3 4b 1 6 1e ... d c 34 0 0 1e af 7d 41 36 37 21 ] (1204 elements)
} 

```
The `detector[debug1]` log now shows the type pedigree of the new
`velodyne.packet` as the type sequence `ps_msg_header` -> `ps_byte_array_msg'
-> `velodyne_packet`.  

What if the detector is incorrect? To experiment with a detector error, modify `velodyne.toml`:
```
    ...
    detector = [
        { name = "ps_byte_array_msg", data_type = "71" }
    ]
```
where the `data_type` value is temporarily incorrect.
```bash
➜  polysync-transcode -P . -d debug1:detector --slice 0 velodyne.plog dump
detector[debug1]: [ ps_byte_array_msg ] (1 elements) matched from current "ps_msg_header"
detector[debug1]: type not detected, returning undecoded bytes
ps_log_record {
    ...
    ps_byte_array_msg {
        ...
        data_type: 70
        ...
    } 
    raw: [ ff ee d1 42 0 0 17 3e 17 3 4b 1 ... d c 34 0 0 1e af 7d 41 36 37 21 ] (1206 elements)
} 
```
This time, the `ps_byte_array_msg` was decoded, but the rest remains undecoded
because `type not detected, returning undecoded bytes`.

For the next section, put the correct value `70` back into `velodyne.toml`.

## Describing the Packet

The Velodyne manual shows that the packet is exactly 12 "Blocks Firing Data"
and exactly 1200 bytes, or exactly 100 bytes per "Firing Data".  Because there is an array, we will make `velodyne.firing_data` a *nested type* of `velodyne.packet`.  It always starts with two 16 bit header values:
```toml
[velodyne.packet]
    description = [
        { name = "blocks", type = "velodyne.firing_data" }
    ]
    detector = [
        { name = "ps_byte_array_msg", data_type = "70" }
    ]

[velodyne.firing_data]
    description = [
        { name = "LaserBlockID", type = "uint16", format = "hex" },
        { name = "Rotational", type = "uint16", format = "hex" },
    ]
```
and try it:
```bash
➜  polysync-transcode -P . --slice 0 velodyne.plog dump
ps_log_record {
    ...
    velodyne.packet {
        blocks {
            LaserBlockID: 0xeeff
            Rotational: 0x42d1
        } 
    } 
    raw: [ 0 0 17 3e 17 3 4b 1 6 1e 1b 4 ... d c 34 0 0 1e af 7d 41 36 37 21 ] (1202 elements)
}
```
and confirm that the `LaserBlockID = 0xeeff` just like the manual described. Also from the manual, we see that "Firing Data"'s payload is an array of 32 "Lasers".  So we can make yet another type `velodyne.laser` that nests inside `velodyne.firing_data`.  The nested type becomes a *nested array* by the existance of a field named `count`.  In this example, we know there are exactly 32 lasers, so we can hardcode the count:
```
...
[velodyne.firing_data]
    description = [
        { name = "LaserBlockID", type = "uint16", format = "hex" },
        { name = "Rotational", type = "uint16", format = "hex" },
        { name = "Lasers", type = "velodyne.laser", count=32 }
    ]

[velodyne.laser]
    description = [
        { name = "distance", type="uint16", format = "hex" },
        { name = "intensity", type="uint8" }
    ]
```
and examine our 32 element laser data:
```bash
➜  polysync-transcode -P . --slice 0 velodyne.plog dump
ps_log_record {
    ...
    velodyne.packet {
        blocks {
            LaserBlockID: 0xeeff
            Rotational: 0x42d1
            Lasers {
                1: velodyne.laser {
                        distance: 0x0
                        intensity: 23
                }
                2: velodyne.laser {
                        distance: 0x173e
                        intensity: 3
                }
                ...
                32: velodyne.laser {
                        distance: 0x0
                        intensity: 30
                }
            } 
        } 
    } 
    raw: [ ff ee e3 42 0 0 17 3f 17 3 47 1 ... d c 34 0 0 1e af 7d 41 36 37 21 ] (1106 elements)
} 

```
To finish off the data model, we use the same trick to make `blocks` a nested array, and model the last six bytes as an GPS timestamp type.  The final version of `velodyne.toml` is:
```
[velodyne.packet]
    description = [
        { name = "blocks", type = "velodyne.firing_data", count = 12 },
        { name = "timestamp", type = "velodyne.timestamp" }
    ]
    detector = [
        { name = "ps_byte_array_msg", data_type = "70" }
    ]

[velodyne.firing_data]
    description = [
        { name = "LaserBlockID", type = "uint16", format = "hex" },
        { name = "Rotational", type = "uint16", format = "hex" },
        { name = "Lasers", type = "velodyne.laser", count=32 }
    ]

[velodyne.laser]
    description = [
        { name = "distance", type="uint16", format = "hex" },
        { name = "intensity", type="uint8" }
    ]

[velodyne.timestamp]
    description = [
        { name = "GPS_timestamp", type="uint32", format = "hex" },
        { name = "StatusType", type = "uint8" },
        { name = "StatusValue", type = "uint8" }
    ]
```
And the decode
```bash
➜  polysync-transcode -P . --slice 0 velodyne.plog dump
```
will spew a huge amount of human readable data. 





