# 11 — Images, Audio and Video as Digital Data

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 11 — Images, Audio and Video as Digital Data

## 1. Introduction and purpose

A photograph, a recording of a person's voice and a video clip appear to contain very different kinds of information. To a filesystem, each ordinary file is a sequence of bytes with an associated name and metadata. To the applications that interpret those bytes, however, those files represent different kinds of measurements, structures and timing relationships.

A computer cannot store the continuous physical world directly as infinitely precise values. A digital camera measures light at discrete locations, a microphone and audio conversion system produce measurements at discrete times, and a video recording represents successive images with timing information. The resulting numerical values can be encoded, compressed and stored in files.

Consider an AI system that reads a compressed image from storage. The image might occupy only a relatively small file, but after decoding it into numerical pixel values it can occupy substantially more memory. A speech system similarly works with decoded audio samples, not merely the number of bytes in an MP3 file. A video pipeline may require many decoded frames for every second of a recording. This distinction influences disk capacity, network transfer, memory pressure, processing cost and data quality.

This lesson teaches foundational multimedia representation and calculations. You will learn to distinguish physical information, numerical samples, raw payload, encoded file bytes and the information a decoder makes available. It does not require programming, codec implementation, signal-processing mathematics or neural-network knowledge.

## 2. Prerequisites, learning objectives and study methodology

### 2.1 Prerequisites

| Earlier material | Recall before starting |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bits, bytes, binary integers, hexadecimal, decimal and binary units. |
| Module 05 — Memory Architecture and Hierarchy | RAM, secondary storage, capacity, bandwidth and latency are different concepts. |
| Module 06 — Storage Devices and Data Persistence | Logical file length differs from allocated storage; encoded bytes still require storage. |
| [Lesson 03](03-file-names-extensions-hidden-files-and-case-sensitivity.md) | A filename extension and signature are format hints, not comprehensive validation. |
| [Lesson 04](04-filesystem-metadata-timestamps-and-file-identifiers.md) | Logical sizes and timestamps are metadata; they do not prove content identity. |
| [Lesson 09](09-text-versus-binary-files-and-line-endings.md) | Binary data requires an appropriate interpretation; bytes are not automatically text. |
| [Lesson 10](10-csv-json-yaml-and-plain-text-format-awareness.md) | A format is a contract; successful parsing does not establish every semantic property. |

**Entry diagnostic:** Without notes, answer: (1) How many bits are in one byte? (2) How many bytes are in one MiB? (3) Convert 2 Mb/s to bit/s. (4) Is a 1 MB file necessarily a 1 MiB file? (5) Does `.mp4` prove a particular codec? (6) Does a file's logical length necessarily equal the amount of memory needed to interpret it?

**Key:** 1. 8. 2. 1,048,576. 3. 2,000,000. 4. No; MB is decimal and MiB is binary. 5. No. 6. No. Correct all six before continuing; this is a supplemental readiness check, not a new module-level gate.

### 2.2 Learning objectives

By the end, independently:

- Explain digital sampling, quantization and encoding, using examples of images, sound and video.
- Distinguish raster images from vector representations; interpret width, height, resolution, pixel, channel and sample bit depth.
- Calculate the tightly packed raw size of a raster image and identify the assumptions required by the calculation.
- Explain audio sampling rate, PCM, channel count, audio frames, sample depth and bit rate; calculate raw audio size and duration-related quantities.
- Explain video frames, frame rate, timing and pixel format; calculate raw frame size, data rate, duration and total raw payload.
- Estimate encoded media payload from average bit rate and duration, accounting separately for audio streams and container overhead.
- Distinguish file format, codec, container, extension, raw data and decoded representation.
- Inspect the three trusted Case G media assets, or interpret their supplied properties, without altering originals or installing software.
- Explain why a small encoded file can produce a much larger decoded representation, and why encoding quality and file integrity are distinct.

### 2.3 Study sequence and evidence rules

Read sections 3–8 in order; reproduce the original two diagrams; solve the examples by hand before checking the answers; perform the bounded inspection in section 10 if a safe route is available; complete the independent exercises and record the mastery decision in [learning-notes.md](learning-notes.md).

Use the module conventions: **S** = supplied scenario or fixture information; **C** = calculated expectation; **D** = documented fact; **O** = your own observation; **I** = inference; **U** = unknown or unavailable; **V** = author verification, not your observation. A reference value remains S/C/V even when you copy it into your notebook. **M** = independently master; **A** = accurate awareness; **D (depth)** = defer implementation. The lesson uses M for the calculations and foundational distinctions, A for advanced representation options, and defers implementation of codecs and signal-processing algorithms. Evidence label D and depth label D are separate conventions.

## 3. Foundations: from physical information to stored bytes

### 3.1 Signals, samples and quantization

A physical signal is a measurable quantity that varies with position or time. Light intensity, color-related measurements and air-pressure variations are examples. A digital representation uses discrete values that a computer can encode as bits.

**Sampling** means taking measurements at selected positions or times. A raster image samples a spatial grid; digital audio samples sound over time; video represents images at successive presentation times. Real sensors and acquisition pipelines may perform additional processing, so this is a simplified educational model, not a universal hardware design.

**Quantization** means representing a measurement using a finite set of numerical levels. For an unsigned integer sample of `d` bits, there are `2^d` possible bit patterns. An 8-bit unsigned sample has 256 possible values, from 0 through 255. A signed 16-bit two's-complement PCM sample has 65,536 possible codes, from −32,768 through 32,767. The interpretation of the values depends on the representation; these are not universal physical amplitude or brightness units.

**Encoding** specifies how numerical information is represented in stored bytes. An encoding may be uncompressed, losslessly compressed, or lossy. A decoder interprets an encoding to recover the represented values (exactly or approximately, depending on the encoding).

```text
Physical scene or sound (conceptual source)
    -> sample at discrete positions and/or times
    -> quantize values into supported numerical levels
    -> encode numerical representation into bytes
    -> package/store as a file where applicable
    -> read and decode according to format
    -> numerical values for display, playback or analysis
```

A finite spatial or temporal sampling grid cannot represent every detail of the original continuous signal. Quantization also has finite precision. An increase in sample count or stored depth can improve representation in suitable circumstances but does not automatically improve the original source quality. Detailed sampling theory, aliasing, filtering, reconstruction and color science are deferred.

### 3.2 Representation layers and four different sizes

| Quantity | What it describes | Example |
|---|---|---|
| Raw sample payload | Bytes for numerical values in a declared layout, excluding overhead unless stated | RGB8 pixel bytes |
| Encoded stream payload | Bytes in the encoded media stream(s) | Compressed video and audio streams |
| Logical file size | All bytes of the stored file, including applicable container structures, metadata and padding | Size of `clip.mp4` in file properties |
| Allocated storage or runtime memory | Filesystem allocation, or memory used by decoded data and processing | Allocated blocks; decoded frames and buffers |

