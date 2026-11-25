> Denne siden er en del av [SPARQL-kurs](SPARQL%E2%80%90kurs#Innhold)

<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-1"><-- del 1</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-3">del 3 --></a></div>

---

# Del 2: Vi gjør oss kjent med Greps SPARQL-tjeneste
**- og bruker det vi har lært i del 1**

#### 1. Åpne spørrevinduet

> Vi bruker Beta til testing. Den har dagferske data, akkurat som "Prod."). Som navnet indikerer – [Prod.](https://sparql-data.udir.no/#/dataset/repositories/query) skal kun brukes til produksjonsformål.

#### 2. Dette bruker vi på siden (og dette ser vi bort fra)
![Spørrevinduet i Apache Jena Fuseki](bilder/fuseki-sporrevindu.png)<br>
Siden er Fuseki slik den følger med ut av boksen, og den har langt flere menyvalg enn vi trenger. Ingen av menyvalgene er farlige å klikke på, men de er stort sett støy for oss, og du trenger ikke å lete rundt i dem. Det eneste du skal ha fokus på er dette:

* **Spørrevinduet:** det store redigeringsfeltet midt på siden. Her skriver (eller limer) du inn spørringen.
* **Kjør-knappen:** den store avspillingsknappen (▶) øverst til høyre i redigeringsfeltet. Du kan også trykke `Ctrl`+`Enter`.
* **Table og Response:** fanene nederst til venstre. *Table* viser resultatet som en tabell, og *Response* viser det rå svaret slik tjenesten leverer det (som JSON-LD).
* **Nedlasting:** knappen nederst til høyre, som du bruker for å laste ned resultatet som CSV (så kan du åpne det i Excel). CSV er det eneste formatet du kan laste ned.

Resten er støy for oss i dette kurset: menyvalgene øverst (*datasets*, *manage*, *help*), fanene *add data*, *edit* og *info*, *Example Queries*, *Prefixes*-knappene, valgene for *Content Type* og fanen *Geo*. La dem stå.

Det eneste du bør sjekke før du kjører spørringer, er at feltet *SPARQL Endpoint* viser `/repositories/201906`. Det skal det gjøre når du kommer fra lenken over, og da trenger du ikke å velge noe selv.

Spørringen du ser i vinduet fra start, betyr: "gi meg alle tripler (`?sub ?pred ?obj`), men bare 10 av dem".


## Den første spørringen mot Grep
Skriv spørringen ved å erstatte teksten i det store redigeringsfeltet med teksten med eksempelspørringen i boksen nedenfor.
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
    ?s rdf:type u:aarstrinn .
}
```
Det skal nå se slik ut:<br>
![Spørringen limt inn i spørrevinduet](bilder/fuseki_spoerrevindu_med_spoerring.png)<br>
Trykk på kjør-knappen (▶, eller `Ctrl`+`Enter`), så får du dette resultatet:<br>
![image](bilder/fuseki_resultat_aarstrinn.png)<br>
<SUP>Husk at du selv må skrive `PREFIX`-linjene først i hver spørring. Tjenesten har foreløpig ingen forhåndsdefinerte prefikser for Grep, så `u:` og `d:` kjennes ikke igjen med mindre du har definert dem i spørringen. *Prefixes*-knappene i Fuseki gjelder bare standardprefikser som `rdf` og `rdfs`, ikke Greps egne. Fuseki viser dessuten URIene i sin fulle form i resultatet, for eksempel `<http://psi.udir.no/kl06/aarstrinn10>`. I teksten bruker vi de korte formene, som `d:aarstrinn10`. Vi utdyper prefikser for Grep senere.</SUP> 

I denne spørringen er subjektet en variabel vi har kalt opp etter "subjekt", `?s`. Predikatet er `rdf:type`. Vi vil altså liste opp forekomster av en spesifikk type, nemlig den typen vi har spesifisert på objekt-plassen, `u:aarstrinn`. 

Nå visste jo jeg på forhånd at det er noe som heter <nocode>\<http://psi.udir.no/ontologi/kl06/aarstrinn</nocode>>. Hva om jeg kommer hit for første gang og ønsker å vite hvilke typer elementer som er tilgjengelig i Grep? Vi vil ha alle forekomster av ?s som er `rdf:type "ett eller annet". Vi bare kaller "ett eller annet" for `?o` (etter objekt). `?o` er altså nå en variabel, og ikke en konstant som i den første spørringen. Vi skriver:
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>

