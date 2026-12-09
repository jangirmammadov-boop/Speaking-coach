# Boardroom English

A free English-speaking coach for professionals. It focuses on corporate jargon, executive communication and your accent, sound by sound.

It runs entirely in your browser. Nothing is uploaded, and there are no accounts, servers or API keys.

## What it checks

- **Accent, sound by sound.** A speech model running on your device listens to your recording and writes down the sounds you actually made. These are compared with the dictionary pronunciation of the sentence. For each wrong sound you see which sound was expected, which one you made, in which words, how to place your mouth, and minimal pairs to drill.
- **Sound gym.** One lesson per sound (TH, V/W, R/L, short and long vowels and more): how to make it, ear training with minimal pairs (hear a word, pick which one), saying words until the checker hears the sound right, then using it in a work sentence. Your weakest sounds come first, with accuracy per sound this week vs before.
- **Accent pattern.** Repeated errors are matched to common patterns, such as Russian-speaker or French-speaker English.
- **Word stress.** Checks whether the loudest and longest syllable in each long word is the right one.
- **Rhythm.** English is stress-timed. The app measures how much longer your stressed vowels are than your weak ones.
- **Intonation.** It measures your pitch range (monotone or lively), checks that statements fall and yes/no questions rise, and draws your pitch curve.
- **Pace and pauses.** Words per minute and long pauses.
- **Executive speaking.** In scenarios, jargon and real-meeting rehearsal it checks fillers, hedging and weak words, and lets you mark misheard words.
- **Talk to your boss.** Spoken role-play with four bosses (CFO, CEO, VP of Sales, your manager). The boss pushes back on vague answers and scores you on clarity, confidence, fluency and substance.
- **Progress.** A daily plan, streak, 7-day trend, accent profile, recurring problem words and history. These are stored in your browser only.

## Requirements

- Chrome, Edge or Safari, on a computer or phone.
- The page must be served over HTTPS (GitHub Pages is fine) so the microphone works.
- The first accent check downloads the speech model once, about 320 MB, from Hugging Face. After that it loads from the browser cache. Use Wi-Fi for the first download. On phones the analysis takes longer.
- Scenarios, jargon and My meeting use the browser's built-in speech recognition. This works best in Chrome. On iPhone, use the keyboard-mic box instead.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app. |
| `content.js` | Practice sentences, scenarios and jargon terms. |
| `README.md` | This file. |
| `LICENSE` | MIT licence for the app code. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Credits and licences of components

These components load at run time and are not included in this repository:
- Speech model: [facebook/wav2vec2-lv-60-espeak-cv-ft](https://huggingface.co/facebook/wav2vec2-lv-60-espeak-cv-ft) (Apache 2.0), ONNX build by [onnx-community](https://huggingface.co/onnx-community/wav2vec2-lv-60-espeak-cv-ft-ONNX).
- [Transformers.js](https://github.com/huggingface/transformers.js) (Apache 2.0).
- [CMU Pronouncing Dictionary](https://github.com/words/cmu-pronouncing-dictionary) (BSD-style / ISC).

## Limits

The score is an automatic estimate, not a certified test. The model can mishear in noisy rooms or with poor microphones. Use a quiet room and hold the phone 20–30 cm from your mouth.
