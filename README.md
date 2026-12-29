# Same record, two prompts: a test on a Transparence Europe project

**English** | [Français](README.fr.md)

> **Why this test?** We want to examine how much the wording of a prompt influences an AI's output, and how to arrive at reliable and comparable results when thousands of citizens analyse public records with different AIs. That is why the same record was submitted twice to the same model, with only the prompt changing.

This test compares the prompt of the citizen initiative [Transparence Europe](https://transparence-europe.encouragingskylark16.chatgpt.site/?lang=fr) with an alternative prompt, both applied to the same EU-funded project. It is meant as a constructive contribution to the initiative, built on one simple principle: an anomaly is not fraud. The goal is to help participants get more reliable results.

## Method

- **Record:** [Micro-Bio-CHP, 101083409](https://cordis.europa.eu/project/id/101083409), tested on 29 December 2026.
- **A:** the French prompt from the Transparence Europe site, used unchanged.
- **B:** an alternative "verification first" prompt, in French. The AI first checks its access to sources, compares several official databases and considers ordinary explanations before reaching a conclusion.
- Two independent runs: neither saw the other's prompt, and neither looked at other participants' analyses on the site.
- **Same model for both:** Grok Bot, the AI assistant of Sander de Wijs (version unknown), with web access and the ability to download CSV files and do calculations.
- No report was submitted to the Transparence Europe site.
- The prompts and reports are in French, because the initiative works in French.

**Limitations:** this is one record and one model, tested once per prompt. It is not a statistical study. An ordinary chatbot without web access or a calculation tool may give different results.

## Results

| | A — site prompt | B — verification first |
|---|---|---|
| Duration | About 2 minutes | About 4 to 5 minutes |
| Sources consulted | CORDIS (project page, CSV export, results) and the project website, including deliverable D8.7 | CORDIS, the EU Financial Transparency System (FTS) and its FAQ, the project website and the Wuppertal Institut. The Funding & Tenders portal could not be read. |
| Conclusion | **"Report an anomaly"** ("Signaler une anomalie") | **"C. Open question"**, confidence level: **medium** |
| Gap of €551,151.25 | Calculation reproduced: €3,924,195 − €3,373,043.75 = €551,151.25 (14.0% of the cap). No explanation in the sources consulted; A notes this does not prove a loss or a financial irregularity. | Same calculation. The FTS shows a different allocation that adds up to exactly €3,924,195. The gap is not fully explained. |
| Payments | Not available | €3,531,775 paid for the whole project according to the FTS (data up to 31 December 2024). Final payments after closure not found. |
| Consortium | Six organisations in CORDIS; coordinator: BIOS BIOENERGIESYSTEME GMBH | The same data in CORDIS. In the FTS, WINDHAGER ZENTRALHEIZUNG TECHNIK GMBH appears as coordinator with €899,637.40, while it is absent from CORDIS. The FTS describes this allocation as estimated. |
| End date | CORDIS: 2026-03-31 | CORDIS: 2026-03-31; FTS: 2025-09-30, a six-month difference |
| Report length | 3,054 characters, about 443 words (prompt A limited the report to 3,800 characters) | 29,239 characters, about 4,105 words |

## Takeaways

- With the same AI and the same record, a differently worded request can lead to a different conclusion.
- It helps to ask the AI to check its sources first, including other official databases, and to consider ordinary explanations before concluding. In both reports, the Transparence Europe data matches CORDIS.
- B states its level of certainty clearly. A change in the consortium, an extension and outdated CORDIS data form a plausible administrative explanation, but one that is **not proven**.
- A person still needs to check the grant agreement and its amendments with the EU agency CINEA. Report B is also much longer, which makes it harder to review and moderate.

## Files

- [Prompt B, generic version to fill in](prompt/prompt-verification-fr.md) (French)
- [Prompt B, exact version tested](prompt/prompt-verification-fr-test-101083409.md) (French)
- [Prompt A, original site version](prompt/prompt-site-original-fr.md) (French)
- [Report A](rapports/TE-101083409-A-prompt-site.md) (French)
- [Report B](rapports/TE-101083409-B-prompt-verification.md) (French)
- [Run notes A](notes/execution-A.md) and [run notes B](notes/execution-B.md)

## License and contact

Free to reuse (CC BY 4.0): see [LICENSE](LICENSE). This license does not cover the original Transparence Europe prompt or the third-party content quoted.

Author: Sander de Wijs — X [@sander_wijs](https://x.com/sander_wijs)
