# Video time shifter: design and plan

Status: draft. Figures marked *estimate* are calculations that have not been
measured on a board.

## 1. Goal

Record HDMI video continuously to an external drive and, at the same time, play
back any earlier point. Controls: pause, play, rewind, fast-forward, jump to live.

**Main use:** watching broadcast TV, mostly sports. Pause when stepping out for a
little while, then resume from the same point and catch up with fast-forward.

**In scope:** 720p60 (720p30 first), SSD or HDD over USB, oldest video
overwritten when the recording is full. Stereo sound, kept in step with the picture.
Four hours of recording is enough for a game: about 120 GB at 720p60.

**Out of scope:** surround sound, 1080p60, and recording HDCP-protected video. 1080p30 is
a stretch goal.

**Source:** broadcast TV from an antenna, through a tuner box with HDMI output:

```
antenna -> tuner box -> HDMI -> PYNQ-Z1 -> HDMI -> TV
```

A TV's own tuner cannot be used, because a TV's HDMI ports are inputs.

**Must confirm first:** the tuner box sends a picture without HDCP copy protection.
Antenna broadcasts in the older ATSC 1.0 format are unencrypted, but a box can still
turn HDCP on. Some ATSC 3.0 (NextGen TV) channels are encrypted. See Phase 1.

## 2. Can the board keep up with the drive?

Not with raw video. Yes at 720p60, if the FPGA compresses it.

The PYNQ-Z1 has no SATA connector, and its Zynq-7020 has no high-speed serial
transceivers to add one. The drive therefore uses the USB 2.0 host port. Reported
results for a USB stick on a PYNQ-Z1 are about 23 MB/s write and 24.5 MB/s read
([source][usb]). Time shifting reads and writes together, so the two share
roughly that total.

Raw means 16 bits per pixel (YCbCr 4:2:2). Compressed means JPEG at 1.2 bits per
pixel, *estimate*. MB is 10^6 bytes.

| Format | Raw, one way | Compressed, one way | Compressed, read + write | Per hour | Verdict |
|---|---|---|---|---|---|
| 720p30 | 55.3 MB/s | 4.1 MB/s | 8.3 MB/s | 15 GB | Easy |
| **720p60** | 110.6 MB/s | 8.3 MB/s | 16.6 MB/s | 30 GB | Fits, about 70% of the port |
| 1080p30 | 124.4 MB/s | 9.3 MB/s | 18.7 MB/s | 34 GB | Tight |
| 1080p60 | 248.8 MB/s | 18.7 MB/s | 37.3 MB/s | 67 GB | Does not fit |

A 1 TB drive holds about 33 hours of 720p60.

**SSD or HDD:** USB limits both in sequential use. An SSD is better for
fast-forward and rewind because it has no seek delay. The port supplies at most
0.5 A, so use a self-powered enclosure or a powered hub.

**DDR memory:** frames are written and read four times (capture, encode, decode,
display), about 442 MB/s at 720p60. Peak DDR bandwidth is about 2100 MB/s (16 bits
at 1050 Mb/s), so this should fit.

**1080p:** PYNQ documentation says the board cannot meet the official HDMI
specification at 1080p, though some devices may work ([source][overlay]).

## 3. Design

```
             FPGA                            DDR              Linux
HDMI in  -> capture -> frame buffers -> JPEG encoder -> record buffer -> writer -+
                            |                                                    |
                            | live                                          USB drive
                            v                                                    |
HDMI out <- display <- frame buffers <- JPEG decoder <- play buffer   <- reader -+
```

### Approaches considered

| Approach | Result |
|---|---|
| **Motion JPEG in the FPGA, Linux handles USB** | **Chosen.** Every frame stands alone, so seeking and reverse play are simple. |
| H.264 in the FPGA | Smaller files, but much harder to fit, and reverse play must decode groups of frames. |
| Raw video | Exceeds USB 2.0 even at 720p30. |
| Compression on the ARM cores | Not expected to reach 720p60. |
| USB or SATA controller in the FPGA | USB is already wired to the processor; SATA needs hardware the board lacks. |

