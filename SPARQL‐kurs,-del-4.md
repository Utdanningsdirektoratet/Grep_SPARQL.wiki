# Del 4, Flere baller i lufta
<!-- <div align="right"><img width="250" src="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/3de07474-fc2f-4c59-9503-5f260f5bc105"><br>
</SUP>Bildet er generert av DALL-E</SUP></div>
-->
Her er litt tekst som skal stå til venstre på siden. Dette er en vanlig tekst som du skriver i Markdown.

<div style="display: flex; align-items: flex-start;">
    <div style="flex: 1; padding-right: 20px;">
        <p>Dette er mer tekst som skal stå til venstre og fylle mesteparten av bredden.</p>
        <p>Her er enda litt mer tekst på venstre side for å demonstrere layouten.</p>
        <p>Her er mer tekst som står til venstre på siden. Dette er også vanlig Markdown-tekst.</p>
        <p>Her er enda en paragraf med tekst for å sikre at vi har nok innhold på venstre side for å teste layouten.</p>
    </div>
    <div style="flex: 0 0 300px; text-align: center;">
        <figure style="margin: 0;">
            <img src="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/3de07474-fc2f-4c59-9503-5f260f5bc105" alt="Beskrivelse av bildet" style="max-width: 100%;">
            <figcaption>Dette er teksten under bildet.</figcaption>
        </figure>
    </div>
</div>

<p>Her er mer tekst som står til venstre på siden. Dette er også vanlig Markdown-tekst.</p>
<p>Her er enda en paragraf med tekst for å sikre at vi har nok innhold på venstre side for å teste layouten.</p>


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
Denne læreplanen har koblinger til 9 kompetansemålsett, men hva disse heter og hva de inneholder er ukjent for oss her vi "står" nå. Vi må traversere og parse videre for å få tak i den informasjonen. Det eneste vi har, er identifikatoren (URIen) som tar oss til den informasjonen.

Med den kunnskapen vi har til nå, så kan vi jo ta en stikkprøve, og slå opp ett av disse kompetansemålsettene. La oss slå opp `d:KV116`:

> _"KV" i "KV116" står for "kompetansemål og vurdering" etter kapittelet i læreplanen
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
    d:KV116 ?p ?o
}
```
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/cc2b1994-8089-46ae-b7ee-37c53da64bae)<br>
Men alt dette kunne vi ikke se fra `d:NOR01-06` selv om vi faktisk sier at kompetansemålsettene er en del av denne læreplanen. Vi sier også at læreplanen består av disse og disse kompetansemålsettene.
> Termen "Kompetansemålsett" er noe vi i Grep-teamet har funnet på og konstruert for å kunne digitalisere læreplanen. Vi trengte en mindre digital del som skulle være en "kontainer" for kompetansemålene for de ulike målgruppene eller fagene i læreplanen. Definisjonen på et kompetansemålsett (LK20) er: "Et sett med kompetansemål, som gjelder for et angitt trinn eller nivå etter Kunnskapsløftet LK20 (fagfornyelsen)"


## Vi traverserer
OK – til nå har vi, hver for seg, slått opp "NOR01-06" og "KV116". Det er nå moroa begynner; vi skal stå på "NOR01-06" og traversere oss videre ned i strukturen etter lista over kompetansemålsett for denne læreplanen. Så skal vi hente fram (parse) tittelen til de ulike komtansemålsettene:
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
    d:NOR01-06 u:kompetansemaalsett ?kms .
    ?kms u:tittel ?kmsTittel .
    FILTER(LANG(?kmsTittel)="default")
}
```
Da får vi dette resultatet:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/315d0cc8-7691-48ce-b120-2bc33dd510b1)<br>
...og ikke tenk på rekkefølge ennå.

Det vi altså har gjort, er at vi i den første linja i SELECT-delen, slår opp en gitt læreplan. Variabelen på objekt-plassen har vi for enkelhets skyld kalt "?kms" (for kompetansemålsett), for det er jo en liste av kompetansemålsett ligger bak dette objektet, siden vi i predikatet ber om `u:kompetansemaalsett`. Så er det punktum, og ny linje.
Vi henter fram igjen det som vi satt på objektplassen, og setter dette inn som subjekt i neste linje, og spør videre derfra: `d:KV116 ?p ?o`.
Da vi kun slo opp "KV116", la du merke til egenskapen "rekkefoelge" i resultatet? Se evt. også bildet under den spørringen ovenfor (se rad 17). Nå kan vi faktisk benytte oss av den for å sortere kompetansemålsettene i det endelige resulatatsettet:
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
    d:NOR01-06 u:kompetansemaalsett ?kms .
    ?kms u:tittel ?kmsTittel ;
         u:rekkefoelge ?kmsR.    # Her henter vi fram rekkefølge
    FILTER(LANG(?kmsTittel)="default")
}
# Og i linjen nedenfor bruker vi rekkefølgen til å sortere resultatet
ORDER BY ?kmsR  
```
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/cfe6a7d3-6289-4602-9be3-438554fc6b05)<br>
Vi henter fram rekkefølgen ved hjelp av `?kms u:rekkefoelge ?kmsR`, så bruker vi det i siste linje i spørringen etter `ORDER BY`.

### Øvelse 1: Traversere kompetansemål fra kompetansemålsett
Kan du overføre det vi har sett på til nå, til også å liste opp kompetansemålene til hvert enkelt kompetansemålsett, og i tillegg sortere kompetansemålene? Med andre ord – kan du liste alle kompetansemålene til hvert kompetansemålsett for NOR01-06?

# Fasit, øvelser
## Fasit, Øvelse 1: Traversere kompetansemål fra kompetansemålsett
Svaret er egentlig bare å gjøre nøyaktig det samme for kompetansemål som vi gjorde for kompetansemålsett. 
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
    d:NOR01-06 u:kompetansemaalsett ?kms .
    ?kms u:tittel ?kmsTittel ;
         u:rekkefoelge ?kmsR ;
         u:kompetansemaal ?km .
    ?km u:tittel ?kmTittel ;
        u:rekkefoelge ?kmR .
    FILTER(
        (LANG(?kmsTittel)="default") &&
        (LANG(?kmTittel)="default")
    )
}
ORDER BY ?kmsR ?kmR
```

<br><br><br><br>
<div align="center"><a href="SPARQL‐kurs%2C-del-3/"><-- del 3</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL‐kurs%2C-del-5/">del 5 --></a></div>
<br><br><br>



