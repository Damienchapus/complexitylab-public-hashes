# Complexity Lab — public hashes

> 🔬 **The laboratory, online: [complexity-lab.org](https://complexity-lab.org)** —
> every prediction's title, its verdict criterion by criterion, and the published
> refutations live there. This repository holds **only the fingerprints**: they
> prove dates, not conclusions.
> · Prediction register: [complexity-lab.org/anteriorite.html](https://complexity-lab.org/anteriorite.html)
> · Contribute: [complexity-lab.org/contribuer.html](https://complexity-lab.org/contribuer.html)

This folder contains **no research data**. It contains **cryptographic
fingerprints** (SHA-256), published for a single reason: to prove that a piece of
work existed on a given date, without revealing its content.

That is the principle of pre-registration. A fingerprint cannot be reversed:
nobody can deduce a research hypothesis from its signature. The author, however,
can at any time produce the original document and show that it yields exactly
this fingerprint — which proves they held it before the measurement.

> 📏 *A proof you hold alone and can rewrite proves nothing: what counts is the
> date a third party can observe.*

## What is published here, and what is not

| | |
|---|---|
| ✅ Published | the SHA-256 fingerprints, the dates, the number of criteria in each sealed prediction (announced and confronted) and how many held |
| ⛔ **Not** published | the **title** and the **content** of the predictions, patient data, the cohorts, the register, the code |

The titles are deliberately absent. A pre-registration title describes the
hypothesis under test: publishing it would amount to handing over the research in
progress, which is precisely what the fingerprint avoids.

## The frozen snapshot

⚠️ **This is a snapshot taken on 14 October 2026, not a live figure.** The
laboratory has kept sealing predictions since. The current, automatically
recomputed counts are published on
[complexity-lab.org](https://complexity-lab.org); the numbers below are kept as
they were on that date, because a snapshot that gets quietly updated is no longer
a snapshot.

| | |
|---|---|
| Hash chain | **651,647** links |
| Head fingerprint | `ae06a0fb2f489ae9ba50c41eb98dda3596de958b365e4fc8798c1eacaa10f9a2` |
| Sealed predictions | **46**, of which **45 judged** (see `scelles.tsv`) |
| Criteria | **203** announced · **195** confronted · **134** held · **61** refuted |
| Snapshot date | 2026-10-14T22:20Z |

⚠️ **Two criteria columns, and that is deliberate.** `criteres_annonces` counts
every sealed criterion; `criteres_confrontes` counts only those that received a
verdict. The 8 of difference belong to a prediction that was posed while its
computation was still running. With a single number the arithmetic did not add
up: 134 + 61 make 195, not 203.

> 📏 *A counter that does not say what it counts flatters whoever publishes it.*

Every link in the chain contains the fingerprint of the previous one: altering a
single past measurement would invalidate every following link. The chain is
re-verified on every pass of the control tool, and it was verified inside each
backup copy.

## The priority seals of 14 October 2026

There are two, and they add up — one piece never replaces the previous one.

**The 00:23 UTC one, anchored in Bitcoin:**

| | |
|---|---|
| Files covered | 242 (1,703,016,278 bytes) |
| **Root fingerprint of the content** | `397d0deb03105c8d7d3813924bb33a51abd98ede35a91ea92c4167b552f81094` |
| Fingerprint of the submitted piece | `14752a5d35a379b39904d0c440ecd8c6f03e627037bf08df612f3780847d8dcc` |
| State of the code | git commit `4d6bad805350335d6b2520b178f9be148f01d742` |
| Bitcoin | **anchored** · 4 calendars out of 4 · blocks 971,315, 971,319, 971,354, 971,357 |

⚠️ This piece freezes **work in progress**, and that is intended: at the second it
was sealed, prediction no. 32 had been posed but not yet judged (its verdict, 5
criteria held out of 6, has since been recorded in the register). A priority seal
proves that a text existed on a date; it does not prove the work was finished,
and it does not allow its outcome to be chosen afterwards — the criteria were
written inside the sealed text, with their direction and their threshold.

> 📏 *A proof of date is not a proof of completion.*

**The 07:55 UTC one, submitted the same day:**

| | |
|---|---|
| Files covered | 253 (about 1,830,395 KB, 1,745.7 MB) |
| **Root fingerprint of the content** | `04d03caa28f19cd9e891789a1a870e2587c179e12a89eb78539fafe9cb652619` |
| Fingerprint of the submitted piece | `e3660383a9e269b76861f2e41b978bffa018e54da898cd1c39365317dbaf1d6f` |
| Bitcoin | submitted to the 4 calendars · **not yet mature** |

Method: SHA-256 of each file, then the lines `<sha256> <bytes> <path>` sorted by
path and joined — the root fingerprint is the SHA-256 of that whole. It is
therefore recomputable by anyone holding the same files.

### Timestamping through the Bitcoin chain

The fingerprint of the piece was submitted to **four independent OpenTimestamps
calendars**, which aggregate it and then record it in a Bitcoin transaction:

- `a.pool.opentimestamps.org`
- `b.pool.opentimestamps.org`
- `a.pool.eternitywall.com`
- `ots.btc.catallaxy.com`

All four acknowledged receipt (4 receipts out of 4, no failure). **Only the
fingerprint left the machine — never a file.**

The calendars aggregate requests before recording them in a block; the operation
takes from a few hours to a few days. **The 00:23 piece is now mature**: its four
attestations have been collected, blocks 971,315, 971,319, 971,354 and 971,357.
The two pieces of 11 October 2026 are mature as well (block 971,087). The 07:55
one is not yet, and until it is, it is *submitted*, not *proven* — which is
written here rather than assumed.

## What changed since the first publication

This repository was published on 14 October 2026 with 32 predictions. It carries
**41** the same day: nine more in a single day, including this laboratory's first
measurements on a **clinical outcome** (treatment response, survival) and several
**refutations** — one of which removes three quarters of the reach of its most
cited result, and another which shows that correcting a real bias **degrades**
the ranking.

⭐ **And the 42nd is the refutation of the 37th.** This laboratory's first
measurement on a clinical outcome (AUC 0.728 on 26 patients) was redone the same
day on 65 patients: **0.541**, and 30% of randomly drawn gene sets do just as
well, against 2.5% on the first cohort. The sealed prediction required, before
the measurement, that this refutation be written "as loudly as if it had held".
It is, on the page of the very figure it corrects.

The detail of each prediction, its title and its verdict criterion by criterion
are at <https://complexity-lab.org/anteriorite.html>. Only the fingerprints
appear here: they prove the dates, not the conclusions.

## Check it yourself

```bash
# The fingerprint of a priority piece
sha256sum anteriorite-20261013-222345.txt
# -> 14752a5d35a379b39904d0c440ecd8c6f03e627037bf08df612f3780847d8dcc

# The OpenTimestamps attestation (the `ots` tool): it names the Bitcoin block
ots verify anteriorite-20261013-222345.txt.ots
```

## The success rate is not published here, and that is deliberate

`scelles.tsv` gives, for each prediction, the number of criteria posed and the
number held. The total follows — but it depends on counting conventions (what do
you do with a badly posed criterion, or a partially verified prediction?). Two
independent counts of the same register produced different totals on 14 October
2026 — one of them read verdicts in a link format the register no longer writes,
and returned "nothing" instead of "I cannot read that". The aggregate figure is
therefore published on <https://complexity-lab.org>, with its definition, and
recomputed automatically from the register — not copied by hand here.

> 📏 *A counter that does not say what it counts flatters whoever publishes it.*

## What these fingerprints do not prove

- They do **not** prove that a result is correct. They prove that a prediction
  was written **before** being confronted with the measurement.
- They do **not** prove an invention, nor do they reserve any ownership of one.
- A fingerprint proves a **content**. The **date** becomes opposable through
  deposit outside the workstation — that is the role of the Bitcoin anchoring
  above.

## Related repository

[**complexity-lab-verification**](https://github.com/Damienchapus/complexity-lab-verification)
— the runnable machinery behind these fingerprints: the recomputable-claims
ledger, its SHA-256 chain, the watchdog that re-derives every published figure,
sealed pre-registration and the refutation kit. Apache 2.0, 27 tests, no network.

---

*Complexity Lab — Damien Chapus (sole trader). The external data sources used by
this laboratory, their licences and their limits are documented publicly on
<https://complexity-lab.org>.*

*Ce README était en français jusqu'au 01/12/2026. Il est passé à l'anglais parce
qu'un dépôt de recherche se lit en anglais, et pour que le laboratoire en ligne
soit trouvé : <https://complexity-lab.org>.*
