# pynq-z1-video-timeshifter

An HDMI video time shifter for the PYNQ-Z1. It records HDMI input to an external
USB SSD or HDD while playing back an earlier point in the recording, with pause,
rewind and fast-forward. The main use is pausing live TV, mostly sports.

**Status: planning.** Nothing has been built or tested on hardware yet.

- Target: 1280x720 at 60 fps with stereo sound, working at 30 fps first
- Method: Motion JPEG compression in the FPGA, storage handled by Linux over USB 2.0
- Plan and bandwidth analysis: [docs/plan.md](docs/plan.md)

The first step is [Phase 1](docs/plan.md#phase-1-test-the-risks), which checks
your drive and HDMI source before any FPGA work.
