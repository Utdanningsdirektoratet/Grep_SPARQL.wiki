> Denne siden er en del av [SPARQL-kurs](SPARQL%E2%80%90kurs#Innhold)

<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-5"><-- del 5</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-7">del 7 --></a></div>

---

# Del 6: Property paths - om å kaste flyndre med SPARQL
<img width="500" src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/Stone_skimming_-Patagonia-9Mar2010.jpg/1280px-Stone_skimming_-Patagonia-9Mar2010.jpg"><br>
<SUP><a href="https://commons.wikimedia.org/w/index.php?curid=10275490">Av Killy Ridols – Patagonia</a>, CC BY-SA 2.0</SUP>

Det å kaste flyndre på vannet er gøy. Det å kaste flyndre med SPARQL er praktisk. Vi tar utgangspunkt i denne spørringen:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel ;
            u:grep-type ?type ;
            u:erstatter ?erstatter .
    ?erstatter u:tittel ?erstTittel ;
            u:gyldig-fra ?gyldigFra ;
            u:grep-type ?erstType .
    FILTER(lang(?tittel) = "default" && (lang(?erstTittel) = "default"))
} ORDER BY ?gyldigFra
```
Denne erstatter-relasjonen mellom læreplaner kan vi følge helt fra NOR1-01 og fram til nyere revisjoner. Da kurset ble skrevet, var NOR01-06 den gjeldende planen, og det er den vi bruker som utgangspunkt i eksemplene.

NOR01-06 erstatter NOR1-05 som erstatter NOR1-04 som erstatter NOR1-03 som erstatter NOR1-02 som til slutt erstatter NOR1-01. For å få fram dette i SPARQL, trenger vi bare å tilføye ett eneste tegn, nemlig `*` etter predikatet `u:erstatter`, slik: `u:erstatter* ?erstatter .`

```sparql
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel ;
            u:grep-type ?type ;
            u:erstatter* ?erstatter .
    ?erstatter u:tittel ?erstTittel ;
            u:gyldig-fra ?gyldigFra ;
            u:grep-type ?erstType .
    FILTER(lang(?tittel) = "default" && (lang(?erstTittel) = "default"))
} ORDER BY ?gyldigFra
```
Her har vi tatt med gyldig fra-dato slik at vi kan sortere (`ORDER BY`) kronologisk etter ?gyldigFra. Vi får da hele rekken med erstatter-relasjoner med utgangspunkt i NOR01-06. Vi har kastet flyndre fra NOR01-06...
Hvis du ikke vil ha med elementet du har tatt utgangspunkt i, erstatter du `*` med `+` i spørringen.

Du kan gjøre samme øvelsen med `u:erstattes-av`. Dette er den samme relasjonen, bare andre veien.

Spørringen under bruker et prinsipp i SPARQL, kalt "Property Path". Vi kan skrive
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
d:NOR01-06 u:erstatter/u:erstatter/u:erstatter ?erstatter
}
```
for å "sprette" tre ganger, men utfordringen er at vi ofte ikke vet hvor mange "sprett" vi trenger for å komme til endes i denne erstatter-rekken. Derfor er altså `u:erstatter*` en smart løsning.


Eksempelet nedenfor er også et matnyttig eksempel på bruk av property path. Her spør vi etter fagkoder for en gitt læreplan:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:kompetansemaalsett/u:etter-fag/u:fagkode-referanser ?fagkoder .
} ORDER BY ?fagkoder
```
Legg merke til det som er markert med rødt i grafen nedenfor. Det illustrerer at egenskapene (propertiene) på rekke og rad i predikat delen (midten) av spørringen  `d:NOR01-06 u:kompetansemaalsett/u:etter-fag/u:fagkode-referanser ?fagkoder` i spørringen utgjør en sti av proprties. Derav navnet "Proprty Paths". <br>
![Fra læreplan til fagkoder](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/blob/main/Dokumentasjon/wiki-img/lp-graf-lp-til-fagkode.png?raw=true)<br>

Hvis man skulle spørre om de samme uten å bruke Property Path, ville spørringen se slik ut:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:kompetansemaalsett ?kms .
        ?kms u:etter-fag ?opplaeringsfag .
        ?opplaeringsfag u:fagkode-referanser ?fagkoder .
} ORDER BY ?fagkoder
```
<br><br>

