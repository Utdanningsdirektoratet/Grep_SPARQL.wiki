> For Norwegian, see [[Videreutvikling]]

# Further development of Grep's SPARQL interface
We are continuously developing Grep. Much of what we do is not directly visible to data consumers and is about operations and efficiency, as well as the underlying systems for curriculum development and administration of the other code sets. We do not write much about that here. Below we list what is of more direct use to our data consumers.

> See also the further development of the [REST interface](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/engVidereutvikling)
>
> The linked case pages (GREPF-…, GraphDB …) are in Norwegian. They are dated history and describe the service as it was at the time.

## Larger epics and miscellaneous:
- [[Ontology for Grep|engOntologi-for-Grep]] (being tested. We may also go for [SKOS](https://data.norge.no/specification/skos-ap-no-begrep/))

## Work in progress
- 📅 [[GREPF-3047]] Duplicates of blank nodes for validity (`u:gyldig-fra`/`u:gyldig-til`) in Beta and Prod. Loading should replace data, not add to it
- 📅 [[GREPF-3056]] Validity on some links (`benyttes-paa-aarstrinn`, `relaterte-fag`, `tilknyttede-*` and `merkelapper`) is missing from JSON-LD and SPARQL

## Change log
> descending order
- ✔️ [[GREPF‐2827]] (2026.11.09) Switching the SPARQL engine from GraphDB to Apache Jena Fuseki
- ✔️ [[GREPF‐1983]] (2024.12.02) New final assessment, "modulvurdering" (module assessment; Boolean property on subject code)
- ✔️ [[GREPF-2272]] (2024.09.12) Exposing the subject-specific descriptions of basic skills and interdisciplinary topics in the graph
- ✔️ [[GREPF-2196]] (2024.09.12) Error with bnodes in the link between programme subjects and underlying main subject areas
- ✔️ [[GREPF-2268]] (2024.09.12) Error in bnodes in expressions of assessment and their link to permitted grades without validity
- ✔️ CONTENT (2024.06.24) Editorial content: [[Numerisk verdi for aarstrinn tatt i bruk]] (numeric value for year levels taken into use)
- ✔️ [[GREPF-1228]] (2024.05.27) Flattening the assessment chapter (vurderingsordninger-kapittel) in the curriculum
- ✔️ [[GREPF-2074]] (2023.09.28) Link from expression of assessment to grade, called "tillatte-uttrykk"
- ✔️ [[GREPF-2142]] (2023.11.15) "laereplanstruktur" in KL06 (new attribute for curricula to indicate whether a curriculum is [module-structured](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner-for-voksne) (link to the REST wiki, in Norwegian)) or not
- ✔️ [[GREPF‐2158]] (2023.09.28) "opprinnelige-planer" in KL06 (new reference between curricula for [module-structured curricula](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner-for-voksne) (link to the REST wiki, in Norwegian))
- ✔️ [[GREPF‐2041sparql]] (2023.05.30) "hentet-fra" in KL06 (new reference between competence aims for [module-structured curricula](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner-for-voksne) (link to the REST wiki, in Norwegian))
- ✔️ [[GraphDB 1.9.0]] (2023.05.03) | "Typing" of a number of objects that are not types today
- ✔️ [[GREPF-1939]] (2023.04.18) New link between subject codes: tilleggseksamen-ikke-normalt-loep 
- ✔️ [[GraphDB 1.8.0]] (2023.03.28) | Making "sist-endret" available on some objects, as well as details (titles etc.) on several that lacked them
- ✔️ [[GraphDB 1.7.0]] (2022.12.06) | [[Fjerning av falske blanke noder]] (removing false blank nodes), language level and handling the same code in bygger-paa-programomraade for programme areas
- ✔️ [GREPF-1649](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/GREPF-1649#english) (2022.10.04) (the link is to the REST wiki) Mapping of competence aims between old and new laereplan_lk20
- ✔️ [[GraphDB 1.5.3]] (2022.04.06) | Previous names
- ✔️ [[GraphDB 1.5.2]] (2021.10.06) | json/jsonld dump
- ✔️ [[GraphDB 1.5.1]] (2021.08.27) | Validity on links to teaching subjects
- ✔️ [[GraphDB 1.5]] (2021.07.05)   | Fix for validity on links to the programme areas that a programme area builds on
- ✔️ [[GraphDB 1.4]] (2021.06.10)   | Storage queue, belongs to curriculum, semester, cross-area specializations, word explanations + storing log files at deploy
- ✔️ [[GraphDB 1.3]] (2021.05.12) | [[Endringer-i-Greps-RDF-SPARQL-tjeneste-fra-12.-mai-2021]] (changes to Grep's RDF/SPARQL service from 12 May 2021)
### The first phase
- ✔️ [[GraphDB 1.2]] (2021.05.12) | Logging, reading from file
- ✔️ [[GraphDB 1.1.1]] (2021.01.25) | Fix for long queries
- ✔️ [[GraphDB 1.1.0]] (2021.01.11)  | Separation. Own VM. Own web app. Own code base.
- ✔️ [[GraphDB 1.0]] (2020.12.01) | Production launch of new graph search. GraphDB replaces Virtuoso
