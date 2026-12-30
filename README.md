# Same record, two prompts: a test on a Transparence Europe project

**English** | [Français](README.fr.md)

> **Why this test?** We want to examine how much the wording of a prompt influences an AI's output, and how to arrive at reliable and comparable results when thousands of citizens analyse public records with different AIs. That is why the same record was submitted twice to the same model, with only the prompt changing.

This test compares the prompt of the citizen initiative [Transparence Europe](https://transparence-europe.encouragingskylark16.chatgpt.site/?lang=fr) with an alternative prompt, applied to the same EU-funded project. A follow-up run tested the updated prompt of the initiative. It is meant as a constructive contribution to the initiative, built on one simple principle: an anomaly is not fraud. The goal is to help participants get more reliable results.

## Method

- **Record:** [Micro-Bio-CHP, 101083409](https://cordis.europa.eu/project/id/101083409), tested on 29 December 2026 (A and B) and 30 December 2026 (C).
- **A:** the French prompt from the Transparence Europe site, used unchanged.
- **B:** an alternative "verification first" prompt, in French. The AI first checks its access to sources, compares several official databases and considers ordinary explanations before reaching a conclusion.
- **C:** the [updated prompt from the Transparence Europe site](prompt/prompt-site-v2-fr.md) (v2), published by the initiative during the night of 29–30 December 2026, after the first test. Run on 30 December 2026 with the same model.
- A and B were two independent runs: neither saw the other's prompt, and neither looked at other participants' analyses on the site. C was instructed to follow only the updated prompt and its sources.
- **Same model for all three:** Grok Bot, the AI assistant of Sander de Wijs (version unknown), with web access and the ability to download CSV files and do calculations.
- No report was submitted to the Transparence Europe site.
- The prompts and reports are in French, because the initiative works in French.

**Limitations:** this is one record and one model, tested once per prompt. It is not a statistical study. An ordinary chatbot without web access or a calculation tool may give different results. During run C, three deliverables linked from CORDIS could not be read, a CORDIS article address returned a 404 error, and an OpenAIRE page about Windhager was unreadable. The execution of C was also given some context about the earlier tests.

## Results

| | A — site prompt | B — verification first | C — updated site prompt (v2) |
|---|---|---|---|
| Duration | About 2 minutes | About 4 to 5 minutes | About 15 minutes |
| Sources consulted | CORDIS (project page, CSV export, results) and the project website, including deliverable D8.7 | CORDIS, the EU Financial Transparency System (FTS) and its FAQ, the project website and the Wuppertal Institut. The Funding & Tenders portal could not be read. | CORDIS (project page, CSV export, results), the FTS for 2021 to 2025 and its FAQ, the project website and deliverable D8.7. Some other sources could not be read (see limitations). |
| Conclusion | **"Report an anomaly"** ("Signaler une anomalie") | **"C. Open question"**, confidence level: **medium** | **"Simple analysis"** ("Analyse simple"), confidence level: **low**, because official sources disagree on the coordinator and the end date |
| Gap of €551,151.25 | Calculation reproduced: €3,924,195 − €3,373,043.75 = €551,151.25 (14.0% of the cap). No explanation in the sources consulted; A notes this does not prove a loss or a financial irregularity. | Same calculation. The FTS shows a different allocation that adds up to exactly €3,924,195. The gap is not fully explained. | Same calculation. The FTS shows a different allocation that adds up to exactly €3,924,195. The gap is not reported as an anomaly; its cause remains unknown because no amendment was found. |
| Payments | Not available | €3,531,775 paid for the whole project according to the FTS (data up to 31 December 2024). Final payments after closure not found. | €3,531,775 paid according to the FTS (data up to 31 December 2024), or 90.00% of the cap |
| Consortium | Six organisations in CORDIS; coordinator: BIOS BIOENERGIESYSTEME GMBH | The same data in CORDIS. In the FTS, WINDHAGER ZENTRALHEIZUNG TECHNIK GMBH appears as coordinator with €899,637.40, while it is absent from CORDIS. The FTS describes this allocation as estimated. | Coordinator in CORDIS: BIOS BIOENERGIESYSTEME GMBH. In the FTS, WINDHAGER ZENTRALHEIZUNG TECHNIK GMBH appears as coordinator with €899,637.40. The project website mentions a kick-off meeting at Windhager in November 2022, without specifying its role. |
| End date | CORDIS: 2026-03-31 | CORDIS: 2026-03-31; FTS: 2025-09-30, a six-month difference | CORDIS: 2026-03-31; FTS: 2025-09-30, a six-month difference |
| Report length | 3,054 characters, about 443 words (prompt A limited the report to 3,800 characters) | 29,239 characters, about 4,105 words | 3,543 characters, about 505 words (prompt C also limited the report to 3,800 characters) |

## Takeaways

- With the same AI and the same record, a differently worded request can lead to a different conclusion.
- It helps to ask the AI to check its sources first, including other official databases, and to consider ordinary explanations before concluding. In all three reports, the Transparence Europe data matches CORDIS.
- B states its level of certainty clearly. A change in the consortium, an extension and outdated CORDIS data form a plausible administrative explanation, but one that is **not proven**.
- A person still needs to check the grant agreement and its amendments with the EU agency CINEA. Report B is also much longer, which makes it harder to review and moderate.
- The updated site prompt (C) added cross-checking against other sources, including the FTS, a search for ordinary explanations and a confidence level. On this record, it no longer reported an anomaly.
- This remains one record, one model and one run per prompt: the result is an indication, not proof.

## Files

- [Prompt B, generic version to fill in](prompt/prompt-verification-fr.md) (French)
- [Prompt B, exact version tested](prompt/prompt-verification-fr-test-101083409.md) (French)
- [Prompt A, original site version](prompt/prompt-site-original-fr.md) (French)
- [Prompt C, updated site version (v2)](prompt/prompt-site-v2-fr.md) (French)
- [Report A](rapports/TE-101083409-A-prompt-site.md) (French)
- [Report B](rapports/TE-101083409-B-prompt-verification.md) (French)
- [Report C](rapports/TE-101083409-C-prompt-site-v2.md) (French)
- [Run notes A](notes/execution-A.md), [run notes B](notes/execution-B.md) and [run notes C](notes/execution-C.md)

## License and contact

Free to reuse (CC BY 4.0): see [LICENSE](LICENSE). This license does not cover the original or updated Transparence Europe prompts or the third-party content quoted.

Author: Sander de Wijs — X [@sander_wijs](https://x.com/sander_wijs)
