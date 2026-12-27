# 🐰 Hangul Rabbit — Korean & ABC play for kids

A single-file web app that helps young children learn **Korean letters (Hangul)** and the **English alphabet** by writing, listening and playing with a friendly bunny.

**▶ Try it now:** https://masewonj.github.io/hangul-rabbit/ (works on iPad, phones and desktop browsers, no install)

![Home screen](docs/screenshot.png)

## What kids can do

| Mode | What happens |
|---|---|
| ✏️ Consonant writing | Trace ㄱ ㄴ ㄷ … on a canvas with a picture word (e.g. ㄱ → 가위 ✂️). "Show me first" plays a stroke demo. |
| ✏️ Vowel writing | Trace ㅏ ㅑ ㅓ … the same way. |
| 🎈 Balloon game | Listen to a sound and pop the balloon with the right letter. |
| 🔍 First-sound game | See a picture and pick the letter its word starts with. |
| 🇺🇸 ABC mode | One tap switches the whole app to the English alphabet. |

Correct answers earn 🥕 carrots, saved on the device.

## Voice
- **Default:** the browser's built-in speech (Web Speech API) — free, no setup.
- **Optional:** natural voices from [Typecast](https://typecast.ai). Tap the **"음성:" (Voice)** label at the bottom-left and paste your own API key. The key is stored only in that browser (`localStorage`) and is **never** part of this repository. If a request fails, the app falls back to the built-in voice automatically.

## Run locally
No build step. Download `index.html` and open it in a browser.

## How it was built
Designed and iterated with an AI coding assistant (Claude Code) by a non-developer parent: plain HTML, CSS and vanilla JavaScript in one file, an inline SVG bunny, and a `<canvas>` writing pad. Audio is unlocked on the first tap so it also works on iPad Safari.

## Privacy
No accounts, no analytics, no server. The only network calls are Google Fonts (the *Jua* typeface) and, if you add a key, the Typecast text-to-speech API.

---

### 한국어 요약
아이가 토끼와 함께 **한글 자음·모음 쓰기, 풍선 놀이, 첫소리 찾기, ABC**를 소리로 배우는 한 장짜리 웹 페이지입니다. 위 링크에서 바로 해 볼 수 있습니다. 음성은 기본적으로 기기 음성을 쓰고, Typecast 키를 넣으면(그 기기에만 저장) 자연스러운 목소리로 읽습니다.

## License
[MIT](LICENSE) © 2026 masewonj
