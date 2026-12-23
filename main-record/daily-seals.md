# Daily seals of the Sentraxi main record

This page explains `daily-seals.jsonl`, the file next to it.

**This is a paper-trading record.** No real money is traded. This page and the file contain no performance figures.

## What the file is

Sentraxi's main record is sealed at 18:00 New York time on every US trading day. The seal is a SHA-256 hash, a fingerprint of the record so far. The file lists one seal per trading day:

- `date`: the trading day, in New York.
- `sealHash`: that day's seal. `null` means no seal was written that day.
- `sealVersion`: the version of the recipe used to make the seal.

Each seal includes the one before it. Lines are only added. A published line is never changed or removed; if something needs explaining, a dated note is added to this page.

## When publication started

**Publication started on 23 December 2026.** The record on this server began on 26 October 2026. Every seal dated before 23 December 2026 was published later than its own date, on 23 December 2026. For those days, the list shows only what the record contained on 23 December 2026, not that nothing changed before then.

After 23 December 2026, a few days may be published together. A seal's protection starts when it is published, not on the date in the line.

The rule entry of 26 October 2026 said that publishing the seals would follow as its own dated entry. This page is the public notice of it. The entry in the rules history will be added after 1 February 2027.

## What a seal covers

- Every scheduled run of the paper-trading engine: its inputs, scores, paper trades and holdings.
- The daily value rows of nine paper books, each from its own start date: published, shadow, peak-protect, confirm-exit, band-40-35, band-peak-protect, stretch-guard, armoured-exit and signal-and-hold.

## What it does not cover

- **Counted only.** For theses, thesis results, reading corrections and trade corrections, the seal covers how many rows there are, not what they say. An edit to their text would not show.
- **Not hashed.** Some details of each run, such as its running time and its summary.
- **Other work.** Sentraxi 8, First Signal Wide, the US 50 index and Safety Light are not part of these seals.

## What a match means

A match means that the sealed content is the same as when its seal was published. It does not mean that:

- the figures are correct, or the strategy is good;
- real trades were made;
- there are no other books or tests.

The owner of this repository could rewrite its history. A copy of the file saved by someone else at the time is stronger evidence than this repository alone.

## How to check a seal

This needs the record itself, which is not public today. It contains data from outside providers, so releasing it depends on their licences.

1. Take the day's `sealHash` from this file, or better, from an older saved copy.
2. Take that day's row of the seal table. Write its seal version, date, cutoff time, run count, last run hash, row counts and previous seal hash as JSON with sorted keys and no spaces. Its SHA-256 must equal `sealHash`.
3. The row's last run hash is the SHA-256 of the saved text of the last run before the seal. Hash that text and compare.
4. Each saved text contains the hash of the run before it. Follow them back to the first run.
5. Compare the saved texts with the released trades and daily values.
