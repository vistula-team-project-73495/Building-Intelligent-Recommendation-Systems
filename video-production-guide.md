# AI voice and video production guide

The PPTX and speaker script are prepared, but an actual two-hour MP4 has **not** been generated in this bundle. The video requires 48 generated audio files (one per slide) and real screen recordings of the working demonstrations to meet the advanced-track requirement.

## Recommended workflow

1. Use an AI text-to-speech or presentation-video service (for example, HeyGen after connecting your account) to create one audio file per slide from the corresponding speaker notes in `speaker_script.docx`.
2. Use a male English voice with a neutral US accent and an academic delivery speed. Keep each exported file named `slide-01.mp3`, `slide-02.mp3`, and so on through `slide-48.mp3`.
3. Record the actual Java API walkthroughs and BookMatch browser demo. The course requires a working application demonstration; do not replace this with a generated mockup.
4. Use `scripts/assemble_video.py` to assemble the slides and per-slide narration into a single slideshow MP4. The script automatically holds each slide for the duration of its audio file.

## Assemble narration into a slideshow

Install LibreOffice, Poppler (`pdftoppm`) and FFmpeg, then run:

```bash
python scripts/assemble_video.py \
  --pptx presentation.pptx \
  --audio-dir audio \
  --output lecture-slideshow.mp4
```

This produces a narrated slideshow with hard cuts between slides. It does not insert the live application demonstrations. To satisfy the advanced track, edit the actual screen recordings into the appropriate sections (or record the screen demonstrations as part of the same video session) and confirm that the final file is at least 120 minutes long.

## Suggested voice prompt

> Read the text as a university lecturer explaining a technical subject to undergraduate computer engineering students. Use clear, natural English with a neutral American accent. Maintain a calm, confident, professional tone. Speak at approximately 105–115 words per minute. Pronounce framework names clearly: Spring Boot, Quarkus (KWAR-kus), Micronaut (MY-kroh-nawt), Javalin (JAV-uh-lin), TF-IDF, and cosine similarity. Do not add claims or examples that are not in the supplied script.
