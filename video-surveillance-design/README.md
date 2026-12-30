# What do video surveillance designs actually specify?

Open data on **552 smart-infrastructure solution documents that include a video surveillance
design** (out of 1,182 documents in the free reference library at
**[lalogo.ai](https://lalogo.ai/en/)**). We counted what those designs call for: camera
types, resolution, encoding, storage, retention periods and analytics.

Full write-up: <https://lalogo.ai/en/data/video-surveillance-design/>

![What video surveillance designs specify](video-surveillance-design.png)

## Files

| File | What it holds |
| --- | --- |
| `features.csv` | 24 items (camera types, resolutions, codecs, protocols, storage, analytics) with the number and share of the 552 documents that mention each. |
| `by-industry.csv` | For each of 12 industries: how many solution documents include a video surveillance design. |
| `retention.csv` | Retention periods stated in the 84 documents that give one in a recognisable form. |

## Headline findings

- Video surveillance appears in **46.7%** of all solution documents: **73.2%** in public safety, **18.4%** in healthcare.
- **1080p** is still the working resolution (**47.6%** of designs); **4K** is mentioned in **12.7%**.
- **H.264** appears in **43.7%** of designs, **H.265** in **16.8%**.
- Of the designs that state a retention period, **67.9% specify 30 days**; 9.5% specify 90 days.
- **Licence plate recognition (44.0%)** is twice as common as **face recognition (21.9%)**.

## Method and limits (read before citing)

Counts come from keyword matching in the English text of sections tagged as video
surveillance. A mention is not the same as a firm requirement, and one document can
mention several options (for example both 1080p and 4K). Source documents are
Chinese-market engineering solution documents, anonymised, rewritten and translated
into English. Retention figures cover only documents that state a period in a
recognisable form; one document can state more than one period, so shares add up to
more than 100%. The agriculture figure in `by-industry.csv` rests on 20 documents.

**Correction, 30 December 2026:** the ONVIF figure now counts only documents whose
original text names ONVIF (24.5%, previously 30.8%).

## License

Data: **CC BY 4.0**. If you use it, please attribute *lalogo.ai* with a link to
<https://lalogo.ai/en/>.
