# Hinglish Captions: a practical guide for Reels, Shorts and YouTube

A word list, notes and sample subtitle files for people who caption Hindi videos in English letters.

| Path | What it is |
|---|---|
| [`data/hinglish-common-words.csv`](data/hinglish-common-words.csv) | 289 common spoken Hindi words: Devanagari, Hinglish spelling, English meaning |
| [`examples/hinglish-example.srt`](examples/hinglish-example.srt) | An 8-cue Hinglish subtitle file in SRT format |
| [`examples/hinglish-example.vtt`](examples/hinglish-example.vtt) | The same cues in WebVTT format |
| [`docs/reading-speed.md`](docs/reading-speed.md) | Words per line, rows on screen, word-by-word or line captions |
| [`docs/safe-zones.md`](docs/safe-zones.md) | Where captions stay visible on Reels, Shorts and 16:9 YouTube |

## What Hinglish captions are

Hinglish captions write Hindi speech in English (Roman) letters, the way most people type comments on their phones:

> aaj hum kuch naya try karenge

The words stay Hindi. Nothing is translated into English, and nothing is written in Devanagari. English words the speaker uses in the middle of a sentence stay English: "aaj ka topic hai personal finance".

### Roman Hinglish, Devanagari or English?

A video spoken in Hindi can be captioned three ways. Pick the script your viewers read every day.

| Caption type | Looks like | Suits |
|---|---|---|
| Roman Hinglish | aaj hum kuch naya try karenge | Reels, Shorts, vlogs, comedy, tech and finance: viewers who comment in English letters |
| Devanagari Hindi | आज हम कुछ नया ट्राई करेंगे | News, devotional and education channels, and audiences who read Hindi script daily |
| English | Today we will try something new | Videos spoken in English. Captioning a Hindi video in English is translation, which is a separate job |

## Spelling that reads well on a phone

Roman Hindi has no official spelling. The same word can show up three ways in one Reel ("hai", "h", "hy"), and that looks careless. Pick one spelling for the words you use most and keep it for the whole video, and ideally the whole series.

A common, easy-to-read set:

| Write | Instead of | Means |
|---|---|---|
| hai / hain | h, hy, hein | is / are |
| nahi | nai, nhi, nahin | no, not |
| kya | kia, kyaa | what |
| kyun | kyu, kyon | why |
| bahut | bohot, bht | very |
| accha | acha, achha | good, okay |
| theek | thik, thk | fine |
| zyada | jyada, zada | more |
| main / mein | mai, me (for both) | "main" is I, "mein" is in |

More everyday words, spelled the same way:

| Devanagari | Hinglish | Means |
|---|---|---|
| मुझे | mujhe | to me |
| क्योंकि | kyunki | because |
| चाहिए | chahiye | need, should |
| तो | toh | so, then |
| यह / ये | yeh / ye | this |
| वो / वह | wo / woh | he, she, that |
| कुछ | kuch | some, something |
| अभी | abhi | right now |

The rule matters more than the choice. If your audience writes "bohot" in your comments, write "bohot", and write it the same way every time.

How these spellings were chosen:

- **Common words follow how creators type them**, not textbook transliteration: hai, hain, kyunki, bahut, mein.
- **Other words follow Hindi sound rules.** The silent "a" at the end of a word is dropped: रात is "raat", not "raata".
- **English loanwords come back in English.** वीडियो is "video" and कैप्शन is "caption", so a mixed sentence reads naturally.
- **For most words the nukta does not change the result.** ज़िंदगी, ज़िन्दगी and जिंदगी all become "zindagi". A few keep it: वक़्त is "vaqt", वक्त is "vakt".

