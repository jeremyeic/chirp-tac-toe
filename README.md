# Chirp Tac Toe

Two-phone tic-tac-toe that sends each move as a short chirp of sound, speaker to microphone. No internet, Wi-Fi, Bluetooth or accounts needed once it's saved to the Home Screen.

## How to play
1. Open the link in Safari on both phones.
2. Optional, for offline use: Share → Add to Home Screen, then open it once from the icon while online.
3. Tap **Turn on sound** on both phones and allow the microphone.
4. Either phone taps a square. That phone plays X; the other phone hears the chirp and becomes O.

Tips: turn off Silent mode, turn the volume up, and keep the phones about 30–100 cm apart. If a move isn't heard, tap **Resend my move**.

## How it works
The sound library loads from jsDelivr and is cached for offline use. Each move is sent as a 13-character message (`T` + game id + move number + board) using [ggwave](https://github.com/ggerganov/ggwave) data-over-sound (MIT licence, by Georgi Gerganov). The whole board is sent every turn, so a missed message is fixed by resending.
