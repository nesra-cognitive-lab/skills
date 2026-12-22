# Before-and-after examples

Use these trims to calibrate length, heading discipline, and deletion of empty fields. Live Linear templates remain the source of truth for exact headings.

## Feature issue with bloat and invented headings

### Before

- **Title.** `[Feature] Monthly report export`
- **Labels.** `Feature`
- **Description.**

```markdown
## What
Over the last two quarters our finance and ops users have been asking for a better way to share monthly numbers outside the app. Right now they take screenshots of the dashboard and paste them into slides, which takes a lot of time and introduces manual errors. We should build a new export action on the report page (`src/pages/reports/ExportButton.tsx`) that calls `/api/reports/export`.

## Scope
### In
* Export the current filtered report to CSV

### Out
* TBD

## Figma
https://www.figma.com/file/example

## Timeline
Target release is next Friday.
```

### After

- **Title.** `Add CSV export to the monthly report`
- **Labels.** `Feature`
- **Links.** `Figma spec` at `https://www.figma.com/file/example`
- **Due date.** Next Friday
- **Description.**

```markdown
## Background

* Finance and ops users screenshot the monthly report because no export exists.

## Goals

* Let users download the filtered monthly report as CSV.

## Scope

### In

* Export the currently filtered monthly report to CSV.

## Success criteria

- [ ] Report page shows an export action.
- [ ] Export downloads a CSV of the currently filtered monthly report.
```

This trim removes the `[Feature]` prefix, replaces invented headings with the `Feature` template, and deletes the empty `### Out` section. It also moves the Figma link and target date into Linear fields and cuts implementation paths.

## Bug issue in Indonesian with missing fields

### Before

- **Title.** `Filter tanggal rusak`
- **Labels.** None
- **Description.**

```markdown
## Context

* Reporter: Rani (ops)
* Account: PT Contoh
* Problem: Kemarin user komplain kalau filter tanggalnya kadang balik ke default sendiri waktu dia lagi cek laporan mingguan lalu pindah ke tab transaksi, jadi harus pilih ulang lagi.
* Attachment:

## Step to reproduce

* Buka laporan, pilih tanggal, pindah tab.

## Expected result

- [ ] Tidak rusak lagi
```

### After

- **Title.** `Perbaiki filter tanggal yang reset saat pindah tab`
- **Labels.** `Bug`
- **Description.**

```markdown
## Context

* Reporter: Rani (ops)
* Account: PT Contoh
* Problem: Filter tanggal kembali ke default saat pengguna pindah dari tab laporan ke tab transaksi.

## Step to reproduce

* Buka halaman laporan lalu pilih rentang tanggal khusus.
* Pindah ke tab transaksi.
* Kembali ke tab laporan.

## Expected result

- [ ] Rentang tanggal yang dipilih tetap aktif saat pengguna berpindah tab.
```

This trim switches the title to a verb-first Indonesian phrase, adds the `Bug` label, and deletes the empty `Attachment:` line. It keeps the Linear template headings and `Context` field names intact while making steps and expected results specific.

## Spike issue with conflicting labels

### Before

- **Title.** `Onboarding flow`
- **Labels.** `Spike`, `Improvement`
- **Description.**

```markdown
## Background
We noticed drop-off during onboarding. Before we change the form, we need to check funnel analytics to decide whether to merge step 2 and step 3 or remove the company size step. Post the recommendation as a comment on this issue. Dashboard: https://analytics.example.com/onboarding

## Goals
* Figure out onboarding
```

### After

- **Title.** `Investigate onboarding drop-off options`
- **Labels.** `Spike`
- **Description.**

```markdown
## Background

* Onboarding has drop-off, and we need funnel data before changing the form.

## Goals

* Decide whether to merge steps 2 and 3 or remove the company size step.

## Resources

* [Onboarding funnel dashboard](https://analytics.example.com/onboarding)

## Success criteria

- [ ] Format: Decision comment on this issue.
- [ ] Funnel drop-off compared for step 2, step 3, and company size.
- [ ] Clear recommendation between merging steps 2 and 3 or removing company size.
```

This trim drops the mismatched `Improvement` label because the outcome is a research decision, not a form change yet. It moves the dashboard link under `## Resources`, fills `Format:`, and writes observable criteria without inventing facts.