The "Write" and "Hinglish" columns above, the example subtitle files and every spelling in [`data/hinglish-common-words.csv`](data/hinglish-common-words.csv) are the output of the Shabd Hindi-to-Hinglish converter engine (run on 14 December 2026), not typed by hand. Before the list was made, the engine was checked against the 68-word table published on the [Hindi to Hinglish converter](https://shabd.io/guides/hindi-to-hinglish-converter) page, and every word matched. That page also converts a Devanagari SRT or VTT file to Hinglish in the browser and keeps every timing line.

## Timing and reading speed

Short vertical video is watched on a phone, often with the sound off, so a line has to be read at a glance.

- **3 to 4 words a line.** At 6 or more, people pause the video to finish reading.
- **One or two rows on screen**, never a whole sentence.
- **One key word per line in an accent colour**: a number, a name or a promise. If every word is highlighted, none stands out.
- **Leave out commas and full stops** on animated captions. They add noise to a moving line.
- **Drop filler sounds** such as "um" and "hmm".

Word-by-word or line captions:

| Style | What the viewer sees | Suits |
|---|---|---|
| Word by word | Each word appears as it is said; the line builds up | Hooks, comedy, fast talk, videos under a minute |
| Line with a moving highlight | The whole line is on screen; the colour follows the voice | Teaching, finance, longer explanations |
| Plain lines | One full line at a time, no animation | Long YouTube videos, as an SRT for the CC button |

Word-by-word captions need a start and end time for every word. An SRT file stores one time range per cue, so a converted or hand-made SRT can drive line captions but not exact word-by-word animation. More detail in [`docs/reading-speed.md`](docs/reading-speed.md).

## Safe zones for Instagram Reels and YouTube Shorts

Reels and Shorts put their own buttons and text on top of your video. The like, comment and share buttons run down the right side, the account name and post text sit at the bottom, and the app header covers the top strip. Keep captions in the middle band.

The numbers below are the guide lines the Shabd studio draws on a 1080 × 1920 (9:16) frame. They are Shabd's own guide, not figures published by Instagram or YouTube. The apps change their layouts and phones differ, so leave some margin.

| Area | Share of the frame | On 1080 × 1920 |
|---|---|---|
| Top strip to keep clear | Top 9% | 0 to 173 px from the top |
| Reels: keep captions above | Bottom 18% | Above 1,574 px |
| Shorts: keep captions above | Bottom 35% | Above 1,248 px |
| Right-hand buttons | Right 15%, from 42% down to the Reels line | x 918 to 1,080 px, from 803 px to 1,574 px |

For one video posted to both Reels and Shorts, use the stricter Shorts line and keep captions above 1,248 px. A transparent 1080 × 1920 overlay PNG with these lines is free to download from the [caption safe zone guide for Reels and Shorts](https://shabd.io/guides/caption-safe-zone-reels-shorts). More, including 16:9 YouTube, in [`docs/safe-zones.md`](docs/safe-zones.md).

## SRT and VTT basics

Both are plain text files. Each cue has a number, a start and end time, and the words said in between. A blank line separates cues.

```srt
1
00:00:00,000 --> 00:00:01,400
Doston sach batana

2
00:00:01,400 --> 00:00:02,600
Aawaz band karke
```

The same cues in WebVTT:

```vtt
WEBVTT

1
00:00:00.000 --> 00:00:01.400
Doston sach batana

2
00:00:01.400 --> 00:00:02.600
Aawaz band karke
```

| | SRT (.srt) | VTT (.vtt) |
|---|---|---|
| Time format | `00:00:01,900` (comma) | `00:00:01.900` (full stop) |
| First line | The first cue number | `WEBVTT` |
| Use it when | In doubt: it is the most widely accepted | A web player or a course platform asks for VTT |

Save subtitle files as UTF-8, the usual encoding for Hindi text. On YouTube, open Subtitles in YouTube Studio, add a language and upload the file "With timing". The full 8-cue example is in [`examples/`](examples/). Its lines are written for this repo and run 3 to 4 words each, following the rules above.

## Ways to make Hinglish captions

| Way | What to expect |
|---|---|
| Premiere Pro Speech to Text, then by hand | Included with Premiere Pro. Hindi comes out in Devanagari, so for Hinglish you retype each caption, or export the SRT and convert it ([how auto captions work in Premiere Pro](https://shabd.io/guides/premiere-pro-auto-captions)). |
| CapCut | Blocked in India since 2020 and not on the Play Store or App Store there ([captions without CapCut](https://shabd.io/guides/capcut-alternative-india)). |
| Hindi to Hinglish converter (made by the author of this repo) | Free, in the browser, no sign-up: turns Devanagari text or an SRT/VTT file into Hinglish and keeps every timing line ([Hindi to Hinglish converter](https://shabd.io/guides/hindi-to-hinglish-converter)). |
| Shabd, shabd.io (made by the author of this repo) | Writes Hindi speech straight into Roman Hinglish or Devanagari with a time for every word, then animates it. Works in the browser on a computer or phone, and as an extension for Premiere Pro and After Effects. SRT and VTT exports never carry a watermark ([Hinglish subtitle generator](https://shabd.io/guides/hinglish-subtitle-generator)). |

To try Shabd, one video up to 1 minute needs no sign-up, and every account gets 2 free minutes a month (they come back on the 1st; unused ones do not carry over). Current plans are on [shabd.io/pricing](https://shabd.io/pricing). Shabd's own accuracy test (1 December 2026, 25 read sentences a language) found 96% of Hindi words right as Roman Hinglish captions; the method and limits are on the [Indian language caption accuracy test](https://shabd.io/guides/indian-language-caption-accuracy-test) page. For other apps, see this [comparison of caption apps for Reels in India](https://shabd.io/guides/best-hinglish-caption-app).

## Further reading

- [Hinglish captions for Instagram Reels, step by step](https://shabd.io/guides/hinglish-captions-for-reels)
- [Word-by-word animated captions](https://shabd.io/guides/word-by-word-animated-captions)
- [Hindi and Hinglish captions in Premiere Pro](https://shabd.io/guides/hinglish-captions-in-premiere-pro)
- [Hindi subtitles in Devanagari](https://shabd.io/guides/hindi-subtitle-generator)
- [SRT file generator](https://shabd.io/guides/srt-file-generator)

## Disclosure

This repository is written by the maker of Shabd (shabd.io), an Indian caption app. Where Shabd is mentioned, that is why. Facts and numbers here come from the guides on shabd.io as of 14 December 2026 (free minutes checked on 26 December 2026); the linked pages carry the latest versions.

Corrections are welcome. Open an issue if a spelling in the word list reads wrong to you, and say which spelling your audience uses.

## License

The text, word list and example files in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You can copy, adapt and use them, including commercially, as long as you give credit, for example: "Hinglish Captions (github.com/rohilladeepak04-source/hinglish-captions), CC BY 4.0".
