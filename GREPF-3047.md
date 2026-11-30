> Denne siden er en del av [[Videreutvikling]]<br>
> Status: under arbeid (målinger gjort 2026-11-25, 2026-11-27 og 2026-11-30)<br>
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

**Utvikling 2026-11-27:** Prod har nå 5 kopier per kobling (3 to dager tidligere), mens Beta fortsatt har 2. Det kommer altså én ny kopi for hver innlasting, og innlastingene i Prod skjer jevnlig mens Beta ikke er lastet på nytt.

**Utvikling 2026-11-30:** Beta er rettet: alle 16 633 koblinger har 1 kopi (spørring 2). Prod har fortsatt 5 kopier for de 16 619 koblingene, pluss 2 nye koblinger med 1 kopi. Den tunge spørringen i [[Blanke noder for gyldighetsinformasjon i referanseobjekter|Blanke-noder-for-gyldighetsinformasjon-i-referanseobjekter]] gir 10 548 rader i Beta og 52 723 i Prod.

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

## Sannsynlig årsak
Blanke noder får nye ID-er ved hver innlasting. Innlastingen legger til data i stedet for å erstatte det som lå der fra før, så kopiene hoper seg opp. Antall kopier tilsvarer antall innlastinger objektet har vært med i: Beta er lastet 2 ganger, Prod 5, og referansen én gang. Nyopprettede fagkoder har færre kopier enn resten (for eksempel `TFU3Z01` med 4 og `TFU3001` med 3), fordi de ikke fantes ved de første innlastingene. Det viser at hver innlasting er en full import, og ikke bare endringer.

## Omfang
Alle blanke noder i databasen ligger under predikater som starter med `gyldighet-` (kontrollert 2026-11-27, se spørring 5). Dublettene gjelder dermed én type blank node og én feil, ikke flere. Det gjelder både gyldighetsnoder med fra og til og noder uten `u:gyldig-fra` (åpne perioder, 26 925 stk i Prod, som også har 5 kopier hver).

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

### 4. Dubletter per predikat (alle blanke noder)
Sammenligner antall blanke noder med antall unike kombinasjoner av (subjekt, innhold), per predikat. Etter fiks skal den gi 0 rader. Den er tung i Prod, så kjør den helst først i Beta eller sandkassen.
```sparql
SELECT ?p
       (COUNT(*) AS ?blankeNoder)
       (COUNT(DISTINCT CONCAT(STR(?s), "|", ?sig)) AS ?unike)
WHERE {
  {
    SELECT ?s ?p ?b
           (GROUP_CONCAT(CONCAT(STR(?p2), "=", STR(?o2)); separator="|") AS ?sig)
    WHERE {
      ?s ?p ?b .
      FILTER isBlank(?b)
      ?b ?p2 ?o2 .
      FILTER (!isBlank(?o2))
    }
    GROUP BY ?s ?p ?b
  }
}
GROUP BY ?p
HAVING (COUNT(*) > COUNT(DISTINCT CONCAT(STR(?s), "|", ?sig)))
ORDER BY DESC(?blankeNoder)
```
Rekkefølgen i `GROUP_CONCAT` er ikke garantert, så identiske noder med egenskapene i ulik rekkefølge kan telles som forskjellige. Noder som bare har blanke barn er ikke med.

### 5. Finnes det blanke noder utenfor `gyldighet-*`?
Forventet resultat er 0, og det er også det som er målt.
```sparql
SELECT (COUNT(*) AS ?n)
WHERE {
  ?s ?p ?b .
  FILTER isBlank(?b)
  FILTER (!STRSTARTS(STR(?p), "http://psi.udir.no/ontologi/kl06/gyldighet-"))
}
```

## Inntil videre
Bruk `SELECT DISTINCT` (som i spørring 3) for å få riktige tall og unngå dubletter.
