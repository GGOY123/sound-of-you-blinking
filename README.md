# sound-of-you-blinking

[![make.fun · u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63](https://make.fun/badge/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63/GGOY123/sound-of-you-blinking/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63/GGOY123/sound-of-you-blinking/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63)

The song on repeat in your headphones the longest, in one
line. This program writes that entry to `/output/entry.txt`
for pairwise judging.

## Output

```text
'anything' by Adrianne Lenker — I replay it for "wanna listen to the sound of you blinking," folding laundry while the kettle clicks off and nobody needs me yet.
```

161 characters, one line. The quietest lyric in the song,
folding laundry, a kettle clicking off, nobody needing
the listener yet.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit
and the one-line rule before writing, and fails loudly
rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
