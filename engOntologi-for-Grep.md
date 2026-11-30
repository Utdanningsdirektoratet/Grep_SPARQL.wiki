> For Norwegian, see [[Ontologi for Grep]]<br>
> This topic has the following articles (in reverse chronological order):<br>
> - [The Grep sandbox: documentation ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&lang=en) (current)<br>
> - ~~[[Eksperimentering med Ontologi, versjon 0.2]]~~ (Obsolete, in Norwegian)<br>
> - ~~[[Eksperimentering med Ontologi, versjon 0.1]]~~ (Obsolete, in Norwegian)

# Experimenting with an ontology for Grep
The work on an ontology for Grep now continues in the **Grep sandbox**: an open SPARQL endpoint with a copy of the Grep data, where the ontology is stored together with the data. The sandbox is an experiment, developed by Are Mjølsnes. He does work with Grep at Udir, but it is nevertheless important to point out that the sandbox is not an official Udir service. It may change, be down or disappear without notice. For production use, [[How to use Grep's SPARQL service|engHvordan-bruke-Greps-SPARQL-tjeneste]] still applies.

> _The reasons why I (Are) have moved this experimental work to a private infrastructure are partly_ <br>
> - _to emphasise that we are talking about an **application** of data from Udir, and that the definitions in the ontology and the links/mappings between Grep data and the external sources are **not Udir's official ones**, but subjective interpretations_
> - _but also because many of the links have been made by AI. Even though an estimate based on random samples has shown 95% accuracy with 93% confidence, we would have needed a larger share of human resources from experts at Udir if this were to be published with Udir as the sender. **After all, this is just a mock-up** to show what possibilities these links can offer._

## What you will find in the sandbox
- **The ontology:** classes with a capital initial (from version 0.2), linked to the types in the data, with corrected domain and range. See [The ontology ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&lang=en#the-ontology).
- **[Normalised data ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&lang=en#normalised-data):** 
  - validity as separate resources (that is, validity information on reference objects, solved in a slightly different way than in the official data), 
  - periods as "real" dates and not as text strings such as `semester_hoest_2026` (or rather, in addition to...)
  - title per written form of Norwegian (målform).
- **Links to other knowledge graphs:** STYRK-08, NUS, ESCO and ISCED. See [Links ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&lang=en#links-to-other-knowledge-graphs).
- **Experimental application of the sandbox:** [laereplan-prompt ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&side=laereplan-prompt&lang=en), from subject code to AI prompt. This is a sketch of AI support in assessment work: the part of the curriculum that applied on the assessment date is fetched from the sandbox and combined with assessment data into a prompt for further AI use.

## How to try it
| | |
|---|---|
| **Documentation** | [sparql.mjolne.com/dokumentasjon ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&lang=en) |
| **Write and run queries** | [sparql.mjolne.com ↗](https://sparql.mjolne.com) (choose the endpoint "Sandkassen") |
| **SPARQL endpoint** | `https://grep-fuseki-v3.fly.dev/ds/query` |
| **Source code** | [grep-jena-fuseki ↗](https://github.com/aremjolsnes/grep-jena-fuseki/blob/main/README.en.md) (the sandbox) and [laereplan-prompt ↗](https://github.com/aremjolsnes/laereplan-prompt/blob/main/README.en.md) (the application) |


## Earlier articles
Versions 0.1 and 0.2 describe the first drafts of the ontology. They are obsolete, but remain as history (see the list of articles at the top of the page).

<br><br>
[[Contact us|engTa-kontakt-med-oss]] if you have views on this, or ideas or suggestions for changes.
