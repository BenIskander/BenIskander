# Ben Iskander

I’m a construction superintendent who builds software for the field and the office. When an addendum lands, I want to know what changed, where it shows up on the drawings, and what still needs a call to the design team.

## [Plan Review](https://github.com/BenIskander/plan-review) · v1.1.0 released

[Try the live viewer](https://beniskander.github.io/plan-review/) · [Download Windows Setup](https://github.com/BenIskander/plan-review/releases/download/v1.1.0/Plan-Review-v1.1.0-Windows-Setup-x64.zip) · [All editions and release notes](https://github.com/BenIskander/plan-review/releases/tag/v1.1.0)

Plan Review compares an original drawing set with an addendum. You can open a finding on the source sheet, mark up the change, check quantities, and export a PDF meeting brief or a CSV register. The register accounts for every incoming page, including duplicates and scans that need a closer look.

The browser version processes drawings locally. On Windows, optional **Qwen3-1.7B** runs on your computer and selects meeting highlights from the findings. The Full Offline download includes the model for jobsites without internet access.

**Try it on A-101.** Open the sample, choose **Zoom to revision**, then switch to **Changes**. Look at the partition between Commons 102 and Storage 103. Choose **Compare → Summarize changes** to see how the revision appears alongside the other four incoming pages.

## [Engineering Lab](https://github.com/BenIskander/engineering-lab) · Two reproducible studies

### [Drawing Register Check](https://github.com/BenIskander/engineering-lab/tree/main/drawing-register) · Working prototype

This Python and SQLite tool compares a sheet register with a page inventory from CSV exports. In the [seven-page example](https://github.com/BenIskander/engineering-lab/blob/main/drawing-register/SAMPLE.md), A-103 looks missing. Page 7 has an unreadable ID, so the tool flags it for inspection before anyone requests a replacement.

### [CodePact Core](https://github.com/BenIskander/codepact-core) · Tested fix in my fork

A space in a Rust attribute caused the parser to skip an error code. The duplicate check then passed because it saw only one of two matching values. The [patch and regression test](https://github.com/BenIskander/codepact-core/commit/d511bb9af3d44a8bf497769840c49da1b1385dc5) restore the missing entry. The [before-and-after study](https://github.com/BenIskander/engineering-lab/tree/main/2026-12-15-codepact) shows the warning on the correct line.

<!-- fork-diary:start -->
## [Fork Diary](https://github.com/BenIskander/fork-diary) · Developer journal

I write about bugs from the first symptom to the test that catches them. Start with [why zero retries became three](https://github.com/BenIskander/fork-diary/blob/main/EXAMPLE.md), run the [four JavaScript test cases](https://github.com/BenIskander/fork-diary/blob/main/examples/retries.cjs), or browse the [journal](https://github.com/BenIskander/fork-diary#journal).
<!-- fork-diary:end -->

## Work with me

I’m interested in construction technology, business automation, and tools that connect field and office systems. If your team keeps reconciling the same two reports by hand, [start a conversation in Engineering Lab](https://github.com/BenIskander/engineering-lab/issues). A fictional example of the inputs and the decision you need to make is enough. Please keep client data private.

<sub>Projects identify AI-assisted contributions, testing scope and upstream credits in their documentation.</sub>
