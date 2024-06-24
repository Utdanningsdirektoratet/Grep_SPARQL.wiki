# Del 4, Flere baller i lufta
<img align="right" width="250" src="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/3de07474-fc2f-4c59-9503-5f260f5bc105"><br>
I de tidligere delene har vi blant annet sett på hvordan vi med en sparql-spørring kan liste opp alle typene/klassene i Grep, og vi har valgt oss én type og vi har slått opp én forekomst og "brettet" dette elementet ut for å se hva den inneholder.

I denne delen skal vi ha flere baller i lufta samtidig. Vi skal blant annet kunne slå opp et element, og vi skal via dette elementet slå opp tilhørende eller relaterte elementer og se hva disse har å tilby av data. Vi skal "traversere" og "parse".

> Parse:<br>
> _Tenk deg at du har en oppskrift på en kake. Parsing er som å lese denne oppskriften og forstå hva som står der. Det innebærer å identifisere ingrediensene, mengdene, og instruksjonene i oppskriften slik at du vet hva du trenger og hva du skal gjøre for å lage kaken. Med andre ord, parsing handler om å tolke og strukturere informasjon fra en tekst eller data._
> 
> Traversere:<br>
>_Forestill deg at du har laget kaken og den står foran deg med flere lag. Traversering er som å undersøke kaken lag for lag. Du ser på toppen, deretter skjærer du gjennom hvert lag og ser hva som er inni. I data-verdenen betyr det å gå gjennom en strukturert datastruktur (som et tre eller en liste) og besøke hver enkelt del av den. Det handler om å navigere gjennom dataene som er blitt strukturert._
> 
>_Parsing er å forstå og strukturere dataene, mens traversering er å navigere gjennom og undersøke de strukturerte dataene._

Vi har sett at et element (en forekomst av en type/grep-type) han inneholde flere typer ting, eller sagt på en annen måte; et element kan ha flere typer ting på objekt-plassen når du ser på elementet.

> Litt om sjargongen her. Når vi har slått opp et element, så har vi en triple i spørringen som starter med `[referansen til elementet] [predikat] [objekt]`. Da sier vi ofte at vi "står på" dette objektet. Vi "står på d:NOR01-06" og spør videre på... noe annet". Vi traverserer.

En av de andre type tingene du ser på objekt-plassen for et element, er referanser til andre elementer, f eks. at en fagkode kan være koblet til ett eller flere opplæringsfag, eller at en læreplan har ett eller flere kompetansemålsett. Det siste (det at læreplanen har flere kompetansemålsett) kan se slik ut hvis spørringen din er `d:NOR01-06 ?p ?o`:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/571cf7b3-23dd-475f-ac2d-02504f5b78a6)<br>
Denne læreplanen har koblinger til 12 kompetansemålsett, men hva disse heter og hva de inneholder er ukjent for oss her vi "står" nå. Vi må traversere og parse videre for å få tak i den informasjonen. Det eneste vi har, er identifikatoren (URIen) som tar oss til den informasjonen.

Med den kunnskapen vi har til nå, så kan vi jo ta en stikkprøve, og slå opp ett av disse kompetansemålsettene. La oss ta `d:KV116`:

> _"KV" i "KV116" står for "kompetansemål og vurdering" etter kapittelet i læreplanen
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
    d:KV116 ?p ?o
}
```
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/7405b960-0917-4547-af6b-2f6fc739a7ab)







<br><br><br><br>
<div align="center"><a href="SPARQL‐kurs%2C-del-3/"><-- del 3</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL‐kurs%2C-del-5/">del 5 --></a></div>
<br><br><br>



