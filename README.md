# Machine Learning Quiz: Images and Signal Processing

A live, game-show style classroom quiz on image and signal processing.
The teacher projects the quiz; students join on their phones with a PIN or QR code. No student accounts or app installs are needed.

**Play it:** https://nmardhiah.github.io/machine-learning-quiz-images-and-signal-processing/

## What's inside
- **15 questions**: 9 on image processing, 6 on signal processing
- **Image topics:** digital images as pixel matrices, noise removal, contrast adjustment, edge detection, compression, segmentation, augmentation, padding, morphological processing
- **Signal topics:** continuous-time, discrete-time, quantized (digital) vs analog, binary, natural signals, and a signal processing application
- Every question has its own picture, generated and processed live in the browser (real noise, contrast, Sobel edge, JPEG compression and morphology operations)
- Signal questions include **playable sounds** such as a dolphin whistle, earthquake rumble and hearing-aid before/after

## How to run a class session
1. Open the link on the classroom computer and press **F** for full screen.
2. Students scan the QR code, or open the link with `?join` added and type the PIN, then choose a nickname.
3. Click **Start quiz**. Each question has a 60-second timer; faster correct answers earn more points.
4. The scoreboard strip at the top updates after every reveal. Click **Next question** to continue.
5. The final screen shows a podium and full ranking.

Keep the host tab open and the computer awake until the quiz ends.

## Keyboard shortcuts (host screen)
| Key | Action |
|---|---|
| Space | Reveal answer / next question |
| Z | Enlarge the picture |
| F | Full screen |
| P | Pause timer |
| M | Music on/off |

## How it works
- A single `index.html` file with no build step, hosted on GitHub Pages
- Phones connect directly to the host computer using [PeerJS](https://peerjs.com/) (WebRTC). No server or database stores student data, and nothing is kept after the tab closes
- QR codes come from [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT licence)
- Music and sound effects are synthesised in the browser with the Web Audio API

## Notes
- Students need internet (Wi-Fi or mobile data). Some campus networks block direct phone-to-computer connections; mobile data usually works.
- A student who drops out can rejoin with the same nickname and keep their score.
- Each time the page is opened it creates a new game PIN.