These quantities need not be equal. Filesystem allocation depends on storage mechanisms discussed in Lesson 04. Decoded memory depends on actual output representation, stride, data type, number of buffers and processing. A raw-payload calculation is not a complete estimate of RAM or GPU memory.

### 3.3 Units and notation

| Symbol/unit | Meaning |
|---|---|
| b, bit | Binary digit; distinguish lowercase b from uppercase B |
| B | Byte, 8 bits |
| kB, MB, GB | 1,000; 1,000,000; 1,000,000,000 B respectively |
| KiB, MiB, GiB | 1,024; 1,048,576; 1,073,741,824 B respectively |
| Hz, kHz | Events per second; 1 kHz = 1,000 Hz |
| s, ms | Seconds; 1 ms = 0.001 s |
| kb/s, Mb/s | 1,000 and 1,000,000 bits per second respectively |
| B/s, MB/s | Bytes per second, or millions of bytes per second |
| fps | Video frames per second |
| W, H | Raster width and height, in pixels |
| C, d | Number of channels and stored bits per sample in the stated representation |
| f_s, f, t | Audio sampling rate per channel, video frame rate, duration in seconds |
| R | Bit rate in bit/s unless explicitly labeled otherwise |

Multiply bits by sample counts, divide by 8 exactly once to obtain bytes, and convert to MB or MiB only after calculating the byte total. For examples assuming a tightly packed representation, total bits must be divisible by 8; row padding, separately packed rows, alignment or storage words may require additional accounting in real layouts. Do not round intermediate values prematurely. Approximate conversions below are rounded to four decimal places when useful.

## 4. Digital images: raster and vector representations

### 4.1 Pixels, dimensions, channels and bit depth

A **raster** is a rectangular grid of pixels. A pixel (picture element) is a position in that grid with numerical sample information. Width W is the number of columns, height H is the number of rows. Spatial image resolution in this lesson refers to dimensions such as 1920 × 1080 pixels, not physical print dimensions or display density.

A channel is a component of the pixel representation. A grayscale image can contain one intensity channel; an RGB image has red, green and blue channels; RGBA adds an alpha channel, which can represent opacity. An indexed-color image stores indices into a palette rather than necessarily storing three color samples at every pixel. Other pixel formats may store components with different precisions or spatial sampling grids.

| Representation (stated simple model) | Samples per pixel | Bits per sample | Raw bits per pixel | Raw bytes per pixel |
|---|---:|---:|---:|---:|
| Grayscale8 | 1 | 8 | 8 | 1 |
| RGB8 | 3 | 8 | 24 | 3 |
| RGBA8 | 4 | 8 | 32 | 4 |
| RGB16 | 3 | 16 | 48 | 6 |

The notation RGB8 here means 8 bits per component, not 8 bits per entire pixel. An 8-bit RGB component has 256 possible unsigned codes; three independent 8-bit components admit `256^3 = 16,777,216` code combinations. This does not establish the number of perceptually distinct colors, display gamut, or effective sensor precision. A 16-bit channel increases code space but not necessarily useful detail.

A **vector representation**, by contrast, describes geometry such as paths, points, shapes and fills. For example, a vector circle may be represented by its center, radius and drawing attributes rather than a stored grid of pixels. Rendering it at 640 × 480 versus 1920 × 1080 produces different raster dimensions. SVG is an example of a vector-oriented format that may also embed raster content. A vector file's length cannot be calculated simply by multiplying the displayed width and height.

```text
Raster representation                  Vector representation
rows of numerical pixels               shape + coordinates + attributes
        |                                         |
        v                                         v
interpret pixel format                  rasterize at selected dimensions
        |                                         |
        +--------------> display / pixel grid <--+
```

### 4.2 Raw raster size formula (M)

For a tightly packed, interleaved raster with uniform sample depth, full-resolution channels and an integral total byte count:

- Pixel count `N = W × H`.
- Sample count `N_samples = W × H × C`.
- Raw bits `B_bits = W × H × C × d`.
- Raw bytes `B_raw = W × H × C × d / 8`.

Assumptions: no row padding, alignment overhead, headers, metadata, compression, or subsampling. Width and height are counts, C is samples per pixel and d is bits per sample. The calculation is dimensionally consistent: pixels × samples/pixel × bits/sample = bits; dividing by 8 bits/byte produces bytes.

### 4.3 Worked example: 1920 × 1080 RGB8 (S/C)

1. Pixel count: `1920 × 1080 = 2,073,600 pixels`.
2. Sample count: `2,073,600 × 3 = 6,220,800 samples`.
3. Bits: `6,220,800 × 8 = 49,766,400 bits`.
4. Bytes: `49,766,400 / 8 = 6,220,800 B`.
5. Decimal size: `6,220,800 / 1,000,000 = 6.2208 MB`.
6. Binary size: `6,220,800 / 1,048,576 ≈ 5.9326 MiB`.

This is the raw RGB8 payload, not a prediction of JPEG size, PNG size or total working memory. If both dimensions double and the other parameters remain fixed, the number of pixels and payload increase by a factor of four, not two.

### 4.4 Original roadmap tile diagram and encoded size (S/C)

```text
2×2 conceptual RGB tile (each cell contains R,G,B samples)
+------------+------------+
| 10,20,30   | 10,20,30   |
+------------+------------+
| 10,20,30   | 10,20,30   |
+------------+------------+
4 pixels × 3 samples × 1 B/sample = 12 B raw pixel payload
          -> PNG encoding + chunks/overhead -> actual encoded file
```

This simplified tile also matches the values of the supplied fixture. The row-major interleaved conceptual raw bytes are `0A 14 1E` repeated four times (decimal 10, 20, 30). This is not the on-disk PNG byte sequence. The actual `tile.png` contains 79 B, including its encoded image and format structure. The difference `79 − 12 = 67 B` is the difference in total lengths, not necessarily the exact amount of header overhead: the encoded image payload itself may have a different length from the raw bytes.

### 4.5 PNG, JPEG and layout constraints

| Topic | Foundational interpretation |
|---|---|
| PNG (Portable Network Graphics) | Lossless compressed raster representation for supported image types, including applicable grayscale, indexed and truecolor images and alpha. File structure includes chunks, which carry information such as dimensions and encoded image data. |
| JPEG | Typical photographic JPEG workflows use lossy compression; some JPEG-family modes and technologies support other behavior. Quality settings and image content affect stored size. |
| Header and metadata | Information that helps decoders interpret the file; dimensions, profiles and auxiliary data may be present, depending on the format. |
| Pixel format | Numerical sample layout and interpretation. RGB, RGBA, indexed color and chroma-subsampled formats do not have one universal bytes-per-pixel formula. |
| Row stride/padding (A) | A memory buffer may reserve more bytes per row than the useful pixels occupy; raw packed payload then differs from buffer size. |

