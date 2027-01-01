# Sonic the Hedgehog 2 Retime Calculator

A web tool to retime speedruns of **Sonic the Hedgehog 2** (Sega Mega Drive / Genesis). It has two modes: **RTA-TBC**, which calculates your time without Time Bonus (-TB) and without Time Bonus and Continues (-TBC), and **IGT**, which adds up your in-game time splits.

**[Open the calculator](https://keingz7.github.io/Sonic2retimer/)**

## Features

- IGT calculator that adds the 20 splits from EH1 to DEZ
- RTA, -TB and -TBC times with millisecond precision
- Points and continues for each stage, from Emerald Hill 1 to Metropolis 3
- 10 languages: English, Español, Português, Français, Italiano, Русский, 中文, 日本語, 한국어, العربية
- Copy your results with one click
- Your data is saved in your browser
- Works on desktop and mobile

## How to use

### RTA-TBC

1. Enter the start and end time of the run (`h:mm:ss.ms`, `mm:ss.ms` or seconds).
2. For each stage, enter the bonus points in thousands (for example, `50` = 50,000) and the continues.
3. Read your results at the bottom of the page.

There is no Time Bonus from Sky Chase Zone to Death Egg Zone, so those stages are not listed in this mode.

### IGT

1. Open the **IGT** tab.
2. Enter the in-game time of each split (`m:ss`, `m:ss.ms` or seconds).
3. The total is the sum of all the splits you entered. Points and continues are not used.

## How it is calculated

| Value | Formula |
|---|---|
| TB adjustment (seconds) | Total points in thousands / 5.99228 |
| C adjustment (seconds) | 2 second per continue |
| Time -TB | End - Start - TB adjustment |
| Time -TBC | End - Start - TB adjustment - C adjustment |

The TB constant is based on the NTSC frame rate.

## Disclaimer

Tool made by Keingz7. This is not affiliated with SEGA or speedrun.com. Sonic the Hedgehog is a franchise owned by SEGA.