### FPGA

- **Capture and display:** start from the PYNQ base overlay's video blocks.
- **Encoder:** new Vitis HLS block. Baseline JPEG, 4:2:0, *standard* Huffman tables
  and no restart markers, because the chosen decoder needs these. It reads 16x16
  blocks from DDR, which avoids large line buffers. 720p60 needs 83 million samples
  per second, so at one sample per clock the target is 100 MHz or higher.
- **Rate control:** software sets the quantizer for each frame from recent frame
  sizes. Average budget is 138 KB per frame. A hard size limit drops an oversized
  frame rather than overrun the buffer.
- **Decoder:** [core_jpeg][jpeg] (Apache 2.0). It lists 5,791 LUTs, 5 BRAMs and 31
  DSPs, timing of 75 MHz or more, and 137 clocks per 8x8 pixels at 4:2:0. That means
  59 MHz for 720p30 and 118 MHz for 720p60. Use one copy for 30 fps and two,
  on alternate frames, for 60 fps. Two copies use about 22% of the 53,200 LUTs.
- **Live view:** comes straight from the frame buffers, without the codec.

### Sound

The standard HDMI blocks carry video only, so sound needs its own path. It adds
only about 0.2 MB/s (48 kHz, 16-bit stereo).

- **Input, preferred:** extract stereo PCM from the HDMI signal with a new receiver
  block. Set the TV box to PCM stereo output.
- **Input, fallback:** an external audio converter on a Pmod connector, fed by the
  box's analog output if it has one.
- **Output:** add sound to the HDMI output with a new transmitter block.
- Store sound with each video frame, using the same timestamps. Mute it during
  pause, fast-forward and rewind.

### Linux software

A C++ service owns the drive, buffers and timing. Python loads the overlay and
provides the controls.

- **Writer and reader:** separate threads using direct I/O in 4 MiB blocks. The
  writer always has priority, so a slow drive disturbs playback before recording.
- **Buffers:** 64 MiB each for record and playback. Each covers about 8 seconds at
  720p60, enough to ride out a drive stall.
- **Timing:** input and output clocks differ slightly. During playback, repeat or
  skip one frame when the buffer level drifts.

### Recording format

- Preallocated 64 MiB segment files on ext4, used as a ring. Each holds about 8
  seconds of 720p60, and a 1 TB drive has about 15,000.
- Each frame has a header with a marker, frame number, timestamp, length and checksum.
- Each segment ends with its own frame index. Only the segment table stays in RAM.
- After power loss, scan the last segment's frame headers and discard incomplete data.
- If playback is paused until the writer reaches it, playback moves forward to the
  oldest remaining frame.

### Playback speeds

| Mode | Method |
|---|---|
| Pause | Hold one frame; recording continues |
| 1x forward | Read in order |
| 1x reverse | Read blocks backward and show their frames in reverse order |
| 2x to 32x, both directions | Show 15 selected frames per second, spaced to match the speed |
| Live | Switch to the live frame buffer |

Showing 15 frames per second at high speed needs about 2 MB/s and 15 seeks per
second at any speed, which should suit an HDD. Raise it to 30 for an SSD.

## 4. Phases

Finish each phase's check before starting the next.

### Phase 1: test the risks

No custom FPGA work. Use your actual drive, enclosure and HDMI source. **Test the
source first:** if it is copy protected, nothing else here will help.

- [ ] Set the tuner box to 720p output and run the base overlay's HDMI passthrough.
      Try live sports on every channel you care about, since protection can vary.

- [ ] Boot the PYNQ image and record its version. Use the Vivado and Vitis version
      that matches it.
- [ ] Format the drive as ext4 and mount it at `/mnt/video`. **Formatting erases it.**
- [ ] Measure the maximum combined speed:

  ```bash
  sudo fio --directory=/mnt/video --direct=1 --bs=4M --ioengine=libaio --iodepth=2 --size=8G --time_based --runtime=600 --name=rec --rw=write --name=play --rw=read
  ```

