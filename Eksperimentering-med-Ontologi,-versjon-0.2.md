> Denne siden er en del av [[Ontologi for Grep]]


# Ny tilnærming: Typer (owl) med stor forbokstav
Den første delen av artikkelen bygger på en ontologi der URI-endelser for typer/Classes er med liten forbokstav. Fila kan lastes ned og implementeres i en egen løsning, og er midlertidig tilgjengelig [her](https://sparql-beta-data.udir.no/sparql) (velg repoet "OntologiLowercase").

## Bakgrunn
Tidligere har URI for klasser (det som i en ontologi ville vært ```owl:Class```) og egenskaper (det som i en ontologi ville vært ```owl:ObjectProperty```) eksistert i samme navnerom. Dette har skapt problemer, spesielt når typer/klasser deler navn med properties, som fører til homonymi i URIene.

Eksempel:<br>
- Typen (```owl:Class```) "Kompetansemålsett": ```http://psi.udir.no/ontologi/kl06/kompetansemaalsett```
- Egenskapen (```owl:ObjectProperty```) "kompetansemålsett": ```http://psi.udir.no/ontologi/kl06/kompetansemaalsett``` (samme URI)<br>

Dette fører til forvirring når man søker etter klasser og også får properties med samme URI.


En SPARQL-motor (som GraphDB og Virtuoso) som skal importere dette til et SPARQL-endepunkt vil også ha problemer, særlig når vi putter på egenskaper som ```rdfs:label``` og ```rdfs:comment``` på de homonyme egenskapene. I endepunktet "v201906" finnes det ikke noen egne egenskaper for egenskapene, og forvirringen unngås. Problemene starter når vi får en ontologi, der selve meningen er å putte på egenskaper på bl.a. egenskapene.

Spørring:<br>
```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT * WHERE { 
  ?s a owl:Class ;
     rdfs:label ?label .
  FILTER (LANG(?label)="nb")
} ORDER BY ?s
```
Utsnitt av retur:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/8f13a7f0-b6f8-4ee5-8695-fde5d7ac389f)<br>

Denne spørringen gir flere treff enn forventet på grunn av URI-konflikter (teknisk sett får vi tripler som ikke er skrevet noe sted).

