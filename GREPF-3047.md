> Denne siden er en del av [[Videreutvikling]]<br>
> Status: under arbeid (målinger gjort 2026-11-25)<br>
---
# Dubletter av blanke noder for gyldighet i Beta og Prod
## Bakgrunn
Hver blank node som brukes til gyldighetsinformasjon (`u:gyldig-fra` / `u:gyldig-til`) finnes flere ganger med identisk innhold i Beta og Prod. Kildedataene (JSON-LD) er riktige, så feilen oppstår trolig i eksporten eller i innlastingen til SPARQL-motoren.

Antall blanke noder med både `u:gyldig-fra` og `u:gyldig-til`:

| Miljø | Blanke noder | Unike kombinasjoner (subjekt, predikat, fra, til) | Kopier per kobling |
|---|---|---|---|
| Referanse (Fuseki, lastet én gang) | 16 619 | 16 619 | 1 |
| Beta | 33 238 | 16 619 | 2 |
| Prod | 49 857 | 16 619 | 3 |

Alle 16 619 koblinger har like mange kopier i hvert miljø.

## Konsekvenser
- Spørringer som går via blanke noder gir flere rader enn forventet.
- Spørringer med `OPTIONAL` på fra og til multipliserer radene (4 rader i Beta, 9 i Prod).
- Den som teller eller viser gyldighetsperioder får dubletter.

### Eksempel
AKT2002, kobling til AKT2Z02. Forventet: 1 rad. Fant: 1 i referansen, 2 i Beta og 3 i Prod (alle med 2007-08-01 til 2015-07-31).
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?b ?fra ?til WHERE {
    d:AKT2002 u:gyldighet-opplaeringsfag-AKT2Z02 ?b .
    ?b u:gyldig-fra ?fra ; u:gyldig-til ?til
}
```

## Mulig årsak
Blanke noder får nye ID-er ved hver innlasting. Hvis data lastes i flere omganger uten at de gamle blanke nodene fjernes, hoper kopiene seg opp. Det kan også være at tømming av gammel database ikke har fjernet alt. Beta ser ut til å være lastet 2 ganger og Prod 3 ganger, mens referansen ble lastet én gang.

## Ønsket løsning
Fjern dublettene, og sørg for at innlasting erstatter dataene (inkludert blanke noder) i stedet for å legge til nye.

## Spørringer for verifisering
Spørring 1 og 2 kan ta litt tid i Prod, fordi de går gjennom alle blanke noder.

### 1. Antall blanke noder og antall unike
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>

SELECT (COUNT(*) AS ?blankeNoder)
       (COUNT(DISTINCT CONCAT(STR(?s), "|", STR(?p), "|", STR(?fra), "|", STR(?til))) AS ?unike)
WHERE {
  ?s ?p ?b .
  ?b u:gyldig-fra ?fra ;
     u:gyldig-til ?til .
  FILTER isBlank(?b)
}
```
Forventet etter fiks: 16 619 mot 16 619.

### 2. Hvor mange kopier hver kobling har
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>

SELECT ?kopier (COUNT(*) AS ?antallKoblinger)
WHERE {
  SELECT ?s ?p ?fra ?til (COUNT(?b) AS ?kopier)
  WHERE {
    ?s ?p ?b .
    ?b u:gyldig-fra ?fra ;
       u:gyldig-til ?til .
    FILTER isBlank(?b)
  }
  GROUP BY ?s ?p ?fra ?til
}
GROUP BY ?kopier
ORDER BY ?kopier
```
Forventet etter fiks: 1 kopi for alle 16 619 koblinger.

### 3. Alle unike koblinger
Gir 16 619 rader i alle miljøer, og kan brukes til å bekrefte at innholdet er identisk mellom dem. Det første resultatet er `d:AGR3001` med `u:gyldighet-opplaeringsfag-AGR3Z01`, fra 2014-08-01 til 2026-07-31.
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>

SELECT DISTINCT ?s ?p ?fra ?til
WHERE {
  ?s ?p ?b .
  ?b u:gyldig-fra ?fra ;
     u:gyldig-til ?til .
  FILTER isBlank(?b)
}
ORDER BY ?s ?p
```

## Inntil videre
Bruk `SELECT DISTINCT` (som i spørring 3) for å få riktige tall og unngå dubletter.
