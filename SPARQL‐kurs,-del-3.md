# Del 3: Håndtere språk i tesktstrenger

Kjør først denne spørringen:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>

select *  where { 
    d:aarstrinn10 u:tittel ?tittel ;
                  u:kortform ?kortform .
}
```
Da får vi et veldig rart resultat – vi får 9 resultater med kombinasjoner av tittel og kortform med de ulike språk-taggene. Hver rad er sanne "påstander" fordi det for eksempel er sant at `d:aarstrinn10` har en tittel på nynorsk og kortform på bokmål (en av radene i tabellen sier det).

Vi ser altså at `?tittel` og `kortform` har en alfakrøll med ulike språkkoder etter seg. For eksempel: `u:tittel "Tiende årstrinn"`<SUP>`@default`</SUP>. For det første er dette en tekststreng (fordi teksten er mellom anførselstegn), og for det andre har vi i dataene markert hvilket språk teksten er på.

> Vi har diktet opp et språk vi har kalt @default i tillegg til @nob (bokmål), @nno (nynorsk) og @sme (nordsamisk). Hvis språket vi spør etter ikke finnes i triplemønsteret du har i spørringen, kan du alltid bruke @default. Det er hovedspråket som du alltid kan bruke som et fallback-språk. Da får du tekststrengen på det språket elementet er fastsatt på. Dette er særlig viktig for læreplaner og tilhørende elementer. Læreplanen kan være fastsatt på bokmål, men ikke oversatt til nynorsk. Hvis du da spør spesifikt etter nynorsk-teksten, vil du ikke få treff. Da er @default bra å ha.

## Filter
Hvis vi vil vise bare ett av språkene, må vi bruke et filter i spørringen, f.eks. slik:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>

select *  where { 
    d:aarstrinn10 u:tittel ?tittel ;
                  u:kortform ?kortform .
    FILTER(LANG(?tittel)="nob")
}
```
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/ce74873f-fe8f-45bc-8a05-586d39e4d5d8)<br>

Da får vi litt færre treff, fordi vi nå tvinger resultatet til kun å vise bokmålstittelen. Vi kan legge på et filter til:

```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>

select *  where { 
    d:aarstrinn10 u:tittel ?tittel ;
                  u:kortform ?kortform .
    FILTER(LANG(?tittel)="nob")
    FILTER(LANG(?kortform)="nob")
}
```
Og får:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/226a0e15-26dc-45b3-b0c5-7dd65d094f84)<br>

Men la oss se nærmere på filteret vi har brukt.<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/aa07bacc-ec39-4bf9-af47-59f59fc9670d)<br>
For det første, kaller vi på funksjonen `FILTER`, og filteret vi skriver, er innenfor parentesene som her er markert med grønt.<br>
Den grønne parentesen starter med `LANG`, som indikerer at det vi vil filtrere på, er språk. RDF har sin måte å indikere at en tekststreng er på et gitt språk, nemlig ved å legge til en "<SUP>@</SUP>" med en språk-kode etter seg. 

> Det finnes egne ISO-standarder for språk-koder
> - <a href="https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes">ISO 639-1</a>: Kode med to bokstaver som indikerer språk. "no" er norsk, men vi kan også bruke "nb" for bokmål og "nn" for nynorsk. Nordamisk har "se". Lule- og sørsamisk finnes ikke i ISO 639-1.
> - <a href="https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes">ISO 639-2</a>: Kode med tre bokstaver som indikerer språk. "nor" er norsk, men vi kan også bruke "nob" for bokmål og "nno" for nynorsk. Nordsamisk har "sme", lulesamisk har "smj" og sørsamisk har "sma".
>
>I Grep har vi valgt å bruke ISO 639-2 fordi vi har innhold på alle de tre nevnte samiske språkene. Vi bruker ikke "macrolanguage"-koden "nor", men hhv "nob" for bokmål og "nno" for nynorsk.
>
>I tillegg har vi "tagget" alle språkversjonerte tekststrenger med "språket" vi har gitt koden "default". Tekststrengen har da innhold, likt det språket elementet vi ser på har som hovedspråk. Ting som fagkoder, årstrinn og annet administrativt innhold er alltid satt til bokmål, mens det er i læreplan-sfæren vi møter på problemstillingen om hvilket språk som er hovedspråk, eller som vi pleier å si – fastsatt språk. En læreplan er fastsatt som forskrift av enten Kunnskapsdepartementet eller Utdanningsdirektoratet, og da på en gitt målform (bokmål eller nynorsk) eller språk (nordsamisk). Vi er pålagt å følge 25%-regelen for representasjon av målformer i det offentlige Norge. De andre språkene læreplanen eventuelt har i tillegg, er da oversettelser av forskriften. Vi kommer tilbake til det...

Filteret i spørringen handler altså om språk (`FILTER(LANG`). Så kan vi se lengre inn i parentes-hierarkiet:<br>
"LANG"-delen har her to elementer:
- `(?tittel)`
- `="nob"`

Med andre ord – variabelen `?tittel` skal være av LANG "nob": `LANG(?tittel)="nob"`

### En bedre måte å håndtere flere filtre
I stedet for å gjenta `FILTER` for hvert filter, legger vi på et parentes til – et parentes som rommer alle filtrene i spørringen:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/1291b3c8-0353-4de7-a521-4486d8846c89)<br>
Da ser spørringen slik ut:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>

select *  where { 
    d:aarstrinn10 u:tittel ?tittel ;
                  u:kortform ?kortform .
    FILTER(
        (LANG(?tittel)="nob") &&
        (LANG(?kortform)="nno")
    )
}
```
Det vi gjør, er å lage en egen FILTER-blokk innenfor en ny parentes, og legger til et `&&` etter hvert filter (unntatt det siste). På denne måten blir det lettere å lese spørringen, og den blir mer effektiv mot spørremotoren.



<br><br>
### Om å møte veggen fordi vi har bedt om for mye (i filteret)
La oss si at vi også vil ha tittelen på bokmål, og kortformen på nordsamisk:
```SPARQL
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>

select *  where { 
    d:aarstrinn10 u:tittel ?tittel ;
                  u:kortform ?kortform .
    FILTER(
        (LANG(?tittel)="nob") &&
        (LANG(?tittel)="sme")
    )
}
```
Da får vi ingen treff. Det er fordi hele spørre-grafen må være sann for at vi skal få noe resultat. Det er ikke sant at vi har en tittel på bokmål OG en kortform på nordsamisk.

### Øvelse 1: Gi meg tittelen på defult-språket for NOR01-06
Læreplanen `d:NOR01-06` - finn default-språket for denne ved hjelp av det du kan fra del 2 og 3.<br>
Se [fasit](#fasit-øvelse-1-gi-meg-tittelen-på-defult-språket-for-nor01-06) nederst på siden

<br><br><br>

---- 

# Fasit, øvelser
## Fasit, Øvelse 1: Gi meg tittelen på defult-språket for NOR01-06
Først slår vi opp den angitte læreplanen, og ber om tittelen. Deretter filtrerer vi på default-språket for tittelen
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>

select ?tittel where { 
    d:NOR01-06 u:tittel ?tittel .
    FILTER(LANG(?tittel)="default")
}
```
Jeg håper denne var ganske grei. Vi har nå brukt to ting vi har lært:<br>
1. Vi har slått opp et gitt element (fra del 1) 
1. Vi har laget et filter for språk (fra denne delen)

<br><br><br><br><br>
Denne siden er ikke ferdig