## URIer og Navnerom
> _Første versjon av Grep (2005/2006) var basert på [Emnekart](https://no.wikipedia.org/wiki/Emnekart). I 2015 gikk vi over til et REST-basert API, men tilbyr RDF/SPARQL i tillegg (Emnekart og RDF ligger begge i skuffen "Semantisk teknologi"). En vanlig praksis helt fra starten i denne typen teknologi var å bruke menneskelesbare URIer, f.eks. http://psi.udir.no/ontologi/kl06/kompetansemaalsett, og ikke kryptiske strenger. Dette har med tiden endret seg. Vi i Grep bærer med oss denne arven på godt og vondt._

### Problemet med homonymi
I en OWL-ontologi kan ikke egenskaper og typer ha samme URI. I Grep har vi flere sammenfall mellom ```owl:Class``` og ```owl:ObjectProperty``` (subclass av ```rdf:Property``` sammen med ```owl:DatatypeProperty```.

Eksempel:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	u:kompetansemaalsett ?property ?objekt
}
```
Som gir:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/23116fd9-2aa6-49a4-887c-4619af620113)<br>
Resultatet blir f.eks. at samme URI gir to sett med `rdfs:label` og `rdfs:comment`, ett for hver av type og egenskap.

> **Ordforklaring, "OWL":**<br>
> _Web Ontology Language (OWL) er et standardisert språk utviklet av World Wide Web Consortium (W3C) for å definere og dele ontologier på nettet. OWL brukes til å representere rike og komplekse kunnskapsstrukturer med klare semantiske forhold mellom begreper. Det gir verktøy for å beskrive klasser, egenskaper og relasjoner i en domenespesifikk ontologi, noe som støtter avansert inferens og dataintegrasjon på tvers av systemer og applikasjoner._

## Mulige løsninger
En løsning må føre til at URIer for typer og egenskaper skiller lag på en eller annen måte. Nedenfor lister vi opp tre mulige løsninger (listen er ikke uttømmende, og forslag mottas med takk).
### Separat Navnerom (med sti for hhv typer og egenskaper):
- Type: http://owl.udir.no/ontologi/kl06/classes/opplaeringsfag
- Egenskap: http://owl.udir.no/ontologi/kl06/properties/opplaeringsfag

### Stor forbokstav for Typer:
- Type: http://psi.udir.no/ontologi/kl06/Opplaeringsfag
- Egenskap: http://psi.udir.no/ontologi/kl06/opplaeringsfag

### Omnavning av egenskaper:
- Egenskap:  
  - http://psi.udir.no/ontologi/kl06/har-opplaeringsfag
  - http://psi.udir.no/ontologi/kl06/er-dokumenttype

## Test av ontologi med stor forbokstav
Vi har testet to repositorier i Beta-miljøet:
- OntologiUppercase: Inneholder kun OWL-ontologi med stor forbokstav.
- OntologiUpperMedV201906: Inneholder OWL-ontologien sammen med dataene (v201906, pr. 2024.05.27).<br>
Begge disse er å finne i [Beta-miljøet](https://sparql-beta-data.udir.no/). 

I disse ontologiene, har vi beholdt navnerommet http://psi.udir.no/ontologi/kl06/, men `owl:Class` har stor forbokstav.

For spesielt interesserte, se [eksempelspørringer](#sp%C3%B8rringer-i-ontologi-med-stor-forbokstav) mot disse ontologiene nederst på siden.

## Konklusjon
For å implementere ontologi i produksnonsmiøjøet må vi skrive om type-URIer til å ha stor forbokstav. Det kan vi ikke uten å bryte v201906-kontrakten. Vi holder derfor ontologien i Beta-miljøet i testøyemed.

Som en del av konklusjonen, drister vi oss til å liste opp noen punkter som handler om nytten av å ha en ontologi:
### Nytten av å ha en ontologi
- Oppslag av typer og egenskaper: Gir mulighet for å lese definisjoner (forstå dataene).
- Identifisering av mulige egenskaper for en gitt type: Bidrar til klarhet og konsistens i dataene.
- Mulighet for semantisk interoperabilitet med andre ontologier ("[Linked Open Data](https://en.wikipedia.org/wiki/Linked_data)", hilsen oppfinneren av www, Tim Berners-Lee 😉)



<br><br><br><br>
Har du forslag til og tips rundt dette, ikke nøl med å [ta kontakt](Ta-kontakt-med-oss).


-----
<br><br><br><br>

# For spesielt interesserte
Følgende egenskaper er homonyme med typer i Grep:<br>
- dokumenttype
- fagkategori
- fagtype
- kompetansemaalsett
- oppgave
- opplaeringsfag
- opplaeringsnivaa
- programfag
- sensur
- sluttkompetanse
- spraaknivaa
- status


## Spørringer i ontologi med stor forbokstav
### OntologiUppercase
I et repo i GrpahDB der innholdet kun er en OWL-ontologi, og alle owl-Class har stor forbokstav som i URIen http://psi.udir.no/ontologi/kl06/Opplaeringsfag, slipper vi forvirringen med typer og klasser som har like URIer. Med dette som en regel, vil brukeren også venne seg til at en URI i ontologi-navnerommet med stor forbokstav alltid er en owl:Class.

I repoet OntologiUppercase i [Beta-miljøet](https://sparql-beta-data.udir.no/sparql/) har vi gjort dette, og vi har mulighet til å teste hvordan dette vil fungere i praksis. Husk at dette repoet ikke har forekomster av typer (det vi kan kalle data). Det betyr at f.eks. ```d:NOR01-06``` fortsatt har predikatet ```u:grep-type``` (eller ```rdf:type``` eller ```a```), med objektet ```u:laereplan_lk20``` og ikke ```u:Laereplan_lk20```.
Følgende spørring viser at vi kan kan hente fram hhv. ```u:opplaeringsfag``` og ```u:Opplaeringsfag``` uten at de er blandet i hver spørring:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT * where { 
u:opplaeringsfag ?p ?o
}
```
Her ser vi at ```u:opplaeringsfag``` er ```rdf:type``` ```owl:ObjectProperty```. 

Tilsvarende for ```u:Opplaeringsfag```:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT * where { 
u:Opplaeringsfag ?p ?o
}
```
Her ser vi at ```u:Opplaeringsfag``` er ```rdf:type``` ```owl:Class```.



<br><br><br>
### OntologiUpperMedV201906
I repoet OntologiUpperMedV201906 ligger både ontologien (der owl:Class er skrevet med stor forbokstav) og dataene. Skulle et slukt repo være "fullkommet, burde også trippelen som definerer opplæringsfaget 'ADI2Z01' vært skrevet slik: ```ADI2Z01 rdf:type u:Opplaeringsfag```, men det blir som vi har vært inne på, å bryte med kontrakten (v201906). Derfor har vi bare importert dataene slik de er i Produksjonsmiljøet. Her er 'ADI2Z01' skrevet slik: ```ADI2Z01 rdf:type u:Opplaeringsfag```

I spørringen nedenfor "trikser" vi litt for å omgå dette. Vi skriver om ```u:opplaeringsfag" til ```u:Opplaeringsfag``` ved hjelp av ```BIND```:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?s ?tittel ?grepType ?owlClass ?rdfsLabel ?rdfsComment WHERE {
  ?s a u:opplaeringsfag;
     u:tittel ?tittel ;
     u:grep-type ?grepType .

  # Binder slik at vi henter u:en_gitt_kode og transformerer den til u:En_gitt_kode med uppercase. 
  # Fra ?grepType til ?owlClass
  # Krav: Den transformerte verdien skal fortsatt være en IRI
  BIND(
    IRI(CONCAT(
      "http://psi.udir.no/ontologi/kl06/",
      UCASE(SUBSTR(STRAFTER(STR(?grepType), "http://psi.udir.no/ontologi/kl06/"), 1, 1)),
      SUBSTR(STRAFTER(STR(?grepType), "http://psi.udir.no/ontologi/kl06/"), 2)
    )) AS ?owlClass
  )

  # Vi kan fortsatt bruke (hente ting fra) ?owlClass - i dette tilfellet ?rdfsLabel og rdfs:comment
  ?owlClass rdfs:label ?rdfsLabel ;
            rdfs:comment ?rdfsComment .
  FILTER (
    (LANG(?rdfsLabel) = "nb")
    && (LANG(?rdfsComment) = "nb")
    && (LANG(?tittel) = "nob")
  )
}
ORDER BY ?tittel
LIMIT 10
```
Klipp fra returen:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/e557f1ea-2ae8-463f-8517-06f6ac7666b0)<br>
Her ser vi at både AKT2Z05 og AKT2Z02 (hentet fra dataene) er forekomster av typen Opplæringsfag (hentet fra ontologien)


