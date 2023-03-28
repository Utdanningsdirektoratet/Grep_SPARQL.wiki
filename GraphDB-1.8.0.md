> Denne siden er en del av [[Endringer-i-Greps-RDF-SPARQL-grensesnitt]]

---
Releasen GraphDB 1.8.0 (28. mars 2023 mellom 16:00 og 18:00, synlig i data i natt), inneholder følgende saker:<br>
* tilgjengeliggjøre "sist-endret" på enkelte objekter
* detaljvisning (titler m.m.) på flere som manglet dette

Vær obs på at releasen gjelder endringer i APIet som forsyner GraphDB med data. For at endringene skal ha effekt, slik at du f.eks. kan kjøre spørringene som er vist nedenfor, må du vente på den "nattlige" tankingen av data til GrpahDB-repoet. Erfaringsmessig skjer dette mellom kl. 21:45 og 22:15 på kvelden.

## tilgjengeliggjøre 'sist-endret' på flere objekter
Dette gjelder følgende typer:
* aarstrinn
* eksamensform
* eksamensordning
* fagtype
* karakter
* merkelapp
* opplæringsnivaa
* semester
* spraak
* spraaknivaa
* status
* trekkordning
* vurderingsuttrykk

Det er selvsagt ikke alle av disse hvor det gir noen praktisk mening å vite "sist-endret"-dato. For eksempel er 'status' en gammel ringrev som har vært med fra tidenes morgen, og vi har heller ingen planer om å gjøre noen endringer på disse ("publisert" og "utgått"), men for vår del var det et poeng i seg selv å behandle all data likt i eksporten fra json til jsonld og dermed RDF/SPARQL.

Det som derimot gir mer verdi, vil vi tro, er neste sak:

## Detaljvisning (titler m.m.) på flere som manglet dette
Dette gjelder:
* eksamensform
* eksamensordning
* trekkordning
* vurderingsuttrykk

Det betyr at du nå f.eks. kan be om:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
   d:eksamensform_6 ?p ?o 
} 
```
Akkurat dette var litt etterlengtet, for vi har fått flere spørsmål om å få tilgjengeliggjort (særlig) titler.

Disse er også gjort til typer, slik at du kan be om forekomster av disse, f.eks.:
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    ?s a u:eksamensform 
}
```