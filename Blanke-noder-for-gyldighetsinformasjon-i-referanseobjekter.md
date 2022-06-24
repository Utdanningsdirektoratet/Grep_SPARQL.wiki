I artikkelen [Forflatning-av-objekter-og-oppløfting-av-attributter,-JSON VS JSON LD](Forflatning-av-objekter-og-oppløfting-av-attributter,-JSON-VS-JSON-LD) sier vi at vi i json-ld, og dermed også RDF/SPARQL, bare kun viser URIen til en referanse. Resten av informasjonen ligger uansett i objektet det refereres til. Men vi har ett unntak, og det er når vi har gyldighetsinformasjon til referanseobjektet er en egenskap for koblingen, og ikke de tilkoblede objektene i seg selv.

### Eksempel
Fagkoden [ADI2001](https://data.udir.no/kl06/v201906/fagkoder/ADI2001) er i seg selv 
- "gyldig-fra": "2007-08-01T00:00:00"
- "gyldig-til": "2022-12-31T00:00:00"

Den har også et referanseobjekt til 'opplaseringfag', som vi gjengir som et json-objektet nedenfor:
```json
"opplaeringsfag": [
   {
      "kode": "ADI2Z01",
      "uri": "http://psi.udir.no/kl06/ADI2Z01",
      "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/ADI2Z01",
      "tittel": "Nyanlegg",
      "gyldighet": {
         "gyldig-fra": null,
         "gyldig-til": "2021-07-31T00:00:00"
      },
      "id": "uuid:33ab6917-0db3-4e57-ac7e-a6eae3c2c064",
      "grep-type": "http://psi.udir.no/ontologi/kl06/opplaeringsfag",
      "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
   }
],
```
Her kan vi se at koblingen mellom fagkoden ADI2001 og opplæringsfaget [ADI2Z01](https://data.udir.no/kl06/v201906/opplaeringsfag/ADI2Z01) er gyldig til "2021-07-31T00:00:00". Men slår vi opp dette opplæringsfaget, vil vi se at dette objektet ikke har noe gyldighetsinformasjon i seg selv.

Når vi skal gjengi dette i RDF-sammenheng, kommer vi derfor ikke forbi blanke noder i utgangspunktet. Og nå er vi nok inne på et at de kanskje mest forvirrende og kompliserte hjørnene av SPARQL, men se disse to videoene laget av Noureddin Sadawi som forklarer dette nærmere (ses best i rekkefølge):
1. [Understanding Blank Nodes](https://www.youtube.com/watch?v=jnL9ZqLHJj0)
2. [Searching with Blank Nodes](https://www.youtube.com/watch?v=y2jbA2pQL44&t=2s)

I vårt tilfelle får vi flere ledd med blanke noder for å komme til nederst i strukturen når vi skal hente verdien "2021-07-31T00:00:00" for "gyldig-til", for denne strukturen er ikke flat:
```json
"opplaeringsfag": [
   {
      "uri": "http://psi.udir.no/kl06/ADI2Z01",
      "gyldighet": {
         "gyldig-til": "2021-07-31T00:00:00"
      }
   }
]
```
I RDF kan vi ikke peke på både uri og gyldighet samtidig, siden RDF baserer seg på tripler, for all informasjon ligger litt forenklet forklart i en tabell med tre kolonner. Vi kan uttrykke det slik:
- ADI2001, opplaeringsfag, ADI2Z01 .
Men vi kan ikke ha seks ledd, slik:
- ADI2001, opplaeringsfag, ADI2Z01, gyldighet, gyldig-til, "2021-07-31T00:00:00"

Dette har vi løst slik at informasjonen kan uttrykkes slik (med kun tre ledd i hver linje, slik RDF krever):
- ADI2001, opplaeringsfag, ADI2Z01 
- ADI2001, gyldighet-opplaeringsfag-ADI2Z01, blankNode01
- blankNode01, gyldig-til, "2021-07-31T00:00:00"
Vi har med andre ord "diktet opp" (egentlig: "fått generert") en egen egenskap for gyldighetsinformasjonen til ADI2001 sin kobling til det spesifikke opplæringsfaget ADI2Z01, nemlig "gyldighet-opplaeringsfag-ADI2Z01", som i sin tur holder på både "gyldig-fra" og gyldig-fra, som ligger i en blank node (i eksempelet, "blankNode01). Generelt kan vi si at denne egenskapen er satt sammen slik: `"gyldighet-"+[type element som er tilkoblet *]+"-"+[koden til tilkoblet element]`.<br>
> \* = enten type eller forflatet property/egenskap for koblingen

#### Hvordan dette i praksis ser ut i sparql:
Her lister vi opp (for ADI2001) alle predikater som har "gyldighet-" i seg, og får i retur disse, med objekter (som er blanke noder)
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
select ?p1 ?o where { 
    d:ADI2001 ?p ?o1 .
        FILTER (regex(str(?p), "gyldighet-", "i"))
}
```
Som gir:
|   |p1|o1|
|:--|:--|:--|
|1|u:gyldighet-vurderingsordning-eksamensform-paa-vitnemaalet-elev-eksamensform_1|_:genid-c4e5aa6d042846cea6525cdbd749f0b9-b2|
|2|u:gyldighet-vurderingsordning-vurderingsuttrykk-elev-vurderingsuttrykk_tall|_:genid-c4e5aa6d042846cea6525cdbd749f0b9-b8|
|3|u:gyldighet-merkelapper-tverrfaglig_eksamen|_:genid-c4e5aa6d042846cea6525cdbd749f0b9-b0|
|4|u:gyldighet-opplaeringsfag-ADI2Z01|_:genid-c4e5aa6d042846cea6525cdbd749f0b9-b1|
|5|u:gyldighet-vurderingsordning-eksamensform-paa-vitnemaalet-privatist-eksamensform_2|_:genid-c4e5aa6d042846cea6525cdbd749f0b9-b3|
|6|u:gyldighet-vurderingsordning-trekkordning-elev-trekkordning_3|_:genid-c4e5aa6d042846cea6525cdbd749f0b9-b4|
|7|u:gyldighet-vurderingsordning-trekkordning-privatist-trekkordning_3|_:genid-c4e5aa6d042846cea6525cdbd749f0b9-b5|
|8|u:gyldighet-vurderingsordning-type-eksamensordning-elev-eksamensordning_11|_:genid-c4e5aa6d042846cea6525cdbd749f0b9-b6|
|9|u:gyldighet-vurderingsordning-type-eksamensordning-privatist-eksamensordning_22|_:genid-c4e5aa6d042846cea6525cdbd749f0b9-b7|
|10|u:gyldighet-vurderingsordning-vurderingsuttrykk-privatist-vurderingsuttrykk_tall|_:genid-c4e5aa6d042846cea6525cdbd749f0b9-b9|

Nå kan vi utforske hva som ligger under variabelen ?o1 der ?p1 er u:gyldighet-opplaeringsfag-ADI2Z01:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
    d:ADI2001 u:gyldighet-opplaeringsfag-ADI2Z01 ?o1 .
    ?o1 ?p2 ?o2 .
}
```
og vi får:
| |o1|p2|o2|
|:--|:--|:--|:--|
|1|_:genid-10f4a3c6b9d84524849533717f532132-b1|u:gyldig-til|"2021-07-31T00:00:00"|

Legg merke til at verdien for ?o1 i dette resultatet ikke er det samme som ?o1 i det forrige resultatet. Det er fordi verdien (referansen) til den blanke noden blir generert av sparql-motoren fra gang til gang. Derfor kan vi ikke referere direkte til disse i spørringer. De oppstår fra gang til gang, og viser bare til verdier som ligger bak. Den eneste måten å få tak i informasjonen bak de blanke nodene, er via generiske variabler, som i dette eksempelet "?o1" som holder på "u:gyldig-til" som her gir "2021-07-31T00:00:00").


