# Del 2: Vi gjør oss kjent med Greps SPARQL-tjeneste
**- og bruker det vi har lært i del 1**

Gå til https://sparql-beta-data.udir.no/sparql 

> Vi bruker Beta til testing. Den har dagferske data. https://sparql-data.udir.no/sparql skal kun brukes til produksjonsformål.

![Velg repository, klikk deretter på "SPARQL"](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/blob/main/Dokumentasjon/wiki-img/001-sparql-intro.png)<br>
Velg repoet "201906" oppe til høyre på siden, og klikk deretter "SPARQL" i venstremenyen hvis den ikke allerede er valgt (du trenger ikke logge inn).

Da får du dette bildet:
![Side med default-spørring ("gi meg alt du har, men bare 100 forekomster")](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/blob/main/Dokumentasjon/wiki-img/002-sparql-intro.png)<br>

## Den føsrste spørringen mot Grep
Skriv spørringen ved å erstatte teksten i det store redigeringsfeltet med teksten med eksempelspørringen i boksen nedenfor.
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	?s rdf:type u:aarstrinn .
}
```
Det skal nå se slik ut:<br>
![Lim inn spørringen og klikk "Run"](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/e5a510d7-91c5-4bf2-924e-a0eaf912b3f1))<br>
Trykk på knappen "Run", så får du dette resultatet:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/8269106a-bd0f-4404-9108-5ae96738573b)<br>

I denne spørringen er subjektet en variabel vi har kalt opp etter "subjekt", `?s`. Predikatet er `rdf:type`. Vi vil altså liste opp forekomster av en spesifikk type, nemlig den typen vi har spesifisert på objekt-plassen, `u:aarstrinn`. 

Nå visste jo jeg på forhånd at det er noe som heter <nocode>\<http://psi.udir.no/ontologi/kl06/aarstrinn</nocode>>. Hva om jeg kommer hit for første gang og ønsker å vite hvilke typer elementer som er tilgjengelig i Grep? Vi vil ha alle forekomster av ?s som er `rdf:type "ett eller annet". Vi bare kaller "ett eller annet" for `?o` (etter objekt). `?o` er altså nå en variabel, og ikke en konstant som i den første spørringen. Vi skriver:
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>

select distinct ?o where { 
	?s rdf:type ?o .
}
```
Som vi var inne på i del 1, så har vi `SELECT DISTINCT` og vi velger å vise kun `?o`. DISTINCT er nyttig her, for ellers ville vi vist alle forekomster av ting som er av en eller annen type. I vårt tilfelle ville vi fått nesten 60 000 treff. Men ved å skrive `SELECT DISTINCT ?s` vår vi (i skrivende stund) 51 treff. Her er et utsnitt av hva vi får:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/54862271-20d6-4b6d-8a1a-ff3bd6c77dec)<br>
Legg merke til de 7 første treffene som er i [navnerommene](https://en.wikipedia.org/wiki/Namespace) til `rdf:`, `owl:` og `rdfs`. De har ingen praktisk bruk for oss i våre spørringer. I Grep har vi laget et navnerom vi har kalt `u:` som vi i PREFIXen øverst i spørringen har definert som  http://psi.udir.no/ontologi/kl06/. Alle forekomstene av disse listes altså opp under "o" i resultatsettet, sammen med de fra `rdf:` osv.

Nå passer det faktisk bra å nevne at vi i Grep har vi laget vår egen type-referanse, kalt `u:grep-type` som vi kan skrive i stedet for `rdf:type`. Da får vi alle Grep-typene, uten de fra de andre navnerommene utenfor psi.udir.no. Alle elementer i Grep er da både `rdf:type` og `u:grep-type`. I spørringene i dette kurset hender det at vi veksler mellom dem, særlig fordi RDF-standarden har definert at vi i stedet for `rdf:` bare kan skrive `a` som i den grammatiske artikkelen "a" i engelsk. Altså som `?s a u:aarstrinn` ("?s is a u:aarstrinn"). Mer semantisk får du det ikke :wink:.

## Øvelse 1: List Grep-typer
Første øvelse blir da å skrive en spørring der vi kun lister opp grep-typene.<br>
Se [fasit](#fasit-øvelse-1-list-grep-typer) nederst på siden


---

# Fasit, øvelser
## Fasit, Øvelse 1: List Grep-typer
Denne skulle være enkel. Vi bare bytter `rdf:type` med `u:grep-type`:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>

select distinct ?o where { 
	?s u:grep-type ?o .
}
```
Vi får nå 44 treff (i skrivende stund), altså bare Grep-typer.<br>
Men legg merke til at vi har fjernet linjen `PREFIX rdf: ...`. Den trenger vi ikke lenger i denne spørringen.