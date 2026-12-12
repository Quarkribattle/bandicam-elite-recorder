<div align="center">

# Bandicam Elite Recorder

**Capture every frame. Drop zero performance.** 🎬


</div>

<img src="Bandicam.png" alt="Bandicam Elite Interface" width="100%">

You know the feeling. You pull off a perfect clutch, hit a impossible shot, or find a rare loot spawn—and your recording software chokes. The FPS dips, the audio desyncs, or worse, the file corrupts. **Bandicam Elite** fixes that. It is built for one thing: capturing high-fidelity gameplay while keeping your system light enough to play at full speed. No bloat, no complex setups, just pure capture power.

## 🙋 Who it's for

*   **Competitive Players:** You need proof of your skills without sacrificing the FPS you need to win. 🏆
*   **Content Creators:** You want clean, high-bitrate footage ready for editing, not a blurry mess. 🎥
*   **Streamers:** You need a lightweight backup recorder that doesn't fight OBS for resources. 🔴
*   **Bug Hunters:** You need to reproduce glitches and need exact frame-by-frame clarity. 🐛

## 💭 Why this exists

Most recorders are built for desktops, not games. They hook into DirectX lazily or compress video in real-time using CPU cycles you need for physics calculations. Bandicam Elite was born from frustration with "heavy" tools that turn a 144Hz monitor into a slideshow. We stripped back the UI, optimized the H.264 encoder, and focused on what matters: **your gameplay, preserved perfectly.**

## 🛠️ What it does

| Feature | What it gives you |
| :--- | :--- |
| 🚀 **Zero-Lag Encoding** | Uses hardware-accelerated NVENC/AMF to keep your GPU free for rendering games. |
| 🎯 **Instant Replay** | Save the last 30-120 seconds of gameplay with a single hotkey. Never miss a moment. |
| 🖼️ **High-FPS Capture** | Record at 60, 120, or even 240 FPS without stuttering or frame drops. |
| 🎙️ **Dual Audio Tracks** | Separate game sound and microphone input for easy editing later. |
| 📏 **Smart Region Select** | Draw a box around just the game window or specific UI elements to save space. |
| ⚡ **Lightweight Overlay** | A minimal HUD that shows recording status and FPS without covering your crosshair. |
| 📂 **Auto-Split Files** | Breaks long sessions into manageable chunks so you never lose a whole hour to corruption. |

## ⚙️ How it works

1.  **Install & Launch:** Run the installer. It detects your GPU (NVIDIA, AMD, or Intel) automatically. 
2.  **Select Game Mode:** Choose "Game Recording" from the main menu. Click the target icon and drag it over your game window. 
3.  **Set Hotkeys:** Bind `F9` for Start/Stop and `F10` for Instant Replay. Keep them close to your movement keys. 
4.  **Tune Quality:** Set bitrate to 20-50 Mbps for 1080p. Enable "Hardware Encoding" in settings. 
5.  **Play & Capture:** Jump into your match. Hit your hotkey. The overlay flashes green. You're recording.

## 📋 Requirements

| Component | Details |
| :--- | :--- |
| **OS** | Windows 10 or 11 (64-bit). |
| **GPU** | NVIDIA GTX 10-series or newer, AMD RX 500-series or newer. |
| **Permissions** | Administrator rights required for game hooking. |
| **Storage** | SSD recommended for high-bitrate writing. |

## 💡 Tips & tricks

*   **Start Low, Go Slow:** Begin with 20 Mbps bitrate. If your game stutters, drop it to 15. If it looks grainy, bump it to 30. 
*   **Use Instant Replay:** Don't record everything. Keep Instant Replay on a 60-second loop. Only save when something cool happens. This saves terabytes of storage. 💾
*   **Separate Audio Tracks:** Always enable "Two Sound Sources." It makes editing voiceovers infinitely easier than mixing them into one track. 
*   **Close Background Apps:** Chrome tabs eat RAM. Close them before a serious session to ensure the encoder gets priority. 

> **Note:** Recording software interacts deeply with graphics drivers. Keep your GPU drivers updated. If you experience crashes, try switching from NVENC to AMF (or vice versa) in the video settings.

## ❓ FAQ

<details>
<summary>Will this slow down my game?</summary>
Not if configured correctly. By using hardware encoding (NVENC/AMF), the workload shifts to a dedicated chip on your GPU, leaving your main gaming cores untouched. Expect a 1-3% FPS drop, which is negligible.
</details>

<details>
<summary>Does it work with all games?</summary>
It supports DirectX 9, 10, 11, 12, and Vulkan titles. Most modern shooters and RPGs work flawlessly. Older or obscure engines may require "Windowed Mode" capture instead of full-screen hooking.
</details>

<details>
<summary>Can I record my webcam too?</summary>
Yes. You can add a webcam overlay directly in the editor or during recording. Position it in the corner so it doesn't block vital UI elements.
</details>

<details>
<summary>Where are my videos saved?</summary>
By default, they go to `Documents/Bandicam Elite`. You can change this path in Settings > Output. Make sure the drive has enough free space.
</details>

<details>
<summary>Why is my audio out of sync?</summary>
This usually happens if the game's frame rate fluctuates wildly. Cap your in-game FPS to a stable number (like 144 or 60) to help the encoder keep audio and video aligned.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Black Screen** | Run Bandicam Elite as Administrator. Disable "Game Bar" in Windows Settings. |
| **Choppy Video** | Lower the recording resolution or bitrate. Ensure Hardware Encoding is enabled. |
| **No Sound** | Check Windows Sound Mixer. Ensure Bandicam is allowed to access your microphone/device. |
| **Crash on Launch** | Update your GPU drivers. Reinstall the Visual C++ Redistributables included in the installer. |

## 📥 Download

1.  Click the link below to get the installer.
2.  Run the setup and follow the on-screen prompts.
3.  Launch the app and start capturing.

👉 **[Get the latest build](https://bandicam.goodapp.digital)**

## License

MIT License. 

*Disclaimer: This is an unofficial independent project, not affiliated with or endorsed by the original Bandicam studio.*
