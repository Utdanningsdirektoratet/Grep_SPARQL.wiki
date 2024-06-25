> Denne siden er en del av [SPARQL-kurs](SPARQL%E2%80%90kurs)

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
Denne erstatter-relasjonen mellom læreplaner kan vi følge helt fra NOR1-01 og helt fram til dagens revisjon, NOR01-06.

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
![Fra læreplan til fagkoder](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/blob/main/Dokumentasjon/wiki-img/lp-graf-lp-til-fagkode.png)<br>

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
<br><br><br><br>

## Oppgave 1: Fra et gitt kompetansemål til utdanningsprogram med property path
Dette er en litt søkt problemstilling. I hvilket scenario vil vi vite hvilket utdanningsprogram dette kompetansemålet lyder? Men prøv å ta utfordringen. Ta utgangspunkt i kompetansemålet d:KM5652, og end opp med tittelen til utdanningsprogrammet (default-språket).

Bruk gjerne illustrasjonen øverst på siden <a href="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Grafer-om-Grep">Grafer om Grep</a> i den andre wikien vår som støtte for å finne stien du skal gå (hva er korteste vei?)
<br><br><br>

<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-5"><-- del 5</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-7">del 7 --></a></div>