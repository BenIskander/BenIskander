# Ben Iskander

**Software development · Business process automation · Construction technology**

My background is in construction management. I’m interested in the work that happens between systems, when someone has to compare a drawing package with a register, reconcile two exports or decide whether a report is complete enough to act on.

I build software around those decisions. My starting point is usually a small question someone has to answer repeatedly. Which revision arrived? Which record failed to transfer? What still needs a person to check?

## Featured work

### [Drawing Register Check](https://github.com/BenIskander/engineering-lab/tree/main/drawing-register)

A local Python and SQLite tool for construction teams. It compares an expected sheet list with a page inventory and points reviewers to conflicting revisions, duplicates and unidentified pages.

In the [seven-page example](https://github.com/BenIskander/engineering-lab/blob/main/drawing-register/SAMPLE.md), A-103 appears to be missing. Page 7 has no readable ID. The report keeps A-103 open for review until someone checks that page. The prototype works from CSV exports and uses synthetic data in its tests.

### [Engineering Lab](https://github.com/BenIskander/engineering-lab)

I use the lab to investigate software behavior and publish experiments with repeatable checks. One [open-source study](https://github.com/BenIskander/engineering-lab/tree/main/2026-12-15-codepact) traces a missed duplicate error code to a space in a Rust attribute. The [CodePact fork](https://github.com/BenIskander/codepact-core/commit/d511bb9af3d44a8bf497769840c49da1b1385dc5) includes the parser change and regression test.

<!-- fork-diary:start -->
### [Fork Diary](https://github.com/BenIskander/fork-diary)

Short engineering notes about programming mistakes, their consequences and the tests that catch them. Start with [why zero can turn into three retries](https://github.com/BenIskander/fork-diary/blob/main/EXAMPLE.md) or [browse the journal](https://github.com/BenIskander/fork-diary#journal).
<!-- fork-diary:end -->

## What I’m exploring

- **Construction technology** · How can project teams check drawing revisions, procurement records and handoffs before issuing a report?
- **Business toolkits and systems integration** · Where could a small connector replace repeated data entry between spreadsheets and business systems?
- **Applied AI** · Which document fields can software suggest reliably, and when should it show a reviewer the source page and ask for a decision?

## Collaboration

I’m interested in working with construction teams, business owners and developers on document control, reporting and integrations. [Start a conversation in Engineering Lab](https://github.com/BenIskander/engineering-lab/issues) with the input, the decision you need to make and the step that takes the most effort. Please use fictional examples and keep client data private.

<sub>Projects identify AI-assisted contributions, testing scope and upstream credits in their documentation.</sub>
