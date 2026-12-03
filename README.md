# Keshav M.

School student in India. I build **local-first software** — tools that keep
working when the network, the vendor, or the cloud account does not.

Every project below has the same constraint: **your data stays on your machine**,
and any AI is one you bring your own key for.

---

### [OpenFill](https://github.com/itskeshavm-sketch/openfill) — job-application autofill that never phones home

A Chrome extension that fills job applications across Workday, Greenhouse, Lever,
Ashby and 20+ other ATS platforms. Imports your resume locally, keeps structured
work and education history, remembers per-site corrections, and tracks what you
applied to. No account, no telemetry, no server — the key stays in the browser.

`JavaScript` `Chrome MV3` `clean-room reimplementation` `BYOK`

**[Download the release zip](https://github.com/itskeshavm-sketch/openfill/releases/latest)** ·
[Source](https://github.com/itskeshavm-sketch/openfill)

---

### [HUSH](https://github.com/itskeshavm-sketch/hush) — encrypted messaging you can host yourself

End-to-end encrypted Android messenger. No accounts, no server history, and no
edit path anywhere in the codebase. X3DH and a Double Ratchet, written out and
tested; the relay is about four hundred lines of Node with no database, so it has
nowhere to store a message even if you asked it to.

`Kotlin` `Jetpack Compose` `X3DH` `Double Ratchet` `Node.js`

**[Download the APK](https://github.com/itskeshavm-sketch/hush/releases/latest)** ·
[Run the relay](https://github.com/itskeshavm-sketch/hush#quick-start--relay-on-your-own-machine)

*Not independently audited — the README says so at the top.*

---

### [VyaparTrack](https://github.com/itskeshavm-sketch/vyapartrack) — WhatsApp orders into a real ledger

Small shops in India run on WhatsApp. This turns Hinglish order messages into
customers, items, cost, profit and revenue — parsed entirely on the phone, with
no API key and no server. It handles spoken fractions, native scripts and
Devanagari digits.

`Node.js` `Android` `offline NLP` `Hinglish`

**[Download the APK](https://github.com/itskeshavm-sketch/vyapartrack/releases/latest)**

---

## Research: the result I had to retract

I built a two-stage bone X-ray classifier (normal / benign / malignant) with
Grad-CAM and a measured uncertainty band. It scored **89.5%** on my own test
split. Then I checked the split: the training pool and the "held-out" pool
overlapped. I rebuilt the evaluation on 240 radiographs drawn from unseen case
reports and got an **AUC of 0.4839** — near chance.

The correction is written into the repository, dated, with the record path, and
the original tables are left in place to be read with it. The clean, reproducible
version of that benchmark is being prepared for [IRIS](https://iris.exstemplar.com/)
2027.

`PyTorch` `EfficientNet` `Grad-CAM` `external validation`

---

## How I work

- **Ship the download, not the promise.** A README describing an app nobody can
  install is a lie with good formatting.
- **Say what does not work.** Every project has a status table, and the ones with
  real limits say so before you install anything.
- **Small enough to read.** A relay should fit in your head. A parser should
  still work when the network is down.

## Right now

- Getting OpenFill onto the Chrome Web Store.
- Cleaning the bone X-ray work into a reproducible benchmark for IRIS 2027.
- Learning in public — [Hack Club](https://hackclub.com/), Kaggle, and reading
  more code than I write.

---

The best way to reach me is an issue on any repository above. I read all of them.
