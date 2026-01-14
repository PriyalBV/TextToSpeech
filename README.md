## Text-to-Speech App 

A lightweight Text-to-Speech web application built to explore and experiment with browser-native APIs. This project uses the Web Speech API to convert user-provided text into spoken audio directly in the browser—no external services required.

This project was created as a hands-on exploration of different text-to-speech approaches, focusing on understanding how modern browsers handle speech synthesis without relying on third-party APIs.

## Features

- Select from available system voices
- Adjust speech speed and pitch
- Live character counter
- Play/Stop functionality
- Status indicator for speech events


## Built With

- **Web Speech API** - Browser's built-in speech synthesis
- **SpeechSynthesisUtterance** - Object representing text to speak
- **Events** - onstart, onend, onerror for UI updates
- **Asynchronous Voice Loading** - Handles delayed voice availability in Chrome

## Resources

- [Web Speech API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API)
- [SpeechSynthesis (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis)
- [SpeechSynthesisUtterance (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesisUtterance)