select distinct ?o where { 
    ?s rdf:type ?o .
}
```
Som vi var inne på i del 1, så har vi `SELECT DISTINCT` og vi velger å vise kun `?o`. DISTINCT er nyttig her, for ellers ville vi vist `?o` for alle forekomster av ting som er av en eller annen type. I vårt tilfelle ville vi fått nesten 50 000 treff. Men ved å skrive `SELECT DISTINCT ?o` får vi (i skrivende stund) 44 treff. Her er et utsnitt av hva vi får:<br>
![image](bilder/fuseki_resultat_typer.png)<br>
Legg merke til at alle treffene er typer i vårt eget [navnerom](https://en.wikipedia.org/wiki/Namespace), som vi har kalt `u:`. Det har vi i PREFIXen øverst i spørringen definert som http://psi.udir.no/ontologi/kl06/. Typer fra standard-navnerommene som `rdf:`, `rdfs:` og `owl:` er ikke med i resultatsettet.

> Hva er et navnerom i SPARQL?:<br>
> Tenk deg at du har mange forskjellige dokumenter på datamaskinen din. For å holde orden på dem, legger du dem i mapper. Hver mappe har et navn som hjelper deg å finne dokumentene du leter etter. For eksempel, du har en mappe for "Bilder", en for "Dokumenter", og en annen for "Musikk".
>
> I SPARQL og RDF-verdenen bruker vi noe lignende som heter "navnerom" for å organisere data. Et navnerom fungerer som en mappe eller en kategori som grupperer sammen relaterte ressurser og deres navn.
> 
> Hvorfor er navnerom viktig?<br>
> Navnerom hjelper oss med å unngå navnekonflikter. For eksempel, tenk deg at du har to forskjellige dokumenter med samme navn "Rapport.doc". Hvis du legger begge i samme mappe, vil det bli forvirrende. Men hvis du legger én "Rapport.doc" i "Dokumenter"-mappen og den andre i "Prosjekter"-mappen, er det ingen konflikt.
> 
> På samme måte, i RDF, kan vi har to forskjellige begreper som heter "type". Ved å bruke navnerom, kan vi skille dem fra hverandre. Dette gir mening når du leser de neste par avsnittene. Det som skiller dette fra sammenligningen med mapper, er at vi her snakker om URIer, og ikke lokasjoner på en PC. Det fine med URIer, er også at starten av en URI (domenet), lett kan se hvem som eier dette navnerommet. Dermed er det lettere å avgjøre om dette er en kilde di vil stole på.

Nå passer det faktisk bra å nevne at vi i Grep har vi laget vår egen type-referanse, kalt `u:grep-type` som vi kan skrive i stedet for `rdf:type`. Alle elementer i Grep har både `rdf:type` og `u:grep-type`, og med samme verdi. De to gir derfor samme svar i Grep i dag.

I spørringene i dette kurset hender det at vi veksler mellom dem, særlig fordi RDF-standarden har definert at vi i stedet for `rdf:` bare kan skrive `a` som i den grammatiske artikkelen "a" i engelsk. Altså som `?s a u:aarstrinn` ("?s is a u:aarstrinn"). Mer semantisk får du det ikke :wink:.

### Øvelse 1: List Grep-typer
Første øvelse blir da å skrive en spørring der vi kun lister opp grep-typene.<br>
Se [fasit](#fasit-øvelse-1-list-grep-typer) nederst på siden

<br><br>

## Den andre spørringen mot Grep: Slå opp en forekomst av en type
I den andre spørringen skal vi slå opp en forekomst av en type og se hva den har å by på.<br>
OK – vi vet at subjektet nå skal være være med i regningen. Hvis vi nå fjerner `DISTINCT` og tar med `?s` i `SELECT, så får vi listet opp alle forekomstene av typen Årstinn. Deretter kan vi velge en av dem som vi slår opp.

Først lister vi altså opp alle forekomstene av Årstinn:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>

