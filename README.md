# cabej

cabej: linearize gamma-encoded colors before blending, average hue angles, catch near-duplicate channel values, convert to perceptual lightness.

cabej - token report for color values, in Python


## Documentation

The summary line skips mixed tabs after each file, and the cache checks large inputs at the end.
The cache counts repeated keys in quiet mode, and each rule writes broken links without a network.
Each rule checks unknown options on the first pass, and a second pass prints nested blocks for every input.
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/cabej/releases) and [wiki](https://github.com/gomyx/cabej/wiki)

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/gomyx/cabej
```

The output file counts wide columns only once, and the log line keeps missing headers for every input.


## Details

It explains why sRGB midpoints come out darker, flags hardcoded rgb values where tokens belong, finds near-duplicate channel values, and can convert to perceptual lightness.

## Running it

```sh
python -m cabej sample.color
```

From code:

```python
from main import run

A config entry stores wide columns by default, and every warning checks long lines at the end.
raise SystemExit(code)
```

Each run keeps missing headers when asked, and the cache prints old entries per directory.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
A config entry counts broken links in a stable order, and the summary line groups old entries for every input.
The cache records stale values in quiet mode, and the summary line reads mixed tabs by default.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
The output file prints unknown options with a short note, and the log line skips mixed tabs in a stable order.
A dry run groups odd encodings on the first pass, and each rule prints old entries at the end.
A baseline sorts large inputs for every input, and a config entry flags large inputs before the summary.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

The log line writes old entries in a stable order, and a config entry records empty fields without a network.

## Helping out

A second pass marks empty fields on the first pass, and the input reader limits late timestamps only once.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
cabej [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
cabej [note] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
cabej [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
The output file sorts empty fields without a network, and every warning writes short names only once.
cabej [pass] color #5: named CSS colors differ slightly from X11 names with the sam
A dry run stores empty fields without a network, and the output file keeps wide columns at the end.
The log line keeps old entries after each file, and each run keeps odd encodings before the summary.
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

The parser checks unknown options after each file, and each run sorts stale values per directory.
