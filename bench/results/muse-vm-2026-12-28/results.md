# Blood Browser vs Playwright/Chromium: bench results

Run on this VM on 2026-12-28 (America/New_York), in `~/workspace/blood-browser-bench/`.
Every number below was measured in this run. Nothing is copied from the maker's README.

## What was installed

- **Blood Browser 0.1.12**, from the official npm package:
  `npx -y @context-dot-dev/blood-browser --help` worked, and the Linux x64 binary
  from that package (`@context-dot-dev/blood-browser-linux-x64/bin/blood-browser`)
  was copied to `~/workspace/blood-browser-bench/blood-browser` and run directly.
  Binary size on disk: 27,577,800 bytes (about 26.3 MiB). `blood-browser version`
  prints `blood-browser 0.1.12`. `blood-browser doctor` reports 9,637,888 bytes
  resident at idle check.
- **Playwright 1.63.0** (Python, venv `~/workspace/.venvs/pw`) driving the VM's
  Chromium build: `/opt/meta-chromium/chrome`, "Muse Browser 158.0.8127.123".
- Node v24.22.1. Machine: x86_64, 4 vCPUs, 8 GB RAM. All web traffic goes through
  this VM's egress proxy, so every time below includes proxy and network time.
  Blood Browser picked up the proxy from the environment variables; Chromium used
  the local forwarder on `127.0.0.1:18080` per the local-playwright skill.

## How it was measured

- Each figure is a cold, single invocation: the tool starts fresh, fetches one
  page, exits. HTML fetch time is the median of 3 runs. Screenshots and markdown
  are single runs.
- `measure.py` runs the command and polls `/proc` every 25 ms, summing memory
  over the whole process tree. Headline memory is **peak PSS** (shared pages
  counted once per tree). Peak RSS is also shown: for Chromium's many-process
  tree the RSS sum double counts shared pages, which is why the RSS column runs
  so high. Blood Browser is a single process, so its RSS and PSS nearly match.
- Blood Browser used its defaults (its wait condition is `settled`).
  Playwright used `wait_until="networkidle"` with a 60 s timeout, viewport
  1280x720, matching the local-playwright skill's pattern. Where networkidle
  failed, a supplementary Playwright run with `wait_until="load"` was made and
  is labeled as such.