For a supplied hypothetical RGB8 raster 3 pixels wide and 2 rows high, the tightly packed payload is `3 × 2 × 3 = 18 B`. If a particular memory layout uses 12 bytes per row (9 useful bytes and 3 padding bytes), its two-row buffer occupies 24 B. This padding example is an assumed layout, not a rule for PNG or every operating system. For packed sub-byte samples, calculate actual row packing rather than blindly rounding an entire image once.

Lossless decoding can reproduce the represented sample information while a new encoding of the same image produces different file bytes. Matching pixels, matching appearance and matching SHA-256 hashes are different properties. Never use image re-encoding as a file-integrity test. Lossless and lossy compression are developed further in Lesson 12.

## 5. Digital audio: samples, frames and PCM

### 5.1 Sound as a numerical time sequence

Sound consists of variations in pressure that propagate through a medium. A microphone and conversion system can represent an acoustic signal as a sequence of numerical measurements. The **sampling rate** `f_s` is the number of samples per second **per channel**. A rate of 44.1 kHz means 44,100 sampling instants per second for each channel.

**PCM** (pulse-code modulation) represents quantized sample values as numerical codes. In this lesson, the size examples use constant-rate uncompressed integer PCM with the stated number of stored bits per sample, packed without padding. Other sample formats exist; for example, a format may store 24 useful bits in a 32-bit word. The calculation must use the actual storage layout.

A **channel** represents one stream of sample values, such as one mono channel or the left and right channels in a stereo representation. An **audio frame** in the PCM examples contains one sample from each channel at a sampling instant. It is not an encoded codec frame or a video image.

```text
Sampling instant    0          1          2          3
Mono                m0         m1         m2         m3
Stereo left         L0         L1         L2         L3
Stereo right        R0         R1         R2         R3
Interleaved stereo: [L0,R0]    [L1,R1]    [L2,R2]    [L3,R3]
                     frame 0    frame 1    frame 2    frame 3
```

Four stereo sampling instants produce four audio frames and eight individual channel samples. For packed PCM16, each channel sample occupies two bytes, each stereo frame occupies four bytes, and the illustrated payload occupies 16 B. The numerical labels are placeholders, not literal sound values.

### 5.2 Original roadmap audio diagram

```text
Sound wave -> discrete samples per channel -> quantized numerical values
           -> PCM byte representation -> WAVE container (example)
           -> lossless FLAC or lossy MP3 encoding (different alternatives)
```

Interpret the last line as alternative encoding choices from the numerical audio samples, not a mandatory operation on a WAVE file. The branches may be separate storage paths:

```text
Quantized audio samples
    |-- PCM encoding -> WAVE file (example)
    |-- FLAC lossless audio encoding -> FLAC file (example)
    +-- MP3 lossy audio encoding -> MP3 file (example)
```

The representation, encoding and file format are related but not interchangeable terms.

### 5.3 Constant-rate PCM calculations (M)

Given `f_s` samples/s/channel, `C` channels, `d` stored bits/sample, `t` seconds:

- Audio frames: `N_frames = f_s × t` (assuming integral frame count).
- Total individual samples: `N_samples = f_s × t × C`.
- Bits per audio frame: `C × d`.
- Raw bit rate: `R = f_s × C × d` bit/s.
- Raw byte rate: `R / 8` B/s.
- Payload length: `B_raw = f_s × t × C × d / 8 = R × t / 8` B.
- If the raw payload and rate are known, `t = B_raw × 8 / R` seconds (R > 0).

The model excludes headers, chunk metadata, alignment padding, compression, and other streams. If actual frame count is available, using the actual count is preferable to calculating from a rounded duration. For constant rate with exact count, `t = N_frames / f_s`.

### 5.4 Worked example: 44.1 kHz stereo PCM16 for 10 seconds (S/C)

1. Convert sampling rate: `44.1 kHz = 44,100 samples/s/channel`.
2. Frames: `44,100 × 10 = 441,000`.
3. Individual samples: `441,000 × 2 = 882,000`.
4. Raw bit rate: `44,100 × 2 × 16 = 1,411,200 bit/s` (1.4112 Mb/s).
5. Raw payload: `1,411,200 × 10 / 8 = 1,764,000 B`.
6. Decimal size: `1.764 MB`; binary size: `≈ 1.6823 MiB`.

Do not multiply the rate by channel count a second time after computing R. Stereo describes two channels, not twice the duration.

### 5.5 Worked example: supplied `tone.wav` (S/C/V reference)

The fixture uses signed little-endian PCM16, mono, 8,000 samples/s/channel, 800 audio frames and 0.1 s of silence.

- Duration: `800 / 8000 = 0.1 s`.
- Bit rate: `8000 × 1 × 16 = 128,000 bit/s`.
- Payload: `800 × 1 × 16 / 8 = 1,600 B`.
- Actual WAVE file length: 1,644 B.
- For this fixture, non-sample bytes: `1644 − 1600 = 44 B`.

The 44-byte overhead is specific to the generated file. WAVE files can have additional chunks, metadata, different headers or other encodings; do not assume every WAV file has a 44-byte header. Silence consists of numerical samples here; it is not an empty file and does not require zero raw PCM bytes. Do not raise the device volume in an attempt to hear the intentionally silent fixture.

### 5.6 Audio formats and quality trade-offs

| Term | Role | Implication |
|---|---|---|
| WAVE/WAV | Audio file container/format, commonly carrying PCM but also supporting other encodings | Check actual encoding, sampling rate and channels. |
| PCM | Numerical audio sample encoding used for these raw calculations | Fixed bit rate under the declared constant-rate packed model. |
| FLAC (Free Lossless Audio Codec) | Lossless audio coding and associated stream/file format | Intended to reconstruct the encoded source sample information without loss; encoded size depends on content. |
| MP3 (MPEG Audio Layer III) | Common lossy audio encoding and file representation | May reduce size substantially; source sample values are not guaranteed to be exactly recoverable. |

Increasing sampling rate, stored sample depth or channel count increases the uncompressed payload in direct proportion when the other factors are fixed. This does not recreate information absent from the source or ensure perceived quality. A recording's usefulness for speech recognition may also depend on noise, microphone characteristics, language, clipping and recording conditions. These are engineering considerations, not a signal-processing tutorial.

## 6. Digital video: frames, pixel format, timing and streams

### 6.1 Video representation

Video represents visual content over time. Each displayed frame is a raster image with a width, height and numerical pixel representation. Frame rate describes the number of frames per second in a stated constant-rate example. Duration describes the playback interval. Real media can have variable frame timing, presentation timestamps and multiple streams; multiplying rounded duration by a nominal fps may not recover the exact frame count.

