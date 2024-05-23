

## Ny tilnærming: Typer (owl:Class) med stor forbokstav
Vår policy i dette eksperimentet har så langt vært at URI for owl:Class, owl:DatatypeProperty og owl:ObjectProperty har levd i samme navnerom. Det viser seg å skape en del trøbbel i graf-sammenheng, særlig når vi får typer/klasser som deler navn (og dermed også URI) med properties.<br>
**Eksempel:**<br>
- **Typen (owl:Class) "Kompetansemålsett":** http://psi.udir.no/ontologi/kl06/kompetansemaalsett
- **Egenskapen (i dette tilfellet owl:ObjectProperty) "kompetansemålsett": http://psi.udir.no/ontologi/kl06/kompetansemaalsett

Disse har altså samme URI. Det går fint å bare søke opp distinkt alle ```?s a owl:Class```. Da får vi de 44 typene som vi p.t. har. Men – hvis vi også vil ta med rdfs:label og rdfs:comment, så drar vi også med oss ?s som er ```?s a owl:ObjectProperty``` der ?s også deler URI med ```?s a owl:Class```. I skrivende stund får vi nå 56 treff.

**Spørringen:**<br>
```SPARQL
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
select distinct * where { 
	?s a owl:Class ;
       rdfs:label ?label .
    FILTER (LANG(?label)="nb")
    FILTER (LANG(?label)="nb")
} ORDER BY ?s
```
Utsnitt av retur:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/8f13a7f0-b6f8-4ee5-8695-fde5d7ac389f)<br>
Da får vi noen ekstra oppføringer som den som er rammet inn i rødt. Årsaken er at hvis du legger inn mange grafer/tripler der u:kompetansemaalsett er subjekt, så vil alle kombinasjoner av property-objekt-par også være sanne for subjektet u:kompetansemaalsett. Vi kan vise dette eksplisitt ved følgende spørring:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	u:kompetansemaalsett ?property ?objekt
}
```
Som gir:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/be09a8c7-b946-4613-851a-0006e1773ca1)<br>
Det første vi ser, er at u:kompetansemaalsett er både av typen owl:Class og owl:ObjectProperty. Så om vi enten ber om u:kompetansemaalsett som klasse eller property, så er alt annet under i tabellen sant. Det er u:kompetansemaalsett som er subjekt i spørringen, og alt i tabellen handler om dette ene subjektet.


Vi skriver mer om en mulig løsning nedenfor, men først litt om URIer. 

## Litt om URIer og navnerom
Vår løsning har menneskelesbare URIer, og har levd godt med det til nå. Vi skriver http://psi.udir.no/ontologi/kl06/kompetansemaalsett og ikke f.eks http://psi.udir.no/ontologi/kl06/3c1d0b79-bbf7-49c6-bd15-18eeac7ddd52. Så har det med tiden blitt slik at vi har fått en rekke properties som heter det samme som typen. Etter vår policy til nå, og uten en ontologi, så har ikke dette vært noe praktisk problem. I daglig bruk er det ikke typen/klassen som er subjektet eller objektet i spørringen, men forekomstene av typen. To eksempler på URI for forekomst av kompetansemålsett:
- http://psi.udir.no/kl06/KMS354 (type: u:kompetansemaalsett)
- http://psi.udir.no/kl06/KV370 (type: u:kompetansemaalsett_lk20)

Legg merke til at forekomstene av de ulike typene ligger i navnerommet<br>
http://psi.udir.no/kl06/,<br> 
mens navnerommet for typer og egenskaper er <br>
http://psi.udir.no/ontologi/kl06/

Siden meningen med URIer er at de skal være globalt unike identifikatorer, så kan vi ikke lage statements der én og samme URI både er en owl:Class og owl:ObjectProperty samtidig. 

Properties er todelt i OWL; vi har owl:DatatypePropery og owl:ObjectProperty.<br>
- owl:DataTypeProperty holder på egenskaper der "range" er datatyper; litteraler, boolske verdier, tall, datoer osv
- owlObjectProperty holder på egenskaper der "range" er referanse til ett eller flere andre objekter (f.eks i egen løsning)

Vi er ikke redd for at vi får like URIer mellom de to property-typene, men som sagt har vi flere (p.t. 12) mellom owl:ObjectProperty og owl:Class. Dette gjelder følgende:<br>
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

Det er ingen typer som sammenfaller med owl:DataTypeProperty.

## Noen mulige veier videre mot en løsning
Som vi har sett, er det ved navnerommene og utformingen av URIer som skoen trykker.

Siden vi offisielt p.t. ikke har noen ontologi (vi er tross alt i tenke- og utprøvingsboksen), kunne vi flyttet hele ontologien til et annet navnerom, f.eks.<br>
- http://owl.udir.no/ontologi/kl06/classes/ og
- http://owl.udir.no/ontologi/kl06/properties/ (blanding av de to property-typene)

Evt på norsk:<br>
- http://owl.udir.no/ontologi/kl06/typer/ og
- http://owl.udir.no/ontologi/kl06/egenskaper/

Da kunne vi fortsatt brukt   ...under arbeid...






