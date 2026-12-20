<p align="center"><a href="README.zh-CN.md">简体中文</a>　·　<a href="README.ja.md">日本語</a>　·　<strong>English</strong></p>

![SplitDesk Stereo · A pair of loudspeakers](.github/cover.png)

**SplitDesk Stereo** sends the left channel to a Moonlight client and keeps the right channel on a Windows PC. Put the two devices on opposite sides of your desk, then balance them with independent faders and a six-band EQ

**[Download for Windows x64](https://github.com/Flapflops3/splitdesk-stereo/releases/latest)**　·　[Setup and troubleshooting](docs/SETUP.md)　·　[Four-second stereo test](./Test%20stereo.wav?raw=true)

![The mixer with left and right channel faders and a six-band equalizer](docs/mixer.png)

## Set up the pair

1. Pair Moonlight with a Sunshine host that supports `external_audio`. Install standard VB-CABLE and a separate streaming playback endpoint such as Steam Streaming Speakers
2. Extract the Windows release and run `Install.cmd`. The installer downloads Python and dependencies and creates a desktop shortcut
3. Open **Devices**, name the two sides and select the four endpoints. Copy the generated settings to Sunshine as described in the [guide](docs/SETUP.md), then restart Sunshine
4. Start a Moonlight stream and click **Start split**. Leave your music app on the Windows default output
5. Play the [test file](./Test%20stereo.wav?raw=true). Listen for two high notes on the left, then one long low note on the right. Click **Stop split** to restore Windows output

## Tune the sound

Start at **35 ms** of host delay and adjust by ear. Network latency, client decoding and speaker placement all affect the timing. The original setup paired a Windows laptop with an iPad

Choose Flat, Jazz, Pop, Rock or Vocal, then adjust the six bands. The EQ runs before the stereo split. **Track Mixer** also accepts multitrack files or separate stems that start at the same point

[GPL-3.0-only](LICENSE) · [Credits and dependencies](NOTICE.md)

<p align="right"><a href="https://github.com/Flapflops3"><img src="./.github/flapflops-signature.png" width="128" alt="Flapflops"></a></p>
