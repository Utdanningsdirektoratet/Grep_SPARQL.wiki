> For English, see [[Experimenting with an ontology for Grep|engOntologi-for-Grep]]<br>
> Dette temaet har følgende artikler (kronologisk synkende):<br>
> - [Grep-sandkassen: dokumentasjon ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&lang=nb) (gjeldende)<br>
> - ~~[[Eksperimentering med Ontologi, versjon 0.2]]~~ (Utgått)<br>
> - ~~[[Eksperimentering med Ontologi, versjon 0.1]]~~ (Utgått)

# Eksperimentering med ontologi for Grep
Arbeidet med ontologi for Grep fortsetter nå i **Grep-sandkassen**: et åpent SPARQL-endepunkt med en kopi av Grep-dataene, der ontologien ligger sammen med dataene. Sandkassen er et eksperiment, utviklet av Are Mjølsnes. Han jobber riktig nok med Grep i Udir, men det er likevel viktig å påpeke at Sandkassen ikke er en offisiell Udir-tjeneste. Den kan endres, være nede eller forsvinne uten varsel. Til produksjonsbruk gjelder fortsatt [[Hvordan bruke Greps SPARQL tjeneste]].

> _Årsaken til at jeg (Are) har trukket dette eksperimentelle ut til en privat infrastruktur er dels_ <br>
> - _for å understreke at vi her snakker om **anvendelse** av data fra Udir, og at definisjonene i ontologien og koblingene/mappingene mellom Grep-data og de eksterne kildne **ikke er Udirs offisielle**, men subjektive tolkninger_
> - _men også fordi mange av koblingene er gjort av AI. Selv om en beregning basert på stikkprøver har vist en 95% treffsikkerhet med 93% sikkerhet, måtte vi brukt større andel mennskelige ressurser fra fagfolk i Udir om dette skulle være utgitt med Udir som avsender. **Dette er tross alt bare en mockup** for å vise hvilke muligheter disse koblingene kan gi._

## Hva du finner i sandkassen
- **Ontologien:** klasser med stor forbokstav (fra versjon 0.2), koblet til typene i dataene, med rettet domene og rekkevidde. Se [Ontologien ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&lang=nb#ontologien).
- **[Normaliserte data ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&lang=nb#normaliserte-data):** 
  - gyldighet som egne ressurser (altså gyldighetsinformasjon på referanseobjekter, løst på en litt annen måte enn i de offisielle dataene), 
  - perioder som "ekte" datoer og ikke som tekststrenger som f.eks. `semester_hoest_2026` (eller rettere, i tillegg til...)
  - tittel per målform.
- **Koblinger til andre kunnskapsgrafer:** STYRK-08, NUS, ESCO og ISCED. Se [Koblinger ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&lang=nb#koblinger-til-andre-kunnskapsgrafer).
- **Eksperimentell anvendelse av Sandkassen:** [laereplan-prompt ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&side=laereplan-prompt&lang=nb), fra fagkode til AI-prompt. Dette er en skisse til AI-støtte i vurderingsarbeid: den delen av læreplanen som gjaldt på vurderingsdatoen, hentes fra Sandkassen og settes sammen med vurderingsdata til en prompt til videre AI-bruk.

## Slik prøver du
| | |
|---|---|
| **Dokumentasjon** | [sparql.mjolne.com/dokumentasjon ↗](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&lang=nb) |
| **Skriv og kjør spørringer** | [sparql.mjolne.com ↗](https://sparql.mjolne.com) (velg endepunktet «Sandkassen») |
| **SPARQL-endepunkt** | `https://grep-fuseki-v3.fly.dev/ds/query` |
| **Kildekode** | [grep-jena-fuseki ↗](https://github.com/aremjolsnes/grep-jena-fuseki) (sandkassen) og [laereplan-prompt ↗](https://github.com/aremjolsnes/laereplan-prompt) (anvendelsen) |


## Tidligere artikler
Versjon 0.1 og 0.2 beskriver de første utkastene til ontologien. De er utgått, men står som historikk (se artikkeloversikten øverst på siden).

<br><br>
[[Ta kontakt med oss]] om du har synspunkter om dette, har ideer eller forslag til endringer.
