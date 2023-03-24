Denne siden er en del av [[Eksperimentering med tillegg til Grep]]
---
Som et ledd i å eksperimentere med hvordan vi kan berike Grep – eller omvendt – finne datasett som kan bli rikere ved å kobles mot Grep, har vi her tatt for oss [Rammeverk for grunnleggende ferdigheter](https://www.udir.no/laring-og-trivsel/rammeverk/rammeverk-for-grunnleggende-ferdigheter/) (lenke til teksten på udir.no). Dette er riktig nok en tekst der målgruppen var læreplangruppene som skrev læreplanen, men dette kan likevel ses på som et innblikk i forarbeidet til utviklingen av de grunnleggende ferdighetene i læreplanen.<br>

## Dette har vi gjort
Først tok vi for oss selve dokumentet på udir.no (se lenke ovenfor), og ved hjelp av klipp og lim, skrev vi et [Turtle](https://www.w3.org/TR/turtle/)-dokument ([rammeverk_for_grf.ttl](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/blob/main/ontologi-draft/rammeverk_for_grf.ttl)), som vi deretter importere til et nytt repo i Beta-miljøet vårt. Gå til https://sparql-beta-data.udir.no/sparql og velg repoet "RammeverkForGRF" oppe i høyre hjørne av siden. Klikk deretter på "SPARQL" i venstremenyen for å gjøre sparql-spørringene vi gjengir i teksten nedenfor.

## Først en liten rundtur:
Ta først en titt på teksten i "Rammeverk for..." (lenke ovenfor) for å bli kjent med begrepene. Så kan vi kjøre en spørring for å se hvordan vi har lagt det opp i sparql-endepunktet:

### Liste over klasser/typer
```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
select distinct ?type where { 
	?s owl:Class ?type .
}
```
som returnerer en liste over (de fire) typene som finnes dette repoet. Vi har også gjengitt typen u:grunnleggende_ferdighet_lk20 fra repoet "201906", og deretter lagt på litt ontologi i tillegg (mer om det senere). Slik vises resultatet:<br>
![image](https://user-images.githubusercontent.com/716899/227593954-28d2c911-7e5e-4b39-9eaf-d4072dbd9041.png)<br>

### Liste over properties
I [OWL](https://www.w3.org/TR/owl-ref) (Web Ontology Language) skilles det mellom owl:ObjectProperty og owl:DatatypeProperty, så her er liste over begge:
Først owl:ObjectProperty:
```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
select distinct * where { 
	?s a owl:ObjectProperty ;
           rdfs:label ?term ;
           rdfs:comment ?definisjon ;
           rdfs:domain ?domene ;
           rdfs:range ?instans .
FILTER(lang(?term)="nb")
FILTER(lang(?definisjon)="nb")          
}
```
Som gir:<br>
![image](https://user-images.githubusercontent.com/716899/227593259-f063d24a-a002-442c-a90e-4b270942a52f.png)<br>
Det er disse egenskapene som får modellen til å henge sammen.<br>
Legg merke til at vi bruker ISO 639-1 for språkkoder her. Det er slik OWL-standarden er definert. Ellers i Grep bruker vi ISO 639-2 for blant annet å kunne fange opp de tre samiske språkene i innholdet ellers.

Så til owl:DatatypeProperties:
```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
select distinct * where { 
	?s a owl:DatatypeProperty ;
           rdfs:label ?term ;
           rdfs:comment ?definisjon ;
           rdfs:domain ?domene ;
           rdfs:range ?instans .
FILTER(lang(?term)="nb")
FILTER(lang(?definisjon)="nb")          
}
```
Som gir dette resultatet:<br>
![image](https://user-images.githubusercontent.com/716899/227592724-d95ed219-dcf9-41a7-a318-33b45a752064.png)<br>
Her ser vi at `?instans` ikke er andre objekter i modellen, men referanse til datatypen.<br>
I dette eksperimentet har vi ikke tatt oss bryet med å definere de egenskapene vi har "lånt" fra Grep ellers, slik som `u:rekkefoelge` som har `rdfs:range xsd:integer` m.fl.

### Så til selve innholdet
Vi lager like godt en spørring som viser alt (strukturert):
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?grf ?grunnleggendeFerdighet ?ferdighetsomraade ?fOmrBeskrivelse ?nivaa ?nivaabeskr ?nivaabeskrivelse where { 
	?nivaabeskr a u:nivaabeskrivelse ;
             u:beskrivelse ?nivaabeskrivelse ;
             u:rekkefoelge ?nivBeskR ;
             u:tilhoerer-ferdighetsnivaa ?niv ;
             u:tilhoerer-grunnleggende-ferdighet ?grf ;
             u:tilhoer-ferdighetsomraade ?ferdighOmr .
    FILTER (lang(?nivaabeskrivelse)="nob")
    ?niv u:tittel ?nivaa ;
         u:rekkefoelge ?nivR .
    FILTER(lang(?nivaa)="nob")
    ?ferdighOmr u:tittel ?ferdighetsomraade ;
         		u:beskrivelse ?fOmrBeskrivelse ;
                u:rekkefoelge ?omrR .
    FILTER(lang(?ferdighetsomraade)="nob")
    ?grf u:tittel ?grunnleggendeFerdighet ;
         u:rekkefoelge ?grfR .
    FILTER(lang(?grunnleggendeFerdighet)="nob")
    FILTER(lang(?fOmrBeskrivelse)="nob")
} 
ORDER BY ?grfR ?omrR ?nivR
```
som gir 105 linjer med treff (se utdrdag nedenfor):<br>
![image](https://user-images.githubusercontent.com/716899/227598246-4043d527-b426-45d6-a4eb-02483f291ead.png)<br>

### Kobling til Grep (repo:201906)
I den neste spørringen står vi fortsatt i repoet "RammeverkForGRF", men vi sammenfletter det med data fra det vi kaller "default-repoet", i vårt tilfelle "201906". Se spesielt `SERVICE <repository:201906> {...}`. Her tar vi utgangspunkt i et gitt kompetansemål (`d:KM1015`), og henter tittel og uri, samt binder `?grf` til det vi finner som `?grf` i repoet vårt ("Rammeverk...") :
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select ?KM ?kompetansemaal ?grf ?grunnleggendeFerdighet ?ferdighetsomraade ?fOmrBeskrivelse ?nivaa ?nivaabeskr ?nivaabeskrivelse where { 
SERVICE <repository:201906> {
    d:KM1015 u:tilknyttede-grunnleggende-ferdigheter ?grf ;
            u:tittel ?kompetansemaal ;
            u:uri ?KM .
        FILTER(lang(?kompetansemaal)="default")
    }   
    ?nivaabeskr a u:nivaabeskrivelse ;
             u:beskrivelse ?nivaabeskrivelse ;
             u:rekkefoelge ?nivBeskR ;
             u:tilhoerer-ferdighetsnivaa ?niv ;
             u:tilhoerer-grunnleggende-ferdighet ?grf ;
             u:tilhoer-ferdighetsomraade ?ferdighOmr .
    FILTER (lang(?nivaabeskrivelse)="nob")
    ?niv u:tittel ?nivaa ;
         u:rekkefoelge ?nivR .
    FILTER(lang(?nivaa)="nob")
    ?ferdighOmr u:tittel ?ferdighetsomraade ;
         		u:beskrivelse ?fOmrBeskrivelse ;
                u:rekkefoelge ?omrR .
    FILTER(lang(?ferdighetsomraade)="nob")
    ?grf u:tittel ?grunnleggendeFerdighet ;
         u:rekkefoelge ?grfR .
    FILTER(lang(?grunnleggendeFerdighet)="nob")
    FILTER(lang(?fOmrBeskrivelse)="nob")
} 
ORDER BY ?grfR ?omrR ?nivR
```
Da får vi noe som ligner bildet (utsnitt) nedenfor:<br>
![image](https://user-images.githubusercontent.com/716899/227601940-5ff3ff0e-08f7-43df-8890-a1b8c80dfd02.png)<br>
Denne spesifikke spørringen gir 25 treff, og det stemmer bra. Kompetansemålet er kun koblet til én grunnleggende ferdighet (d:GF5, Digitale ferdigheter). Det er fem ferdighetsområder for digitale ferdigheter, og hver av disse har fem ferdighetsnivåer.

## Noen svakheter
* I noen læreplaner har de (læreplanforfatterne) valgt å koble alle kompetansemål til alle grunnelggende ferdigheter. Det er utenfor vår (vi i Grep-teamet) kontroll.
* Det finnes ingen kobling direkte mellom kompetansemål og nivå, før noen med autoritet setter seg ned og kobler

Men vi ser på det likevel som en bra måte å presentere "bakom-informasjon" eller "forarbeid til forskriften". Enkelte kan også kunne se nytten i å lese de grunnleggende ferdighetene i læreplanen "mellom linjene". Hvilke nivåer, og hvordan henger de sammen for de ulike ferdighetene.




Følg med for å se flere eksperimenter, og kom gjerne med forslag ([[Ta kontakt med oss]])