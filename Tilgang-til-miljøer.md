> _Denne siden hører til [[Hvordan bruke Greps SPARQL-tjeneste]]_

Her er en oversikt endepunktene til de ulike miljøene for Greps SPARQL-tjeneste:

1. **Sandkassen:**<br>
Sandkassen fyrer vi opp ved behov - f.eks når vi ønsker å teste konsepter under utvikling. Ferske data eller test-data importeres ved behov til ulike repo for ulike test-formål.
     1. Workbench: http://sandkasse-data.udir.no:7200/
     1. API: [[http://sandkasse-data.udir.no:7200/repositories/[navn på repo]|http://sandkasse-data.udir.no:7200/repositories/201906]]



1. **Beta:**<br>
Beta-miljøet er det foretrukne testmiljøet. Bruk denne hvis du ønsker å teste ut større spørringer (mens du jobber med spørre-optimalisering).
Data importeres fra REST i produksjon hver kveld, for tiden ca i 23:30-tiden.
     1. Workbench: https://sparql-beta-data.udir.no/sparql
     1. API: [[https://sparql-beta-data.udir.no/repositories/[navn på repo]|https://sparql-beta-data.udir.no/repositories/201906]]

1. **Produksjon (Prod):**<br>
Produksjonsmiljøet får data fra REST i Prod. hver natt, for tiden ca. i 00:30-tiden.
     1. Workbench: https://sparql-data.udir.no/sparql
     1. API: [[https://sparql-data.udir.no/repositories/[navn på repo]|https://sparql-data.udir.no/repositories/201906]]

