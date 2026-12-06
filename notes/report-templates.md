# Report and documentation template sources

Last checked: 6 Dec 2026.

These notes list public, openly licensed report and documentation templates. They are worth encoding as code templates. There is no single public repository that covers every common internal report type.

The best reusable, openly licensed collection for documentation is The Good Docs Project. The best for decision records is Markdown Architectural Decision Records (MADR). The best for incident reviews is PagerDuty's Markdown postmortem templates.

Daily and weekly briefings still need to be scripted in code. So do weekly team action plans and reports, research summaries, and a machine-friendly project status report.

A post-run or job-run review is a short write-up after an automated job finishes. It covers what happened, what failed, and what to do next. That is distinct from a production-incident postmortem.

Every link below was opened again over public Hypertext Transfer Protocol (HTTP). Rank is by fit to briefing, decision, status, incident, and documentation report types. Rank also considers openness of licence, Markdown or repository form, recent maintenance, and credibility.

When two sources are otherwise close in quality, a United States (US) source is ranked first. That preference favors US companies and US public bodies when choosing what to reuse. Nationality of the ranked sources is recorded once here, not in every row.

US companies or US public bodies in the ranked list are PagerDuty, the U.S. Geological Survey, and the Department of Homeland Security. The list also includes the Cybersecurity and Infrastructure Security Agency (CISA), Google Site Reliability Engineering, and the Texas Department of Information Resources. The Good Docs Project is an open-community project, not a US corporation. Markdown Architectural Decision Records is an open community. Its published authors are not a US corporation. Diátaxis is published at diataxis.fr, a non-US site. The GOV.UK Service Manual is United Kingdom (UK) government.

Times in these notes are Eastern Time (ET).

## Glossary

- Eastern Time (ET): the time zone used for dates and times in these notes.
- Hypertext Transfer Protocol (HTTP): the protocol used to fetch the linked pages.
- Uniform Resource Locator (URL): a web address. These notes usually say "link".
- Portable Document Format (PDF): a fixed-layout document file.
- Hypertext Markup Language (HTML): a web page format.
- JavaScript Object Notation (JSON): a machine-readable data format.
- Cybersecurity and Infrastructure Security Agency (CISA): a US federal agency.
- Project Management (PM) Essentials: the Texas status-report template series.
- megabyte: a measure of file size. The Texas Word file is 3.21 megabytes.

## Ranked sources