```text
Time (constant frame interval, conceptual)
  0         1/f         2/f                 ...
[frame 0] [frame 1]   [frame 2]             [frame N-1]
  |         |           |                     |
  +---------+-----------+---------------------+
                    video encoding
                         |
               encoded video stream
```

A stream is a sequence of encoded data with a particular role, such as video or audio. Encoders may use relationships across frames as well as within individual frames. A video file may additionally contain audio, subtitles, timing tables and other metadata. The encoded stream length is not obtained by simply counting pixels unless the encoding and layout are known to be raw.

### 6.2 Raw frame, data-rate and duration formulas (M)

For constant frame rate `f` frames/s, duration `t` s, integral frame count and a fixed tightly packed full-resolution raster of W × H pixels, C channels and d bits/sample:

- Raw frame size `F = W × H × C × d / 8` B/frame.
- Frame count `N = f × t`.
- Raw byte rate `Q = F × f` B/s.
- Raw bit rate `R_raw = 8 × F × f` bit/s.
- Raw video payload `B_video = F × N = Q × t` B.

This model excludes audio, container metadata, padding, compression and chroma subsampling. For other pixel formats, first calculate F from their actual plane layout or supplied bytes per frame, then multiply by the actual frame count. These formulas do not estimate the size of a compressed file merely from resolution and duration.

### 6.3 Worked example: 1280 × 720 RGB8, 30 fps, 5 seconds (S/C)

| Step | Calculation | Result |
|---|---|---:|
| Pixels/frame | `1280 × 720` | 921,600 |
| Raw frame bytes | `921600 × 3 × 8 / 8` | 2,764,800 B |
| Frame count | `30 × 5` | 150 |
| Raw byte rate | `2,764,800 × 30` | 82,944,000 B/s |
| Raw bit rate | `82,944,000 × 8` | 663,552,000 bit/s |
| Total raw payload | `2,764,800 × 150` | 414,720,000 B |
| Unit conversion | `/ 1,000,000` or `/ 1,048,576` | 414.72 MB ≈ 395.5078 MiB |

The raw video rate here is 663.552 Mb/s. That is not the encoded video bit rate. A 30 fps clip does not necessarily occupy the same number of bytes per frame after encoding; encoded frame sizes can differ greatly.

### 6.4 Pixel formats: planar YUV 4:2:0 awareness (A, fixture arithmetic M)

A common representation in video is informally called YUV. In the digital `yuv420p` example, Y is the luma-related component and U/V conventionally refer to two chroma components (commonly digital Cb and Cr). Rather than assigning three equally sampled components to every pixel, chroma subsampling reduces spatial chroma sample counts. This introductory counting model does not teach color conversion or chroma siting.

For planar 8-bit 4:2:0 with even width W and height H, a full-resolution Y plane contains `W × H` samples; each chroma plane contains `(W/2) × (H/2)` samples. Each sample is one byte. For the 16 × 16 fixture:

```text
Y plane:   16 x 16 = 256 samples (full spatial grid)
U plane:    8 x  8 =  64 samples (half width and height)
V plane:    8 x  8 =  64 samples (half width and height)
                       ---
                      384 bytes per frame (8-bit, no padding)
```

Thus one frame contains `256 + 64 + 64 = 384 B`; two frames contain 768 B. In general, this narrowly specified even-dimension model yields `W × H × 3/2` B/frame. It is not the general formula for odd dimensions, higher depths, padded planes, other subsampling schemes, or all H.264 streams. The decoded output may be converted to RGB or another format, changing its raw size.

The supplied MP4 file is 1,591 B, contains an H.264 video stream, 16 × 16 pixels, `yuv420p` (8-bit), two frames, 2 fps over 1 s, and no audio. The tiny encoded file exceeds the calculated unpadded decoded payload. This is possible because the stored format has encoding structures and container overhead. It is not evidence that H.264 generally expands video, and `768/1591` must not be reported as a universal codec compression ratio.

## 7. Encoded multimedia bit rate, file size and compatibility

### 7.1 Codec versus container versus format

A **codec** (coder/decoder) implements a media encoding/decoding method. H.264/AVC and AV1 are video coding examples; MP3 and FLAC are audio coding examples. A **container** defines how streams, timing and associated information are packaged together; MP4 and Matroska (often `.mkv`) are examples. WAVE is an audio container example. Some terms name both an encoding and an associated file/stream representation, so identify the role in context instead of forcing all formats into exclusive categories.

```text
Raw video frames -> video encoder -> encoded video stream --+
                                                            |
Raw audio samples -> audio encoder -> encoded audio stream -+--> container
                                                            |       |
Timing / optional subtitles / metadata ---------------------+       v
                                                             stored file
                                                                  |
                                               container reader separates streams
                                                                  |
                                       corresponding decoders interpret each stream
                                                                  |
                                               decoded images / samples / timing
```

Packaging is sometimes called multiplexing; separating streams is demultiplexing (awareness). The diagram shows a typical conceptual multimedia workflow, not a mandatory implementation. A container may hold only one stream; the fixture MP4 contains no audio. Different containers permit different codec combinations and profiles. The same extension does not establish the stream codec, bit depth, profile, or whether an installed player supports it. A player can recognize the container yet be unable to decode a stream. Conversely, support for a codec does not imply support for every container or profile carrying it.

| Example | Primary role in this lesson | Extension/compatibility caveat |
|---|---|---|
| `.png` | PNG raster image format | Verify actual format; do not infer dimensions from suffix. |
| `.jpg` / `.jpeg` | Common JPEG image representation | Encoding settings and profiles differ. |
| `.wav` | WAVE audio container | PCM is common, not universal. |
| `.flac` | FLAC lossless audio file/stream | Actual properties still need inspection. |
| `.mp3` | MPEG Audio Layer III audio representation | Bit rate and channel mode can vary. |
| `.mp4` | MP4 container | Does not uniquely determine codec, audio presence or playback support. |
| `.mkv` | Matroska container | Can carry a variety of stream encodings, subject to specification and tool support. |
| H.264/AVC, AV1 | Video coding methods | A codec name is not a unique filename extension or exact raw pixel format. |

### 7.2 Average encoded bit rate formula (M)

Bit rate is the number of bits per unit time, not a file-size unit. Constant bit rate is a simplified assumption; variable bit rate means the rate changes over time. For a stream with average encoded bit rate R measured over duration t, its bit count over that interval is approximately `R × t` when R or t are estimated. For multiple streams covering the same interval, and no other data:

`B_encoded_payload ≈ (R_video + R_audio + R_other) × t / 8` B.

If streams cover different intervals, compute each payload separately over its own duration and add the results. Actual file size also includes applicable container structure, metadata, padding or other data. Use an overall file-average rate only with its documented definition: it may already include overhead and all streams, so adding audio or overhead again would double count. If measuring average **whole-file** rate from a known length and duration, `R_file = file_bytes × 8 / t`; this is not the same as a video-only stream rate.

