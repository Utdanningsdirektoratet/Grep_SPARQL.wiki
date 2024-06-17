> _Denne artikkelen er skrevet som en dreiebok for et kurs for en Udir-ansatt som ønsker å bli mer selvhjulpen i det å bruke SPARQL for å finne ut ting rundt fag og læreplaner. "Kurset" har helt klart en del pedagogiske og didaktiske utfordringer. Noen kjente svakheter: Vi går for fort fram, så det blir en alt for bratt læringskurve. I en kurs-setting må vi derfor gå grundigere inn i hver del. Det er ganske mange nye konsepter som presenteres på rekke og grad. Vi kunne og hatt flere oppgaver/øvelser underveis. Dokumentet revideres etter første test-kurs (arme sjel_ :scream:_)._

# Søk i Grep ved hjelp av SPARQL
Denne, siden er tenkt som en innføring i SPARQL, nok til å kunne være noenlunde selvhjulpen til å kunne søke i Grep-data ved hjelp av Greps SPARQL-grensesnitt.

SPARQL (SPARQL Protocol and RDF Query Language) er et språk som brukes til å forespørre og manipulere data som er lagret i RDF (Resource Description Framework) format. Sengelektyre: [W3C Recommendation: SPARQL Query Language for RDF](https://www.w3.org/TR/rdf-sparql-query/) :nerd_face: 

> Spørringene i kurset kjøres her:<br>
> https://sparql-beta-data.udir.no/sparql <br>
> Velg repoet "201906" oppe i høyre hjørne, og klikk på "SPARQL" i venstremenyen så du ser feltet du kan skrive spørringene i.
> 
> Det finnes også en del spørringer i [[Samling av SPARQL-spørringer]] som kan være nyttige å kikke på.


## Innhold
- [Innledning](#innledning)
  - [En SPARQL-spørrings anatomi](#en-sparql-spørrings-anatomi)
    - [PREFIX](#PREFIX)
    - [SELECT](#SELECT)
    - [WHERE](#WHERE)
    - [Modifikatorer](#Modifikatorer)
- [Vi går rett på sak med noen spørringer mot Grep](#Vi-går-rett-på-sak-med-noen-spørringer-mot-Grep)
  - [Vi slår opp et kjent subjekt](#Vi-slår-opp-et-kjent-subjekt)
- [Noen eksplorative spørringer mot Grep](#noen-eksplorative-spørringer-mot-grep)
- [Spørring: Hente kompetansemål knyttet til et kjerneelement i en gitt læreplan](#hente-kompetansemål-knyttet-til-et-kjerneelement-i-en-gitt-læreplan)
- [Spørring: Blant alle LK-20-planene, hvilke av dem er gyldige fra et gitt år?](#blant-alle-lk-20-planene-hvilke-av-dem-er-gyldige-fra-et-gitt-år)
- [Spørring: Læreplaner for et gitt programområde](#læreplaner-for-et-gitt-programområde)
- Øvelser:
  - [Forklaringer i MAT01-05](#forklaringer-i-MAT01-05)
- [Fasit for øvelser](#fasit-for-øvelser)

---
<br><br><br>
### Innledning
#### En SPARQL-spørrings anatomi
En SPARQL-spørring består av flere deler som hver har en spesifikk funksjon. Her er de viktigste delene av en SPARQL-spørring:<br>
- [PREFIX](#PREFIX)
- [SELECT](#SELECT)
- [WHERE](#WHERE)
- [Modifikatorer](#Modifikatorer)

![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/6bdfb742-6e32-4aa4-8b65-195bd8386ed3)<br>
##### PREFIX:
Denne delen brukes til å definere forkortelser (prefikser) for URIer som brukes i spørringen, noe som gjør det enklere å lese og skrive spørringen. For eksempel:<br>
Når jeg skriver `u:` i en spørring, er det det samme som å skrive `http://psi.udir.no/ontologi/kl06/`<br>
`u:laereplan_lk20` er altså det samme som `http://psi.udir.no/ontologi/kl06/laereplan_lk20`

Med andre ord: `u:laereplan_lk20` blir `http://psi.udir.no/ontologi/kl06/laereplan_lk20` fordi vi har definert dette øverst i `PREFIX u: <http://psi.udir.no/ontologi/kl06/>` som i bildet over, så vi kan skrive `u:laereplan_lk20` i selve spørringen.


##### SELECT:
Denne delen spesifiserer hvilke variabler som skal returneres i resultatsettet. For eksempel:
```SPARQL
SELECT ?p ?o
```
Når du klikker "Run" for å kjøre en spørring som har `SELECT ?p ?o` i SELECT-delen, blir kolonne-overskriftene "p" og "o", som i <br>

|    |   p     |    o     |
|----|---------|----------|
|  1 | celle 2 | celle 3  |
| 2  | celle 5 | celle 6  |
| 3  | celle 8 | celle 9  |


Hvis du vil vise alle i variablene i spørringen, skriver du:
```SPARQL
SELECT *
```

##### WHERE:
Denne delen inneholder mønstre (triple patterns) som dataene i resultatet må matche. Dette er kjernen i spørringen der du definerer hvilke data du er interessert i. 

```SPARQL
SELECT * WHERE { 
	?subjekt ?predikat ?objekt
}
```
Her ser vi at triple-mønsteret består av tre variabler (variabler er de med `?` foran). Et triple-mønster har en fast syntaks, der rekkefølgen betyr alt. Dette er grunnen til at vi kaller dette en semantisk teknologi. Spørringen over kan oversettes til noe i retning av "subjektet har objekt". Det blir som ordstilingen på norsk – det at vi sier at norsk er et SVO-språk (subjekt, verb, objekt).

**Norsk som et SVO-språk**
- **Subjekt (S)** er den som utfører handlignen
- **Verb (V)** beskriver handlingen
- **Objekt (O)** er den som blir påvirket av handlingen

For eksempel:
- "Katten (S) spiser (V) fisken (O)."

**SPARQL og RDF-trekanter (eller tripler):**<br>
I RDF og SPARQL, bruker vi en lignende struktur kalt "triple-patterns" (eller "triple-mønster" på norsk). Her har vi:
- **Subjekt (S):** Ressursen eller entiteten vi snakker om.
- **Predikat (P):** Egenskapen eller relasjonen som beskriver subjektet.
- **Objekt (O):** Verdien eller en annen ressurs som predikatet peker til.

For eksempel, hvis vi har en datauttalelse <sup>eller hva skal vi kalle det? Vi bruker "data statement" på engelsk</sup> om en katt, kan det se slik ut:<br>
`<http://eksempel.org/katt123> <http://eksempel.org/harNavn> "Mons".`

Her er:
- **Subjekt:** `<http://eksempel.org/katt123>` (identifikatoren til en spesifikk katt)
- **Predikat:** `<http://eksempel.org/harNavn>` (som å si: "navnet til katten:")
- **Objekt:** `"Mons"` (selve navnet på katten)

**Sammenhengen mellom verb og predikat**<br>
For å knytte dette til SVO-strukturen i norsk, kan vi tenke på "predikat" som en type "verb" i setningen. I både naturlig språk og RDF, er predikatet/verb det som beskriver hva som skjer eller relasjonen mellom subjektet og objektet.

I eksempelet over:<br>
- I naturlig språk: "Katten (S) har navn (V) Mons(O)."
- I RDF/SPARQL: `<http://eksempel.org/katt123> <http://eksempel.org/harNavn> "Mons"`.

**Eksempel i SPARQL:**<br>
Dette kan se slik ut i en SAPRQL-spørring:
```SPARQL
PREFIX ex: <http://eksempel.org/>
SELECT ?navn WHERE {
  ex:katt123 ex:harNavn ?navn .
}
```
Og her har vi ikke skrevet `Mons` i objekt-delen av spørringen, men lagt til en variabel vi har kalt `?navn`. Da får vi alle katter som har navn i databasen.

Her sier vi:
- Finn objektet `?navn`
- hvor subjektet `ex:katt123`
- har predikatet `ex:harNavn`.

Inne i WHERE-klausulen kan vi bygge dette ut, for å påstå (statements) og finne ut mer og mer av dataene som ligger i databasen (eller "triplestore" som det heter på fagspråket). Vi kan legge til flere og flere setninger – og vi vender oss tilbake til data fra Grep.

For eksempel:
```SPARQL
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT * WHERE { 
	?s rdf:type u:laereplan_lk20 .
	?s u:tittel ?tittel .
}
```

Legg merke til at WHERE-klausulen er rammet inn med klammeparenteser:
```SPARQL
WHERE {

}
```
Det er det som er mellom klammeparentesene som kalles en spørring. Vi kan også lage en spørring inni en spørring, kalt delspørring. Vi sier ikke så mye mer om det nå, annet enn å vise kjapt hvordan det kan se ut:
```SPARQL
PREFIX ex: <http://example.org/>

SELECT ?person ?bokTittel
WHERE {
  # Delspørring for å finne personer som har skrevet minst én bok
  {
    SELECT DISTINCT ?person
    WHERE {
      ?person ex:harSkrevet ?bok .
    }
  }
  # Hovedspørring som bruker resultatene fra delspørringen
  ?person ex:harSkrevet ?bok .
  ?bok ex:tittel ?bokTittel .
}
``` 

Tilbake til eksempelet over der vi skrev:
```SPARQL
    ?s rdf:type u:laereplan_lk20 .
    ?s u:tittel ?tittel .
```

Så lenge variabelen `?s` er på subjekt-plassen, og du vil fortsette med `?s` i neste linje som i spørringen over, kan vi gjøre følgende for å effektivisere:
```SPARQL
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT * WHERE { 
	?s rdf:type u:laereplan_lk20 ;
	   u:tittel ?tittel .
}
```
<sup>_Dette blir altså som å si at jeg vil hente mer fra `?s`, enn bare å gi et "statement" om at `?s` skal være av typen `u:laereplan_lk20`; jeg vil også ha `?s` sin tittel._</sup>

Vi avslutter hver linje der `?s` er subjekt med semikolon. Siste linje med `?s` som subjekt, avsluttes med punktum. Det blir som å skrive leddsetninger i naturlig språk. Og slik fortsetter vi for hvert subjekt vi henter ting fra.

Et annet lite triks er å erstatte `rdf:type` med bare `a`. Da kan vi skrive spørringen vår slik:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT * WHERE { 
	?s a u:laereplan_lk20 ;
	   u:tittel ?tittel .
}
```

>*RDF-prefikset er en ressurs for URIer fra Resource Description Framework  
(RDF) Model and Syntax Specification. Det er en ressurs som alle SPARQL-endepunkt bruker for å strukturere dataene etter RDF-standarden. Meningen er å ha en global standard for å definere ting som typer, egenskaper (properties) og datatyper, pluss en del ting som handler om datastruktur. Vi går ikke mer i detalj på dette her.*

##### Modifikatorer
De tingene vi skriver under WHERE-klausulen, kalles modifikatorer. Disse påvirker hvordan resultatene av spørringen blir behandlet eller presentert. Disse inkluderer `LIMIT`, `ORDER BY`, `OFFSET`, `GROUP BY`, og `HAVING`, som styrer sortering, antall resultater, gruppering og andre aspekter av hvordan resultatene presenteres. Vi tar ikke med alle disse i dette kurset, og vi kommer tilbake til de vi bruker etter hvert. Vi bare viser et kjapt et eksempel:<br>
```SPARQL
PREFIX ex: <http://example.org/>
SELECT ?person ?boktittel
WHERE {
  ?person ex:harSkrevet ?bok .
  ?bok ex:tittel ?boktittel .
}
ORDER BY ?person
LIMIT 10
```
Modifikatorer: `ORDER BY ?person` sorterer resultatene etter personen, og `LIMIT 10` begrenser antall resultater til 10.
<br><br><br>



## Vi går rett på sak med noen spørringer mot Grep

### Vi slår opp et kjent subjekt
Subjektet trenger ikke å være en variabel. Den kan også være en konstant (noe vi kjenner og adresserer). La oss si at vi ønsker å se alt hva en gitt lærelan består av. Alle matte-lærere med respekt for seg selv vet at koden for læreplanen i matematikk er "MAT01-06". Vi skriver:

```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
SELECT * WHERE { 
d:MAT01-05 ?p ?o
}
```
> _Kjør denne spørringen, og stopp opp og gjør deg kjent med det du får i resultat-tabellen. Legg spesielt merke til predikatene og se hvilke typer elementer denne læreplanen inneholder. Objektene – hvoran ser de ut? Er det tekst-strenger (med indikasjon på språk (`<sup>@default</sup>, <sup>@nno</sup> osv); eller er det referanser til andre objekter (som vi kan bruke til subjekter senere)?_
Her er subjektet en gitt læreplan (`d:MAT01-05`) og vi lister alle predikater med tilhørende objekter. Dette er faktisk alt innholdet i denne læreplanen.

Legg merke til predikatet `u:tittel`. Her listes tittelen på alle språk som denne læreplanen har tilgjengelig. Men hva om vi bare vil ha tittel? Vi gjør om predikatatet fra å være en variabel, til å være en konstant, `u:tittel`. Videre ønsker vi kun bokmålstittelen (@nob). For å få til det, må vi bruke filter:
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT * WHERE { 
d:MAT01-05 u:tittel ?o .
    FILTER(LANG(?o)="nob")  # Her er filteret som tvinger `?o` til kun å vise bokmål
}
```

> Her kan vi legge inn ei økt der vi ser nærmere på språk som ressurs i løsningen

> *En liten anekdote om prefiksene `d:` og `u:`*
> Vi kunne like gjerne skrevet `a:` og `b:`, men vær obs på at vi har bygget inn i repoet "v201906" at det skal være `d:` og `u:`, slik at når du starter å skrive d: eller u:, så vil du i GrpahDB se at disse automatisk kommer opp i PREFIX-delen i starten av spørringen.*

> *Anekdote 2 om `d:` og `u:`*
> *Hos oss i Grep er det slik at alle forekomster av typer ligger i `d:` (altså selve innholdet), mens alle typer og egenskaper (properties) ligger i `u:`. Mer om det senere...*


Til nå har vi sett at `d:MAT01-05` er subjekt, og `u:tittel` er predikat, og `?o` er objekt i spørringen. Av og til benevner vi også predikatene som properties, eller egenskaper f.eks ved å si at "tittel" er en property/egenskap for `d:MAT01-05`, der verdien (`?o`) er selve tittelen (på flere språk). Det handler om at "predikat" er rollen i syntaksen til trippelen, mens den har en funksjon som "property" i dataene. Verdien for dette subjektet er "Læreplan i matematikk 1.–10. trinn"@nob, og vi ser at verdien for `?o` i dette tilfellet er en *literal*. 

Men objektet kan også være andre ting som senere kan brukes som subjekt (altså et element med eget innhold).

Ta f.eks egenskapen `u:kompetansemaalsett` for læreplanen vi ser på nå:
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT * WHERE { 
    d:MAT01-05 u:tittel ?o ;
           u:kompetansemaalsett ?kms .
    FILTER(LANG(?o)="nob")
}
```

Her binder vi variabelen vi kaller `?kms` til det vi i dataene finner som verdier for egenskapen `u:kompetansemaalsett`, og får som resultat lista over alle kompetansemålsett som denne læreplanen har.

Så kan vi videre hente data fra hvert av kompetansmålsettene. Vi setter punktum for læreplanen som subjekt, og går videre og setter kompetansemålsettene på subjektplassen i neste triple, og henter deres tittel, og bygger ut filteret slik at vi kun får ut ønsket språk/målform her også. I dette tilfellet bytter vi til et fiktivt "språk" vi i Grep har kalt "default". Det betyr bare det språket som det angitte elementet er fastsatt på. Ber du alltid om nynorsk (@nno), kan du fort gå glipp av elementer som kanskje ikke er oversatt til nynorsk. "Default" gir alltid resultat.

> Her må vi smette inn med at det ikke er alle "literaler" som er språkversjonert. Skriv en spørring med `?s u:tilleggsopplysninger ?o` i WHERE-klausulen så ser du at tilleggsopplysninger for fagkoder er språkversjonert, men ikke det samme for læreplan.

```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT * WHERE { 
    d:MAT01-05 u:tittel ?o ;
           u:kompetansemaalsett ?kms .
    ?kms u:tittel ?kmsTittel .
    FILTER(
        (LANG(?o)="default")
        && (LANG(?kmsTittel)="default")
    )
}
ORDER BY ?kmsTittel
```

Her ser vi at av også har sortert etter `?kmsTittel` i håp om en god rekkefølge. Det får vi ikke, siden "10." sorterer før "2.". For noen typer elementer (hvilke kan vi spørre om senere) har vi lagt til en egenskap, `u:rekkefoegle`, nettopp for å bøte på slike problemer:
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT * WHERE { 
    d:MAT01-05 u:tittel ?o ;
           u:kompetansemaalsett ?kms .
    ?kms u:tittel ?kmsTittel ;
         u:rekkefoelge ?rekkefoegle .
    FILTER(
        (LANG(?o)="default")
        && (LANG(?kmsTittel)="default")
    )
}
ORDER BY ?rekkefoegle
```
(vi sorterer etter `?rekkefoegle`)

Så, hvilke typer elementer har egenskapen `u:rekkefoelge`?
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select DISTINCT ?type where { 
	?s a ?type ;
    u:rekkefoelge [].
}
```

Her har vi lagt inn flere funkjsoner vi ikke har vært innom:
- `?type` i SELECT-delen; vi vil kun ha `?type` med i resultatet (derfor ikke `*`)
- `select DISTINCT`: Vi vil kun ha distinkt bare én av hver type (vi vil ikke ha "type" med hver gang vi treffer på den gitte typen)
- `[]`= "Tomt array". Vi ønsker ikke å hente ut noe av objektet, bare markere objekt-plassen som et tomt array (eller bare markere objektet som fenomenet "denne mengden") siden vi kun er på jakt etter `?type`.


<br><br><br>

### Noen eksplorative spørringer mot Grep
VI tar noen steg tilbake, og prøver å kjøre noen spørringer for å for oversikt over hva vi kan hente fra Greps SPARQL-endepunkt.

Vi har allerede vært inne på dette med typer og egenskaper. Typer og egenskaper er hovedbestanddelene i en sk. [tripplestore](https://da.wikipedia.org/wiki/Triplestore)  (lager av tripler) som dette.

Enten **er** noe en type, som i `d:MAT01-05 a u:laereplan_lk20`, eller så **har** noe en egenkap med en gitt verdi, som i `d:MAT01-05 u:tittel "Læreplan i matematikk 1.–10. trinn"@default`.

Vi kan også spørre om hvilke typer som er tilgjengelige i databasen:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select DISTINCT ?type where { 
	?s a ?type .
}
ORDER BY ?type
```
Her ser vi at vi får (i skrivende stund) 51 treff. Hvis vi skroller til slutten av resultatlista, ser vi noen typer som ikke er i navnerommet til Grep (`http://psi.udir.no/ontologi/kl06/` eller `u:`), men navnerommene `rdf:`, `rdfs:` og `owl:`.

I Grep har vi laget en egen egenskap som gjør av vi ikke trenger å forholde oss til de eksterne navnerommene, men kan jobbe internt i Grep. Vi har opprettet `u:grep-type`. Da kan vi skrive om spørringen slik:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select DISTINCT ?type where { 
	?s u:grep-type ?type .
}
ORDER BY ?type
```
Da får vi (i skrivende stund) 44 treff.

Det er ikke like enkelt å vite hvilke av disse typene som er viktigst å kjenne til eller å ta utgangspunkt i. Noen av dem kan oppfattes som "containere" for større ting, som f.eks læreplan (`u:laereplan` og `u:laereplan_lk20`), andre er typer som egentlig bare brukes som egenskaper for de ande typene.

I [Grep-wiki, har vi derfor laget en illustrasjon](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Grafer-om-Grep) som viser de viktigste typene, og hvordan disse i grovt henger sammen. Den kan være fin å ha foran seg når du skal navigere rundt i Grep.<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/cea3a97a-a785-4933-a2dd-ac9c38ac8442)<nr>
Her ser du f.eks. at hvis vi setter `u:laereplan_lk20` i sentrum i det vi har kalt læreplan-grafen, så består læreplanen blant annet av kompetansaemålsett og kompetansemål, og at hvis du vil se hvilke fagkoder (`u:fagkode`) som er koblet til en læreplan, så ser vi at vi må gå via lærpelanens kompetansemålsett, og deretter kompetansemålsettets kobling til opplæringsfag (`u:opplaeringsfag`), som til slutt har en kobling til `u:fagkode`.

Å gå fra lærpelan til fagkode, vil resultere i en ganske stor vifte. En læreplan har flere kompetansemålsett, og hvert komtansemålsett kan ha kobling mot flere opplæringsfag, og til slutt – hvert opplæringsfag kan ha kobling mot flere fagkoder.

En slik øvelse krever tunga rett i munnen på flere måter. Det viktigste er kanskje det å holde styr på statusen på de tilkoblede elementene. Er det tilkoblede elementet gyldig (publisert/utgått), og finnes det gyldighetsinformasjon for selve koblingen (gyldig fra/til)? Dette blir en spørring vi få ta senere, steg for steg.

I mellomtiden kan vi fortsette å jobbe i læreplan-sfæren. Her er det mer å hente...

### Spørring: Hente kompetansemål, knyttet til kjerneelementer i en gitt læreplan
For eksempel kan vi liste opp læreplanens kompetansemål, sortert etter kompetansemålsett og kjerneelementer – med andre ord; hvilke kompetansemål er koblet til kjerneelemeter.

Det er dette området i modellen vi konsentrerer oss om nå, og vi tar bare med hvordan de ulike typene henger sammen:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/83af8eec-38c3-4eb1-92bf-4552fcefab51)<br>
*Denne modellen viser også hvilke egenskaper som blir brukt for å binde disse typene sammen*

Vi bruker `#` i spørringen for å forklare underveis
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select DISTINCT ?kmsTittel ?keTittel ?kmTittel  where { 
    # liste opp alle kompetansemål ved hjelp av "property path" (vi må innom kompetansemålsett)
    # Skråstreken: property path (som å kaste flyndre...)
    d:MAT01-05 u:kompetansemaalsett/u:kompetansemaal ?km .
    # Henter div informasjon fra kompetansemål (?km)
    ?km u:tittel ?kmTittel ;
        u:tilhoerer-kompetansemaalsett ?kms ;
        u:tilknyttede-kjerneelementer ?ke ;
        u:rekkefoelge ?kmR .
    # Henter div info fra kometansemålsett (?kms)
    ?kms u:rekkefoelge ?kmsR ;
         u:tittel ?kmsTittel .
    # Henter div info fra kjerneelementer (?ke)
    ?ke u:tittel ?keTittel ;
        u:rekkefoelge ?keR .
    # Samler opp alle titler og filtrerer kun default-språket 
    FILTER (
        (LANG(?kmTittel)="default") &&
        (LANG(?kmsTittel)="default") &&
        (LANG(?keTittel)="default")
    )
} 
# Her bruker vi rekkefølge-statementet til de ulike elementene til sortering
ORDER BY ?kmsR ?keR ?kmR
```

Den første linja i SELECT-delen er 
```SPARQL
	 d:MAT01-05 u:kompetansemaalsett/u:kompetansemaal ?km 
```
Subjektet er en forekomst av typen `u:laereplan_lk20`. Predikatet er en toleddet konstruksjon, kalt property path. Vi kunne også skrevet:
```SPARQL
	 d:MAT01-05 u:kompetansemaalsett ?kms .
     ?kms u:kompetansemaal ?km .
```
Vi bruker skråstreken som skilletegn mellom properties for å lage en sti, eller som vi pleier å si, det å [kaste flyndre i SPARQL](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/SPARQL-–-Noen-utvalgte-tips-og-triks#property-paths)<sup>(egen artikkel i QPARQL-wikien)</sup>. 
`u:kompetansemaalsett/u:kompetansemaal` betyr egentlig `u:kompetansemaalsett` sin `u:kompetansemaal`, og vi kan i prinsippet forsette å sprette bortover: `u:kompetansemaalsett/u:kompetansemaal/u:tittel` (som er tittelen til kompetansemål i dette kompetansemålsettet).

I de neste fire linjene i spørrignen, henter vi diverse ting fra kompetansemål. Men hvordan vet vi hva vi trenger? Vi kjenner ikke nødvendivis til
- u:tittel
- u:tilhoerer-kompetansemaalsett
- u:tilknyttede-kjerneelementer og
- u:rekkefoelge

I praksis, så lenge vi ikke kjenner til navnet på det vi skal ha i predikat-delen av trippelen, må vi kanskje slå dette opp. Slik kan du gjøre:

Start spørringen slik (og vi vil først finne veien fra kompetansemålsett til kompetansemål):

```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	 d:MAT01-05 ?p ?kms .
}
```
Vi skriver variabelen `?kms` på objekt-plassen, for det er kompetansemålsett vi ønsker å finne vien til.
Når du har kjørt denne spørringen, vil du se at vi nedover listen har noe som heter `u:kompetansemaalsett` på predikat-delen av triplene nedover. Vi skriver videre:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	 d:MAT01-05 u:kompetansemaalsett ?kms .
}
```
og får:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/51d95fc4-a255-4d7c-a3a0-c4f11dca4a14)<br>
Her får vi en liste over kompetansmålsett. Ctrl+ klikk på ett av kompetansemålsettene i lista, så får du opp en ny fane i nettleseren din der det kompetansemålsettet du klikket på er subjekt, og du får listet opp mulige predikater og objekter for dette elementet:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/de8262b4-10b3-4e21-9eb1-58ccb7a3d776)<br>
Nederst i dette utsnittet, ser du at predikatet u:kompetansemaal fører til ulike kompetansemål (de med "d:KM198" osv). Derfor kan vi lukke denne fanen, og gå tilbake til spørringen vår og skrive: `d:MAT01-05 u:kompetansemaalsett/u:kompetansemaal ?km` (og altså legge til variabelen ?km) slik at spørringen lister opp alle kompetansemål for hvert komtansemålsett i denne læreplanen.

Når du så Ctrl+klikker på ett av kompetansemålene, så gjør vi det samme i den fanen vi får opp, så vi ser
- u:tittel
- u:tilhoerer-kompetansemaalsett
- u:tilknyttede-kjerneelementer og
- u:rekkefoelge<br>
for kompetansemål og kan skrive:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select DISTINCT ?kmsTittel ?keTittel ?kmTittel  where { 
    d:MAT01-05 u:kompetansemaalsett/u:kompetansemaal ?km .
    ?km u:tittel ?kmTittel ;
        u:tilhoerer-kompetansemaalsett ?kms ;
        u:tilknyttede-kjerneelementer ?ke ;
        u:rekkefoelge ?kmR .
```
<img align="right" src="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/e66b4169-f853-478d-b6b6-09e7bd0c81d5">
...og slik fortsetter vi til vi har skrevet hele spørringen.

Denne metoden, kombinert med å ha den grafiske modellen foran seg, gjør at du relativt greit kan navigere rundt og få tak i den informasjonen du trenger. Øvelse gjør mester...

#### Øvelse: Forklaringer i MAT01-05
Lag en spørring som lister opp alle kompetansemålene som har "forklaring" i læreplanen `d:MAR01-05`

> *Tips:*
*Kompetansemål har en egenskap som heter `u:tilhoerer-laereplan`, så her kan det være greit å starte bakfra. Kompetansemål som har forklaring, har en egenskap som heter `u:forklaring`*

Se "fasit" nederst i artikkelen<br>


<!-- ![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/e66b4169-f853-478d-b6b6-09e7bd0c81d5)<br> -->


### Ny spørring: Blant alle LK20-planene, hvilke av dem er gyldige fra et gitt år?
En av egenskapene til `u:laereplan_lk20` (LK20) og `u:laereplan` (LK06) er `u:gyldig-fra`. Det angir hvilken dato læreplanen er gyldig fra, og verdien du får ut, er etter formen "2020-08-01T00:00:00".

Det er flere metoder vi kan se på her, og alle kan ha noe ved seg som det kan være verdt å tenke på.

La oss starte med den enkleste metoden:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	?s a u:laereplan_lk20 ;
	   u:gyldig-fra "2024-08-01T00:00:00" .
}
```
Vi får to treff:
- d:FMF01-03
- d:SYM03-01

> *Hvordan jeg fant ut hvordan jeg skulle skrive datoen (dato-formatet)?*
*Jeg slo opp en tilfeldig læreplan, og kopierte verdien for egenskapen `gyldig-fra`, så endret jeg bare årstallet.*

Vi kan også gjøre slik:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?s where {
	?s a u:laereplan_lk20 ;
       u:gyldig-fra ?gyldigFra .
    FILTER (regex(str(?gyldigFra), "2024", "i"))   
}
```
Nå får vi tre treff:
- d:FMF01-03
- d:SYM03-01
- d:BOR03-03 (som har `u:gyldig-fra "2024-04-01T00:00:00"`, altså i april. og ikke i august)

Her bruker vi "regex", eller "[Regular expressions](https://en.wikipedia.org/wiki/Regular_expression)" <sup>(Lenke til Wikipedia-artikkel)</sup>, som er et eget felt innen programmering generelt. Men vi kan forklare filteret, trinn for trinn:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/b66e49f7-7ac5-4d79-8fc6-7850d0f23ff5)<br>
Den grønne parentesen, viser at alt innenfor er etter reglene i regex.<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/30537da3-169a-4c99-9086-509c633cd8d7)<br>
Så går vi innover i parentes-strukturen; alt innenfor den grønne parentesen skal tvinges til å være "string" (datatype string, vi skal ikke se på strengen som datatypen dato eller årstall, men bare en streng). Denne parentesen består av tre ting; (?gyldigFra), strengen "2024" og flagget "i"). `"i"` betyr at vi ikke bryr oss om store eller små bokstaver i strengen `"2004"`. Ved å fjerne `, "i"`, så bryr vi oss om det.  I vår spørring er forresten strengen bare tall, så `"i"` har her ingen praktisk betydning.


En tredje metode er å bruke "større eller lik" (`>=`) i filteret slik:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?s where {
	?s a u:laereplan_lk20 ;
       u:gyldig-fra ?gyldigFra .
    FILTER (?gyldigFra >= "2024")   
}
```
I skrivende stund (31.05.24) er dette før vi får inn alle de modulstrukturerte læreplanene, så vi får de samme tre treffene som over.

For å filtrere bort de modulstrukturerte læreplanene, kan vi tvinge spørringen til kun å hente de "vanlige" læreplanene:
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?s where {
	?s a u:laereplan_lk20 ;
       u:gyldig-fra ?gyldigFra ;
       u:laereplanstruktur d:laereplanstruktur_1 .
    FILTER (?gyldigFra >= "2024")   
}
```
De modulstrukturerte lærpelanene har `u:laereplanstruktur d:laereplanstruktur_2`, de "vanlige" har `d:laereplanstruktur_1`.

Som jeg har nevnt tidligere, er verdien vi får fra `?gyldigFra` i databasen lagret som strenger. I vårt tilfelle, tilfredsstiller disse strengene formatet for datatypen `dateTime`, og da lan vi leke litt videre:

```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
select * where {
	?s a u:laereplan_lk20 ;
       u:gyldig-fra ?gyldigFra ;
       u:laereplanstruktur d:laereplanstruktur_1 .
    BIND (xsd:dateTime(?gyldigFra) AS ?dato)
    BIND (YEAR(xsd:dateTime(?gyldigFra)) AS ?year)
    FILTER (?year >= 2024)   
}
```
Vi får slike resultater:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/254efbfe-75be-4562-aeb9-ab2c62ffc055)<br>
Og her kan vi se hvilken datatype vi får ut i resultatet med <sup>^xsd:dateTime</sup> og <sup>^xsd:integer</sup> nedover i tabellen. Merk at hvis vi nå filtrerer etter `?year` så kan vi ikke lenger behandle verdiene som datatypen "string", men "integer". Det betyr av vi nå må skrive `<= 2024`, der 2024 er uten anførselstegn. Det å skrive noe i anførselstegn i et filter, er et signal om at det vi skriver er av datatypen `sting` (altså en tekststreng som kan bestå av både bokstaver og tall).

Linjen `BIND (YEAR(xsd:dateTime(?gyldigFra)) AS ?year)` betyr at vi ved hjelp av `xsd:dateTime`, omformer strengen til å bli av datatypen `dateTime`, og videre `YEAR`, at vi kun vil ha ut årstallet fra denne datoen. Det å kun få ut årstallet kunne vi ikke gjort uten å først gjøre om hele strengen til datatypen `dateTime`.

Hvis vi ikke vil gjøre om til dato, kan vi manipulere strengen ved å hente ut kun årstallet slik (og da jobber vi med datoen som en "streng"):
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where {
	?s a u:laereplan_lk20 ;
       u:gyldig-fra ?gyldigFra ;
       u:laereplanstruktur d:laereplanstruktur_1 .
     BIND(SUBSTR(STR(?gyldigFra), 1, 4) AS ?year)
    FILTER (?year >= "2024")   
}
```
...der BIND-linja betyr at vi henter ut kun de fire første tegnene i strengen (fra den 1. posisjonen og 4 tegn lang).

Bare for å teste:
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where {
	?s a u:laereplan_lk20 ;
       u:gyldig-fra ?gyldigFra ;
       u:laereplanstruktur d:laereplanstruktur_1 .
     BIND(SUBSTR(STR(?gyldigFra), 6, 5) AS ?year)
#    FILTER (?year >= "2024")   
} LIMIT 1
```
Vi kommenterer bort filteret (ved å starte linjen med `#`), ellers får vi 0 treff, og legger i tillegg på en limit for å gjøre spørringen kjapp (vi trenger bare ett treff for å få et bevis på at det vi gjør er riktig).
Resultat: Vi får "08-01" fra den hele strengen "2021-08-01T00:00:00"



### Ny spørring: Læreplaner for et programområde
Vi tar utgangspunkt i et gitt programområde, og ønsker å få listet opp læreplaner (inkl. tittel) som gjelder for programområdet

Målet er å gjenskape lista over læreplaner udir.no viser for [Anleggsgartner vg2](https://www.udir.no/kl06/BAANG2----). Koden for programområdet er "BAANG2----". URI: `d:BAANG2----`.

> Forkortelser:
>- LP = Læreplan
>- OF = Opplæringsfag
>- PO = Programområde

Hvis vi ser på modellen, kan det virke som at vi kan illustrere sammenhengene slik, og legg spesielt merke til pilenes retning:
`LP <-- OF --> PO`
Vi ser at opplæringsfag er i midten, og har piler hver vei mor hhv læreplan og programområde.

La oss undersøke litt først, og her ser vi ytterligere et eksempel på det vi kan kalle en eksplorativ spørring:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?laereplanreferanse ?programomraadereferanse
WHERE {
    ?s a u:opplaeringsfag ;
       ?laereplanreferanse ?lp ;
       ?programomraadereferanse ?po .
    ?lp a u:laereplan_lk20 .
    ?po a u:programomraade .
}
```
Forklaring:
La oss starte nederst:
- `?po a u:programomraade`: Vi sier at ?po er forekomster av typen `u:programpmraade`
- `?lp a u:laereplan`: Vi sier at `?lp` er forekomster av typen `u:laereplan_lk20`
Så den øverste delen:
- `?s a u:opplaeringsfag ;` Vi sier at `?s`  er forekomster av typen `u:opplaeringsfag`, og semikolonet at vi spør videre på `?s` fram til neste punktum.
- `?laereplanreferanse ?lp`: Vi lager en variabel `?laereplanreferanse`, for for vi ønsker å finne ut av hvordan det predikatet ser ut som fører oss til `?lp`, som vi allerede har definert som læreplaner.
- Vi gjør det samme, bare for programområder.

Resultat:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/086d6196-aba0-4b13-a447-d9c7c454026d)<br>
Da har vi predikatene vi trenger for å binde opplæringsfag med læreplan og programområde.

Så tilbake til oppgaven; vi vil ha læreplaner for et gitt programområde. Vi gjentar modellen her, og vi ser nøyere på pilenes retning:
`LP <-- OF --> PO`
Vi ser at det ikke er noen pil fra programområde til opplæringsfag. Da har vi to muligheter.

1: Vi tar utgangspunkt i opplæringsfag, og bruker programområdet vårt som konstant:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT *
WHERE {
    ?of a u:opplaeringsfag ;
        u:programomraader-referanse d:BAANG2----
}
```
Vi får 24 treff.

En annen metode, er å spørre baklengs:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT *
WHERE {
    d:BAANG2---- ^u:programomraader-referanse ?of
}
```
Dette er altså en reversert spørring. Det vi egentlig sier er at vi har et subjekt på venstre side som er et gitt programområde, men så har vi en variabel på høyre side, `?of` (opplæringsfag). Det vi er på jakt etter er opplæringsfag som har `d:BAANG2----` som programområde-referanse. Den riktige veien å spørre, ville vanligvis vært `?of u:programomraader-referanse d:BAANG2----`.

Disse to spørringene er i prinsippet helt like. Jeg foretrekker å bruke den første, siden vi vet at vi vil ha mer info fra opplæringsfaget enn programområdet.
Vi henter videre de tilknyttede læreplanene:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT *
WHERE {
    ?of a u:opplaeringsfag ;
        u:programomraader-referanse d:BAANG2---- ;
        u:laereplan-referanse ?lp
}
```
Nå får vi 28 treff, så allerede nå ser vi at det ikke nødvendigvis er et én til én forhold mellom opplæringsfag og læreplan, men det kommer vi tilbake til (hint: vi har koblinger til læreplaner som er utgått).

For å lettere lese hva vi har å gjøre med, sper vi på med titler på de ulike elementene, status(publisert) og sortering:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>
SELECT ?of ?ofTittel ?lp ?lpTittel
WHERE {
    ?of a u:opplaeringsfag ;
        u:programomraader-referanse d:BAANG2---- ;
        u:laereplan-referanse ?lp ;
        u:tittel ?ofTittel .
    ?lp u:tittel ?lpTittel ;
        u:status st:publisert .
    FILTER(
        (LANG(?ofTittel)="default") &&
        (LANG(?lpTittel)="default")
    )
} ORDER BY ?of ?lp
```
Her henter vi altså kun de læreplanene som er publisert, og har redusert antall treff så vi nå har 22. Lista på udir.no er på 16, så vi har fortsatt ting å ta hensyn til.

Siden vi har sortert på først opplæringsfag, så læreplan, er det lett å se i resultatsettet at vi har flere tilfeller av læreplaner som har flere opplæringsfag-koblinger. Øverst i resultatet ser vi at læreplanen ANG02-01 har koblinger til både ANG2Z01 og ANG2Z02. Det er fordi læreplanens kobling til opplæringsfag egentlig skjer via kompetansemålsett. I dette tilfellet har vi følgende kompetansemålsett for denne læreplanen:
- rammebetingelser for anleggsgartnerarbeid
- anleggsgartnerarbeid

Men det er ikke farlig – oppgaven vå var å finne læreplaner, og ikke opplæringsfag. Derfor kan vi fjerne `?of ?ofTittel` fra SELECT-delen av spørringen:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>
SELECT ?lp ?lpTittel
WHERE {
    ?of a u:opplaeringsfag ;
        u:programomraader-referanse d:BAANG2---- ;
        u:laereplan-referanse ?lp ;
        u:tittel ?ofTittel .
    ?lp u:tittel ?lpTittel ;
        u:status st:publisert .
    FILTER(
        (LANG(?ofTittel)="default") &&
        (LANG(?lpTittel)="default")
    )
} ORDER BY ?of ?lp
```
Men vi får fortsatt 22 treff, og vi ser at læreplanen ANG02-01 fortsatt gjentas to ganger. Det er her vi ser betydningen av `SELECT DISTINCT`. SPARQL vet ikke at vi ikke skal vise alle tripler som tilfredsstiller det vi har definert i spørringen. Men ved å legge til `DISTINCT` etter `SELECT`, vil SPARQL kun returnere treff én av hver av det vi har skrevet etter `SELECT DISTINCT`:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>
SELECT DISTINCT ?lp ?lpTittel
WHERE {
    ?of a u:opplaeringsfag ;
        u:programomraader-referanse d:BAANG2---- ;
        u:laereplan-referanse ?lp ;
        u:tittel ?ofTittel .
    ?lp u:tittel ?lpTittel ;
        u:status st:publisert .
    FILTER(
        (LANG(?ofTittel)="default") &&
        (LANG(?lpTittel)="default")
    )
} ORDER BY ?of ?lp
```
Vi får nå 16 treff, likt den lista vi har fra udir.no.

**OBS:**
Med en gang vi jobber med programområder (og utdanningsprogram), må vi ofte ta hensyn til når tilbudet er gyldig. Da holder det ikke å bare bruke gyldig-fra/gyldig-til i diverse elementer, men vi må se på egenskapen "første-semester" og "siste semester" i utdanningsprogrammet og programområdet. Noen ganger må vi også se på gyldighetsinformasjon på koblinger mellom enkelte elementer.<!-- I de neste spørringene er dette viktige bestanddeler (og med det, "upper vi gamet" noen hakk i flere av tilfellene).-->


## Fasit for øvelser
#### Forklaringer i MAT01-05
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT *
WHERE {
    ?s a u:kompetansemaal_lk20 ;
       u:tilhoerer-laereplan d:MAT01-05 ;
       u:tittel ?tittel ;
       u:forklaring ?forklaring .
   FILTER (LANG(?tittel)="default")
}
```
Vi tar det, linje for linje i WHERE-delen:
1. Først lister vi opp alle kompetansemål
2. Så begrenser vi det til alle kompetansemål som tilhører MAT01-05
3. Deretter får vi fram tittelen til kompetansemålet
4. Til slutt spør vi etter forklaringen for dette kompetansemålet.
5. Vi filtrerer titttelen, så vi kun får kompetansemålets titte på default-språket (som i dette tilfellet er på nynorsk (@nno))

"Just for the smell of it": Hva med med samme for kjerneelementer i den samme læreplanen?
- vi bare bytter objektet i første linje med `u:kjerneelement_lk20`

##### Anekdote (en ikke så rent liten heller...): 
Da jeg lagde denne oppgaven, ble jeg litt nysgjerring på hvorfor jeg kun får ut tre språk, eller i prinsippet to, for forklaringene; nynorsk og engelsk.  Jeg synes å huske at læreplanen er oversatt til langt flere språk.
Vi spør derfor:
```
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT *
WHERE {
    d:MAT01-05 u:tilgjengelige-spraak ?spraak
}
```
Jo, tilgjengelige språk for denne læreplanen er
- @nob
- @eng
- @nno
- @sme (nordsamisk)
- @sma (sørsamisk)
Med andre ord – forklaringene i denne læreplanen er ikke oversatt til annet enn engelsk. Det betyr at de som kjører spørringen i oppgaven, og ber om bokmål eller ett av de samiske språkene, vil ikke få forklaringene - det blir et tomt resultat. Vi kan selvsagt gå rundt det og lage IF-setninger som sørger for at vi får default-språket om vi ikke får treff på valgt språk, men det er en helt annen øvelse.

**En helt annen øvelse:**
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT *
WHERE {
    ?s a u:kompetansemaal_lk20 ;
       u:tilhoerer-laereplan d:MAT01-05 ;
       u:tittel ?tittel .

    FILTER (LANG(?tittel) = "default")

    OPTIONAL {
        ?s u:forklaring ?forklaring_nob .
        FILTER (LANG(?forklaring_nob) = "nob")
    }
    OPTIONAL {
        ?s u:forklaring ?forklaring_default .
        FILTER (LANG(?forklaring_default) = "default")
    }

    BIND(COALESCE(?forklaring_nob, ?forklaring_default) AS ?forklaring)
    
    FILTER(BOUND(?forklaring))
}
```
Som gir:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/60237bc8-b9ef-4a73-afc0-3c7d521972d7)<br>
<sup>_høyreklikk på bildet, og velg "Åpne bildet i ny fane" for å se en større versjon._</sup><br>
Her ser vi at vi ikke får treff på `?forklaring_nob`, fallback-språket "default" i `forklaring_default` får vi selvsagt treff på, og på grunn av `BIND(COALELSE(...` får vi treff på `forklaring`, og her ser vi <sup>@default</sup> etter strengen. Hadde forklaringen vært oversatt på bokmål, hadde vi sett <sup>@nob</sup>.
Prøv å bytt filteret til å vise engelsk forklaring slik: `FILTER (LANG(?forklaring_nob) = "eng")`, så ser vi at `forklaring` i resultatet har <sup>@eng</sup>.

For et "pent" resultat, skriver vi 
```SPARQL
SELECT ?s ?tittel ?forklaring
```
oppe i select-delen i stedet for bare `*`.

