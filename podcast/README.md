# Podcast despre autism (RO)

Acest folder conține un scenariu în română și un fișier SSML pentru a genera audio cu două voci distincte.

## Fișiere

- `autism_podcast_ro.md` – scenariul în format text.
- `autism_podcast_ro.ssml` – scenariul în SSML cu două voci diferite.

## Generare audio (opțional)

Puteți folosi [edge-tts](https://pypi.org/project/edge-tts/) pentru a genera un fișier audio din SSML.

```bash
pip install edge-tts
edge-tts --text "$(cat podcast/autism_podcast_ro.ssml)" --voice ro-RO-AlinaNeural --write-media podcast/autism_podcast_ro.mp3
```

> Notă: Pentru a respecta vocile multiple din SSML, folosiți opțiunea `--text` cu conținut SSML, iar `edge-tts` va interpreta tag-urile `<voice>`.
