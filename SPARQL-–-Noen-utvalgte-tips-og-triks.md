> For English, see [[SPARQL – Some selected tips and tricks|engSPARQL-–-Noen-utvalgte-tips-og-triks]]

> Se også vårt eget kurs i SPARQL: [Søk i Grep med hjelp av SPARQL](SPARQL%E2%80%90kurs). Dette skal forsøksvis passe om du er uten forkunnskaper i emnet.<br>

Den beste måten å bruke denne siden på, er å selv teste spørringene nedenfor i SPARQL-løsningen vår. Gå til https://sparql-beta-data.udir.no/#/dataset/repositories/query og kjør spørringene der, så ser du resultatene. Da er det også lettere å følge og forstå forklaringene. På siden [Hvordan bruke Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#workbench-for-mennesker) kan du sette deg inn i hvordan du kommer i gang.

### Innhold:
- [Det mest grunnleggende](#det-mest-grunnleggende)
- [Det nest mest grunnleggende](#det-nest-mest-grunnleggende)
- [Property Paths - om å kaste flyndre med sparql](#property-paths)
- [Sorteringskode for læreplan, uavhengig av revisjon](#sorteringskode-for-l%C3%A6replan-uavhengig-av-revisjon)
- [Behandle datoer (gjøre om dato til årstall)](#behandle-datoer-gjøre-om-dato-til-årstall)
- [Fra liste over typer, hente data fra en tilfeldig forekomst av hver av typene ved hjelp av SAMPLE-funksjonen](#fra-liste-over-typer-hente-data-fra-en-tilfeldig-forekomst-av-hver-av-typene-ved-hjelp-av-sample-funksjonen)
- [Gyldige kryssløp det kan søkes på i et gitt tidspunkt (et litt vrient SPARQL case)](#gyldige-kryssl%C3%B8p-det-kan-s%C3%B8kes-p%C3%A5-i-et-gitt-tidspunkt-et-litt-vrient-sparql-case)


En slags YouTube-versjon av noe av det du finner på denne siden: https://www.youtube.com/watch?v=4U1qRC4AUAE

## Det mest grunnleggende
Hvis du kjenner til spørrespråk for vanlige relasjonsdatabaser, for eksempel SQL, vet du at det der handler om tabeller, innholdet i dem og relasjoner mellom tabellene. RDF og SPARQL fungerer ikke på samme måten, selv om det i høy grad handler om relasjoner. En enkel måte å forklare et SPARQL-endepunkt på, er å se på det som en database med én eneste stor tabell med kun tre kolonner som hver av dem har en semantisk funksjon – henholdsvis subjekt, predikat og objekt. Med disse tre kolonnene kan du i prinsippet uttrykke det samme som hvilken som helst database.

Illustrasjon:
For eksempel kan uttrykket "Jeg (med denne ID-en) heter Are", kan uttrykkes slik:<br>
| \<https://www.eksempel.no/personnummer/14046512345<nocode>></nocode> | \<http://xmlns.com/foaf/0.1/name<nocode>></nocode> | "Are" |

Det er tungvint å skrive disse lange URLene hele tiden, derfor vil du se at vi i starten av spørringene ofte bruker såkalte prefix. Uttrykket over kan da uttrykkes slik:

PREFIX pnr:  \<https://www.eksempel.no/personnummer/<nocode>></nocode> <br>
PREFIX foaf: \<http://xmlns.com/foaf/0.1/<nocode>></nocode> <br>
| Subjekt | Predikat | Objekt |
|---------|----------|-------:|
| [pnr:14046512345](https://www.eksempel.no/personnummer/14046512345) | [foaf:name](http://xmlns.com/foaf/0.1/name) | "Are" |



> SPARQL står for "SPARQL Protocol and RDF Query Language" (RDF står for Resource Description Framework).<br>

<br>

<a name="q1"></a>Den mest grunnleggende spørringen du kan skrive, er :<br>
<a href="#q1"><sup>Spørring 1</sup></a><br>
```sparql
# spørring 1
select * where { 
	?s ?p ?o .
} limit 500 
```
<a href="#q1"><sup>Spørring 1</sup></a><br>
Her er både subjektet, predikatet og objektet variabler (variabler starter alltid med "?"), og spørringen vil da returnere alt som er i databasen du kjører spørringen i. Derfor har jeg lagt til `limit 500` for å begrense resultatet til 500.<br>
`#` helt øverst i spørringen er tegnet for kommentar. Alt etter "#" i linjen fjernes fra evalueringen, men er fin å bruke til forklaringer.

<a name="q2"></a>Oppslag på et element:
<br><a href="#q2"><sup>Spørring 2</sup><br></a>
```sparql
# Spørring 2
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:NOR01-06 ?p ?o .
}
```
Her kjenner vi koden til et element, `http://psi.udir.no/kl06/NOR01-06` som vi ved hjelp av prefixet `d:` forkorter til `d:NOR01-06`.<br>`?p` og `?o` gir oss hhv propertiene/egenskapene (?p), og egenskapenes verdier (?o).

<a name="q3"></a>Hvis du ikke kjenner noen læreplankode, kan du søke dem opp ved for eksempel å skrive
<br><a href="#q3"><sup>Spørring 3</sup><br></a>
```sparql
# Spørring 3
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	?laereplan rdf:type u:laereplan_lk20 .
}
```
Her ligger variabelen på subjekt-plassen, og vi kjenner verdiene for predikatet og objektet. Denne spørringen gir en liste over alle læreplaner av LK20-typen.

<a name="q4"></a>Vi kan også la både subjekt og predikatet være variabler, mens vi angir objektet f.eks. slik:
<br><a href="#q4"><sup>Spørring 4</sup><br></a>
```sparql
# Spørring 4
select * where { 
	?s ?p "Læreplan i norsk"@nob .
}
```
Da får vi en liste over alle læreplaner som har strengen "Læreplan i Norsk". (`"@nob` angir språk – i dette tilfellet bokmål). Og i resultatet ser vi at denne strengen på objektplassen er verdien for predikatet `u:tittel`, mens subjektet lister opp læreplaner som har nøyaktig denne tittelen. 


<a name="q5"></a>Objektet kan være alle mulige datatyper, som string, dato, IRI, integer, boolean osv. I det neste eksempelet er objektet en IRI:
<br><a href="#q5"><sup>Spørring 5</sup></a>
```sparql
# Spørring 5
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	d:NOR01-06 u:grep-type ?o .
}
```
"NOR01-06" er altså en læreplan av LK20-typen. `u:grep-type` er en egenskap for alle elementer for å angi hvilken typen/klasse de er i Greps datamodell.
<a name="q6"></a>Så hvis du i <a href="#q3">spørring 3</a> heller ikke kjenner til typene, kan du liste alle grep-typene slik:
<br><a href="#q6"><sup>Spørring 6</sup></a>
```sparql
# Spørring 6
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?type where { 
    ?s u:grep-type ?type
}
```
Her ser du vi har skrevet `distinct` i select-delen av spørringen, og i tillegg ber vi om at bare `?type` skal vises i resultatet ("type" blir da overskriften for raden i tabellen du får i resultatet). Distinct, fordi vi ikke vil ha med alle elementer som er av de ulike typene (altså innholdet i arrayet), men kun de ulike typene én gang hver (distinkt).

<a name="q7"></a>Apropos array – den neste spørringen kan også skrives slik:
<br><a href="#q7"><sup>Spørring 7</sup></a>
```sparql
# Spørring 7
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?type where { 
    [] u:grep-type ?type
}
```
Vi bruker symbolet for array (`[]`) når vi ikke bryr oss om hvilke elementer som er i arrayet, og i denne konkrete spørringen spør vi jo uansett bare etter det vi har kalt ?type. I denne sammenhengen er ikke dette et tomt array, men et symbol for array som representerer en mengde gitt av de andre delene av grafmønsteret vi beskriver i spørringen.


<a name="q8"></a>Den forrige spørringen gir altså alt som er definert som grep-typer i Grep-databasen, men det finnes også to universelle metoder som fungerer for alle RDF/SPARQL-repoer, enten:
<br><a href="#q8"><sup>Spørring 8</sup></a>
```sparql
# Spørring 8
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
select distinct ?type where { 
    ?s rdf:type ?type
}
```

<a name="q9"></a>eller enda enklere:
<br><a href="#q9"><sup>Spørring 9</sup></a>
```sparql
# Spørring 9
select distinct ?type where { 
    ?s a ?type
}
```
`a` her, er bare en innebygget måte etter SPARQL-standarden å skrive `rdf:type` uten å bruke prefixet rdf:. `a` er alltid predikat i spørringen. Bokstaven "a" er rett og slett den ubestemte artikkelen på engelsk, som i "?s is a ?type".


## Det nest mest grunnleggende
Nå kan vi utvide spørringene for å finne det du vil ha fram i spørringen, men også traversere og spørre videre i objekter som er relatert til det objektet vi ser på. Vi ser også på hvordan vi håndterer språkversjoner av tekststrenger.

<a name="q10"></a>Vi tar utgangspunkt i <a href="#q2">spørring 2, "oppslag på element"</a>. Her bytter vi variabelen `?p` med noe vi fant i resultatet, nemlig `u:tittel`, så kaller vi objekt-variabelen `?tittel`:
<br><a href="#q10"><sup>Spørring 10</sup></a>
```sparql
# Spørring 10
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:NOR01-06 u:tittel ?tittel .
}
```
Da får vi dette resultatet:
| | tittel |
|:---:|:---:|
|1|"Læreplan i norsk"@default|
|2|"Læreplan i norsk"@nob|
|3|"Læreplan i norsk"@nno|
|4|"Curriculum for Norwegian"@eng|

<a name="q11"></a>Men vi kan også velge å hente en tittel på kun ett spesifikt språk:
<br><a href="#q11"><sup>Spørring 11</sup></a>
```sparql
# Spørring 11
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel .
    FILTER(lang(?tittel) = "default")
}
```
Da får vi følgende resultat:
| | tittel |
|:---:|:---:|
|1|"Læreplan i norsk"@default|

Vi i Grep har diktet opp et språk vi har kalt @default for å kunne hente tekstverdien på det språket som læreplanen er fastsatt på (forskriftsfestet språk). Læreplaner kan enten være fastsatt på bokmål, nynorsk eller nordsamisk. 
<a name="q12"></a>Hvis du lurer på hvilket språk læreplanen er fastsatt på, kan du legge til dette i spørringen:
<br><a href="#q12"><sup>Spørring 12</sup></a>
```sparql
# Spørring 12
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel ;
            u:fastsatt-spraak ?fastsattSpraak .
    FILTER(lang(?tittel) = "default")
}
```
Resultat:
| | tittel | fastsattSpraak |
|:---:|:---:|:---:|
|1|"Læreplan i norsk"@default| d:nob |

Legg merke til semikolon og punktum i spørringen over. Vi kan spørre videre på `d:NOR01-06` ved å bruke `;` på slutten av hver linje helt til vi er ferdige. Da avslutter vi med `.`.
<a name="q13"></a>Men følgende spørring er egentlig helt den samme:
<br><a href="#q13"><sup>Spørring 13</sup></a>
```sparql
# Spørring 13
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel .
        d:NOR01-06 u:fastsatt-spraak ?fastsattSpraak .
    FILTER(lang(?tittel) = "default")
}
```
Men da må vi i tilfelle avslutte hver linje med `.`. Ingen tvil om at metoden med `;` er enklere og mer oversiktlig.

<a name="q14"></a>Videre – vi kan hente ut hvilken læreplan `NOR01-06` erstatter, og vi tar med tittelen til denne i samme slengen:
<br><a href="#q14"><sup>Spørring 14</sup></a>
```sparql
# Spørring 14
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel ;
            u:grep-type ?type ;
            u:fastsatt-spraak ?fastsattSpraak ;
            u:erstatter ?erstatter .
    ?erstatter u:tittel ?erstTittel ;
               u:grep-type ?erstType .
    FILTER (
               lang(?tittel) = "default" 
               && (lang(?erstTittel) = "default")
    )
}
```
Resultat:
| | tittel | type | fastsattSpraak | erstatter | erstTittel | erstType |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|1|"Læreplan i norsk"@default| u:laereplan_lk20 | d:nob | d:NOR1-05 | "Læreplan i norsk"@default | u:laereplan |

Legg merke til at når vi får fram noe fra en variabel, kan vi spørre videre på denne (som i ` ?erstatter u:tittel ?erstTittel .`), og vi kan borre videre  – for eksempel som her – finne hvilken Grep-type vi har fått fram. Vi har her også lagt til en linje under NOR01-06 for å finne grep-typen for denne for sammenligning. Her ser du at vi har to læreplan-typer: 'laereplan' (for LK06-planene) og 'laereplan_lk20' (for LK20-planene).

<a name="q15"></a>Legg også merke til filteret nederst i spørringen. Det samme kan skrives slik:
<br><a href="#q15"><sup>Spørring 15</sup></a>
```sparql
# Spørring 15
    FILTER(lang(?tittel) = "default")
    FILTER (lang(?erstTittel) = "default")
```
<a name="q16"></a>Apropos filter – vi kan også bruke regulære uttrykk (regular expressions/regex) i filtre. I spørringen under, spør vi etter alle læreplaner av LK20-typen som inneholder "norsk" i tittelen:
<br><a href="#q16"><sup>Spørring 16</sup></a>
```sparql
# Spørring 16
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	?lp a u:laereplan_lk20 ;
        u:tittel ?tittel .
    FILTER (lang(?tittel) = "default" && REGEX(str(?tittel), "norsk", "i" ))
}
ORDER BY ?lp
```
Husk at vi må spesifisere datatypen vi vil behandle ?tittel med, derfor skriver vi `REGEX(str(` - altså "str" for string (tekststreng). "i"-flagget betyr at vi ikke bryr oss om store og små bokstaver. Vi tar ikke opp mer om regex i denne omgang, men det finnes mange ressurser der ute som handler om det. Regex er noe som kan brukes i mange (alle?) programmerings- og spørrespråk.

> Setningen over om å spesifisere datatype for regex, gjelder ikke alle SPARQL-løsninger. I Apache Jena Fuseki som vi bruker for Grep i dag, må vi gjøre det. I Virtuoso som vi brukte tidligere, var ikke dette nødvendig (det kan hende dette er innstilling man kan gjøre i bakkant).

<a name="q17"></a>En annen ting vi i Grep ofte bruker regex-filter til, er å filtrere på status – om vi skal returnere enten utgåtte eller publiserte elementer. Ting som er utgått, slettes ikke. Vi bare setter et utgått-stempel på dem.

I eksempelet nedenfor bruker vi to regex-filtre. Det første for å finne alle revisjonene av "Læreplan i norsk", uavhengig av om de er av LK06- eller LK20-typen, og det andre for å kun vise læreplaner som er publisert.
<br><a href="#q17"><sup>Spørring 17</sup></a>
```sparql
# Spørring 17
PREFIX u:<http://psi.udir.no/ontologi/kl06/>
PREFIX d:<http://psi.udir.no/kl06/>
SELECT DISTINCT * WHERE {
    [] a u:opplaeringsfag ; u:laereplan-referanse ?lp . # lure sparql til å hente både LK06- og LK20-planer ;-)
    ?lp u:status ?status ;
        u:tittel ?lpTittel .
    FILTER (
        (REGEX(str(?lp), "NOR1-", "i") || REGEX(str(?lp), "NOR01-", "i" ))
        && REGEX(str(?status), "publisert", "i")
        && (lang(?lpTittel) = "default")
    )
}
```

> **Merk:** Alle LK06-læreplaner har nå status utgått, så denne spørringen viser i dag bare den publiserte LK20-planen.

> **Husk:** En læreplan kan ha 'status' "publisert", men ikke gyldig (ennå/lenger). Bruk derfor egenskapen 'gyldig-fra' og evt. 'gyldig-til' for å avgjøre om læreplanen er i bruk. Læreplanene bruker å bli publisert i god tid før de skal gjelde, slik at skolen kan forberede seg.

Legg også merke til `||` (OR) i det første regex-filteret. Her sier vi at vi kun er ute etter `?lp` som inneholder "NOR1-" **ELLER** "NOR01-". 

> Kodene til LK06-læreplaner består av tre bokstaver, etterfulgt av ett tall + bindestrek + to tall (f.eks. NOR1-01), mens LK20-planer har dette mønsteret: Tre bokstaver, etterfulgt av to tall + bindestrek + to tall (f.eks. NOR01-06). Læreplan i norsk har disse revisjonene: NOR1-01, NOR1-02, NOR1-03, NOR1-04, NOR1-05 og så kom fagfornyelsen (LK20) og vi fikk NOR01-06. Siden har det kommet flere revisjoner, som NOR01-07 og NOR01-08.<br><br>De to siste tallene er altså løpenummer for revisjoner/versjoner av en og samme læreplan.<br><br>_Vi har bare måttet legge til en posisjon etter det vi kaller "grunnkoden" ("NOR") fordi vi for noen læreplaner er oppe i 9  ulike varianter av et fag, f.eks. MAT09-01, "Læreplan i matematikk fellesfag vg1 teoretisk (matematikk T)". Hadde vi ikke hatt to tall etter grunnkoden, ville vi fått problemer hvis det skulle dukke opp en tiende variant.<br><br>Dette er selvsagt en av ulempene med å putte menneskelig semantikk i koder. Fordelen er på den andre siden at lærere i hele landet kan kodene på sine fag, og da er det greit at det er et menneskelesbart mønster._

<a name="q17_om_status"></a>
### Litt om "status":
Tilbake til regex-filteret på `?status` i spørringen over. Vi kan selvsagt skrive URLen til status-verdien direkte på objektplassen i spørringen, f.eks `?lp u:status st:publisert` der vi på forhånd har prefikset `PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>`, men det gjør spørringen avhengig av hvordan status-adressen er skrevet. I dag er prefikset `st:` det samme i alle miljøene, "https://data.udir.no/kl06/v201906/status/status_" (tidligere var det forskjellig i Beta og Prod). Regex-filteret over treffer uansett hva adressen er, og er derfor mer robust. <a name="*1"></a>Med andre ord – status-verdien er ikke en del av ontologien (som kan nås via `u:`), men en 'url-data'-verdi <a href="#f1"><sup>*1</sup></a>. Men når du har testet spørringen din, og vil bruke Prod-miljøet i ditt produksjonssystem, kan du fint filtrere på publiserte elementer ved å skrive `?lp u:status st:publisert`, forutsatt at du tar med prefixen `PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>` i spørringen.

<br><br><br>

## Property paths
**- om å kaste flyndre med SPARQL**<br>

<a name="q18"></a>Vi tar utgangspunkt i spørringen over som handler om at en læreplan erstatter en annen læreplan. 
<br><a href="#q18"><sup>Spørring 18</sup></a>
```sparql
# Spørring 18
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel ;
            u:grep-type ?type ;
            u:erstatter ?erstatter .
    ?erstatter u:tittel ?erstTittel ;
            u:gyldig-fra ?gyldigFra ;
            u:grep-type ?erstType .
    FILTER(lang(?tittel) = "default" && (lang(?erstTittel) = "default"))
} ORDER BY ?gyldigFra
```
Denne erstatter-relasjonen mellom læreplaner kan vi følge helt fra NOR1-01 og fram til nyere revisjoner. Da denne siden ble skrevet, var NOR01-06 den gjeldende planen, og det er den vi bruker som utgangspunkt i eksemplene.
<a name="q19"></a>NOR01-06 erstatter NOR1-05 som erstatter NOR1-04 som erstatter NOR1-03 som erstatter NOR1-02 som til slutt erstatter NOR1-01. For å få fram dette i SPARQL, trenger vi bare å tilføye ett eneste tegn, nemlig `*` etter predikatet `u:erstatter`, slik: `u:erstatter* ?erstatter .`
<br><a href="#q19"><sup>Spørring 19</sup></a>
```sparql
# Spørring 19
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel ;
            u:grep-type ?type ;
            u:erstatter* ?erstatter .
    ?erstatter u:tittel ?erstTittel ;
            u:gyldig-fra ?gyldigFra ;
            u:grep-type ?erstType .
    FILTER(lang(?tittel) = "default" && (lang(?erstTittel) = "default"))
} ORDER BY ?gyldigFra
```
Her har vi tatt med gyldig fra-dato slik at vi kan sortere (`ORDER BY`) kronologisk etter ?gyldigFra. Vi får da hele rekken med erstatter-relasjoner med utgangspunkt i NOR01-06. Vi har kastet flyndre fra NOR01-06...
Hvis du ikke vil ha med elementet du har tatt utgangspunkt i, erstatter du `*` med `+` i spørringen.

Du kan gjøre samme øvelsen med `u:erstattes-av`. Dette er den samme relasjonen, bare andre veien. Hvordan du bruker den til å finne planen som gjelder nå, viser vi i [SPARQL-kurset, del 6](SPARQL%E2%80%90kurs-%E2%80%90-del-6#finn-gjeldende-l%C3%A6replan).

<a name="q20"></a>Spørringen over bruker et prinsipp i SPARQL, kalt "Property Path". Vi kan skrive
<br><a href="#q20"><sup>Spørring 20</sup></a>
```sparql
# Spørring 20
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
d:NOR01-06 u:erstatter/u:erstatter/u:erstatter ?erstatter
}
```
for å "sprette" tre ganger, men utfordringen er at vi ofte ikke vet hvor mange "sprett" vi trenger for å komme til endes i denne erstatter-rekken. Derfor er altså `u:erstatter*` en smart løsning.

<a name="q21"></a>Eksempelet nedenfor er også et matnyttig eksempel på bruk av property path. Her spør vi etter fagkoder for en gitt læreplan:
<br><a href="#q21"><sup>Spørring 21</sup></a>
```sparql
# Spørring 21
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:kompetansemaalsett/u:etter-fag/u:fagkode-referanser ?fagkoder .
} ORDER BY ?fagkoder
```
Legg merke til det som er markert med rødt i grafen nedenfor. Det illustrerer at egenskapene (propertiene) på rekke og rad i predikat delen (midten) av spørringen  `d:NOR01-06 u:kompetansemaalsett/u:etter-fag/u:fagkode-referanser ?fagkoder` i spørringen utgjør en sti av properties. Derav navnet "Property Paths".
![Fra læreplan til fagkoder](bilder/lp-graf-lp-til-fagkode.png)

<a name="q22"></a>Hvis man skulle spørre om de samme uten å bruke Property Path, ville spørringen se slik ut:
<br><a href="#q22"><sup>Spørring 22</sup></a>
```sparql
# Spørring 22
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:kompetansemaalsett ?kms .
        ?kms u:etter-fag ?opplaeringsfag .
        ?opplaeringsfag u:fagkode-referanser ?fagkoder .
} ORDER BY ?fagkoder
```
<br><br><br><br>


## Sorteringskode for læreplan, uavhengig av revisjon
> _Her får du to tips i ett:_<br>
> _Både hvordan du kan binde begge læreplantypene til én variabel, <br>og hvordan du kan sortere lista du da får etter revisjoner av hver plan_<br>

La oss si du har en spørring som lister opp alle læreplaner, uansett "reform" (altså både LK06- og LK20-læreplaner). Så ønsker du å sortere disse etter koden, slik at f.eks. revisjonene av læreplanen i Norsk kommer etter hverandre kronologisk slik: 
- NOR1-01
- NOR1-02
- NOR1-03
- NOR1-04
- NOR1-05
- NOR01-06
> _Hver av disse kodene representerer hver sin revisjon av læreplanen i Norsk_<br>

Men problemet er at LK20-læreplanene har en ekstra posisjon etter bokstavdelen av koden (i dette tilfellet "NOR"), derfor vil de nyeste i rekken (NOR01-06 og senere) komme først i sorteringen.

Løsningen kan være å kombinere funksjonene ```BIND```, ```BIND(IF``` og konkatenering ```CONCAT```. Vi konstruerer rett og slett vår egen kode vi kan sortere på.

<a name="q23"></a>For eksempel slik:
<br><a href="#q23"><sup>Spørring 23</sup></a>
```sparql
# Spørring 23
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?kode ?tittel where { 
        [] a u:opplaeringsfag ; u:laereplan-referanse ?lp .
    ?lp u:kode ?kode ;
        u:tittel ?tittel ;
        u:grep-type ?grepType.
    BIND(SUBSTR(?kode, 1, 3 ) as ?grunnkode )
        BIND(
            IF(
               ?grepType = u:laereplan_lk20, ?kode,
               (CONCAT(?grunnkode, "0",(SUBSTR(?kode, 4, 5)) ))
            ) AS ?sorteringskode
        )
    FILTER (lang(?tittel) = "default")
} ORDER BY ?sorteringskode
```
Forklaring:
1. I den første linja etter SELECT-linja spør vi etter verdien for egenskapen 'u:laereplan-referanse' i arrayet (`[]`) av 'opplaeringsfag'. Disse verdiene blir da bundet til variabelen ?lp.<br>Siden 'opplaeringsfag' kan finne på å referere til både LK06- og LK20-planer, er dette en bra metode for å hente ut alle læreplaner, uavhengig av om de er av LK06- eller LK20-typen.
2. De neste tre linjene henter vi ut `?kode`, `?tittel` og `?grepType` (den siste for å kunne skille på LK06 og LK20 nedenfor)
3. ```BIND(SUBSTR(?kode, 1, 3 ) as ?grunnkode )``` Her henter vi ut de tre første tegnene i læreplankoden og kaller dem ```?grunnkode```.
4. Den første linja under ```BIND(IF```: Hvis læreplanens 'grep-type' er 'u:laereplan_lk20', henter vi ut ```?kode```, men:
5. Hvis læreplanen ikke er av LK20-typen i linja over (underforstått, `u:laereplan`) konkatenerer vi slik at vi får ?grunnkode + "0", etterfulgt av resten av koden (?kode) slik at for eksempel "NOR1-01" blir til "NOR01-01", og dermed får den samme formen som LK-20-planen "NOR01-06".
6. Resultatet av IF-setningen bindes til ?sorteringskode, og denne kan vi bruke i siste linja i spørringen: ```ORDER BY ?sorteringskode```


## Behandle datoer (gjøre om dato til årstall)
Først ser vi på en metode ved hjelp av variabel-tildeling  med strengmanipulering og regulære uttrykk (regex). Det vi ønsker, er å gjøre om en dato som f.eks "2020-06-15T14:53:36.0809377" til "2020". I spørringen nedenfor vil det si at vi ønsker å få ut årstallet fra strengen vi får fra egenskapen "sist-endret" for læreplaner:
<a name="q24"></a>
<br><a href="#q24"><sup>Spørring 24</sup></a>
```sparql
# Spørring 24
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?lp ?dato (substr((?dato), 1, 4) AS ?aarstall) where  {
    ?lp a u:laereplan_lk20 ;
          u:sist-endret ?dato .
} ORDER BY DESC(?aarstall)
LIMIT 100
```
I spørringen over, skjer alt dette i select-delen av spørringen. Da trenger vi ikke å skrive "BIND(" osv, – bindingen skjer implisitt. Men vi kan også putte variabeltildelingen inne i selve spørringen. Da må vi sette "BIND(" foran uttrykket slik:
<a name="q25"></a>
<br><a href="#q25"><sup>Spørring 25</sup></a>
```sparql
# Spørring 25
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?lp ?dato ?aarstall where  {
    ?lp a u:laereplan_lk20 ;
          u:sist-endret ?dato .
    BIND (substr((?dato), 1, 4) AS ?aarstall)
} ORDER BY DESC(?aarstall)
LIMIT 100
```

Her er en annen variant som ikke består av variabeltildeling på den samme måten som i de to forrige spørringene, men som likevel gir det samme resultatet. Vi bruker funksjoner, knyttet til dato som dataformat (her fra skjemaet xsd:dateTime kombinert med YEAR-funksjonen):
<a name="q26"></a>
<br><a href="#q26"><sup>Spørring 26</sup></a>
```sparql
# Spørring 26
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
select ?lp ?dato ?aarstall
where {
    ?lp a u:laereplan_lk20 ;
        u:sist-endret ?dato
    BIND (xsd:dateTime(?dato) AS ?sistEndretDato) 
    BIND (YEAR(?sistEndretDato) as ?aarstall)    
} 
ORDER BY DESC(?aarstall)
limit 100 
```
Her passer vi på at `?sistEndretDato` kommer ut som et gyldig datoformat (xsd:dateTime). Dermed kan vi behandle `?sistEndretDato` i neste linje som en faktisk dato, og videre gjøre det vi får av `?aarstall` om til nettopp årstall (med `BIND(YEAR`-funksjonen). Disse to BIND-operasjonene kan kombineres slik:
<a name="q27"></a>
<br><a href="#q27"><sup>Spørring 27</sup></a>
```SPARQL
# Spørring 27
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
select ?lp ?dato ?aarstall
where {
    ?lp a u:laereplan_lk20 ;
        u:sist-endret ?dato
    BIND (YEAR(xsd:dateTime(?dato)) AS ?aarstall) 
} 
ORDER BY DESC(?aarstall)
limit 100 
```
<a name="q28"></a>
<br><a href="#q28"><sup>Spørring 28</sup></a>
## Fra liste over typer, hente data fra en tilfeldig forekomst av hver av typene ved hjelp av SAMPLE-funksjonen
La oss si at du ønsker å se hvordan 'url-data'-verdier er utformet for hver av grep-typene. Først må vi lage en spørring som distinkt (se 'DISTINCT' i spørringen nedenfor) lister opp alle typene i grep. Vi har i Grep en egen property som heter 'grep-type', så vi kan bruke den som predikat i stedet for 'a' eller 'rdf:type':

```SPARQL
# Spørring 28
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?type WHERE { 
    ?s u:grep-type ?type .
}
```
Denne spørringen gir i skrivende stund 44 typer. Det er dels fordi vi i SELECT-delen kun spør etter '?type', og dels fordi vi har skrevet 'DISTINCT' foran (altså, vi ber distinkt om type). Uten ```DISTINCT``` vil hver ?type gjentas like mange ganger som det er forekomster av typen. Legger vi til ?s i SELECT-delen i tillegg til ?type (fortsatt uten DISTINCT), får vi se alle forekomstene, og det er i denne spørringen hele databasen, og det ønsker vi ikke.

> Subjektet ?s i denne spørringen representerer forekomstene av det vi har angitt som ?type

Vi ønsker å bygge ut denne spørringen videre for å hente ut 'url-data'-verdier fra hver type. Vi kan ikke skrive slik:
<a name="q29"></a>
<br><a href="#q29"><sup>Spørring 29</sup></a>
```SPARQL
# Spørring 29
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?type WHERE { 
    ?s u:grep-type ?type ;
       u:url-data ?urlData .
}
ORDER BY ?type
```
Da får vi samme problem som om vi skrev ?s i SELECT-delen. Vi får listet opp 'url-data'-verdien for hver og en av forekomstene av ?s. Derfor må vi ty til en annen angrepsvinkel, nemlig SAMPLE-funksjonen:
<a name="q30"></a>
<br><a href="#q30"><sup>Spørring 30</sup></a>
```SPARQL
# Spørring 30
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?type (SAMPLE(?urlData) AS ?sampleData) WHERE { 
    ?s u:grep-type ?type ;
       u:url-data ?urlData .
}
GROUP BY ?type
ORDER BY ?type
```
Da får vi akkurat det vi er ute etter, nemlig et vilkårlig eksempel av ?urlData for hver av ?type i spørringen.<br>
Viktige stikkord her er
- DISTINCT (sikrer at vi kun får én av hver ?type)
- ORDER BY (se forklaringen nedenfor)

### Forklaring av SAMPLE-funksjonen i SPARQL
SAMPLE-funksjonen returnerer en vilkårlig verdi fra det angitte settet med verdier.

**SAMPLE-syntaks:**<br>
Bruk følgende syntaks når du inkorporerer SAMPLE-funksjonen i spørringer:
```SPARQL
SAMPLE(expression/uttrykk)
```
Merk: En **GROUP BY**-setning er nødvendig for spørringer som inneholder SAMPLE-funksjoner hvis resultatleddet viser ikke-aggregerte variabler. Inkluder alle ikke-aggregerte variabler i GROUP BY-setningen.



## Gyldige kryssløp det kan søkes på i et gitt tidspunkt (et litt vrient SPARQL case)
I forkant av hver vår får vi spørsmål om hvilke gyldige kryssløp elever, lærlinger og praksiskandidater kan søke på, enten fra et vg1- eller vg2-programområde til vg3. Like ofte som spørsmålet kommer, skaper dette litt utfordringer for oss som skal hjelpe til. [Se den egne artikkelen som beskriver dette i detalj](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Gyldige-kryssløp-det-kan-søkes-på-i-et-gitt-tidspunkt-(et-litt-vrient-SPARQL-case)), og som er ment som en "note to self" og en dokumentasjon vi kan falle tilbake til neste gang spørsmålet kommer.


<br><br><br>
----
> <a name="f1">Fotnote 1:</a><br><sup>(<a href="#*1">Se "*1" i teksten</a>)</sup><br> _Merk at status-verdiene ligger i samme navnerom som når vi spør etter 'url-data' for alle elementer i Grep, altså slik, enten_
> - _https\:\/\/data.udir.no/kl06/v201906/status/status_publisert eller_
> - _https\:\/\/data.udir.no/kl06/v201906/status/status_utgaatt._
>
> _Prefikset `PREFIX d: <https://data.udir.no/kl06/v201906/>` gjør at man da kunne tenke seg å skrive `d:status/status_`, men siden SPARQL ikke tillater skråstrek i prefikset, har vi derfor valgt å lage oss en egen prefiks for status:_
> - _`PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>`_
>
> _Da kan vi kalle på de to statusene ved enten å skrive `st:publisert` eller `st:utgaatt`._ <br>