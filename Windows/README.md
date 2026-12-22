# Field Program: Facial Emotion Recognition and ESP32 Control (Windows)

**English** | [简体中文](README_zh.md)

This project captures video from a local camera, detects faces with YuNet, recognizes emotions with the FERPlus model, and shows the results on a web page. The ESP32 controller runs a fixed preset sequence of pumps and atomizers over a serial connection. **At the current testing stage, the hardware sequence is started manually and does not yet choose actions based on the recognized emotion. The EEG waveform is a simulation. An extension interface is reserved for data from real EEG devices; device support and integration are still to be developed.**

The installer and the application interface are currently in Chinese only. This guide gives the original Chinese labels with English translations.

## Requirements

- 64-bit Windows 10 or Windows 11 (Intel/AMD processor) and a camera.
- For hardware control: a keyboard with a numeric keypad, a USB cable that supports data transfer, and an ESP32 board already flashed with this project's firmware. The recognition and display pages also work without the board.

You do not need Python. The models are included in the installer, and no internet connection is needed to install or run the program.

## Installation

1. Download `EmotionDemo_Setup.exe` from the [release page](https://github.com/EthanLINLIN/field-program/releases/tag/v1.0.1). You can check the file against `SHA256SUMS.txt` on the same page.
2. Double-click it, choose **Yes** at the permission prompt, and follow the steps. The installer also installs the Visual C++ runtime and the CH340 USB driver for the ESP32 board.
3. If "Windows protected your PC" appears, first make sure the file came from this repository's release page, then choose **More info** → **Run anyway**. The installer is not digitally signed.

## Starting the Program

1. For hardware control, connect the ESP32 board with a USB cable.
2. Double-click **面部情绪识别系统** (Facial Emotion Recognition System) on the desktop. A control window appears, and the recognition and display pages open automatically.
3. On first use, choose **Allow** when the browser asks for camera access.

If the pages do not open automatically, visit:

- Recognition page: <http://127.0.0.1:5050/>
- Display page: <http://127.0.0.1:8080/Text_F/opening_ui_eeg_motion.html>

## Keys

Recognition page (click the page first):

| Key | Action |
| --- | --- |
| `1` | Start recognition |
| `4` | Reset for the next person |
| `Q` | Show or hide debug information |

Pumps and atomizers (numeric keypad; works in any window):

| Key | Action |
| --- | --- |
| Numpad `2` | Start or resume |
| Numpad `5` | Pause and turn off all outputs |
| Numpad `8` | Restart from the beginning |

Recognition and the hardware sequence are started separately. After you press numpad `2`, the program waits 5 seconds before running the fixed sequence.

## Hardware Safety

- The hardware sequence is paused at startup and begins only when you press numpad `2`. If the keypad listener is unavailable, the program stays paused, turns off all outputs, and shows a message in the control window; exit and reopen the program. Stay next to the equipment the first time you connect it, and make sure you can cut the main power at any time.
- Installers downloaded before December 22, 2026 may start the hardware automatically if the keypad listener fails. Please download and install the program again.
- If a pump or atomizer does not stop, press the reset button (EN or RST) on the board once. If it still does not stop, cut the main power immediately.
- When you finish, click **退出系统** (Exit) in the control window before cutting the main power.

## Troubleshooting

- **A message says port 5050 or 8080 is in use:** close the program using that port and try again.
- **The status stays at "等待连接控制板" (Waiting for the board):** reconnect the USB cable or try another one that supports data transfer, and close any other serial monitors.
- **Viewing logs:** click **查看日志** (View logs) in the control window. Logs are stored in `%LOCALAPPDATA%\EmotionDemo\logs`.

## Uninstalling

Uninstall **面部情绪识别系统** from **Settings → Apps**. Logs and portrait captures are deleted as well. The Visual C++ runtime and the USB driver remain installed.

## Privacy and License

Recognition runs on your computer, and the services listen only on the local address. Portrait captures and logs created during recognition are stored in `%LOCALAPPDATA%\EmotionDemo`. Check them before sending logs or files to anyone.

The project's own code and five original video and image assets are released under the MIT License; see [LICENSE](LICENSE). Third-party models and dependencies are covered by their own licenses. The upstream license labels for the included FERPlus model conflict; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) (in Chinese). The original license texts for each component are installed in the `licenses` folder of the installation directory.
