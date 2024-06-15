> 2024-06-15: ette er en ny revisjon etter en gjennomgang av alle spørringene etter inntreden av moduslstrukturerte læreplaner (for voksne). Vi benyttet også anledningen til å omstrukturere ved å lage kapitler etter hvilken grep-type som har hovedrollen i spørringen. Noen ganger også etter forholdet mellom to typer (f.eks. fra læreplaner til fagkoder, og omvendt). Den forrige versjonen kan nås på [[Samling av SPARQL-spørringer_2022]]


## Miljøer
Denne siden inneholder eksempler på SPARQL-spørringer som kan testes mot miljøene
* Sandkassen: repoet "KL06_201906" på http://sandkasse-data.udir.no:7200/sparql (fyres opp og oppdateres ved behov)
* Beta: https://beta-data.udir.no/kl06/sparql (bruk denne til testing) (data oppdateres nattlig)
* Produksjon: https://sparql-data.udir.no/sparql (bruk denne kun til produksjonsformål) (data oppdateres nattlig)

<details closed>
  <summary><H2>Først noen innledende tips:</H2>&nbsp;&nbsp; [klikk for å åpne avsnittet]</summary>
  [Prof. Dr. Harald Sack](https://www.fiz-karlsruhe.de/en/forschung/lebenslauf-prof-dr-harald-sack) fra FIZ Karlsruhe – Leibniz Institute for Information Infrastructure, har laget et par foredragsserier på Youtube som kan anbefales for de som ønsker å gå i dybden:
- [Linked Data Engenering (Semantic Web) OpenHPI](https://www.youtube.com/playlist?list=PLoOmvuyo5UAfY6jb46jCpMoqb-dbVewxg) (45 videoer fra 2019)
- [Knowledge Engeneering with Semantic Web Technologies](https://www.youtube.com/playlist?list=PLoOmvuyo5UAcBXlhTti7kzetSsi1PpJGR) (70 videoer fra 2019)

En annen som også kan anbefales i samme sjanger, er Professur fur Wissensbasierte Systeme, Markus Krötzsh fra Technische Universität Dresden. Han har blant annet delt denne spillelisten:
- [Knowledgde Graphs (lecture)](https://www.youtube.com/playlist?list=PLar5iR7mhb4dJHDSjmeo6W7HomHBSZf9t) (33 videoer, februar 2021)

I tillegg til mye matnyttig (i betydningen praktisk og håndfast), byr han også på en del om grafteori i denne sammenhengen.

Merk at Harald Sack bruker Virtuoso i eksemplene sine, og ikke GraphDB mot dbpedia. Derfor kan det være noen få avvik på hvordan man utformer spørringer. Dette er også greit å vite for de som har brukt forrige versjon av Greps SPARQL-tjeneste, som jo var basert på Virtuoso. Vi har f.eks. funnet at
- i GraphDB, må du i "FILTER(LANG("... eksplisitt definere "default" for å få default-språket for en språkversjonert streng, og ikke en tom streng ("") som vi gjorde i Virtuoso
- i GraphDB krever REGEX-filteret "str" for å gjøre om til streng hvis du vil filtrere på noe som er url - f.eks i `"FILTER REGEX(str(?status), "publisert", "i")"` er `?status` i dette tilfellet i utgangspunktet returnert som url, om du ikke som i eksempelet over spesifiserer at du vil ha den som en streng. Dette filteret finner du mange eksempler på i samlingen nedenfor.
- Når du konkatenerer i SELECT-delen av spørringer, må du i GrapDB sette hele konkateneringsuttrykket i en ytre parentes, slik som i snutten nedenfor:<br>
```sparql
SELECT DISTINCT ?s (concat(group_concat(distinct ?x;separator=', ')) as ?y) ...osv 
```

Vi håper ikke de innledende linjene var avskrekkende. Det meste i videoene nevnt over er bygd på de samme prinsippene, og kan brukes hos oss. Nedenfor finner du mange eksempler du kan ta utgangspunkt i, og vi håper de er til hjelp.

</details>