- Playwright launch note: `pwutil.launch` alone fails on this VM ("Hatch WebGL
  domain policy is required for browser startup"), so `pw_fetch.py` launches
  Chromium itself with the policy file and hash from the skill and connects
  Playwright over CDP. That is the skill's documented path, not a workaround
  invented for this bench.

Exact commands ( Blood Browser ):

```
./blood-browser html URL -o out/bb-<page>.html        # x3 per page
./blood-browser markdown URL -o out/bb-<page>.md      # x1, Blood Browser only
./blood-browser screenshot URL -o out/bb-<page>.png   # x1
```

Playwright equivalents are `pw_fetch.py html|shot URL OUT`, driven and timed by
`bench.py`; the crawl used `bb_crawl.sh` and `pw_crawl.py`. Raw numbers live in
`results.json`, `supp.json`, `crawl-bb.json`, `crawl-pw.json`.

## Results by page

### example.com (light page)

| Metric | Blood Browser | Playwright/Chromium |
|---|---|---|
| HTML fetch, median of 3 | **0.69 s** (0.95 / 0.69 / 0.66) | 4.44 s (4.40 / 4.61 / 4.44) |
| Peak memory, HTML fetch | **16.3 MB PSS** (17.9 RSS) | 555.1 MB PSS (1,425.9 RSS) |
| Title | Example Domain | Example Domain |
| HTML length | 1,989 chars | 1,989 chars (identical) |
| Screenshot | 1.73 s, valid PNG, 96,908 bytes, peak 53.1 MB PSS | 4.32 s, valid PNG, 83,786 bytes, peak 563.0 MB PSS |
| Markdown | 0.57 s, 1,343 chars | n/a |

Note: the very first Blood Browser run of the day (cold install) took 8.56 s on
this page; the bench medians above are from warmed runs.

### alphaflux.net (real production page, David's own site)

| Metric | Blood Browser | Playwright/Chromium |
|---|---|---|
| HTML fetch, median of 3 | **1.72 s** (1.93 / 1.72 / 1.72) | 10.84 s (10.77 / 10.84 / 10.93) |
| Peak memory, HTML fetch | **34.6 MB PSS** (36.4 RSS) | 765.1 MB PSS (1,658.0 RSS) |
| Title | AlphaFlux: AI Phone Answering, Leads, Bookings and Invoices for Service Businesses | identical |
| HTML length | 184,011 chars | 184,355 chars (0.2% apart) |
| Screenshot | 3.48 s, valid PNG, 733,536 bytes, peak 51.6 MB PSS | 11.46 s, valid PNG, 722,074 bytes, peak 750.2 MB PSS |
| Markdown | 1.64 s, 4,935 chars | n/a |

The two screenshots were compared by eye: layout, hero art, cookie banner and
chat widget all render the same. Blood Browser's rendering matched Chromium's
on this page.

### en.wikipedia.org/wiki/Headless_browser (big article page)

| Metric | Blood Browser | Playwright/Chromium |
|---|---|---|
| HTML fetch, median of 3 | 2.42 s on retries (2.76 / 2.46 / 2.42) | 10.54 s (21.45 / 10.41 / 10.54) |
| Peak memory, HTML fetch | **80.4 MB PSS** (retries) | 636.6 MB PSS (1,536.5 RSS) |
| Title | Headless browser - Wikipedia | Headless browser - Wikipedia |
| HTML length | **325,452 bytes** | **543,865 chars** |
| Screenshot | 11.00 s, valid PNG, 178,725 bytes, peak 95.8 MB PSS | 9.85 s, valid PNG, 156,452 bytes, peak 603.7 MB PSS |
| Markdown | 1.36 s, 18,658 chars | n/a |

Failures and gaps, stated plainly:

- Blood Browser's **first** HTML attempt on this page failed with
  `blood-browser: returned with 2 requests pending` and a nonzero exit, though
  it still wrote a 325,447-byte HTML file. Three retries all succeeded at about
  2.4 s each. So: one intermittent failure in four attempts.
- Blood Browser's serialized HTML is only about 60% the size of Chromium's on
  this page (325 KB vs 544 KB), even though the title is right and the markdown
  extraction is substantial. Something Chromium serializes is not in Blood
  Browser's output here. On example.com and alphaflux.net the lengths matched
  closely, so this gap is page dependent.

### weather.com (JavaScript-heavy page)

| Metric | Blood Browser | Playwright/Chromium |
|---|---|---|
| HTML fetch, median of 3 | 30.16 s (27.71 / 30.17 / 30.16) | **failed** with networkidle (see below) |
| Peak memory, HTML fetch | 773.8 MB PSS (775.6 RSS) | n/a |
| Title | National and Local Weather Radar, Daily Forecast, Hurricane and information from The Weather Channel and weather.com | n/a |
| HTML length | 884,996 chars | n/a |
| Screenshot | 30.26 s, valid PNG, 207,114 bytes, peak 805.2 MB PSS | failed with networkidle |
| Markdown | 30.17 s, 18,896 chars | n/a |
| Supplementary, wait_until="load" | n/a | **3.81 s**, peak 543.7 MB PSS, correct title, 497,510 chars |

What happened on the Playwright side: weather.com never reaches network idle
(constant trackers and beacons), so the 60 s networkidle runs timed out, and one
diagnostic attempt was served an "Access Denied" page (title "Access Denied",
289 chars). With `wait_until="load"` Chromium got the real page in 3.81 s, but
its snapshot holds 497,510 chars against Blood Browser's 884,996: Blood Browser
waited out its full settle window and captured far more lazy-loaded content.
Blood Browser got the real page every time, but took about 30 s and used
773.8 MB PSS doing it. On this page its memory advantage is gone.

### bbc.com (fallback JavaScript-heavy page, benched because weather.com failed for one tool)

| Metric | Blood Browser | Playwright/Chromium |
|---|---|---|
| HTML fetch, median of 3 | **11.66 s** (17.33 / 8.29 / 11.66) | **failed** with networkidle (see below) |
| Peak memory, HTML fetch | **281.6 MB PSS** (283.4 RSS) | n/a |
| Title | BBC Home - Breaking News, World News, US News, Sports, Business, Innovation, Climate, Culture, Travel, Video & Audio | identical (on the runs that completed) |
| HTML length | 706,527 chars | 703,763 chars (diagnostic networkidle re-run); 690,820 chars (load) |
| Screenshot | 13.00 s, valid PNG, 100,924 bytes, peak 274.6 MB PSS | networkidle: 60 s timeout. Load: 30.93 s, valid PNG, 55,346 bytes, peak 691.4 MB PSS |
| Markdown | 30.07 s, 62,061 chars | n/a |
| Supplementary HTML, wait_until="load", median of 3 | n/a | 33.60 s (33.34 / 33.60 / 33.77), peak about 680-699 MB PSS |

BBC also never settles to network idle, so Playwright's networkidle runs timed
out at 60 s even though a re-run proved Chromium renders the page fine (correct
title, 703,763 chars). With `wait_until="load"` Chromium needed about 33.6 s a
page through this proxy, so on BBC Blood Browser was both faster (11.66 s) and
lighter (281.6 MB vs about 690 MB PSS), with matching title and near matching
HTML size.

## Crawl test: 20 Wikipedia articles

The 20 URLs are article links taken from the Headless_browser article (list in
`crawl-urls.txt`). Blood Browser ran as 20 cold single-page invocations in a
loop (its native multi-page shape was not forced). Playwright ran one browser
and visited the 20 pages in sequence with `wait_until="load"`.

| Metric | Blood Browser | Playwright/Chromium |
|---|---|---|
| Total wall time, 20 pages | **33.76 s** | 281.16 s |
| Pages OK / failed | **20 / 0** | 18 / 2 |
| Peak memory during crawl | **150.0 MB PSS** | 804.6 MB PSS |

Playwright's two failures were 60 s timeouts on
`https://en.wikipedia.org/wiki/Command-line_interface` and
`https://en.wikipedia.org/wiki/DARPA`. Blood Browser's peak is the largest
single page fetch, since its processes run one at a time; Chromium's peak is
the one long-lived browser tree.

## Patterns worth knowing

- **Blood Browser seems to have a settle ceiling near 30 s.** On heavy pages
  its times cluster at 30.0 to 30.3 s across html, markdown and screenshot
  (weather.com all three, BBC markdown). It still returns output at the cap.
- **Its memory edge is real but page dependent.** 16 to 35 MB PSS on light and
  medium pages against Chromium's 555 to 765 MB. On weather.com it used
  773.8 MB PSS, no better than Chromium class weight, and on BBC 281.6 MB.
  The maker's "933 pages in 29 MB" crawl claim did not reproduce here: our
  20-page Wikipedia crawl peaked at 150.0 MB PSS. Same direction, roughly 5x
  the claimed number, on heavier real pages.
- **Speed:** about 6x faster than Chromium on light pages (0.69 s vs 4.44 s;
  1.72 s vs 10.84 s), faster on BBC (11.66 s vs 33.60 s in load mode), and far
  faster over the 20-page crawl (33.76 s vs 281.16 s). The one reversal is
  weather.com in load mode, where Chromium's earlier, smaller snapshot took
  3.81 s against Blood Browser's fuller 30.16 s capture. Those two numbers are
  not the same job: the wait conditions differ.
- **Output parity:** titles matched on every page both tools completed.
  HTML sizes matched closely on example.com (identical), alphaflux.net (0.2%
  apart) and bbc.com (about 0.4% apart against the completed Chromium run).
  The one real gap is Wikipedia, where Blood Browser's HTML was about 60% of
  Chromium's size. Screenshots from both tools were valid PNGs at 1280x720,
  and the alphaflux.net pair matched visually.

## Verdict

Where Blood Browser matched Chromium: page titles everywhere, finished HTML
size and content on light, medium and news pages, screenshot rendering quality
(verified by eye on alphaflux.net), and crawl reliability (20 of 20 pages,
against Chromium's 18 of 20). It did all that at a fraction of the memory on
ordinary pages and several times faster.

Where it did not match: heavy pages erase the memory advantage (773.8 MB PSS
on weather.com) and hit its roughly 30 s settle ceiling; its Wikipedia HTML
serialization is materially smaller than Chromium's (325 KB vs 544 KB) for a
reason not identified here; and it failed once in four Wikipedia HTML attempts
with "returned with 2 requests pending". Playwright's failures in this bench
were wait-condition artifacts (networkidle never fires on weather.com or
bbc.com) plus one "Access Denied" response from weather.com; with
`wait_until="load"` Chromium completed every page it was retested on.

For scraping and automation on ordinary pages, Blood Browser 0.1.12 is
genuinely faster and far lighter than the Playwright/Chromium setup on this
VM. For heavy, never-settling pages it is neither light nor fast, and its
output differences on Wikipedia say it is not yet a drop-in replacement for
Chromium when byte-level DOM fidelity matters.

## Files in this bench

- `blood-browser` - the 0.1.12 binary from the official npm package
- `measure.py` - timing and process-tree memory sampler
- `bench.py`, `rerun.py` - per-page bench driver and the recovery/finishing run
- `pw_fetch.py` - Playwright single-page unit (CDP launch path)
- `bb_crawl.sh`, `pw_crawl.py`, `run_crawls.sh`, `crawl-urls.txt` - crawl test
- `results.json`, `supp.json`, `crawl-bb.json`, `crawl-pw.json`,
  `crawl-bb-count.txt`, `crawl-pw-count.txt` - raw measured numbers
- `out/` - every HTML, markdown and screenshot output from both tools
- `bench.log`, `rerun.log` - run logs (the first bench run was cut short by a
  service restart during the weather.com page; the first three pages were
  recovered from its log and the rest re-run, which is why two logs exist)
