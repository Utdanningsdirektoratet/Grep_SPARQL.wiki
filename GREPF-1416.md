> Denne siden er en del av [[GraphDB-1.5.3]]

---
## Beskrivelse
I forbindelse med utvikling av den nye typen i Grep – "tidligere_navn", må vi sørge for at gyldighetsinformasjonen til referansen til aktuelle elementene kommer med i jsonld og sparql.

## Akseptansekrav
### AK.1: Finne forekomster av gyldighetsinformasjon for historisk navn og koblet objekt
<u>Når</u> jeg skriver inn følgende i spørrefeltet (Se også [SPARQL-wikien for veiledning](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#graphdb-workbench-for-mennesker)):
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
SELECT * WHERE {
d:tidligere_navn_1 ?p ?o}
```
og deretter klikker "Run",<br>
<u>Så</u> skal jeg kunne se at der jeg i kolonne "p" finner forekomster av noe med http://psi.udir.no/ontologi/kl06/tidligere-navn-for-XXX  og http://psi.udir.no/ontologi/kl06/gyldighet-tidligere-navn-for-XXX med blanke noder i "o-kolonnen for disse, og der XXX tilsvarer koden til de originale referanseobjektene i "p"-kolonnen.

#### Eksempel:
|p|o|
|--|--|
|http://www.w3.org/1999/02/22-rdf-syntax-ns#type|http://psi.udir.no/ontologi/kl06/tidligere_navn|
|http://psi.udir.no/ontologi/kl06/grep-type|http://psi.udir.no/ontologi/kl06/tidligere_navn|
|http://psi.udir.no/ontologi/kl06/id|"d9c83ecd-fae6-4474-be93-501099eb05d9"|
|http://psi.udir.no/ontologi/kl06/kode|"tidligere_navn_1"|
|http://psi.udir.no/ontologi/kl06/url-data|https://data.udir.no/kl06/v201906/tidligere-navn/tidligere_navn_1|
|http://psi.udir.no/ontologi/kl06/uri|http://psi.udir.no/kl06/tidligere_navn_1|
|http://psi.udir.no/ontologi/kl06/tittel|"Helse- og sosialfag"@default|
|http://psi.udir.no/ontologi/kl06/tittel|"Helse- og sosialfag"@nob   osv... |
|http://psi.udir.no/ontologi/kl06/status|https://data.udir.no/kl06/v201906/status/status_publisert|
|http://psi.udir.no/ontologi/kl06/sist-endret|"2022-01-13T13:28:57.3966667"|
|http://psi.udir.no/ontologi/kl06/tidligere-navn-for-HS|http://psi.udir.no/kl06/HS|
|http://psi.udir.no/ontologi/kl06/gyldighet-tidligere-navn-for-HS|_:genid-.... (en blank node) (altså forflatning på vanlig måte for gyldighetsinformasjon)|