### Finn gjeldende læreplan
Kurset ble skrevet da NOR01-06 var den gjeldende læreplanen i norsk. Det har kommet nyere versjoner siden, og det vil det fortsette å gjøre. Hvordan finner vi planen som gjelder nå, uten å vite koden på forhånd?

Vi starter på en plan vi kjenner, følger `u:erstattes-av` så langt kjeden går, og velger den med nyest gyldig-fra-dato:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>

select ?ny ?gyldigFra where {
    d:NOR01-06 u:erstattes-av* ?ny .
    ?ny u:gyldig-fra ?gyldigFra .
} ORDER BY DESC(?gyldigFra) LIMIT 1
```
Slik leser vi spørringen:
- `u:erstattes-av*` følger kjeden fremover, fra planen vi starter på til den nyeste. Stjernen gjør at vi også får med utgangspunktet selv. Da får vi riktig svar også hvis vi starter på en plan som allerede er den nyeste.
- `?ny u:gyldig-fra ?gyldigFra` henter datoen hver plan i kjeden gjelder fra.
- `ORDER BY DESC(?gyldigFra) LIMIT 1` sorterer med nyeste først, og beholder bare den første raden.

Prøv å fjerne `ORDER BY` og `LIMIT 1`. Da ser du hele kjeden, fra planen vi starter på og fram til den nyeste.

Merk at `u:erstatter*` går motsatt vei, fra en nyere plan og bakover til de eldre. Den kan derfor ikke brukes for å finne gjeldende plan fra en eldre plan. Til det trenger vi `u:erstattes-av*`.

<br><br><br><br>

## Oppgave 1: Fra et gitt kompetansemål til utdanningsprogram med property path
Dette er en litt søkt problemstilling. I hvilket scenario vil vi vite i hvilket utdanningsprogram dette kompetansemålet lyder? Men prøv å ta utfordringen. Ta utgangspunkt i kompetansemålet d:KM5652, og end opp med tittelen til utdanningsprogrammet, og bind det til variabelen `?up` (etter utdanningsprogram). Filtrer så vi kun ser default-språket i resultatet.'

Se "[fasit](#fasit-oppgave-1-fra-et-gitt-kompetansem%C3%A5l-til-utdanningsprogram-med-property-path)" nederst på siden.

Bruk gjerne illustrasjonen øverst på siden "<a href="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Grafer-om-Grep">Grafer om Grep</a>" i den andre wikien vår som støtte for å finne stien av egenskaper du skal gå (hva er korteste vei?). Illustrasjonen er forresten en bra støtte for å se for seg hvordan de viktigste typene i Grep henger sammen. Jeg (Are) bruker den omtrent daglig, og har hengt den opp på hjemmekontoret mitt.
<br><br><br>

## Oppsummering, del 6
Vi har vært igjennom et triks vi kan bruke for å effektivisere enkelte spørringssituasjoner der vi vil ha et subjekt på den ene siden, og via flere ledd med predikater, ende opp med et objekt i den andre enden av datamodellen. Property paths er et nyttig hjelpemiddel i så måte, og fortjener derfor en egen del i dette kurset.

I den neste delen skal vi bevege oss inn i de mørkeste avkroker av Grep. Vi skal inn i det skjulte. Det skal handle om å finne fram i det som i RDF kalles blanke noder (bNodes).

<br><br><br>
<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-5"><-- del 5</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-7">del 7 --></a></div>
<br><br><br>

## Fasit, oppgave 1: Fra et gitt kompetansemål til utdanningsprogram med property path
I denne oppgaven, tvang jeg deg til hele 5 fiskesprett når du skulle kaste flyndre med proprty path (en sti med egenskaper). Her er et forslag til løsning på oppgaven:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select distinct * where { 
	d:KM5652 u:tilhoerer-kompetansemaalsett/u:etter-fag/u:programomraader-referanse/u:utdanningsprogram-referanse/u:tittel ?up .
    FILTER (LANG(?up)="default")
}
```
Og resultatet er ganske enkelt:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/5b4296cd-f9e1-4a2d-b964-064ab1b36bfb)