| Rank | Source | Covers | Format and licence | Last updated | Caveat |
| ---: | --- | --- | --- | --- | --- |
| 1 | [The Good Docs Project](https://gitlab.com/tgdp/templates) | Documentation: how-to, concept, tutorial, reference, troubleshooting, release notes, runbook, meeting notes, README, application programming interface and software development kit guides. Not briefings, weekly action reports, decision memos, or project status. | Markdown in a public GitLab repo. MIT No Attribution (MIT-0). | Latest main commit 12 Nov 2026, 7:38 PM ET. That commit merged a software development kit getting-started template. The date comes from the GitLab application programming interface. | Strongest openly licensed, machine-friendly documentation set, and it is still being maintained. The project's terms page mentions the Zero-Clause BSD licence. The repository LICENSE file, which governs the templates, is MIT-0. |
| 2 | [Markdown Architectural Decision Records (MADR)](https://adr.github.io/madr/) | Decision memos and decision records (context and problem, options, outcome, consequences, confirmation). Software-architecture framing, but the sections work for other decisions. | Markdown templates in a public GitHub repo. Dual MIT or Creative Commons Zero 1.0 (user may choose). | Develop branch commit 4 Dec 2026, 3:27 AM ET (GitHub atom feed). Site Last-Modified 24 Feb 2026. The parent index loaded, Last-Modified 3 Dec 2026, 8:56 AM ET. | Best fill-in Markdown decision template, with a very permissive licence and active maintenance. |
| 3 | [PagerDuty incident response and postmortem templates](https://docs.pagerduty.com/ops-guides/incident-response-guide/postmortem-template) | Incident reviews and postmortems (overview first, what happened, contributing factors, resolution, impact, timeline, what went well or poorly, action items, messaging). Closest public fit to post-run or job-run reviews. It is written for production incidents, not those internal reviews. | Markdown in public GitHub repos, Apache License 2.0. | incident-response-docs 2 Jul 2026, 11:10 AM ET. postmortem-docs 13 Apr 2026, 1:25 PM ET (GitHub atom feeds). Rendered docs Last-Modified 3 Dec 2026, about 1:34 PM ET. | It uses a real Open Source Initiative licence. A ready Markdown template already asks for owners and follow-up actions. |
| 4 | US federal decision and action memo templates ([U.S. Geological Survey](https://www.usgs.gov/media/files/decision-memorandum-template); [Department of Homeland Security](https://www.dhs.gov/sites/default/files/2022-03/Action%20Memo%20Template.pdf)) | Decision memos and short decision briefings. U.S. Geological Survey sections include the decision to be made, current status, options, recommended option, dissenting opinion, and next steps. The Department of Homeland Security template starts with purpose, then background or context, options, timeliness, and a clear recommendation. This is the closest official match to "lead with the answer" and separate recommendations. | Word and Portable Document Format (PDF), not Markdown. The U.S. Geological Survey page labels the file "Sources/Usage Public Domain" and is dated 22 Apr 2022. The Word file metadata modified time is 22 Apr 2022, 10:43 AM ET. The Department of Homeland Security file loaded. Last-Modified is 31 Mar 2022, 4:41 PM ET. It is a US federal publication. The extracted text has no copyright notice. | Files last revised in 2022. | Strong structural fit and clear public-domain labeling on the U.S. Geological Survey file, but the formats are not code-friendly. |
| 5 | [Cybersecurity and Infrastructure Security Agency (CISA) after-action report and improvement plan templates](https://www.cisa.gov/resources-tools/resources/ctep-package-documents) | After-action and improvement-plan reviews, with findings and follow-up actions. These are tabletop-exercise reports, not software-incident or internal job-run reviews. The Tabletop Exercise Package file says users may add sections for their own needs. | Portable Document Format. These are US federal publications. No copyright notice was found in the extracted text. | CISA Tabletop Exercise Package file Last-Modified 30 Jan 2023, 10:25 AM ET. The file itself is labeled 2020. Emergency Services file Last-Modified 19 Jan 2024, 9:15 AM ET. | Useful public-domain after-action structure, but the setting is emergency exercises and the files are not Markdown. |
| 6 | [Google Site Reliability Engineering postmortem materials](https://sre.google/workbook/postmortem-culture/) | Incident postmortems (summary, impact, root causes, trigger, resolution, detection, action items with owner, lessons, timeline). High-credibility model for incident and serious post-run reviews. | The books are copyrighted O'Reilly publications ("Copyright 2016 Google, Inc." and "Copyright 2018 Google LLC" in the prefaces). They allow use of example code with limits, and are not an open template licence. An earlier unsigned-in folder view showed a shared Google Doc titled "Postmortem Checklist." It was marked modified 31 May 2018. A fill-in template file could not be confirmed in that view. | Practice chapter and example postmortem Last-Modified 8 Oct 2026, 12:48 AM ET. | Best-known practice model, but not a safely copy-into-code template pack. Use it as guidance when scripting a template, not as a drop-in licensed file. |
| 7 | [Diátaxis documentation framework](https://diataxis.fr) | Documentation information architecture only (tutorial, how-to, explanation, reference). It is a method, not a fill-in report template set. It lines up with The Good Docs Project's core types. | Prose site and GitHub repo, Creative Commons Attribution-ShareAlike 4.0 (ShareAlike would apply if the text itself is adapted). | Main branch 6 Aug 2026, 3:17 AM ET. Site Last-Modified 6 Aug 2026, 3:20 AM ET. | Strong documentation guidance, but not templates. ShareAlike makes it a complement to item 1 rather than a first choice. |
| 8 | [GOV.UK Service Manual](https://www.gov.uk/service-manual) | Guidance on writing and running services, including documentation practice. It is not a repository of fill-in report templates. | Hypertext Markup Language (HTML) guidance. The footer states all content is available under the Open Government Licence v3.0, except where otherwise stated, and Crown copyright. | The page loaded. A precise last-updated date for the whole manual was not shown in the extracted homepage text. | High-quality public writing guidance under a clear reuse licence, but it is not a report-template collection. |
| 9 | [Texas Department of Information Resources, Project Management (PM) Essentials Status Report Template](https://dir.texas.gov/resource-library-item/pm-essentials-status-report-template) | Project status reports. This was the only official status-report template verified that is close to internal project reporting. | Word (.docx, 3.21 megabytes). The item page does not state an open licence. The site footer reads "©2026 Texas Department of Information Resources," so reuse in code should not be assumed. | 26 Aug 2021 (stated on the item page). | Relevant type, but stale, not Markdown, and the licence is unclear. Use only as a field-list reference if legal review is comfortable. Otherwise script a status template. |

### Source links

1. The Good Docs Project: guides <https://www.thegooddocsproject.dev/template>; repository <https://gitlab.com/tgdp/templates>; licence file <https://gitlab.com/tgdp/templates/-/raw/main/LICENSE>; terms <https://www.thegooddocsproject.dev/terms-of-use>. Do not use the archived GitHub mirror at <https://github.com/thegooddocsproject/templates>. That page loads, and the last commit is 18 Sep 2022.
2. MADR: site <https://adr.github.io/madr/>; repository <https://github.com/adr/madr/>; parent index <https://adr.github.io/>.
3. PagerDuty: rendered template <https://docs.pagerduty.com/ops-guides/incident-response-guide/postmortem-template>. Markdown source <https://raw.githubusercontent.com/PagerDuty/incident-response-docs/master/docs/after/post_mortem_template.md>. Repositories: <https://github.com/PagerDuty/incident-response-docs> (Apache License 2.0, copyright 2016 PagerDuty, Inc.) and <https://github.com/PagerDuty/postmortem-docs> (Apache License 2.0, copyright 2019 PagerDuty, Inc.). The short hosts <https://response.pagerduty.com> and <https://postmortems.pagerduty.com> still load. They redirected to <https://docs.pagerduty.com/ops-guides/incident-response-guide> and <https://docs.pagerduty.com/ops-guides/postmortem-best-practices>.
4. Federal memos: U.S. Geological Survey page <https://www.usgs.gov/media/files/decision-memorandum-template>; Word file <https://d9-wret.s3.us-west-2.amazonaws.com/assets/palladium/production/s3fs-public/media/files/Decision%20Memorandum%20Template.docx>; Department of Homeland Security PDF <https://www.dhs.gov/sites/default/files/2022-03/Action%20Memo%20Template.pdf>.
5. Cybersecurity and Infrastructure Security Agency: package page <https://www.cisa.gov/resources-tools/resources/ctep-package-documents>; Tabletop Exercise Package After-Action Report / Improvement Plan <https://www.cisa.gov/sites/default/files/2023-01/8_-_ctep_aar-ip_template_2020_final_508.pdf>; Emergency Services After-Action Report / Improvement Plan <https://www.cisa.gov/sites/default/files/2024-01/essstep-after-action-report-improvement-plan-template_112023_508.pdf>.
6. Google Site Reliability Engineering: practice chapter <https://sre.google/workbook/postmortem-culture/>; example postmortem <https://sre.google/sre-book/example-postmortem/>; public workbook table of contents <https://sre.google/workbook/table-of-contents/>. That workbook page returned HTTP 200. The preface describes a shared-materials folder. This note does not link that Drive folder.
7. Diátaxis: site <https://diataxis.fr>; source <https://github.com/evildmp/diataxis-documentation-framework>.
8. GOV.UK: manual <https://www.gov.uk/service-manual>; licence <https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/>.
9. Texas Department of Information Resources: item page <https://dir.texas.gov/resource-library-item/pm-essentials-status-report-template>; Word file <https://dir.texas.gov/sites/default/files/2021-08/PM%20Essentials%20Project%20Status%20Report%20Template_ver03%20%282%29.docx>.

## Checked and not recommended as the public repository to reuse

- Atlassian Team Playbook, <https://www.atlassian.com/team-playbook> — page loaded. The frequently asked questions say plays are free and may be shared, but an Open Source Initiative or Creative Commons licence was not found. These are workshop plays (decision roles, project poster, retrospectives), not a Markdown report repo. Atlassian is an Australian company.
- Notion template gallery, <https://www.notion.com/templates>, and marketplace terms, <https://www.notion.com/help/template-gallery-guidelines-and-terms> — not an open repository. The terms are product-licence terms, not MIT or Creative Commons Zero.
- Microsoft Create, <https://create.microsoft.com/en-us/templates> — loaded, then redirected to <https://m365.cloud.microsoft/create>. Not an open, machine-friendly repo.
- Google Docs template gallery — <https://docs.google.com/templates> redirected to a Google sign-in page, so it is not a publicly reusable repository. The path workspace.google.com/templates returned HTTP 404. That 404 page is not linked.
- Project Management Institute official reuse terms could not be verified. The former permissions path www.pmi.org/permissions returned HTTP 403, a Cloudflare challenge, to scripted clients. No working replacement was found. Not treated as freely reusable.
- dastergon/postmortem-templates, <https://github.com/dastergon/postmortem-templates> — loaded. The repo claims Creative Commons Zero. The README says the templates are derived from copyrighted books, including the Google Site Reliability Engineering book. The last commit was 23 Dec 2021, 12:30 PM ET. Not a safe or current source.
- U.S. Web Design System templates, <https://designsystem.digital.gov/templates/> (Last-Modified 19 Oct 2026, 9:20 PM ET). These are website page layouts (404, documentation page, landing, authentication, forms), not report templates.
- plainlanguage.gov now redirects to <https://digital.gov/guides/plain-language> — US writing guidance, not report templates.
- General Services Administration Technology Transformation Services handbook, <https://github.com/GSA-TTS/handbook> — public domain / Creative Commons Zero. The repo was archived on 9 Jun 2026 and is read-only. The templates are handbook page templates, not internal report templates. The live handbook host handbook.tts.gsa.gov failed a Transport Layer Security handshake (unexpected end of file while reading). The live handbook was not verified.
- An Administration for Children and Families PDF at <https://acf.gov/sites/default/files/documents/cb/managing_small_projects_transcript.pdf> loaded, but it is a webinar transcript, not the template worksheets themselves.

## Gaps to script in code

No good public, openly licensed, machine-friendly template was found for:

- Daily briefings
- Weekly briefings
- Weekly action plans and weekly action reports for a managed team
- Research summaries
- A Markdown project status report. The only official status template found is the 2021 Texas Word file, with no clear open licence.
- Post-run or job-run reviews as a distinct type. PagerDuty and Site Reliability Engineering cover production incidents. The Cybersecurity and Infrastructure Security Agency covers exercise after-action reports.
- A standing close-out section that asks the reader what needs their attention. That section should list open decisions or actions at the end of the report. An explicit split of facts, assumptions, and recommendations was also not found. None of the public templates use that exact wrapper.

## Recommendation

Encode The Good Docs Project as code templates. Also encode Markdown Architectural Decision Records plus the federal memo sections, and PagerDuty. Use Site Reliability Engineering as practice guidance, not as a copied file. Script the briefing, weekly team-plan, research-summary, and status-report formats. Apply the principles below in code on top of every type.

Official pages and raw repository files were fetched over public HTTP. GitHub's JavaScript Object Notation (JSON) application programming interface returned 403. So last-commit dates for GitHub repos come from public commit atom feeds.

Searches that stopped adding new top-ranked sources included commercial galleries and the Project Management Institute. They also included the archived Good Docs GitHub mirror. Further searches that stopped were the Administration for Children and Families transcript, the U.S. Web Design System, and the archived Technology Transformation Services handbook.

## Principles

- Use artificial intelligence (AI) language models for judgment, and code for format. Use a public best-practice template where one exists. Otherwise script a standard template in code so format is produced by code. The models only make judgment calls.
- Templates should be standard and deterministic. The same inputs give the same layout, headings, section order, and fixed wording. Those come from versioned template files rendered by code. They are never reinvented by a model on each run.
- Lead with the answer. Put the most important finding or outcome in the first two sentences.
- Keep facts, assumptions, and recommendations visibly separate.
- Every recommended action states what needs to happen, who owns it, and the date, when known.

## Link check results

All ranked-source links loaded on this re-check. The two Texas Department of Information Resources links sit behind a bot check. A scripted client may receive HTTP 403 or HTTP 200. The item page and Word file do load in a browser. An earlier independent check on this date recorded HTTP 403 for both. This re-check received HTTP 200 for both with a scripted client.

Results below are from this re-check, using curl with redirects followed. Four addresses were checked and are not linked in this file, because they did not resolve or were private Drive redirects. Details are in the rejected-sources list above. The former g.co short link redirected to a Google Drive folder and was replaced by the public workbook table of contents.

| Link | HTTP result | Notes |
| --- | ---: | --- |
| <https://gitlab.com/tgdp/templates> | 200 |  |
| <https://adr.github.io/madr/> | 200 |  |
| <https://docs.pagerduty.com/ops-guides/incident-response-guide/postmortem-template> | 200 |  |
| <https://www.usgs.gov/media/files/decision-memorandum-template> | 200 |  |
| <https://www.dhs.gov/sites/default/files/2022-03/Action%20Memo%20Template.pdf> | 200 |  |
| <https://www.cisa.gov/resources-tools/resources/ctep-package-documents> | 200 |  |
| <https://sre.google/workbook/postmortem-culture/> | 200 |  |
| <https://diataxis.fr> | 200 |  |
| <https://www.gov.uk/service-manual> | 200 |  |
| <https://dir.texas.gov/resource-library-item/pm-essentials-status-report-template> | 200 | bot check; earlier independent check recorded HTTP 403; this re-check HTTP 200 |
| <https://www.thegooddocsproject.dev/template> | 200 |  |
| <https://gitlab.com/tgdp/templates/-/raw/main/LICENSE> | 200 |  |
| <https://www.thegooddocsproject.dev/terms-of-use> | 200 |  |
| <https://github.com/thegooddocsproject/templates> | 200 |  |
| <https://github.com/adr/madr/> | 200 |  |
| <https://adr.github.io/> | 200 |  |
| <https://raw.githubusercontent.com/PagerDuty/incident-response-docs/master/docs/after/post_mortem_template.md> | 200 |  |
| <https://github.com/PagerDuty/incident-response-docs> | 200 |  |
| <https://github.com/PagerDuty/postmortem-docs> | 200 |  |
| <https://response.pagerduty.com> | 200 | redirected to https://docs.pagerduty.com/ops-guides/incident-response-guide |
| <https://postmortems.pagerduty.com> | 200 | redirected to https://docs.pagerduty.com/ops-guides/postmortem-best-practices |
| <https://docs.pagerduty.com/ops-guides/incident-response-guide> | 200 |  |
| <https://docs.pagerduty.com/ops-guides/postmortem-best-practices> | 200 |  |
| <https://d9-wret.s3.us-west-2.amazonaws.com/assets/palladium/production/s3fs-public/media/files/Decision%20Memorandum%20Template.docx> | 200 |  |
| <https://www.cisa.gov/sites/default/files/2023-01/8_-_ctep_aar-ip_template_2020_final_508.pdf> | 200 |  |
| <https://www.cisa.gov/sites/default/files/2024-01/essstep-after-action-report-improvement-plan-template_112023_508.pdf> | 200 |  |
| <https://sre.google/sre-book/example-postmortem/> | 200 |  |
| <https://sre.google/workbook/table-of-contents/> | 200 |  |
| <https://github.com/evildmp/diataxis-documentation-framework> | 200 |  |
| <https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/> | 200 |  |
| <https://dir.texas.gov/sites/default/files/2021-08/PM%20Essentials%20Project%20Status%20Report%20Template_ver03%20%282%29.docx> | 200 | bot check; earlier independent check recorded HTTP 403; this re-check HTTP 200 |
| <https://www.atlassian.com/team-playbook> | 200 |  |
| <https://www.notion.com/templates> | 200 |  |
| <https://www.notion.com/help/template-gallery-guidelines-and-terms> | 200 |  |
| <https://create.microsoft.com/en-us/templates> | 200 | redirected to https://m365.cloud.microsoft/create?fromcode=cmm6iw1gxpp&source=create_flow |
| <https://m365.cloud.microsoft/create> | 200 |  |
| <https://docs.google.com/templates> | 200 | redirected to https://accounts.google.com/v3/signin/identifier?continue=https://docs.google.com/templates&followup=https://docs.google.com/templates&osid=1&passive=1209600&service=wise&flowName=WebLiteSignIn&flowEntry=ServiceLogin&dsh=S269588233:1796562329132633; redirected to a Google sign-in page |
| <https://github.com/dastergon/postmortem-templates> | 200 |  |
| <https://designsystem.digital.gov/templates/> | 200 |  |
| <https://digital.gov/guides/plain-language> | 200 |  |
| <https://github.com/GSA-TTS/handbook> | 200 |  |
| <https://acf.gov/sites/default/files/documents/cb/managing_small_projects_transcript.pdf> | 200 |  |
