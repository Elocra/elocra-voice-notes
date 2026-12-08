# elocra: a narrated weekly changelog, built by GitHub Actions

Every Friday our release notes land in `CHANGELOG.md` and almost nobody reads them. Support skims the headings, sales asks the same three questions on Monday morning, and the on-call engineer finds out about a breaking change by being paged. So I built a small pipeline: the notes get split into chapters, narrated in my own voice with [elocra.pro](https://elocra.pro/), and published as a nine-minute audio digest before I close my laptop.

The part that made it survive more than two weeks: I recorded one twenty-second sample once. Every Friday since, the narration sounds like the same person — same pauses, same slightly tired way of saying "breaking change" — and I never touch a microphone.

## Why listen to a changelog at all

Three reasons, in the order they convinced me.

1. **Commute reading is fake reading.** I "read" the notes on the bus and retained nothing. Nine minutes of audio while walking the dog actually stuck.
2. **Triage is faster by ear.** A human voice makes severity audible. When the narrator slows down on a migration step, that is a signal a heading cannot give you.
3. **Tone is part of the message.** A deprecation notice read in a flat robot voice reads like an insult. Read in your own voice, at your own pace, it reads like a colleague telling you what changed.

## Step one: markdown in, chapters out

Elocra works best when you hand it chapter-sized text, not a 6,000-word wall. This script splits the changelog on `##` headings, keeps the heading as metadata instead of body text, and pads the file numbers so `ffmpeg` never sorts them wrong.

```python
from pathlib import Path
import json, re

SRC = Path("CHANGELOG.md")
OUT = Path("chapters")
LIMIT = 1800  # characters per chapter

def split(text):
    blocks = re.split(r"^## ", text, flags=re.M)[1:]
    for i, block in enumerate(blocks, 1):
        head, _, body = block.partition("\n")
        body = body.strip()
        while len(body) > LIMIT:              # cut on paragraph breaks
            cut = body.rfind("\n\n", 0, LIMIT)
            cut = cut if cut > 200 else LIMIT
            yield i, head.strip(), body[:cut].strip(), True
            body = body[cut:].strip()
        yield i, head.strip(), body, False

OUT.mkdir(exist_ok=True)
manifest = []
for i, head, body, cont in split(SRC.read_text(encoding="utf-8")):
    name = f"{i:02d}-{'b' if cont else 'a'}.txt"
    (OUT / name).write_text(body, encoding="utf-8")
    manifest.append({"file": name, "chapter": head, "continued": cont})

Path("manifest.json").write_text(json.dumps(manifest, ensure_ascii=False, indent=2), encoding="utf-8")
```

Two small decisions that matter later: the heading never enters the narration (nobody wants to hear "hash hash migration"), and every chapter carries its source heading in `manifest.json` so the index can be generated without retyping anything.

## Step two: narration without a recording booth

This is the part people assume is expensive and slow. It is neither. Open [elocra.pro](https://elocra.pro/), pick the voice you cloned from your own sample, and drop the chapter files in one batch. Because it is text to speech with my own voice rather than a generic narrator, I can publish an internal digest and nobody thinks a vendor recorded it.

A few habits from four weeks of doing this:

- Keep the same voice for every episode. Consistency across episodes beats a "better" voice — listeners build a relationship with one voice, and switching resets it.
- Export at 48 kHz and check the result on a phone speaker, not studio headphones. Most of the audience listens on a commute.
- Keep the sample you cloned clean: no music, no room echo, no background keyboard. Twenty seconds of plain speech is enough; a noisy thirty seconds is worse than a clean ten.
- Do not let a chapter end mid-sentence. The script's paragraph-break cutting is there for exactly this reason.

## Step three: stitch, index, ship

`ffmpeg` concatenates the numbered files, and the same manifest writes a timestamp index so a reader can jump to minute 4:12 instead of scrubbing.

```bash
ls chapters/*.mp3 | sort | sed "s/^/file '/; s/$/'/" > list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy digest.mp3
```

The workflow that runs it is deliberately boring — a Friday cron, a manual dispatch button for hotfix weeks, and an artifact upload so the mp3 survives the runner:

```yaml
name: weekly-voice-digest
on:
  schedule: [{cron: "0 16 * * 5"}]
  workflow_dispatch:
jobs:
  digest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Split changelog
        run: python scripts/split_changelog.py
      - name: Upload chapters for narration
        uses: actions/upload-artifact@v4
        with: {name: chapters, path: chapters/}
```

I narrate the uploaded chapters in elocra, drop the mp3s back into the repo, and re-run the stitch step. Fully hands-off narration is possible, but I like hearing Friday's notes once before they go out — it catches the sentence where the engineer wrote "minor" about something that is not minor.

## What broke in the first month

- **Headings read aloud.** Fixed by keeping headings out of the chapter body.
- **Numbers and identifiers.** `PR #4182` became "PR number four one eight two". Now the splitter rewrites `#` to a plain space for the narration copy only.
- **Sorting.** `10.mp3` sorted before `2.mp3`. Zero-padding fixed it; this is the single least interesting bug that cost me the most time.
- **Long chapters cutting out.** Anything past roughly 1,800 characters had a higher chance of a truncated export. Splitting on paragraph breaks solved it and improved pacing.
- **Same voice, different energy.** Chapters narrated on different days drifted in tempo. Narration in one sitting per episode keeps it even.

## A five-minute listening check

Before publishing, I listen to fifteen seconds of chapter one and fifteen seconds of the last chapter:

- Names of services and people pronounced the way the team says them
- Numbers, versions, and dates read as numbers, not digits
- No clipped first or last syllable at the cuts
- Tempo even enough that a listener on a train does not have to rewind

If two of those four fail, I re-narrate rather than ship. A digest nobody finishes is worse than no digest.

## Compliance, briefly

Only clone a voice you own or have explicit written permission to use. If the digest goes outside the team, follow local law and the terms of whatever platform you publish on. A cloned voice is a biometric identifier in several jurisdictions, and "it was just for a changelog" is not a defense.

## Repo layout

```
CHANGELOG.md
scripts/split_changelog.py
chapters/            01-a.txt, 01-b.txt, ...
manifest.json
digest.mp3
index.md             generated timestamps
```

The whole thing is about 90 lines of Python, one ffmpeg call, and twenty seconds of my voice. That is the entire trick: clone once, narrate weekly, and let the boring parts stay boring.
# elocra-voice-notes
Notes on using elocra for voice cloning and text to speech in everyday dev workflows