select ?s where { 
    ?s a u:aarstrinn .
}
```
OK – la oss velge `d:aarstrinn10` fra resultatet over. Da skriver vi:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>

select * where { 
    d:aarstrinn10 ?p ?o .
}
```
Her har vi altså forekomsten av noe ("noe" fordi vi i denne spørringen ikke bryr oss om type) på subjektplassen av spørringen, og vi ber om alle `?p` (predikat) og `?o` (objekt) for denne vi nå slår opp direkte. Vi får dette resultatet:<br>
![image](bilder/fuseki_resultat_d_aarstrinn.png)<br>
Her ser vi alt hva elementet "Tiende årstrinn" har å by på. Studer alle predikat-objekt-parene en liten stund...

Det første vi legger merke til, er at vi ser p-o-paret `rdf:type u:aarstrinn`, og `u:grep-type u:aarstrinn`. Disse kjenner vi nå, men vi ser nå viktigheten av at alle elementene er merket med hva de er. Videre ser vi en del ting som elementet _har_. Vi har ting som id, kode. Id kan enten være en URI, som i dette tilfellet, men også ting som ser slik ut: "e633b624-cdb0-4053-b522-8efc938304e9". Dette kalles UUID. Meningen med id, er uansett at de skal være globalt unike. I SPARQL bruker vi ikke så mye energi på IDer. Vi er mer opptatt av URIer som også er globalt unike identifikatorer. For eksempel ser vi nede i resultatsettet for `d:aarstrinn10` at den har p-o-paret `u:uri d:aarstrinn10`. Vi sier da at tiende årstrinn har en egenskap `u:uri` med verdien `d:aarstrinn10`. Det er URIer vi slår opp for å se eller bruke det de har. Det er URIen `d:aarstrinn10` som er "telefonnummeret" til "tiende årstrinn".

De som bruker REST-APIet, bruker en annen identifikator for å slå opp elementer (de har en annen "telefonkatalog", om du vil). De bruker egenskapen `u:url-data` (se etter den i resultatet). Det gjør at du kan slå opp json-fila https://beta-data.udir.no/kl06/v201906/aarstrinn/aarstrinn10 i dette tilfellet. Klikk på lenken, så får du se... Og har du en extension til nettleseren din som viser "JSON" pent, så blir det lettere å lese det du får opp,  men det er ikke viktig for dette kurset.

Videre ser vi noen `?o` som har en alfakrøll og språkkoder etter seg. For eksempel: `u:tittel "Tiende årstrinn"`<SUP>`@default`</SUP>. For det første er dette en tekststreng (fordi teksten er mellom anførselstegn), og for det andre har vi markert hvilket språk teksten er på.

> Vi i Grep har diktet opp et språk vi har kalt @default i tillegg til @nob (bokmål), @nno (nynorsk) og @sme (nordsamisk), i tillegg til noen flere. Hvis språket vi spør etter ikke finnes i triplemønsteret du har i spørringen, kan du alltid bruke @default. Det er hovedspråket som du alltid kan bruke som et fallback-språk. Da får du tekststrengen på det språket elementet er fastsatt på. Dette er særlig viktig for læreplaner og tilhørende elementer. Læreplanen kan være fastsatt på bokmål, men ikke oversatt til nynorsk. Hvis du da spør spesifikt etter nynorsk-teksten, vil du ikke få treff. Da er @default bra å ha.

Vi kommer tilbake til det med språk i neste del, men først tar vi med en spørring der vi ikke lister opp alle egenskapene til det årstrinnet vi har slått opp, men velger oss ut noen utvalgte:

## Den tredje spørringen mot Grep: Velge noen utvalgte egenskaper vi viser i resultatet
I de neste avsnittene kommer vi inn på tre nye ting vi kan lære:
1. at teksten vi ber om, gjentas i resultatet for hvert språk (vi kommer tilbake til filtrering i neste del)
1. at tekststrenger både kan være språkversjonert, og ikke
1. at vi ikke trenger å gjenta objektet for hver ting vi spør om 

Nå ønsker vi å vise koden til dette elementet, og vi vil vise kode og tittel:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>

