> Denne siden er under utvikling <br>

Den beste måten å bruke denne siden på, er å selv teste spørringene nedenfor i SPARQL-løsningen vår. Gå til https://sparql-beta-data.udir.no/sparql og kjør spørringene der, så ser du resultatene. Da er det også lettere å følge og forstå forklaringene. På siden [Hvordan-bruke-Greps-SPARQL-tjeneste#graphdb-workbench-for-mennesker](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#graphdb-workbench-for-mennesker) kan du sette deg inn i hvordan du kommer i gang.

### Innhold:
- [Det mest grunnleggende](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/SPARQL-%E2%80%93-Noen-utvalgte-tips-og-triks#det-mest-grunnleggende)
- [Sorteringskode for læreplan-uavhengig-av-revisjon](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/SPARQL-%E2%80%93-Noen-utvalgte-tips-og-triks#sorteringskode-for-l%C3%A6repelan-uavhengig-av-revisjon)

## Det mest grunnleggende
Hvis du kjenner til spørrespråk for vanlige relasjonsdatabaser, for eksempel SQL, vet du at alt handler om tabeller og innholdet i dem. En enkel måte å forklare et SPARQL-endepunkt på, er å se på det som en database med én enste stor tabell med tre kolonner som hver har en semantisk funksjon – henholdsvis subjekt, predikat og objekt. Med disse tre kolonnene kan du i prinsippet huse en hvilken som helst database.

Illustrasjon:
For eksempel kan uttrykket "Jeg (med denne ID-en) heter Are", kan uttrykkes slik:<br>
| \<https://www.eksempel.no/personnummer/14046512345<nocode>></nocode> | \<http://xmlns.com/foaf/0.1/name<nocode>></nocode> | "Are" |

Det er tungvint å skrive disse URLene hele tiden, derfor vil du se at vi i starten av spørringene bruker prefix. Uttrykket over skrives da slik:

PREFIX pnr:  \<https://www.eksempel.no/personnummer/<nocode>></nocode> <br>
PREFIX foaf: \<http://xmlns.com/foaf/0.1/<nocode>></nocode> <br>
| [pnr:14046512345](https://www.eksempel.no/personnummer/14046512345) | [foaf:name](http://xmlns.com/foaf/0.1/name) | "Are |

> SPARQL står for  "Simple Protocol and RDF (Resource Description Framework) Query Language", og akronymet "RDF" i akronymet står for "Resource Description Framework".<br>

Den mest grunnleggende spørringen du kan skrive, er:<a name="#q1"> </a>
```sparql
select * where { 
	?s ?p ?o .
} limit 500 
```

Her er både subjektet, predikatet og objektet variabler (variabler starter alltid med "?"), og spørringen vil da returnere med alt som er i databasen. Derfor har jeg lagt til ```limit 500``` for å begrense resultatet til 500.<br>

<a href="#q1">1</a><br>
Oppslag på et element:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:NOR01-06 ?p ?o .
}
```
Her kjenner vi koden til et element, ```http://psi.udir.no/kl06/NOR01-06``` som vi ved hjelp av prefixet ```d:``` forkorter til ```d:NOR01-06```.<br>```?p``` og ```?o``` gir oss hhv propertiene/egenskapene (?p), og egenskapenes verdier (?o).

Hvis du ikke kjenner noen læreplankode, kan du søke dem opp ved for eksempel å skrive
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	?laereplan rdf:type u:laereplan_lk20 .
}
```
Her er variabelen på subjekt-plassen, og vi kjenner verdiene for predikatet og objektet. Denne spørringen gir en liste over alle læreplaner av LK20-typen.

Vi kan også la både subjekt og objekt være variabler, mens vi angir objektet, f.eks slik:
```sparql
select * where { 
	?s ?p "Læreplan i norsk"@nob .
}
```
Da får vi en liste over alle læreplaner som har strengen "Læreplan i Norsk". (```"@nob``` angir språk – i dette tilfellet bokmål). Og i resultatet ser vi at denne strengen på objektplassen er verdien for predikatet ```u:tittel```, mens subjektet lister opp læreplaner som har nøyaktig denne tittelen. 

Objektet kan være alle mulige datatyper, som string, dato, IRI, integer, boolian osv. I det neste eksempelet er objektet en IRI:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	d:NOR01-06 u:grep-type ?o .
}
```
"NOR01-06" er altså en læreplan av LK20-typen. ```u:grep-type``` er en egenskap for alle elementer for å angi hvilken typen/klasse de er i Greps datamodell. Hvis du vil liste alle grep-typene, kan du skrive:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?type where { 
    [] u:grep-type ?type
}
```
Her ser du vi har skrevet ```distinct``` i select-delen av spørringen, og i tillegg ber vi om at bare ``?type`` skal vises i resultatet. Distinct, fordi vi ikke vil ha alle elementer som er av de ulike typene, men kun de ulike typene én gang hver (distinkt).


<br><br><br><br>[Todo: skrive litt mer om det mest grunnleggende før litt mer matnyttige tips fra Grep]<br><br><br><br>


## Sorteringskode for lærepelan, uavhengig av revisjon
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

Men problemet er at LK20-læreplanene har en ekstra posisjon etter bokstavdelen av koden (i dette tilfelle "NOR"), derfor vil den siste i rekken (NOR01-06) være den første i sorteringen.

Løsningen kan være å kombinere funksjonene ```BIND```, ```BIND(IF``` og konkatinering ```CONCAT```

For eksempel slik:
```sparql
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
1. I den første linja etter SELECT-linja spør vi etter verdien for egenskapen 'u:laereplan-referanse' i arrayet (```[]```) av 'opplaeringsfag'. Disse verdiene blir da bundet til variabelen ?lp.<br>Siden 'opplaeringsfag' kan finne på å referere til både LK06- og LK20-planer, er dette en bra metode for å hente ut alle læreplaner, uavhengig av om de er av LK06- eller LK20-typen.
2. De neste tre linjene henter vi ut ```?kode```, ```?tittel``` og ```?grep-type``` (den siste for å kunne skille på LK06 og LK20 nedenfor)
3. ```BIND(SUBSTR(?kode, 1, 3 ) as ?grunnkode )``` Her henter vi ut de tre første tegnene i læreplankoden og kaller dem ```?grunnkode```.
4. Den første linja under ```BIND(IF```: Hvis læreplanens 'grep-type' er 'u:laereplan_lk20', henter vi ut ```?kode```, men:
5. Hvis læreplanen ikke er av LK20-typen i linja over, konkatinerer vi slik av vi får ?grunnkode + "0", etterfulgt av resten av koden (?kode) slik at for eksempel "NOR1-01" blir til "NOR01-01", og dermed får den samme formen som LK-20-planen "NOR01-06".
6. Resultatet av IF-setningen bindes til ?sorteringskode, og denne kan vi bruke i siste linja i spørringen: ```ORDER BY ?sorteringskode```

