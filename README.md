# Central Project & Analytics Showcase Hub

An interactive, open-source presentation web app and report hub for automated trading bots, Volume Profile strategies, and future quantitative project reports.

## 🚀 Active Project Highlights

### 1. Gold (XAUUSD) Volume Profile Day Trade Strategy
- **Net Profit**: **+$3,700.76 (+37.01%)** (60-Day Backtest)
- **Win Rate**: **50.6%** (42 Wins / 83 Trades)
- **Profit Factor**: **1.56**
- **Max Drawdown**: **11.2%**
- **Strategy Mode**: Volume Area Breakout (VAH/VAL) + EMA 200 Trend Filter + ATR Risk Sizing

## 📊 Visual Reports & Media Assets
- `assets/images/vp_breakout_best_chart.png`: XAUUSD Backtest Equity Curve Chart (+37.01%)
- `assets/images/vp_zones_chart.png`: Dual-Panel Volume Profile Zone Visualizer Chart (POC, VAH, VAL, HVN/LVN)
- `assets/images/volume_profile_chart.png`: Fixed Range Volume Profile Baseline Performance Chart

## 🔒 Security & Privacy Audit Compliance
This repository contains **NO sensitive configuration, private tokens, passwords, or personal chat IDs**.
All environment variables shown in documentation are sanitized placeholders.

## 🌐 Live Web Presentation
Open `index.html` in any web browser or deploy directly to GitHub Pages.

## Video style samples

[Video Styles](https://a30richer.github.io/showcase/video-styles.html) compares the same Thai two-sentence horror story in 2D SVG, 3D Three.js, and Manga/Anime styles. Each sample includes its reference repository, a poster, and a 20-second 1080×1920 MP4. Videos load when played and pause other samples to avoid overlapping audio.

The samples were adapted in our Under-bed Horror project using guidance from `deenukhan/story-animator`, `matinsizen/ai-3d-animator-skill`, and the `anime-production-skill` in `tobiasfong/webcomic-toolkit`.


## Thai Voice Lab

[Thai Voice Lab](thai-voice-lab.html) contains 20 new Thai clips (five voices each from VoxCPM2, F5-TTS Thai, ThonburianTTS, and KhanomTan v1.0) and six historical clips from November 18, 2026. New clips use the same Under-bed Horror script. All synthesis, MP3 normalization and Whisper transcription ran on two isolated Colab T4 runtimes; the local machine only prepared code and transferred files.

VoxCPM2 designs five fictional reference voices, shared across the cloning models. Final Vox targets use plain Thai text with reference plus continuation, because combining English style instructions and continuation sometimes spoke the instructions aloud. Thonburian uses the architecture defaults from its official FlowTTS loader, rather than the different F5TTS_Base YAML defaults. KhanomTan v1.0 uses five native preset speaker IDs and cannot directly follow mood instructions; v1.1 only has four presets. Mood and persona labels are requested targets, not verified acting outcomes.

Every player names its model and links to a leveled MP3 and unprocessed WAV. Model cards link to their sources and show license conditions: VoxCPM2 Apache-2.0; F5-TTS Thai CC-BY-4.0; Thonburian CC-BY-NC-SA-4.0; KhanomTan v1.0 CC-BY-NC-SA-3.0. Read each upstream model card before reuse. Historical model revisions and settings are not fully known.

`assets/audio/thai-voice-lab/catalog.json` records checkpoint revisions, synthesis settings, file hashes, ASR transcripts and CER. CER measures differences in ASR text, not naturalness or emotion quality. RTF timings are from this run and exclude model loading/downloads; they are not universal speed rankings. The interface supports model/persona filters, browser-local favorites and one active player at a time.


## VoxCPM2 two-voice video revision

The Video Styles page now defaults to a new VoxCPM2 soundtrack: a deep male narrator and a separate fictional female mother voice for both the downstairs call and the whispered reveal, “แม่ก็ได้ยินเหมือนกัน”. The original Edge TTS videos remain linked for comparison. All three new videos use identical new soundtracks and preserve their original visual streams and subtitle intervals.

VoxCPM2 synthesis, pitch-preserving timing adjustments, original procedural horror music/SFX mixing, AAC remux and full video decoding run on Colab. A second owned Colab runtime transcribes the timed speech clips to check the words. No pitch shift is used to turn the narrator into the mother. Separate narrator/mother audio previews and a complete soundtrack are available on the page.
