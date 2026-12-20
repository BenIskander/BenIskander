# Ben Iskander

I’m a construction superintendent who builds software for the field and the office. When an addendum lands, I want to know what changed on the drawings, which quantities need another look, and whether materials will arrive on time.

## [Plan Review](https://github.com/BenIskander/plan-review) · v1.1.1 released

[Try the live viewer](https://beniskander.github.io/plan-review/) · [Download Windows Setup](https://github.com/BenIskander/plan-review/releases/download/v1.1.1/Plan-Review-v1.1.1-Windows-Setup-x64.zip) · [All editions and release notes](https://github.com/BenIskander/plan-review/releases/tag/v1.1.1)

Plan Review compares an original drawing set with an addendum. Open a finding on the source sheet, mark up the change, track a follow-up, and export a PDF meeting brief or a CSV register. The register accounts for every incoming page, including duplicates and scans that need a closer look.

The browser version processes drawings locally. On Windows, optional **Qwen3-1.7B** runs on your computer and selects meeting highlights from the findings. The Full Offline download includes the model for jobsites without internet access.

**Try it on A-101.** Open the sample, choose **Zoom to revision**, then switch to **Changes**. The partition between Commons 102 and Storage 103 appears in red at its old location and blue at its new one. Choose **Compare → Summarize changes** to review all five incoming pages.

## [Fieldscale](https://github.com/BenIskander/fieldscale) · [v0.4.1 evaluation build](https://github.com/BenIskander/fieldscale/releases/tag/v0.4.1)

Fieldscale is a Windows takeoff tool built with TypeScript and Electron. Calibrate a PDF against a known dimension, trace areas, and count fixtures. Export reviewed quantities to Excel by trade or as a consolidated bill of quantities.

**Try it on Willow Creek.** In **Quantities**, load and approve the four sample lines. Widen the slab opening from 8 ft to 10 ft. Concrete and flooring need review again. The trim and fixture approvals stay in place.

## [Procurement Tracker](https://github.com/BenIskander/procurement-tracker) · [v0.2.3 released](https://github.com/BenIskander/procurement-tracker/releases/tag/v0.2.3)

Import an Excel or CSV log. Procurement Tracker works back from the date materials are due on site to calculate the latest dates for submittal, order release, and shipment. Compare the forecast with the supplier’s promised delivery date to see where to follow up.

The Python app runs locally. For submittal review, compare product data with the specifications and open each citation on the source page. Optional OCR and **Qwen3-VL-2B-Instruct** can flag requirements on scanned drawings for you to verify.

## [Engineering Lab](https://github.com/BenIskander/engineering-lab) · Two reproducible studies

### [Drawing Register Check](https://github.com/BenIskander/engineering-lab/tree/main/drawing-register) · Working prototype

This Python and SQLite tool compares a sheet register with a page inventory from CSV exports. In the [seven-page example](https://github.com/BenIskander/engineering-lab/blob/main/drawing-register/SAMPLE.md), A-103 looks missing. Page 7 has an unreadable ID, so the tool flags it for inspection before anyone requests a replacement.

### [CodePact Core](https://github.com/BenIskander/codepact-core) · Tested fix in my fork

A space in a Rust attribute caused the parser to skip an error code. The duplicate check then passed because it saw only one of two matching values. The [patch and regression test](https://github.com/BenIskander/codepact-core/commit/d511bb9af3d44a8bf497769840c49da1b1385dc5) restore the missing entry. The [before-and-after study](https://github.com/BenIskander/engineering-lab/tree/main/2026-12-15-codepact) shows the warning on the correct line.

<!-- fork-diary:start -->
### [Fork Diary](https://github.com/BenIskander/fork-diary#journal)

I share small, tested changes to open-source software. [Why does 7 p.m. come back as 7 a.m. in Egyptian Arabic?](https://github.com/BenIskander/fork-diary/blob/main/entries/004-egyptian-evening-hours.md)
<!-- fork-diary:end -->

## Work with me

I’m interested in construction technology, business automation, and tools that connect field and office systems. If your team keeps reconciling the same two reports by hand, [start a conversation in Engineering Lab](https://github.com/BenIskander/engineering-lab/issues). A fictional example of the inputs and the decision you need to make is enough. Please keep client data private.

<sub>Projects identify AI-assisted contributions, testing scope and upstream credits in their documentation.</sub>