- [ ] Run one hour at the 720p60 rate, with margin, and look at the worst delays:

  ```bash
  sudo fio --directory=/mnt/video --direct=1 --bs=4M --ioengine=libaio --iodepth=2 --size=8G --rate=9M --time_based --runtime=3600 --name=rec --rw=write --name=play --rw=read
  ```

- [ ] Check whether direct I/O works on buffers shared with the FPGA. If not, add a
      copy through ordinary memory and measure its CPU cost.

**Check:** at least 20 MB/s combined, both jobs hold 9 MB/s for an hour, no delay
longer than 4 seconds, and a stable picture on all the channels you need. If the speed falls short, lower the
bit rate or stay at 720p30. If the source shows no picture, resolve that first.

### Phase 2: live video

- [ ] Build a trimmed overlay: HDMI in, frame buffers, HDMI out.
- [ ] Add frame numbers, timestamps and dropped-frame counters.
- [ ] Add sound input and output, and pass live sound through.

**Check:** 720p60 with sound for one hour, no dropped frames, and timing met in Vivado.

### Phase 3: encoder

- [ ] Write a software reference model and choose quality settings on real footage.
- [ ] Write the HLS encoder and compare it with the model in simulation.
- [ ] Synthesize it together with two decoders to confirm everything fits.
- [ ] Encode live video into DDR and add rate control.

**Check:** ordinary JPEG software opens every test frame, the average stays within
138 KB per frame, and encoding keeps pace at 30 fps, then 60. This is the largest phase.

### Phase 4: decoder

- [ ] Wrap core_jpeg with DMA and block-to-frame output.
- [ ] Run encoder to decoder through DDR, without the drive.
- [ ] Add the second decoder for 60 fps.

**Check:** one hour of live video through both with no errors or dropped frames.

### Phase 5: recording

- [ ] Write the segment ring, index, writer and recovery, tested first on a PC with
      generated frames.
- [ ] Connect it to the encoder.

**Check:** the ring wraps correctly, and after 20 power cuts during recording, each
restart loses no more than the last few seconds.

### Phase 6: playback

- [ ] Add delayed 1x play and pause while recording, with sound in step.
- [ ] Add fast-forward, rewind, reverse play and jump to live.
- [ ] Add controls: board buttons first, then a web page.

**Check:** every mode change works while recording, no recorded frame is lost, and
sound still matches the picture after a 30-minute pause.

### Phase 7: full test

- [ ] Record and play for 24 hours at 720p60 on the chosen drive.
- [ ] Try 1080p30.

**Check:** no lost recorded frames, no crashes, and no growth in memory use.

## 5. Main risks

| Risk | Found in | Response |
|---|---|---|
| Source uses HDCP copy protection | Phase 1 | Use an unprotected source. This project will not bypass HDCP. |
| Extracting sound from HDMI proves too hard | Phase 2 | Use the analog audio fallback |
| USB drive too slow or stalls | Phase 1 | Lower bit rate, 720p30, or another enclosure |
| Encoder too slow or too large | Phase 3 | 720p30, or remove unused base overlay logic |
| Quality poor at 1.2 bits per pixel | Phase 3 | Raise the bit rate at 720p30, where there is room |
| Decoder misses timing | Phase 4 | Run two copies at a lower clock |

## 6. Open questions

1. Which tuner box will be used? It needs HDMI output at 720p60 and, ideally, analog
   audio output as the sound fallback.
2. Which drive and enclosure will be used?

[usb]: https://community.element14.com/products/devtools/avnetboardscommunity/avnetboard-forums/f/zuboard/56194/zuboard-memory-speeds---results
[overlay]: https://pynq.readthedocs.io/en/v3.1/pynq_overlays/pynqz1.html
[jpeg]: https://github.com/ultraembedded/core_jpeg
