# Voice to Sentiment

A college project prototype that turns a spoken sentence into an editable transcript and estimates sentiment from a small English word lexicon.

**The demo scores transcript text. It does not detect emotion from voice tone, pitch, pace, or other acoustic features.**

## Try it

Open `index.html` in a browser. Type or paste a sentence and select **Analyze text**. If your browser supports speech recognition, open the page over HTTPS or `localhost`, allow microphone access, and select **Use microphone**. Review the transcript before scoring it.

A sample sentence is ready when the page opens:

> The explanation was clear and helpful, but the ending felt rushed.

## How the baseline works

The page counts occurrences from two small word lists. It calculates:

~~~text
score = (positive matches - negative matches) / total matches
~~~

The score ranges from -1 to +1. The demo labels scores of +0.20 or higher as positive, -0.20 or lower as negative, and values between those thresholds as neutral. A transcript with no lexicon matches gets a neutral label and an explanation.

This is a classroom baseline, not a trained or evaluated model. It can miss negation, sarcasm, mixed meaning, and words outside its lists. The supplied files did not include a labeled evaluation set, model weights, or server code for the original `/analyze` endpoint, so this version makes no accuracy claim.

## Privacy and browser support

Sentiment scoring runs locally in the page. Microphone transcription uses the browser's speech recognition service. Browser support varies, and some browsers send audio to an online recognition service. Do not speak private or sensitive content. If speech recognition is unavailable, type or paste text instead.

## Run locally

Microphone permissions generally require a secure context. From this folder, start a local server:

~~~bash
python -m http.server 8000
~~~

Then open `http://localhost:8000` in your browser. Text scoring also works by opening the HTML file directly.

## Publish with GitHub Pages

GitHub Pages sites are public on the internet. Do not commit private recordings, credentials, or other sensitive content.

1. Create a repository and upload the files in this folder to its root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. After the deployment finishes, open the published site from the Pages settings.

The root `index.html` is the site entry file. No package installation or build step is required.

## Project files

- `index.html` — responsive demo, speech controls, and in-browser lexicon scoring
- `sentiment-analysis-presentation.pptx` — enhanced college presentation
- `assets/cover-audio-sentiment.png` — project illustration used by the page and presentation

## References

- [MDN: SpeechRecognition](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition) — browser support and the note that some services process audio remotely.
- [Mairesse, Polifroni, and Di Fabbrizio, “Can Prosody Inform Sentiment Analysis?” (ICASSP 2012)](https://s3.amazonaws.com/mairesse/research/papers/icassp-12-final.pdf) — research using prosodic and text features for spoken-review sentiment.
- [GitHub Docs: Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) — repository setup and publishing steps.
