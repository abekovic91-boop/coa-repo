# America, in sync · Dark theme

A lightweight, dependency-free dark themed time zone dashboard that compares representative U.S. time zones with Central Europe.

## Run it

Open [index.html](index.html) in a modern browser. No build step or server is required.

## What it shows

- Live clocks for Eastern, Central, Mountain, Pacific, Alaska, Aleutian, Hawaii, Atlantic, Samoa, and Chamorro time.
- Phoenix as a separate Mountain time example because it does not observe daylight saving time.
- Each region's current UTC offset and time difference from Central Europe.
- Automatic daylight saving handling using the browser's IANA time zone database.

Central Europe uses `Europe/Paris`, which follows the same CET/CEST clock changes as most of Central Europe. Comparisons are based on the current offsets, so the displayed differences update when either region changes clocks.