select *  where { 
    d:aarstrinn10 u:kode ?kode .
    d:aarstrinn10 u:rekkefoelge ?rekkefoelge .
    d:aarstrinn10 u:tittel ?tittel .
}
```
Vi får dette resultatet:<br>
![image](bilder/fuseki_resultat_d_aarstrinn_kode_tittel.png)<br>
Vi får tre resultater, fordi hver linje er sant for hvert språk av tittel. Hadde vi filtrert, slik at vi kun ser en av oversettelsene, hadde vi kun fått ett resultat.

Vi ser også at `kode` er en tekststreng, `aarstrinn10`, og at den ikke har definert noe språk. Fuseki viser vanlige tekststrenger uten anførselstegn. Tekster som har en språkkode, slik som tittelen, vises derimot med anførselstegn og `@`-koden bak.

Så ser vi også i spørringen vår, at vi har gjentatt objektet for hver linje i spørringen. Det trenger vi ikke. Spørringen nedenfor er i prinsippet helt lik den over:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>

select *  where { 
    d:aarstrinn10 u:kode ?kode ;
                  u:rekkefoelge ?rekkefoelge ;
                  u:tittel ?tittel .
}
```
Vi bruker semikolon på slutten av hver triple så lenge det er det samme subjektet vi spør om. Så avslutter vi med punktum til slutt.

En liten anekdote:<br>
Vi trenger i prinsippet ikke å skrive spørringen så "pent" som i disse eksemplene, men det er lettere for oss som mennesker å lese dem slik. Den følgende spørringen er helt lik den forrige, og vil fungere helt fint:
```SPARQL
PREFIX u:<http://psi.udir.no/ontologi/kl06/>PREFIX d:<http://psi.udir.no/kl06/>select*where{d:aarstrinn10 u:kode ?kode;u:rekkefoelge ?rekkefoelge;u:tittel ?tittel.}
```

<br><br>
> De som kjører SPARQL-spørringer maskinelt i sine applikasjonskoder, bruker et eget endepunkt. Dette er beskrevet nærmere i avsnittet "[endepunkt for maskiner](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#endepunkt-for-maskiner)" i artikkelen "Hvordan-bruke-Greps-SPARQL-tjeneste" i denne wikien. Men vi er ikke helt der ennå :wink:

<br><br>
### Øvelse 2: Finn en forekomst av en annen Grep-type, og finn ut hva den inneholder
Denne øvelsen har ingen fasit. Meningen er bare å få dette litt inn i fingrene

<br><br>

> <H3>Tips</H3>I REST-wikien vår har vi <a href="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/liste-over-alle-typene-i-Grep">listet opp alle typene i Grep</a>. Se på lenkene i den første kolonnen i tabellen på siden, og klikk på typene. Da får du blant annet lese en beskrivelse av de ulike typene - altså en forklaring på hva de ulike typene er/betyr (på norsk og engelsk)

<br><br>
## Oppsummering, del 2
I denne delen har vi gjort oss litt kjent med Greps sparql-tjeneste, og vi har kjørt noen enkle spørringer. Vi skal nå ha det vi trenger får å kunne 
- liste opp hvilke tilgjengelige typer/klasser Grep har å tilby
- velge oss en type, og liste opp forekomster av denne
- velge oss en forekomst av en type, og liste hva denne har å tilby

<a href="SPARQL‐kurs%2C-del-3/">Del 3 </a></div> skal sette oss i stand til å kunne bruke noen enkle filtre i spørringene, og spesielt se på hvordan vi kan håndtere språkversjoering av tekststrenger.




<br><br><br><br>
<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-1/"><-- del 1</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-3/">del 3 --></a></div>
<br><br><br>
















# Fasit, øvelser
## Fasit, Øvelse 1: List Grep-typer
Denne skulle være enkel. Vi bare bytter `rdf:type` med `u:grep-type`:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>

select distinct ?o where { 
    ?s u:grep-type ?o .
}
```
Vi får nå også 44 treff (i skrivende stund), altså det samme som med `rdf:type`, siden alle typene i Grep er Grep-typer.<br>
Men legg merke til at vi har fjernet linjen `PREFIX rdf: ...`. Den trenger vi ikke lenger i denne spørringen.




<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-1"><-- del 1</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-3">del 3 --></a></div>

---