### 7.3 Worked example: video 4 Mb/s + audio 128 kb/s for 60 seconds (S/C)

1. Video: `4 Mb/s = 4,000,000 bit/s`.
2. Audio: `128 kb/s = 128,000 bit/s`.
3. Combined rate: `4,128,000 bit/s`.
4. Bits over duration: `4,128,000 × 60 = 247,680,000 bits`.
5. Payload: `247,680,000 / 8 = 30,960,000 B = 30.96 MB`.

Separate check: video contributes 30,000,000 B; audio contributes 960,000 B. Their sum agrees. This is an encoded stream payload estimate excluding container overhead and additional streams. It is not a promised exact file size. A 4 Mb/s video bit rate must not be multiplied by frame size or fps again.

### 7.4 Why encoded media can have different lengths

Two files with the same resolution and duration may have different codecs, encoded bit rates, complexity, keyframe arrangements, quality settings, audio tracks and metadata. Variable-rate streams may devote more data to difficult scenes and less to simpler scenes, depending on encoder settings. The format/codec may also use a different color or sample representation. Even lossless compression has content-dependent size and overhead.

These are reasons to inspect the actual file size, rather than infer it from extension or resolution. The details of prediction, transform coding, quantization settings, motion estimation and codec optimization are deferred. Quality comparison requires criteria appropriate to the application and source; an encoded file's size alone is not a quality metric.

## 8. Calculation workflow and engineering estimation

### 8.1 Reusable calculation checklist

1. Identify the quantity requested: raw payload, encoded stream bytes, logical file bytes, allocation, or memory.
2. Write the declared representation: width, height, channels, stored bits/sample, pixel layout, sampling/frame rate, duration and whether compression or overhead is included.
3. Convert prefixes to base units (e.g., 48 kHz = 48,000 samples/s/channel; 2 Mb/s = 2,000,000 bit/s).
4. Calculate sample or frame counts first; calculate bits or bytes per frame/sample; multiply only the required factors.
5. Divide bits by 8 exactly once. Keep B/s distinct from bit/s.
6. Convert the final size to MB/MiB if requested; label approximate values and check by a second method.
7. State exclusions and compare with actual metadata only when available; do not claim a theoretical value is observed.

### 8.2 Mandatory additional roadmap exercises (S/C)

Solve these on paper before reading the checks.

| Scenario | Method | Check |
|---|---|---:|
| 640 × 480 RGBA8 raster, tightly packed | `640 × 480 × 4 × 8 / 8` | 1,228,800 B |
| 48 kHz stereo PCM24, 2 s, packed 24-bit samples | `48000 × 2 × 24 × 2 / 8` | 576,000 B |
| Encoded average 2 Mb/s for 8 s, payload only | `2,000,000 × 8 / 8` | 2,000,000 B |

The first result is 307,200 pixels with four bytes per pixel. The second has 96,000 audio frames, 192,000 individual samples and three bytes per sample; `192,000 × 3` verifies the result. The third has 16,000,000 bits total. The `8 s` in the numerator and the `8 bits/byte` denominator are different quantities with different units.

### 8.3 Storage and transfer planning examples

Suppose a planned synthetic collection has 100 raw RGB8 rasters of dimensions 800 × 600 (no overhead). One is `800 × 600 × 3 = 1,440,000 B`; 100 contain `144,000,000 B = 144 MB`. These are paper-only estimates, not permission to generate a dataset beyond module limits. If an encoded collection's actual known sum is 25 MB and a hypothetical link sustains 10 Mb/s for the entire transfer, ideal payload time is `25,000,000 × 8 / 10,000,000 = 20 s`. It excludes protocol overhead, latency, rate variation, congestion, retry and encoding/decoding time. It is not a network test.

For a separate supplied scenario, one tightly packed 1920 × 1080 RGB8 image requires 6,220,800 B of raw samples. If four such decoded images were held simultaneously in that representation, their sample payload would be 24,883,200 B. A processing pipeline can allocate more memory for conversion, tensors, copies or intermediate computation. Actual model memory, batching and tensor dtype/layout are reserved for later engineering modules. Do not extrapolate GPU capacity from this simple payload alone.

## 9. Canonical multimedia fixtures: Case G (also common to I/P/M)

The three media assets are shared byte-for-byte between the four cases. Their properties below are supplied and verified reference values, not a measurement on your machine. Use the canonical case contract in the module roadmap, not newly downloaded files. The fixture script and creation route are in the roadmap and guided lab; there is no new generation script or codec installation requirement in this lesson.

| Relative path from `dataset/` | Encoded logical length (S/V) | Supplied properties (S/V) | Calculated raw sample payload (C) |
|---|---:|---|---:|
| `media/tile.png` | 79 B | PNG; 2 × 2 pixels; RGB, 8 bits/sample; each pixel (10,20,30) | 12 B |
| `media/tone.wav` | 1,644 B | RIFF/WAVE; signed little-endian PCM16; mono; 8,000 Hz; 800 frames; 0.1 s; silence | 1,600 B |
| `media/clip.mp4` | 1,591 B | MP4; H.264; 16 × 16; 8-bit planar YUV 4:2:0; two frames; 2 fps; 1 s; no audio | 768 B |

The encoded logical lengths sum to `79 + 1644 + 1591 = 3314 B`. The stated raw sample payloads sum to `12 + 1600 + 768 = 2380 B`; this is only a sum of three particular raw representations, not storage allocation or actual concurrent memory consumption. It does not imply any universal compression ratio. The PNG signature is `89 50 4E 47 0D 0A 1A 0A`. WAVE's RIFF/WAVE structure and MP4's container structures require appropriate interpretation; a signature alone does not prove full validity.

### 9.1 Canonical SHA-256 references

These SHA-256 digests apply to the complete exact file bytes, not just decoded samples. They are supplied references and must not be recorded as your own measured hashes. Actual hash generation and restore verification are developed in Lesson 15 and the guided lab.

| Relative path | SHA-256 (S/V) |
|---|---|
| `media/tile.png` | `391bd6997c169f75e81c06d47031e13c1ee5df527107c044c6689086edee5776` |
| `media/tone.wav` | `c726d333dd159a31423f3480dbb1c5c4a9dfcd30efe1f7e12ade390dc92e8908` |
| `media/clip.mp4` | `4d9775fe3b5f265be149321209075aee3d61eca9be580ca498ae808515936420` |

Do not attempt to recreate identical assets by manually saving a similar image, sound or video. Encoding settings and format metadata may differ. If the exact fixtures are unavailable, use the supplied values for the paper exercise and record live observation fields U. You must not fabricate an O value or claim that a thumbnail, playback or property display proves the complete bytes match the canonical manifest.

## 10. Safe practical activity: read-only multimedia inspection

### 10.1 Safety and environment

