> Denne siden er en del av [[Videreutvikling]]<br>
> Status: meldt (målinger gjort 2026-11-30)<br>
---
# Gyldighet på enkelte koblinger kommer ikke med i JSON-LD og SPARQL
## Bakgrunn
Fire typer koblinger har gyldighet (`gyldig-fra`/`gyldig-til`) med faktiske datoer i REST. Datoene kommer ikke med i JSON-LD-dumpen, og dermed heller ikke i SPARQL (Beta og Prod). Andre koblinger med gyldighet, for eksempel `etter-fag` på kompetansemålsett og `opplaeringsfag` på fagkode, blir riktig eksportert som `gyldighet-<egenskap>-<kode>` med en blank node.

| Koblingen | Eksempel i REST | I JSON-LD/RDF |
|---|---|---|
| kompetansemålsett (LK06) → `benyttes-paa-aarstrinn` | [KMS1000](https://data.udir.no/kl06/v201906/kompetansemaalsett/KMS1000) → vg2: 2013-08-01 til 2021-07-31 | ingen `gyldighet-benyttes-paa-aarstrinn-*` |
| merknad → `relaterte-fag` | [FAM42](https://data.udir.no/kl06/v201906/merknader/FAM42) → PFO4190: 2012-01-01 til 2016-12-31 | ingen `gyldighet-relaterte-fag-*` |
| merkelapp → `tilknyttede-fag` (også `tilknyttede-laereplaner` og `tilknyttede-programomraader`) | [forsoek](https://data.udir.no/kl06/v201906/merkelapper/forsoek) → IDT3001: 2017-08-01 til 2021-07-31 | ingen `gyldighet-tilknyttede-*` |
| læreplan (LK20) → `merkelapper` | [REI03-02](https://data.udir.no/kl06/v201906/laereplaner-lk20/REI03-02) → laerling: fra 2022-08-01 | ingen `gyldighet-merkelapper-*` |

## Konsekvenser
- Den som henter gyldighetsperioder for disse koblingene fra SPARQL, får ingen treff, selv om periodene finnes.
- Spørringer som filtrerer på gyldighet, behandler disse koblingene som om de gjaldt hele tiden.

## Omfang
Antall koblinger med minst én dato i REST (JSON-dumpen 30.11.2026):

| Koblingen | Antall |
|---|---|
| kompetansemålsett (LK06) → `benyttes-paa-aarstrinn` | 2 057 |
| merknad → `relaterte-fag` | 151 |
| merkelapp → `tilknyttede-fag` | 19 |
| merkelapp → `tilknyttede-laereplaner` | 4 |
| merkelapp → `tilknyttede-programomraader` | 4 |
| læreplan (LK20) → `merkelapper` | 1 |

For `benyttes-paa-aarstrinn` har 1 427 av koblingene samme periode som en av `etter-fag`-koblingene på samme kompetansemålsett, men 630 har en annen periode. Disse datoene finnes i dag bare i REST.

JSON-dumpen og JSON-LD-dumpen (`/dump/json` og `/dump/jsonld`) er sammenlignet for alle forekomster av alle typer. Datoene er også søkt etter i hele JSON-LD-fila, ikke bare under `gyldighet-*`.

## Ønsket løsning
Gyldigheten på disse koblingene eksporteres på samme måte som for de andre koblingene, som `gyldighet-<egenskap>-<kode>` med en blank node som har `gyldig-fra`/`gyldig-til`.

## Spørring for verifisering
Kjørt i Prod, med samme resultat i Beta:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
SELECT ?s ?p WHERE {
  VALUES ?s { d:KMS1000 d:FAM42 d:forsoek d:REI03-02 }
  ?s ?p ?b .
  FILTER(STRSTARTS(STR(?p), "http://psi.udir.no/ontologi/kl06/gyldighet-"))
} GROUP BY ?s ?p
```
Resultat i dag: bare `KMS1000 gyldighet-etter-fag-NOR3Z22`. Ingen av de fire koblingene i tabellen har gyldighet.

Forventet etter fiks: blant annet `KMS1000 gyldighet-benyttes-paa-aarstrinn-vg2`, `FAM42 gyldighet-relaterte-fag-PFO4190`, `forsoek gyldighet-tilknyttede-fag-IDT3001` og `REI03-02 gyldighet-merkelapper-laerling`.

## Dokumentasjon
REST-wikien, «Typer og egenskaper i Grep; REST vs SPARQL», merker i dag disse feltene med [bNode] (blank node). For laereplan_lk20 er det rettet til en merknad om at gyldigheten ikke kommer med. For de andre typene står det fortsatt [bNode].

## Inntil videre
Hent gyldigheten for disse koblingene fra REST-API-et.
