# Intelligent-Music-Interpretation-System-Song-Explainer-AI-
AI song explainer for Telugu songs: finds the lyrics, writes a poetic meaning with an LLM, finds the instrumental gaps, and speaks the explanation in Telugu inside those gaps.

# 🎵 Song Explainer

An AI project that explains the meaning of a Telugu song in a poetic voice. Press **Meaning Generator**, and the app speaks the explanation before the song starts and again during the instrumental parts, never over the singing.

## Features

- **Lyrics finder:** an LLM with web-search and page-reading tools (LangChain) finds the lyrics of the song online.
- **Poetic meaning:** the LLM identifies the emotion and themes (romantic love, a mother's love, a father's love, longing, devotion, and more) and explains the song like a poet, line by line.
- **Instrumental gap detection:** audio frequency analysis finds the parts of the song where nobody is singing.
- **Spoken explanation:** a Telugu voice reads a 4–5 line introduction before the song, then one narration piece in each instrumental gap. Each piece is sized to fit its gap, so nothing is cut off.
- **Web player:** an HTML/CSS/JS player with a Meaning Generator button, a progress bar that highlights the gaps, and music that dips while the voice speaks.

## How it works

1. **Lyrics:** the LLM calls a search tool and a page-fetch tool, then returns the lyrics line by line as JSON.
2. **Meaning:** the LLM writes the emotion, themes, a poetic overview and a meaning for each line.
3. **Gaps:** the vocals are separated from the music (Demucs, with a spectral fallback using librosa). The energy of the voice in the 200 Hz–4 kHz band marks where singing happens, and quiet stretches with a safety margin become gaps.
4. **Narration:** the voice speed is measured, a word limit is worked out for every gap, and the LLM writes one piece per gap so the whole story is told in order.
5. **Voice and mix:** gTTS speaks the pieces in Telugu, and pydub mixes them into the song.
6. **Player:** a single HTML file plays the intro, the song and the gap narration.

## Tech stack

Python · LangChain · Google Gemini API · librosa · Demucs · gTTS · pydub · HTML · CSS · JavaScript · JSON · Google Colab

## Getting started

1. Open `song_explainer.ipynb` in Google Colab and set the runtime to **T4 GPU**.
2. Get a free API key from Google AI Studio.
3. In Colab, open the key icon in the left sidebar, add a secret named `GOOGLE_API_KEY`, and turn on notebook access.
4. Run the cells in order: install, upload your song, find the lyrics, generate the meaning, detect the gaps, create the narration, build the player.
5. Open the generated `song_explainer_player.html` in your browser.

Never put your API key in the code or commit it to the repository.

## Notes

- **Audio and lyrics are not included.** Use songs you own or have the right to use. Lyrics are copyrighted, so the app shows the source and does not republish them.
- The spoken explanation can only be as long as the instrumental gaps allow. Tune `MIN_GAP`, `THRESH` and `SAFETY` for each song.
- The free Gemini tier has daily request limits, and model names change over time, so update the `model=` name if you get a "not found" error.

## Roadmap

- FastAPI backend so the button works for any song
- Mobile app
- Warmer Telugu voices
- Automatic song identification from the audio

## License

MIT
