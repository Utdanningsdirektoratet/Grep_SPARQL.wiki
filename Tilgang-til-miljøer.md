> For English, see [[Access to environments|engTilgang-til-miljøer]]

> _Denne siden hører til [[Hvordan bruke Greps SPARQL-tjeneste]]_

Her er en oversikt over endepunktene til de ulike miljøene for Greps SPARQL-tjeneste:

1. **Beta:**<br>
Beta-miljøet er det foretrukne testmiljøet. Bruk denne hvis du for eksempel ønsker å teste ut større spørringer.
Data importeres fra REST i produksjon hver kveld, for tiden ca i 23:30-tiden.
     1. Workbench: https://sparql-beta-data.udir.no/#/dataset/repositories/query
     1. API: [[https://sparql-beta-data.udir.no/repositories/[navn på repo]|https://sparql-beta-data.udir.no/repositories/201906]]

1. **Produksjon (Prod):**<br>
Produksjonsmiljøet får data fra REST i Prod. hver natt, for tiden ca. i 00:30-tiden.
     1. Workbench: https://sparql-data.udir.no/#/dataset/repositories/query
     1. API: [[https://sparql-data.udir.no/repositories/[navn på repo]|https://sparql-data.udir.no/repositories/201906]]

## Grep-sandkassen (eksternt og eksperimentelt)
Grep-sandkassen er **ikke** et av Udirs miljøer. Det er et åpent, eksperimentelt SPARQL-endepunkt med en kopi av Grep-dataene, utviklet av Are Mjølsnes (som til daglig jobber med Grep, men miljøet er likevel plassert utenfor). Den kan endres, være nede eller forsvinne uten varsel, og skal ikke brukes i produksjon. Den kan likevel være nyttig å se på, for eksempel for å prøve ut ontologi og koblinger til andre kunnskapsgrafer. Les mer om hva du finner der i [[Ontologi for Grep]].

- Workbench: https://sparql.mjolne.com (velg endepunktet «Sandkassen»)
- API: https://grep-fuseki-v3.fly.dev/ds/query
- Dokumentasjon: https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen
