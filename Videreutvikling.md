> For English, see [[Further development of Grep's SPARQL interface|engVidereutvikling]]

# Videreutvikling av Greps SPARQL-grensesnitt
Vi jobber kontinuerlig med å videreutvikle Grep. Mye av det vi gjør er ikke direkte synlig for datakonsumentene, og handler om drift og effektivisering, samt bakenforliggende systemer for læreplanutvikling og administrasjon av øvrig kodeverk. Det skriver vi ikke så mye om her. Nedenfor lister vi opp det som kommer mer direkte til nytte for datakonsumentene våre.

> Se også videreutvikling av [REST-grensesninttet](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Videreutvikling)

## Større "epics" og ymse:
<!-- - [[Ontologi for Grep]] (under fundering/planlegging/eksperimentering). Fullt mulig vi går for [SKOS](https://data.norge.no/specification/skos-ap-no-begrep/)) -->
- [[Ontologi for Grep]] (under utprøving. Det er også mulig vi også går for [SKOS](https://data.norge.no/specification/skos-ap-no-begrep/))

## Under arbeid
- 📅 [[GREPF-3047]] Dubletter av blanke noder for gyldighet (`u:gyldig-fra`/`u:gyldig-til`) i Beta og Prod. Innlasting skal erstatte data, ikke legge til
- 📅 [[GREPF-3056]] Gyldighet på enkelte koblinger (`benyttes-paa-aarstrinn`, `relaterte-fag`, `tilknyttede-*` og `merkelapper`) kommer ikke med i JSON-LD og SPARQL

## Endringslogg
> fallende sortering
<!--- 📅 -->
- ✔️ [[GREPF‐2827]] (2026.11.09) Bytte SPARQL-motor fra GraphDB til Apache Jena Fuseki
- ✔️ [[GREPF‐1983]] (2024.12.02) Ny sluttvurdering, "modulvurdering" (boolsk egenskap på fagkode)
- ✔️ [[GREPF-2272]] (2024.09.12) Eksponere de fagspesifikke beskrivelsene til grunnleggende ferdigheter og tverrfaglige temaer i grafen
- ✔️ [[GREPF-2196]] (2024.09.12) Feil med bNoder i koblingen mellom programfag og underliggende-hovedområder
- ✔️ [[GREPF-2268]] (2024.09.12) Feil i bNoder i vurderingsuttrykk og deres kobling til tillatte karakterer uten gyldighet
- ✔️ INNHOLD (2024.06.24) Redaksjonelt innhold: [[Numerisk verdi for aarstrinn tatt i bruk]]
- ✔️ [[GREPF-1228]] (2024.05.27) Forflate vurderingsordninger-kapittel i læreplanen
- ✔️ [[GREPF-2074]] (2023.09.28) Kobling, vurderingsuttrykk mot karakter, kalt "tillatte-uttrykk"
- ✔️ [[GREPF-2142]] (2023.11.15) "laereplanstruktur" i KL06 (nytt attributt for læreplaner for å angi om en læreplan er [modulstrukturert](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner-for-voksne) (link til REST-wikien)) eller ikke
- ✔️ [[GREPF‐2158]] (2023.09.28) "opprinnelige-planer" i KL06 (ny referanse mellom læreplaner for [modulstrukturerte læreplaner](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner-for-voksne) (link til REST-wikien))
- ✔️ [[GREPF‐2041sparql]] (2023.05.30) "hentet-fra" i KL06 (ny referanse mellom kompetansemål for [modulstrukturerte læreplaner](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner-for-voksne) (link til REST-wikien))
- ✔️ [[GraphDB 1.9.0]] (2023.05.03) | Typing" av en rekke objekter som ikke er typer i dag
- ✔️ [[GREPF-1939]] (2023.04.18) Ny kobling mellom fagkoder: tilleggseksamen-ikke-normalt-loep 
- ✔️ [[GraphDB 1.8.0]] (2023.03.28) | Tilgjengeliggjøre "sist-endret" på enkelte objekter, samt detaljvisning (titler m.m.) på flere som manglet dette
- ✔️ [[GraphDB 1.7.0]] (2022.12.06) | [[Fjerning av falske blanke noder]], språknivå og håndtere samme kode i bygger-paa-programomraade for programområder
- ✔️ [GREPF-1649](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/GREPF-1649) (2022.10.04) (lenken er til REST-wikien) Mapping av kompetansemål mellom gammel og ny laereplan_lk20
- ✔️ [[GraphDB 1.5.3]] (2022.04.06) | Tidligere navn
- ✔️ [[GraphDB 1.5.2]] (2021.10.06) | json/jsonld-dump
- ✔️ [[GraphDB 1.5.1]] (2021.08.27) | Gyldighet på koblinger mot opplæringsfag
- ✔️ [[GraphDB 1.5]] (2021.07.05)   | Fiks for gyldighet på koblinger programområder bygger på
- ✔️ [[GraphDB 1.4]] (2021.06.10)   | Storage queue, tilhører læreplan, semester, kryssløp, ordforklaringer + lagring av loggfiler ved deploy
- ✔️ [[GraphDB 1.3]] (2021.05.12) | [[Endringer-i-Greps-RDF-SPARQL-tjeneste-fra-12.-mai-2021]]  
### Den første fasen
- ✔️ [[GraphDB 1.2]] (2021.05.12) | Logging, lese fra fil
- ✔️ [[GraphDB 1.1.1]] (2021.01.25) | Fiks lange spørringer
- ✔️ [[GraphDB 1.1.0]] (2021.01.11)  | Separasjon. Egen VM. Egen webapp. Egen kodebase.
- ✔️ [[GraphDB 1.0]] (2020.12.01) | Prodsetting nytt grafsøk. GraphDB erstatter Virtuoso