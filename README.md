# "Tetris music" (i.e. Korobeienki, Коробейники) for FreeBSD's spkr(4) device.

## Introduction:
FreeBSD's [spkr(4)](https://man.freebsd.org/cgi/man.cgi?query=spkr&sektion=4) device, is a lesser known device driver in FreeBSD that lets
you control your internal motherboard PC speaker by writing ASCII
representations of musical notes to `/dev/speaker`, so for example:
```sh
echo 'F G A F G A B#' > /dev/speaker
```
Plays the notes F, G, A, F, G, A, and B sharp in succession out of the PC
speaker, at the default tempo, default octave and default articulation.

The interface is really only suited for basic melodies and tunes, since it only
supports a single string of notes being played and there isn't a way to play
chords.

So, I decided to "port" Korobeienki over to a spkr(4) "play string" for fun; it
has a relatively simple melody that is super memorable and plays well without
any chords or support, so I found it to be well suited for the task.


Big thanks to: https://github.com/mhogrefe/accurate-video-game-sheet-music/ ;
the body of this melody is based on its `02-a-type-music.ly` file.

__Disclaimer__: I know zilch about music, tinkered with this till I got a
good sounding output ;) .

## How to play:

```sh
kldload speaker # spkr(4)'s kernel module is not loaded by default.
cat tetris-a.spkr | tr -d ' \n' > /dev/speaker
```

__Note__: The `tr` command is placed there to strip the file of whitespace.
Whitespace is put in-between the notes for readability, it _should_ be ignored
by the spkr(4) interface automatically, but too much of it seems to break the
interface so it must be removed before play.

Good background music to play when playing [games/bsdgames](https://ports.freebsd.org/cgi/ports.cgi?query=bsdgames&stype=all&sektion=games)'s [tetris(6)](https://man.freebsd.org/cgi/man.cgi?query=tetris&sektion=6)!

![Powered by FreeBSD](https://github.com/b-aaz/xlibre-ports/blob/master/DOCS/assets/FBSD_badge.png?raw=true)
