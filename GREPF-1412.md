Denne oppgaven hører til releasen [[GraphDB-1.5.1]]

***

# Problembeskrivelse
Denne oppgaven handler om å bringe tilbake gyldighetsinformasjon for to koblingstyper for opplaeringsfag som ikke er tilgjengelig i SPARQL fordi det er en "slettekommando" i regelsettet lager jsonld, og som igjen blir importert til GrapDB.

Oppgaven kan ses i lys av hvordan [[GREPF-1323]] er løst (som i prinsippet er samme oppgave, bare for programomraade).

Følgende skal bringes fram:
* gyldighetsinformasjon til laereplan-referanse.gyldighet
* gyldighetsinformasjon til fagkode-referanser
og videre løftes til rotnivå (slik det er løst for [[GREPF-1323]]), slik at du får verdier som i eksempelet i AK.1 nedenfor

# Akseptansekriterier:
## AK.1: Finne forekomster av gyldighetsinformasjon for "laereplan-referanse" og "fagkode-referanser"
Når jeg skriver inn følgende i spørrefeltet (Se også [[SPARQL-veiledningen|Hvordan-bruke-Greps-SPARQL-tjeneste#graphdb-workbench-for-mennesker]]): 
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
SELECT * WHERE {
d:ADI2Z01 ?p ?o}
```
og deretter klikker "Run",<br>
Så skal jeg kunne se at jeg i kolonnene "p" og "o" finner 
| p | o |
| :---:   | :---: |
| http://psi.udir.no/ontologi/kl06/laereplan-referanse | http://psi.udir.no/kl06/ADI2-01 |
| http://psi.udir.no/ontologi/kl06/laereplan-referanse | http://psi.udir.no/kl06/ADI2-02 |
| http://psi.udir.no/ontologi/kl06/gyldighet-laereplan-referanse-ADI2-01 | _:genid-.... (en blank node) |
| http://psi.udir.no/ontologi/kl06/gyldighet-laereplan-referanse-ADI2-012 | _:genid-.... (en blank node) |
| http://psi.udir.no/ontologi/kl06/fagkode-referanser | http://psi.udir.no/kl06/ADI2001 |
| http://psi.udir.no/ontologi/kl06/fagkode-referanser | http://psi.udir.no/kl06/ADI2003 |
| http://psi.udir.no/ontologi/kl06/gyldighet-fagkode-referanser-ADI2001 | _:genid-.... (en blank node) |
| http://psi.udir.no/ontologi/kl06/gyldighet-fagkode-referanser-ADI2003 | _:genid-.... (en blank node) |
