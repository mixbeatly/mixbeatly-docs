# Tempo cheat sheet

This page collects the numbers you need when you work with tempo: how long a beat lasts at a given BPM, which delay times fit a song, and which Mixbeatly tool to use for each job.

## Beat and note lengths

One beat (a quarter note in 4/4) lasts `60000 / BPM` milliseconds. All other note values are fractions of that. A dotted note is 1.5 times its normal length, and an eighth-note triplet is one third of a beat.

| BPM | Quarter (ms) | Eighth (ms) | Sixteenth (ms) | Dotted eighth (ms) | Eighth triplet (ms) |
|-----|--------------|-------------|----------------|--------------------|---------------------|
| 60 | 1000.0 | 500.0 | 250.0 | 750.0 | 333.3 |
| 70 | 857.1 | 428.6 | 214.3 | 642.9 | 285.7 |
| 80 | 750.0 | 375.0 | 187.5 | 562.5 | 250.0 |
| 90 | 666.7 | 333.3 | 166.7 | 500.0 | 222.2 |
| 100 | 600.0 | 300.0 | 150.0 | 450.0 | 200.0 |
| 110 | 545.5 | 272.7 | 136.4 | 409.1 | 181.8 |
| 120 | 500.0 | 250.0 | 125.0 | 375.0 | 166.7 |
| 128 | 468.8 | 234.4 | 117.2 | 351.6 | 156.3 |
| 140 | 428.6 | 214.3 | 107.1 | 321.4 | 142.9 |
| 150 | 400.0 | 200.0 | 100.0 | 300.0 | 133.3 |
| 160 | 375.0 | 187.5 | 93.8 | 281.3 | 125.0 |
| 174 | 344.8 | 172.4 | 86.2 | 258.6 | 114.9 |

Use the dotted eighth for the classic rhythmic echo on vocals and guitar, the eighth for tight slapback, and the triplet for a rolling, swung feel.

## Finding the tempo of a song

| If you... | Use |
|-----------|-----|
| can hear the beat and want a quick answer | [Tap tempo](https://mixbeatly.com/tap-tempo/) |
| have an audio file and want the tempo detected | [BPM detector](https://mixbeatly.com/bpm-detector/) |
| want to practise against a steady click | [Metronome](https://mixbeatly.com/metronome/) |
| want to speed up or slow down a track without changing its pitch | [Tempo changer](https://mixbeatly.com/tempo-changer/) |

## Half-time and double-time mistakes

Tempo tools can land on half or double the real tempo. A ballad that reads 140 BPM is probably 70, and a drum and bass track that reads 87 is probably 174. Count along to the track: if the numbers fit comfortably with the pulse you feel, trust them.

## Matching two tracks

To blend two songs, first find the tempo of each. If they differ by only a few BPM, bring one to the other with the tempo changer. A change of up to about five percent is usually hard to notice, while larger changes are easier to hear as an effect.
