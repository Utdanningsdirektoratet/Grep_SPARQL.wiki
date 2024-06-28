
> _Disse sidene var opprinnelig skrevet som en slags dreiebok for et kurs for en Udir-ansatt som ønsker å bli mer selvhjulpen i det å bruke SPARQL for å finne ut ting rundt fag og læreplaner. "Kurset" har helt klart en del pedagogiske og didaktiske utfordringer, men kanskje du likevel kan lære noe av det? Sidene revideres etter hvert som vi oppdager feil og får tips og forslag om endringer. Kurset er også "under arbeid". Det kommer flere deler etter hvert._

# Søk i Grep med hjelp av SPARQL
Dette kurset er tenkt som en innføring i SPARQL, nok til å kunne være noenlunde selvhjulpen til å kunne søke i Grep-data ved hjelp av Greps SPARQL-grensesnitt.

SPARQL (**SPARQL** **P**rotocol **a**nd **R**DF **Q**uery **L**anguage) er et språk som brukes til å forespørre og manipulere data som er lagret i RDF (**R**esource **D**escription **F**ramework) format. Sengelektyre: [SPARQL Query Language for RDF – W3C Recommendation](https://www.w3.org/TR/rdf-sparql-query/) :nerd_face: 

> Spørringene i kurset kjøres her:<br>
> https://sparql-beta-data.udir.no/sparql <br>
> Velg repoet "201906" oppe i høyre hjørne, og klikk på "SPARQL" i venstremenyen så du ser feltet du kan skrive spørringene i.
> 
> Det finnes også en del spørringer i [[Samling av SPARQL-spørringer]] som kan være nyttige å kikke på.
>
> Men alt dette kommer vi tilbake til...

Bruk resten av denne siden som en innholdsfortegnelse, og start med del 1. Hver side har en lenke øverst og nederst hvor du kan bla frem og tilbake, men øverst også en lenke til innholdsfortegnelsen nedenfor.

## Innhold
- **[Del 1: Hva er SPARQL](SPARQL%E2%80%90kurs-%E2%80%90-del-1)**
  - [SPARQL-spørringens anatomi](SPARQL%E2%80%90kurs-%E2%80%90-del-1#sparql-spørringens-anatomi)
- **[Del 2: Vi gjør oss kjent med Greps SPARQL-tjeneste](SPARQL%E2%80%90kurs-%E2%80%90-del-2)**
  - [Den første spørringen mot Grep: List opp forekomster av en type](SPARQL%E2%80%90kurs-%E2%80%90-del-2#den-første-spørringen-mot-grep)
  - [Den andre spørringen mot Grep: Slå opp en forekomst av en type](SPARQL%E2%80%90kurs-%E2%80%90-del-2/#den-andre-sp%C3%B8rringen-mot-grep-sl%C3%A5-opp-en-forekomst-av-en-type)
  - [Den tredje spørringen mot Grep: Velge noen utvalgte egenskaper vi viser i resultatet](SPARQL%E2%80%90kurs-%E2%80%90-del-2#den-tredje-sp%C3%B8rringen-mot-grep-velge-noen-utvalgte-egenskaper-vi-viser-i-resultatet)
- **[Del 3: Håndtere språk i tekststrenger](SPARQL%E2%80%90kurs-%E2%80%90-del-3)**
  - [Filter](SPARQL%E2%80%90kurs-%E2%80%90-del-3#filter)
  - [En bedre måte å håndtere flere filtre](SPARQL%E2%80%90kurs-%E2%80%90-del-3#en-bedre-m%C3%A5te-%C3%A5-h%C3%A5ndtere-flere-filtre)
  - [Om å møte veggen fordi vi har bedt om for mye (i filteret)](SPARQL%E2%80%90kurs-%E2%80%90-del-3#om-%C3%A5-m%C3%B8te-veggen-fordi-vi-har-bedt-om-for-mye-i-filteret)
  - [Regex: Regular expression (regulært uttrykk)](SPARQL%E2%80%90kurs-%E2%80%90-del-3#regex-regular-expression-regul%C3%A6rt-uttrykk)
- **[Del 4: Flere baller i lufta](SPARQL%E2%80%90kurs-%E2%80%90-del-4/)**
  - [Vi traverserer](SPARQL%E2%80%90kurs-%E2%80%90-del-4/#vi-traverserer)
- **[Del 5: Instruksjonen BIND og dens funksjoner](SPARQL%E2%80%90kurs-%E2%80%90-del-5)**
  - [BIND IF](SPARQL%E2%80%90kurs-%E2%80%90-del-5#bind-if)
  - [BIND CONCAT](SPARQL%E2%80%90kurs-%E2%80%90-del-5#bind-concat)
  - [BIND SUBSTR](SPARQL%E2%80%90kurs-%E2%80%90-del-5#bind-substr)
  - [Andre funkjoner BIND kan ha](SPARQL%E2%80%90kurs-%E2%80%90-del-5#andre-funksjoner-bind-kan-ha)
- **[Del 6: Property paths - om å kaste flyndre/fiskesprett med SPARQL](SPARQL%E2%80%90kurs-%E2%80%90-del-6)**
- **[Del 7: Blanke noder og valgfrie mønstre (OPTIONAL)](SPARQL%E2%80%90kurs-%E2%80%90-del-7)**
  - [Hva er blanke noder?](SPARQL%E2%80%90kurs-%E2%80%90-del-7#hva-er-blanke-noder)
  - [Valgfrie mønstre (OPTIONAL)](SPARQL%E2%80%90kurs-%E2%80%90-del-7#valgfrie-m%C3%B8nstre-optional)
- **[Del 8: Aggregeringsfunksjonen COUNT (hvordan telle ting)](SPARQL%E2%80%90kurs-%E2%80%90-del-8)**
  - [Bruk av COUNT med grupperinger](SPARQL%E2%80%90kurs-%E2%80%90-del-8#bruk-av-count-med-grupperinger)
- **[Del 9: UNION og delspørringer](SPARQL%E2%80%90kurs-%E2%80%90-del-9)** (ikke ferdig)
  - [Hva er UNION og delspørringer, og hva er forskjellen?](SPARQL%E2%80%90kurs-%E2%80%90-del-9#hva-er-union-og-delsp%C3%B8rringer-og-hva-er-forskjellen)
    - [UNION](SPARQL%E2%80%90kurs-%E2%80%90-del-9#union)
    - [Delspørring (subquery)](SPARQL%E2%80%90kurs-%E2%80%90-del-9#delsp%C3%B8rring-subquery)
    - [De viktigste forskjellene mellom UNION og delspørringer](SPARQL%E2%80%90kurs-%E2%80%90-del-9#de-viktigste-forskjellene-mellom-union-og-delsp%C3%B8rringer)
  - [Vi bruker UNION i Grep](SPARQL%E2%80%90kurs-%E2%80%90-del-9#vi-bruker-union-i-grep)
  - [Vi bruker delspørringer i Grep](SPARQL%E2%80%90kurs-%E2%80%90-del-9#vi-bruker-delsp%C3%B8rringer-i-grep)
- **[Del 10: Negasjoner i SPARQL](SPARQL%E2%80%90kurs-%E2%80%90-del-10)**
  - [Mengdelære bak MINUS](SPARQL%E2%80%90kurs-%E2%80%90-del-10#mengdel%C3%A6re-bak-minus)
  - [Mengdelære bak FILTER NOT EXISTS](SPARQL%E2%80%90kurs-%E2%80%90-del-10#mengdel%C3%A6re-bak-filter-not-exists)
  - [Viktige forskjeller](SPARQL%E2%80%90kurs-%E2%80%90-del-10#viktige-forskjeller)
  - [Negasjon ved hjelp av utropstegn](SPARQL%E2%80%90kurs-%E2%80%90-del-10#negasjon-ved-hjelp-av-utropstegn)
- **[Del 11: Eksportere et resultat til Excel](SPARQL%E2%80%90kurs-%E2%80%90-del-11)**
<!--

- **[Del 12: ](SPARQL%E2%80%90kurs-%E2%80%90-del-12)**
- **[Del 13: ](SPARQL%E2%80%90kurs-%E2%80%90-del-13)**
- **[Del 14: ](SPARQL%E2%80%90kurs-%E2%80%90-del-14)**
-->