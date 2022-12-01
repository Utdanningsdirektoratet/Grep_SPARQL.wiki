Denne oppgaven hører til releasen [[GraphDB-1.7.0]]

***

# GREPF-1711 – Fjerning av jsonld-objekter i objekter med verdi = null

## Problemstilling
Vi tar utgangspunkt i et tilfeldig eksempel, KMS1023.jsonld:
Her ser vi at egenskapen "programfag" (som ligger på rot i json-dokumentet) har verdien null. I sparql vises derfor ikke "programfag", og det er slik det skal være.
Dette er ikke tilfelle for egenskaper ikke ligger på rot, men som har objekter med underliggende egenskaper som alle har verdien null. I vårt eksempel: 
```json
"programfag": null, 
...
"gyldighet-etter-fag-AGR3Z01": {
   "gyldig-fra": null, 
   "gyldig-til": null
 }, 
 "gyldighet-tilhoerer-laereplan-AGR3-01": { 
   "gyldig-fra": null, 
   "gyldig-til": null 
  }
 }
```
Egenskapene "gyldighet-etter-fag-AGR3Z01" og og "gyldighet-tilhoerer-laereplan-AGR3-01", som begge ligger på rot, har hver seg underliggende egenskaper som har verdien null.<br>
Hvis "gyldighet-etter-fag-AGR3Z01" = A, kan vi illustrere det slik:<br>
`A = { {∅}, {∅} }`<br>
Mengden A består altså av to objekter med tomme mengder/sett.

I praktisk SPARQL, ønsker vi strengt tatt ikke å betrakte tomme menger fordi da måtte regne på dem, dvs. vi må slå dem opp, konstatere at de er tomme, og vi må evt. gå tilbake og filtrere bort tomme mengder. Disse er i disse tilfellene likevel med, fordi de ligger under blanke noder, og først der vil de bli tatt i betraktning.
Med andre ord – både "gyldighet-etter-fag-AGR3Z01" og "gyldighet-tilhoerer-laereplan-AGR3-01" vises, selv om alle underliggende egenskaper har verdien null.
Egenskapen "programfag" ikke er med i sparql, fordi den representerer en tom mengde (har verdien null). SPARQL spiser ikke tomme mengder, noe vi vet fordi egenskapen "programfag" i KMS1023.jsonld ikke er med i sparql-treff. Men alle gyldighet-...-egenskapene med underliggende null-egenskaper blir med fordi de representerer objekter, og "herfra" kan vi ikke evaluere om de er tomme eller ikke før vi slår dem opp (objektene er i tillegg, siden vi snakker om objekt i objekt, blanke noder).

### Problematikken, uttrykt med SPARQL:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
select * where {  
   d:KMS1023 ?p ?o
}
```
Resultat (linje 61 og 62):
| | p | o |
|:--: | :---:   | :---: |
|61| u:gyldighet-etter-fag-AGR3Z01 | _:genid-144df53a... osv. |
|62| u:gyldighet-tilhoerer-laereplan-AGR3-01 | _:genid-144df53a2b5... osv. |

og u:programfag er ikke med i settet.

Siden u:gyldighet-etter-fag-AGR3Z01 og u:gyldighet-tilhoerer-laereplan-AGR3-01 gir blanke noder, spør vi slik for å se hva som ligger bak de blanke nodene:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
select * where {
  d:KMS1023 ?p ?o .
  ?o ?p1 ?o1 .
  FILTER isBlank(?o)
}
```
Filteret "isBlank" er med for å kun se på hva som ligger bak de blanke nodene, og ikke alt annet vi får under ?o. Resultatet er ingen treff.

Vi kan sjekke for å se på et annet eksempel (fagkode), og vi slår på "isBlank"-filteret allerede nå:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
select * where {
  d:MAT1001 ?p ?o .
  FILTER isBlank(?o)
}
```
Og da får vi 12 treff der ?o er blanke noder.

Men spør vi videre på ?o, altså krever at ?o skal inneholde noe,
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
select * where {
  d:MAT1001 ?p ?o .
  ?o ?p1 ?p1 .
  FILTER isBlank(?o)
}
```
får vi bare 8 treff. Vi får altså i den første av de to siste spørringene fire falske treff.

## Løsningsbeskrivelse
Ved forflatnings- og oppløftningsprosessen (fra json til jsonld) vil vi at i de tilfellene alle de underliggende egenskapene har verdien null, skrives f.eks slik:
```json
"gyldighet-etter-fag-AGR3Z01": null
```
I de tilfellene der det finnes verdier, står objektet uendret, som f.eks slik:
```json
  "gyldighet-etter-fag-AGR3Z01": {
    "gyldig-fra": null,
    "gyldig-til": "2010-08-01T00:00:00"
  }
}
```
I det siste tilfellet, vil SPARQL kun vise gyldig-til og dennes verdi. Derfor er det viktig for oppgaveløsningen at vi ikke setter  "gyldighet-etter-fag-AGR3Z01": til null hvis en av egenskapene i objektet har verdier.

## Akseptansekrav
### AK.1
Gitt at jeg har lastet ned dump av jsonld fra https://data.udir.no/kl06/v201906/dump/jsonld, og åpner fila KMS1023.jsonld<br>
Når jeg går til egenskapen "gyldighet-etter-fag-AGR3Z01"<br>
Så skal jeg kunne se at den har verdien null,  og ikke bestå av et objekt med egenskapene "gyldig-fra" og "gyldig-til" der begge har verdien null.
### AK.2
Gitt at jeg går til SPARQL miljøet jeg skal teste i, enten https://sparql-beta-data.udir.no/sparql (Beta) eller https://sparql-data.udir.no/sparql (Prod)<br>
Når jeg kjører følgende spørring og iterativt erstatter "u:laereplan" med "u:xxx" i de kommenterte linjene så jeg til sammen kjører 7 spørringer:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where {
# u:laereplan
# u:laereplan_lk20
# u:kompetansemaalsett
# u:kompetansemaalsett_lk20
# u:fagkode
# u:opplaeringsfag
# u:programomraade
 ?s a u:laereplan ;
 ?p1 ?o1 .
 FILTER NOT EXISTS {?o1 ?p2 ?o2 .}
 FILTER REGEX(str(?p1), "gyldighet", "i")
} ORDER BY ?p1
```
Så skal jeg få ingen treff.

### AK.3
Gitt at jeg går til SPARQL miljøet jeg skal teste i (som definert i AK.2)
Når jeg kjører følgende spørring og iterativt erstatter "u:laereplan" med "u:xxx" i de kommenterte linjene så jeg til sammen kjører 7 spørringer (obs - ikke samme liste som i A.K.1):
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where {
# u:laereplan
# u:kompetansemaalsett
# u:kompetansemaalsett_lk20
# u:fagkode
# u:opplaeringsfag
# u:programomraade
# u:utdanningsprogram
 ?s a u:laereplan ;
 ?p1 ?o1 .
 ?o1 ?p2 ?p3
 FILTER REGEX(str(?p1), "gyldighet", "i")
} ORDER BY ?p1
```
Så skal jeg få verdiene, u:gyldig-fra, og/eller u:gyldig-til i p2-kolonnen, og datoverdier i p3-kolonnen.





