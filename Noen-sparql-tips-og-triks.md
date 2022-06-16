# Noen utvalgte sparql-tips og triks

> Denne siden er under utvikling <br>

### Innhold:
- [Sorteringskode for læreplan-uavhengig-av-revisjon](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Noen-sparql-tips-og-triks/_edit#sorteringskode-for-l%C3%A6repelan-uavhengig-av-revisjon)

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
1. I den første linja etter SELECT-linja spør vi etter verdien for egenskapen 'u:laereplan-referanse' i arrayet (```[]```) av 'opplaeringsfag'. Disse verdiene blir da bundet til variabelen ?lp. Siden 'opplaeringsfag' kan finne på å referere til både LK06- og LK20-planer, er dette en bra metode for å hente ut alle læreplaner, uavhengig av om de er av LK06- eller LK20-typen.
2. De neste tre linjene henter vi ut ```?kode```, ```?tittel``` og ```?grep-type``` (den siste for å kunne skille på LK06 og LK20 nedenfor)
3. ```BIND(SUBSTR(?kode, 1, 3 ) as ?grunnkode )``` Her henter vi ut de tre første tegnene i læreplankoden og kaller dem ```?grunnkode```.
4. Den første linja under ```BIND(IF```: Hvis læreplanens 'grep-type' er 'u:laereplan_lk20', henter vi ut ```?kode```, men:
5. Hvis læreplanen ikke er av LK20-typen i linja over, konkatinerer vi slik av vi får ?grunnkode + "0", etterfulgt av resten av koden (?kode) slik at for eksempel "NOR1-01" blir til "NOR01-01", og dermed får den samme formen som LK-20-planen "NOR01-06".
6. Resultatet av IF-setningen bindes til ?sorteringskode, og denne kan vi bruke i siste linja i spørringen: ```ORDER BY ?sorteringskode```

```sparql

```


```sparql

```