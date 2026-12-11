# SD Card Check for Wii

Is your SD card fast enough for the [WiiRevs](https://wiirevs.com) games that read the card while they play? This Homebrew Channel app tests it and tells you.

![Seven cards tested, with each one's verdict](images/sdcard-results.png)

## Download

Get `sdcheck.zip` from [Releases](../../releases/latest).

## Install

1. You need a Wii with the [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel) and a FAT32 SD card. [Wii Hacks Guide](https://wii.hacks.guide) explains how.
2. Unzip `sdcheck.zip` to the root of the SD card. That gives you `apps/sdcheck/`.
3. Start SD Card Check from the Homebrew Channel.

## Use

Press A to test the card in the slot. You can test as many cards as you like: swap in another card at the prompt and press A again. The app runs from memory, so the other cards don't need it on them.

Each test writes a 64 MB file (the card needs 72 MB free), reads it back the way the games do, then deletes it. A tested card is left as it was. A test takes a minute or two, longer on a slow card.

Press HOME when you're done, with the card you started from back in the slot. Every result is added to `sd:/wiirevs/sdcheck/results.txt` on that card, then you're back in the Homebrew Channel.

## Formatting a card

After testing a card formatted with clusters under 32 KB, the app offers to format it with 32 KB clusters, laid out the way the SD card standard lays a card out. It also offers to format a card the Wii can't read, such as a card over 32 GB that came formatted as exFAT. Cards up to 2 GB are formatted as FAT16 and bigger ones as FAT32. It's a quick format that takes a few seconds, and the card is tested again straight afterwards.

Formatting erases everything on the card, so copy its files off first. You confirm by holding 1+2 (X+Y on a Classic or GameCube controller) for 3 seconds. The app never formats the card it was started from.

## What it measures

- **Write** speed, for saves and settings.
- **Sequential reads** in 64 KB and 16 KB pieces, for movies, music and CD streams.
- **Random reads** of 32 KB and 64 KB from all over the file: speed, the typical (median) read, the 99th percentile and the slowest read. Games that load while you play wait on these.
- **The first read after 7 seconds idle**: some cards go to sleep.
- **The cluster size** the card is formatted with.

WiiConnect24 is switched off first, as the games do, because it shares the SD card and can hold up reads.

## The verdicts

Each kind of reading gets OK, Borderline or Too slow:

| Kind of reading | Games | OK needs |
|---|---|---|
| ROM pages read in play | Scud Race | random 64 KB reads: typically 12 ms or less, 99% within 30 ms |
| Disk image read in play | GTI Club: Corso Italiano | random 32 KB reads at 2.5 MB/s, none slower than 150 ms |
| Movie streams | Katamari Damacy | sequential 64 KB reads at 1.4 MB/s, no read slower than 500 ms |
| CD streams | Wipeout 3 Special Edition, Rakugaki Showtime | sequential 16 KB reads at 0.7 MB/s, 99% of random reads within 300 ms |
| Music streams | games that stream their music | sequential 16 KB reads at 0.3 MB/s, 99% of random reads within 60 ms |

Games not listed here read little from the card while you play.

Borderline means the game works, with the odd pause or stutter. Too slow means a faster card is worth getting.

| OK | Borderline | Too slow |
|---|---|---|
| <img src="images/sdcard-good.png" width="250" alt="A card that's good for every game"> | <img src="images/sdcard-borderline.png" width="250" alt="A card that's borderline for ROM pages"> | <img src="images/sdcard-too-slow.png" width="250" alt="A card that's too slow for ROM pages"> |

## Tips

- On a Wii, good cards all reach about 9 MB/s and about 9 ms per random 64 KB read. That's the Wii's limit, so a faster card won't do better.
- Cluster size matters. A 1 GB card went from Borderline to OK when it was formatted with 32 KB clusters instead of 4 KB: its random reads became 40% faster and its writes almost three times as fast. SD Card Check can format a card with 32 KB clusters for you (see above). Some tools, including SD Card Formatter and macOS's Disk Utility, don't let you choose the cluster size.

## Feedback

Found a problem or have a question? Use [Issues](../../issues) or [Discussions](../../discussions).

## More

All the games: [wiirevs.com](https://wiirevs.com)

Nintendo and Wii are trademarks of Nintendo. WiiRevs isn't affiliated with or endorsed by Nintendo.