Follow the [module README](README.md) and the roadmap's safety contract. Use one chosen Windows, macOS or Linux route. The learner must have a private, locally writable, non-synced workspace and normal privileges. Only inspect the known tiny canonical assets provided for the module. Do not select real personal photographs, recordings, online media, shared or production datasets, unknown links or application system files.

Confirm available storage of at least 128 MiB and no low-space warning. The case contains no more than the nine allowlisted regular files, each at most 1 MiB and total at most 4 MiB. The full case workspace ceiling is 32 MiB logical contents and 100 created files. Run at most one small foreground operation at a time; no benchmark, parallel workload or memory stress. Stop a command/helper if it exceeds 30 s, with normal cancellation only. These are procedural resource bounds, not an OS-enforced resource sandbox.

For this lesson, do not edit, normalize, transcode, re-encode, rename, move, delete, or overwrite media. Do not make test recordings, adjust permissions, mount storage, download codecs, install tools, access private metadata, or process untrusted media. A normal read may update access-related metadata under some filesystem policies; it does not intentionally modify file contents. If the safe organized dataset does not exist yet, use the reference worksheet; full dataset organization is reserved for [guided lab](Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md). If an unexpected item, ambiguous path, link, security prompt, unexpected process, unsupported format, unavailable tool or low-space condition arises, stop the relevant activity and use the supplied route. Never force access or elevate privileges.

### 10.2 Choose one supported route

Prefer the operating system's existing file manager and trusted built-in viewer. No programming and no terminal command are necessary. Inspect only the three exact names after visually confirming the intended case folder and that the paths are ordinary regular files in the intended namespace.

| Platform | Read-only starting point | Limitations |
|---|---|---|
| Windows | File Explorer Properties, including Details when available; use an already installed trusted local viewer/player for known media | Field availability and playback support depend on OS, codecs and file format; close properties without editing. |
| macOS | Finder Get Info and an existing trusted local viewer/player; inspect available media information | UI may round file size, show limited timing/codec fields or omit details. |
| Linux | File manager Properties and trusted local viewer/player if already installed | Desktop environment and installed format support vary. |
| Paper fallback | Use section 9 supplied properties and solve all calculations | Label S/C/V, record O as U; not evidence of actual inspection. |

No unfamiliar terminal commands or additional dependencies are required. Do not use online conversion/validation services. An already installed trusted media inspection tool may be used only if the mentor has approved its read-only use with these exact fixtures; otherwise use the GUI or supplied values. Author-side verification tools are not learner prerequisites.

### 10.3 Procedure and evidence

1. Confirm the sandbox alias privately. Ensure the target path is the known media folder, not a backup, restore or unknown link. Confirm scope and free space before opening any asset.
2. Inspect the logical lengths of `tile.png`, `tone.wav` and `clip.mp4` in bytes where the tool exposes them. If only rounded units are displayed, record the displayed units and leave exact observed byte length U.
3. Inspect the PNG dimensions and available color/sample fields. Record only fields the tool actually reports. Opening or viewing the tiny PNG does not demonstrate every property of the complete file or its hash.
4. Inspect the WAV duration, channel count, sampling rate, sample depth and encoding if exposed. Silence is intentional. Do not use headphones or higher volume to test it; playback is optional and only normal safe volume if used.
5. Inspect MP4 duration, dimensions, frame rate, codec, pixel format and stream information if available. If playback fails, record that specific tool's observed failure (O) without concluding the file is corrupt; codec support and cause may be U. A thumbnail is not evidence that both frames decoded successfully.
6. Calculate the stated raw payloads and compare with the reference logical lengths. Keep actual O values separate from C and S/V. When duration is rounded, use the supplied exact duration for the calculation and identify that assumption.
7. If an observed exact logical length differs from the reference, preserve the original, record the discrepancy and possible explanations as I, and leave integrity unresolved until actual byte/hash checks. Do not modify the baseline or regenerate data to make the observation agree.
8. Close all viewers normally; record tool/route and limitations in the worksheet and [learning-notes.md](learning-notes.md). No cleanup or deletion is required here. Keep sanitized evidence only.

### 10.4 Metadata and calculation worksheet (complete yourself)

**Run context:** date/time zone ___; case alias ___; platform and tool/version if exposed ___; preflight result ___; route (GUI or paper) ___; limitations ___ .

| Asset / field | S/V reference | O observation or U | C result or I explanation |
|---|---|---|---|
| PNG logical file length | 79 B | ___ | ___ |
| PNG dimensions / channels / depth | 2 × 2 / RGB / 8 | ___ | ___ |
| PNG raw sample payload | — | Not an observation | ___ |
| WAV logical file length | 1,644 B | ___ | ___ |
| WAV rate / channels / stored depth | 8,000 Hz / 1 / 16 | ___ | ___ |
| WAV frames / duration | 800 / 0.1 s | ___ | ___ |
| WAV codec / raw payload | PCM16 | ___ | ___ |
| MP4 logical file length | 1,591 B | ___ | ___ |
| MP4 dimensions / timing | 16 × 16 / 2 fps / 1 s | ___ | ___ |
| MP4 codec / pixel format / stream count | H.264 / yuv420p / 1 video, no audio | ___ | ___ |
| MP4 unpadded raw sample payload | — | Not an observation | ___ |

Write a two-sentence conclusion separating what was observed (if anything), what was supplied/calculated, and what remains unknown. Do not include real user names, full paths, personal media, serial numbers or other identifying information. A paper-only worksheet is acceptable for Lesson 11 when appropriate; it does not pass later mandatory live hash/restore gates.

## 11. Industry relevance and engineering trade-offs

| Engineering area | Why these foundations matter |
|---|---|
| Software and backend engineering | Recognize declared media properties, validate uploads and estimate payload limits without trusting filename extensions. |
| Data engineering | Define media contracts, inventory encoding/metadata, preserve raw sources and select appropriate storage representations for downstream consumption. |
| Distributed systems | Account for network bandwidth, encoded size, transfer time, decoding cost and consistency of representations across services. |
| DevOps, SRE and platform engineering | Bound memory/disk use, observe media processing failures, choose supported runtime decoder dependencies and distinguish source size from processing footprint. |
| Computer vision and ML | Understand raster dimensions, color components and decoded sample counts before preprocessing; avoid mistaking compressed storage bytes for numerical input shape. |
| Speech and audio ML | Understand channel and sample-rate assumptions, timing, sample representation and source quality before later transformations. |
| Generative AI and multimodal AI | Reason about document images, audio/video inputs, conversion boundaries and resource budgets without assuming media file size predicts token count. |
| MLOps and AI infrastructure | Track reproducible input artifacts, data provenance, quality and storage/compute trade-offs; preserve exact source bytes where required. |

For example, a data pipeline that accepts a file solely because it ends in `.mp4` may fail later when the stream encoding is unsupported. A model preprocessing stage that assumes every frame is RGB8 may miscalculate buffer size for YUV input. A compressed speech dataset may reduce transfer cost but require decode compute, and lossy artifacts may affect downstream tasks. A system must document the input contract, format support and validation boundary instead of assuming a file extension guarantees semantics.

Choose representations according to use case: exact preservation versus acceptable loss, decode complexity, interoperability, fidelity, capacity and transfer requirements. The smallest file is not necessarily the best representation for accuracy, training reproducibility or operating cost. No one codec is ideal for every workload. Detailed model-input tensors, signal processing, computer vision, audio resampling, codec implementation, media-service security architecture and GPU inference optimization are deferred to their dedicated disciplines.

## 12. Common mistakes and diagnostic reasoning

| Mistake | Correct reasoning |
|---|---|
| Treat 1920 × 1080 as a byte count | It is pixel dimensions; calculate channels, stored depth and layout. |
| Assume all images use three channels | Grayscale, palette, RGBA and other layouts differ. |
| Confuse bit depth per channel with total bits per pixel | Identify what d refers to before multiplying. |
| Use the same RGB formula for YUV 4:2:0 | Calculate each plane's sample count under the stated subsampling model. |
| Multiply by eight to convert bits to bytes | Divide bits by eight; multiply bytes by eight to obtain bits. |
| Confuse 44.1 kHz with 44.1 samples/s | kHz is a factor of 1000. |
| Count two audio channels as twice the frame rate | Each PCM frame has one sample per channel at the same sampling instant. |
| Assume every WAVE header is 44 B | That is the supplied file's overhead; real WAVE structure varies. |
| Infer H.264 from `.mp4` | The container can hold different encodings; inspect the actual stream. |
| Use raw video rate as encoded bit rate | Encoded rate is a separate property of a particular stream. |
| Treat all advertised fps or durations as exact | Timing may be variable or rounded; prefer exact frame/timing evidence when available. |
| Add audio to a whole-file bit rate already including audio | Identify rate scope before combining streams. |
| Assume lossless re-encoding implies identical bytes | Equivalent represented samples can have different encoded file structures or metadata. |
| Infer integrity from playback or matching size | These do not prove exact bytes or authenticity. |
| Install codecs or transcode originals to solve a viewing error | Stop; use the trusted supplied properties and record tool limitations. |

**Diagnostic example:** A learner reports that the video is 768 B because the frame calculation gives 384 B × 2. The error is mixing C raw payload with O/S file size. The supplied logical file length is 1,591 B. If the player does not expose pixel format, the raw calculation uses the supplied `yuv420p` assumption; it does not establish that the learner measured raw memory.

## 13. Independent exercises

Attempt without the answer key. A calculator is permitted. All calculations are paper-only unless explicitly connected to the known bounded workspace. Do not generate large samples or test unknown files.

1. Explain sampling, quantization and encoding using a simple audio example. How do the three differ?
2. Give the number of possible bit patterns for an 8-bit sample and a 12-bit sample. Explain why more codes do not automatically imply better source quality.
3. Compute pixel count, total sample count, bits and bytes for a tightly packed 800 × 600 RGB8 raster.
4. Compute bytes for a 320 × 240 grayscale8 raster and a 320 × 240 RGBA8 raster. What is the size factor between them?
5. A tightly packed RGB8 image is 3 × 2 pixels; a hypothetical decoded buffer has row stride 12 B. Calculate packed size and buffer size. Why differ?
6. Compare raster and vector representation. Why is the source size of a vector drawing not determined by its displayed raster resolution?
7. Explain how the supplied 2 × 2 tile can have 12 raw sample bytes but a 79-byte PNG file. Does the difference equal precisely the PNG header length?
8. For 8 kHz mono packed PCM16 over 2 s, calculate frames, channel sample count, bit rate and raw byte payload.
9. For 48 kHz stereo packed PCM24 over 2 s, calculate frame count, sample count and payload; explain why a 32-bit storage word would change the result.
10. A constant-rate stereo PCM16 payload is exactly 192,000 B at 48 kHz. Calculate duration; exclude all headers.
11. Explain why a 0.1 s PCM silence recording is not an empty file. Identify the canonical WAV raw sample length and actual file length.
12. Calculate raw frame bytes, frame count, byte rate and total raw bytes for 640 × 480 RGB8, constant 10 fps, 3 s, excluding padding/audio.
13. Under the even-dimension 8-bit planar 4:2:0 model, calculate each plane's sample count for 32 × 16, and raw bytes for four frames.
14. An encoded video stream averages 5 Mb/s over 12 s. Estimate payload excluding container and audio. Why cannot you derive the stream codec from its extension?
15. Two encoded streams average 1.5 Mb/s (video) and 96 kb/s (audio), both lasting 20 s. Compute their combined payload bytes, excluding overhead; state all assumptions.
16. Explain the roles of H.264, MP4, Matroska and PCM WAVE. Why can recognizing a container fail to guarantee playback?
17. A local player reports the supplied `clip.mp4` has a 16 × 16 frame and shows a thumbnail, but does not report codec or frame count. Write a truthful O/S/U evidence note. Can you claim that all frames decoded or that SHA-256 matches?
18. A colleague claims a losslessly re-encoded PNG with identical pixel values must have the same file length and hash, and proposes overwriting the original. Explain the misconception, safe response, and appropriate later verification method.

## 14. Answer key and remediation

1. Sampling chooses measurement instants (e.g., 8000 per second per channel); quantization maps values to finite numerical codes; encoding represents those codes in bytes. Packaging adds file/stream structure as applicable. The processes are not interchangeable.
2. `2^8 = 256`, `2^12 = 4096` codes. More available levels may increase representable precision, but actual quality depends on acquisition, noise, source and processing.
3. Pixels `800 × 600 = 480,000`; samples `480,000 × 3 = 1,440,000`; bits `1,440,000 × 8 = 11,520,000`; bytes `1,440,000 B`. No padding, compression or headers.
4. Pixels `76,800`. Grayscale8 = 76,800 B; RGBA8 = 307,200 B. Four times the payload under the assumptions, not four times the actual encoded file length.
5. Packed `3 × 2 × 3 = 18 B`; buffer `12 × 2 = 24 B`. Each row uses 9 sample bytes plus 3 padding bytes, so padding adds 6 B in that buffer.
6. Raster stores a sampled pixel grid. Vector describes geometry and can be rendered to many resolutions. The vector source also depends on complexity, attributes, encoding and any embedded assets.
7. Four pixels × three samples × one byte = 12 B. PNG includes compressed data and format structures; 79 B is the complete stored file. The 67 B difference is not necessarily exactly header bytes because the encoded payload has its own length.
8. Frames `8000 × 2 = 16,000`, samples 16,000; rate `8000 × 1 × 16 = 128,000 bit/s`; bytes `128,000 × 2 / 8 = 32,000 B`.
9. Frames `48000 × 2 = 96,000`; total samples `96,000 × 2 = 192,000`; packed PCM24 = `192,000 × 3 = 576,000 B`. With an assumed 32-bit word for each sample it would be `192,000 × 4 = 768,000 B`, before any other overhead. The declared sample storage matters.
10. Rate `48000 × 2 × 16 = 1,536,000 bit/s`. `192,000 × 8 / 1,536,000 = 1 s`. Independent check: 48,000 frames × four B = 192,000 B.
11. Silence still contains 800 numerical sample values in this PCM fixture; `800 × 2 = 1600 B` raw samples, file length 1644 B. No evidence that the file is empty merely because no sound is audible.
12. Frame size `640 × 480 × 3 = 921,600 B`. Frames `10 × 3 = 30`. Byte rate `921,600 × 10 = 9,216,000 B/s`. Payload `921,600 × 30 = 27,648,000 B`, also `9,216,000 × 3`.
13. Y = `32 × 16 = 512`, U = `16 × 8 = 128`, V = 128. Frame = 768 B. Four frames = 3,072 B. Each sample is one byte and padding is excluded.
14. `5,000,000 × 12 / 8 = 7,500,000 B = 7.5 MB`. The container's extension does not uniquely establish the stream's codec or supported profile.
15. `(1,500,000 + 96,000) × 20 / 8 = 3,990,000 B = 3.99 MB`. Independent check: video 3,750,000 B + audio 240,000 B. Assume decimal bit-rate prefixes, stated average stream rates over equal 20 s intervals, no additional streams or overhead.
16. H.264 is a video coding method; MP4 and Matroska are container formats; PCM is an audio sample encoding and WAVE is a container that can carry PCM. A decoder must support the actual stream encoding/profile and container integration; recognizing one layer does not establish every other layer's compatibility.
17. Example for the supplied scenario: O (scenario-reported, not your observation): viewer shows 16 × 16 and a thumbnail. S/V: H.264, yuv420p, two frames from the reference. U: actual codec/frame count reported by this tool, full decode and hash equality. Do not transform the scenario into a learner observation. No claim of full decoding or matching hash follows.
18. Equivalent decoded pixels can be re-encoded with different metadata or encoding choices; same file bytes are not guaranteed. Do not overwrite the original or canonical baseline. Preserve it; compare exact file bytes or actual SHA-256 against the protected trusted reference in the later integrity workflow. Use a separate explicitly authorized disposable copy only in an appropriate later activity.

**Remediation:** If a unit error occurs, return to §3.3 and rewrite each quantity with units. For image and audio channel errors, redraw a single pixel or one audio frame. For video layout errors, draw the three sample planes before calculating. For encoded/raw confusion, label the quantity and input bit-rate scope before doing arithmetic. For compatibility or integrity errors, redraw the encoder/container/decoder diagram and explain the different verification layers. Then solve a fresh variant with different numbers without looking at the key, and record the error and retest in your notes. Never erase prior failed evidence to appear successful.

## 15. Mastery and completion criteria

The roadmap requires all core calculations correct, assumptions explicit, the common fixture properties identified, correct codec/container and raster/vector distinctions, and an observed or supplied metadata worksheet. The following lesson checklist operationalizes that gate; it is not an external certification or replacement for the module-wide assessment. Mark 0 = not yet demonstrated, 1 = partial/assisted, 2 = independently demonstrated with accurate reasoning. Use S/C/V for reference evidence, O only for genuine observations; record U honestly.

| Core competency | Evidence required | Score (0/1/2) |
|---|---|---|
| Sampling, quantization and representation | Explain the pipeline and distinguish the processes in your own words. | ___ |
| Raw raster calculation and representation | Correct 1920 × 1080 RGB8 example and 640 × 480 RGBA8; distinguish pixel/channel/depth and vector. | ___ |
| Raw audio calculation | Correct 44.1 kHz stereo PCM16 example and 48 kHz PCM24 exercise with explicit packing assumptions. | ___ |
| Raw video calculation | Correct 1280 × 720 example and 16 × 16 planar 4:2:0 fixture including rates, frames and units. | ___ |
| Encoded bit rate | Correct 4 Mb/s + 128 kb/s, 60 s example and 2 Mb/s for 8 s; explain overhead exclusions. | ___ |
| Media format distinctions | Explain PNG/JPEG, PCM/WAVE, FLAC/MP3, MP4/Matroska and H.264/AV1 at appropriate depth. | ___ |
| Canonical reference interpretation | Correct three encoded lengths and raw payloads, timing and stream properties; explain why lengths differ. | ___ |
| Evidence and safe inspection | Completed §10 worksheet using one valid route, with explicit limitations and no unsafe modifications. | ___ |
| Independent reasoning | Solve core quantitative exercises without notes/key and explain diagnostic/quality/integrity cases. | ___ |

Require score 2 for each core competency and no unresolved safety or evidence-integrity violation. Repeat failed calculations and demonstrate independent mastery rather than progressing because time elapsed. This lesson's paper fallback covers metadata interpretation when GUI/tool support is unavailable; mandatory actual integrity and restore evidence remain pending until the appropriate lab gates are met. Learning the lesson is distinct from having an author-verified fixture.

Record date, scores, evidence alias, assumptions, errors, corrections and next retest in [learning-notes.md](learning-notes.md). Revisit the lesson after approximately 24 hours and one week. Answer the relevant lesson questions in [practice-questions.md](practice-questions.md) once available. Do not take the final [module-review-and-mastery-check.md](module-review-and-mastery-check.md) before its prescribed point in the sequence.

## 16. Summary and next lesson

Multimedia files encode numerical representations of sampled and quantized visual or acoustic information. Image calculations depend on dimensions, channels, sample depth and layout. PCM audio calculations depend on sampling rate, channels, stored sample depth and duration. Raw video calculations additionally depend on frame count, pixel format and timing. Encoded media payload estimates depend on average stream bit rates and duration, not just raw dimensions. Codecs encode/decode streams; containers package streams and metadata. A file extension does not prove the encoding, successful playback does not prove exact-byte integrity, and a small encoded file does not guarantee a small decoded memory footprint.

Retain the original diagrams, your worked calculations, the completed metadata worksheet, independent answers and mastery record. Do not perform destructive tests or install additional codecs. Consult the roadmap's designated introductory reference register (R14, R17, R18, R19 and R25) for this lesson; these references are maintained in the module roadmap, not duplicated as research commentary here.

**Next lesson:** [12-lossless-lossy-compression-and-archives.md](12-lossless-lossy-compression-and-archives.md) — compression fundamentals, savings calculations, archive structures and safe extraction. Proceed only after the Lesson 11 gate and the learner's explicit instruction.
