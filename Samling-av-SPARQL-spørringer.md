> For English, see [[Collection of SPARQL queries|engSamling-av-SPARQL-spørringer]]

> 2024-06-15: Dette er en revisjon etter en gjennomgang av alle spørringene etter inntreden av modulstrukturerte læreplaner (for voksne). Vi benyttet også anledningen til å omstrukturere ved å lage kapitler etter hvilken grep-type som har hovedrollen i spørringen. Noen ganger også etter forholdet mellom to typer (f.eks. fra læreplaner til fagkoder, og omvendt). Vi har også forsynt hver spørring med en referanse ([[egenkomponert UID]]) som gjør det enklere å vise til en spesifikk spørring. <!-- Den forrige versjonen kan nås på [[Samling av SPARQL-spørringer_2022]] -->


## Miljøer
Denne siden inneholder eksempler på SPARQL-spørringer som kan testes mot miljøene. Se også [[Tilgang til miljøer]].
* Beta: https://sparql-beta-data.udir.no/#/dataset/repositories/query (bruk denne til testing) (data oppdateres nattlig)
* Produksjon: https://sparql-data.udir.no/#/dataset/repositories/query (bruk denne kun til produksjonsformål) (data oppdateres nattlig)
* Grep-sandkassen er et eksternt og eksperimentelt miljø utenfor Udir (se [[Tilgang til miljøer]])


# Innhold
- [Først noen innledende tips](#F%C3%B8rst-noen-innledende-tips)
- [Utforskende SPARQL-spørringer](#Utforskende-SPARQL-sp%C3%B8rringer)
- [Spørringer mot innholdet](#sp%C3%B8rringer-mot-innholdet)
  - [Spørringer i læreplan-sfæren](#sp%C3%B8rringer-i-l%C3%A6replan-sfæren)
  - [Spørringer mot fagkode-sfæren](#sp%C3%B8rringer-mot-fagkode-sf%C3%A6ren)
  - [Læreplaner og fagkoder](#l%C3%A6replaner-og-fagkoder)
  - [Andre spørringer](#andre-sp%C3%B8rringer)
- [SPARQL-spørringer som tilsvarer "spesialspørringene" i REST](#sparql-sp%C3%B8rringer-som-tilsvarer-spesialsp%C3%B8rringene-i-rest)



<!-- F Ø R S T    N O E N    I N N L E D E N D E    T I P S -->

<details closed>
  <summary>
    <H1>Først noen innledende tips:</H1>&nbsp;&nbsp; [klikk for å åpne/lukke kapittelet]<br>
    <i>Nedenfor (hvis du klikker på overskriften over) har vi samlet noen innledende tips. Først noen anbefalinger til kilder du kan bruke til å sette deg inn i SPARQL generelt, deretter noen tips som handler om SPARQL-spørringer mot Grep spesielt.</i> [<u>Klikk for å åpne avsnittet</u>]<br><br>
  </summary>
Først kan vi nevne at vi har prøvd å lage et kurs i SPARQL: [Søk i Grep med hjelp av SPARQL](SPARQL%E2%80%90kurs).

[Prof. Dr. Harald Sack](https://www.fiz-karlsruhe.de/en/forschung/lebenslauf-prof-dr-harald-sack) fra FIZ Karlsruhe – Leibniz Institute for Information Infrastructure, har laget et par foredragsserier på Youtube som kan anbefales for de som ønsker å gå i dybden:
- [Linked Data Engineering (Semantic Web) OpenHPI](https://www.youtube.com/playlist?list=PLoOmvuyo5UAfY6jb46jCpMoqb-dbVewxg) (45 videoer fra 2019)
- [Knowledge Engineering with Semantic Web Technologies](https://www.youtube.com/playlist?list=PLoOmvuyo5UAcBXlhTti7kzetSsi1PpJGR) (70 videoer fra 2019)

En annen som også kan anbefales i samme sjanger, er Professur für Wissensbasierte Systeme, Markus Krötzsch fra Technische Universität Dresden. Han har blant annet delt denne spillelisten:
- [Knowledge Graphs (lecture)](https://www.youtube.com/playlist?list=PLar5iR7mhb4dJHDSjmeo6W7HomHBSZf9t) (33 videoer, februar 2021)

I tillegg til mye matnyttig (i betydningen praktisk og håndfast), byr han også på en del om grafteori i denne sammenhengen.

Merk at Harald Sack bruker Virtuoso i eksemplene sine, og ikke Apache Jena Fuseki, som er motoren vi bruker. Derfor kan det være noen få avvik på hvordan man utformer spørringer. Dette er også greit å vite for de som brukte den første versjonen av Greps SPARQL-tjeneste, som jo var basert på Virtuoso. Vi har f.eks. funnet at
- i Fuseki må du i "FILTER(LANG("... eksplisitt definere "default" for å få default-språket for en språkversjonert streng, og ikke en tom streng ("") som vi gjorde i Virtuoso
- i Fuseki krever REGEX-filteret "str" for å gjøre om til streng hvis du vil filtrere på noe som er url - f.eks i `"FILTER REGEX(str(?status), "publisert", "i")"` er `?status` i dette tilfellet i utgangspunktet returnert som url, om du ikke som i eksempelet over spesifiserer at du vil ha den som en streng. Dette filteret finner du mange eksempler på i samlingen nedenfor.
- Når du konkatenerer i SELECT-delen av spørringer, må du i Fuseki sette hele konkateneringsuttrykket i en ytre parentes, slik som i snutten nedenfor:<br>
```sparql
SELECT DISTINCT ?s (concat(group_concat(distinct ?x;separator=', ')) as ?y) ...osv 
```

Vi håper ikke de innledende linjene var avskrekkende. Det meste i videoene nevnt over er bygd på de samme prinsippene, og kan brukes hos oss. Nedenfor finner du mange eksempler du kan ta utgangspunkt i, og vi håper de er til hjelp.

</details>

Du er kanskje vant til å se at alle variabler skrives med `?` foran, som i `?s ?p ?o`. Men i de tilfellene vi ikke bryr oss om hva som er bak variabelen, kan vi bruke variablene anonymt ved å bruke symbolet for "array"/liste, nemlig `[]`. Vi kaller ikke på innholdet, men det må uansett representeres av noe i enten subjekt-plassen og/eller i objektplassen i trippelen. Derfor er f.eks `[] u:grep-type []` en gyldig triple, og den betyr "_alt `[`hva som helst`]` som er `u:grep-type` `[`hva som helst`]`, vi bryr oss verken om hva subjektet eller objektet er, bare at det er noe...._"





<!-- U T F O R S K E N D E    S P Ø R R I N G E R -->

<details open>  <!-- details utforskende spørringer -->
  <summary><H1>Utforskende SPARQL-spørringer</H1>&nbsp;&nbsp; [åpne/lukke]</summary>
<a name="xb10g44T"></a>

### List opp typer (rdf-måten med prefix)
<SUP>Ref.: <a href="#xb10g44T">xb10g44T</a></SUP>
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
SELECT DISTINCT ?type
WHERE { 
    [] rdf:type ?type 
}
```
<a name="xb10g46s"></a>eller<br>
<SUP>Ref.: <a href="#xb10g46s">xb10g46s</a></SUP>
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
SELECT DISTINCT ?type
WHERE { 
    [] rdf:type ?type 
}
```
<a name="xb10g46D"></a>eller<br>
<SUP>Ref.: <a href="#xb10g46D">xb10g46D</a></SUP>
```sparql
SELECT DISTINCT ?type WHERE
{
    [] a ?type 
}
```

<a name="xb10g47m"></a>

### List opp typer på Grep-måten (med grep-typer)
<SUP>Ref.: <a href="#xb10g47m">xb10g47m</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?type
WHERE {
[] u:grep-type ?type
}
```

<a name="xb10g47z"></a>

### List opp alle properties
<SUP>Ref.: <a href="#xb10g47z">xb10g47z</a></SUP>
```sparql
SELECT DISTINCT ?property
WHERE {
    [] ?property [] .
    FILTER (!CONTAINS(STR(?property), "gyldighet-"))
}
```
Negasjonsfilteret for å fjerne "gyldighet-" fra resultatet handler om ett av våre tiltak for å _forflate_ gyldighetsinformasjon på koblinger/referanser. Se artikkelen: [[Blanke noder for gyldighetsinformasjon i referanseobjekter]].

<a name="xb11g16e"></a>

### Mer matnyttig: Hvilke properties blir brukt av en bestemt type
<SUP>Ref.: <a href="#xb11g16e">xb11g16e</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?property
WHERE {
    [] a u:laereplan_lk20;
     ?property [] .
FILTER (!CONTAINS(STR(?property), "gyldighet-"))
}
```
<SUP>_Negasjonsfiltere: se forklaring til forrige spørring_</SUP>

<a name="xb10g48s"></a>

### List opp hva et gitt element har
<SUP>Ref.: <a href="#xb10g48s">xb10g48s</a></SUP>
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
SELECT * WHERE {
    d:NOR01-08 ?p ?o
}
```
## Statistikk
<a name="xb10g48C"></a>

### Antall tripler
<SUP>Ref.: <a href="#xb10g48C">xb10g48C</a></SUP>
```sparql
SELECT (COUNT(*) AS ?tripler) WHERE {
    ?s ?p ?o
}
```
<a name="xb10g48Q"></a>

### Antall entiteter
<SUP>Ref.: <a href="#xb10g48Q">xb10g48Q</a></SUP>
```sparql
SELECT (COUNT(distinct ?s) AS ?entiteter) WHERE{
    ?s a []
}
```
<a name="xb10g49&"></a>

### Antall typer A (RDF-typer)
<SUP>Ref.: <a href="#xb10g49&">xb10g49&</a></SUP>
```sparql
SELECT (COUNT(distinct ?o) AS ?typer) WHERE{
    [] a ?o
}
```

<a name="xb10g49l"></a>

### Antall typer B (Grep-typer)
<SUP>Ref.: <a href="#xb10g49l">xb10g49l</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT (COUNT(distinct ?o) AS ?typer) WHERE{
    [] u:grep-type ?o
}
```

<a name="xb10g49w"></a>

### Antall distinkte predikater
<SUP>Ref.: <a href="#xb10g49w">xb10g49w</a></SUP>
```sparql
SELECT (COUNT(distinct ?p) AS ?predikater) WHERE{
    [] ?p []
}
```

<a name="xd12g38D"></a>

### Hvilke egenskaper er like for alle typer
For noen spørringer siden så vi at vi kunne telle antall grep-typer (<a href="#xb10g49l">xb10g49l</a>). I denne spørringen lister vi opp alle predikater/properties som er brukt av alle disse typene. Med andre ord – hvilke egenskaper finnes for alle grep-typer?
<br><SUP>Ref.: <a href="#xd12g38D">xd12g38D</a></SUP><br>
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?property
WHERE {
    [] ?property [] ;
       u:grep-type ?type .
    {
        SELECT (COUNT(DISTINCT ?type) AS ?totaltAntallTyper)
        WHERE {
            [] u:grep-type ?type .
        }
    }
}
GROUP BY ?property ?totaltAntallTyper
HAVING (COUNT(DISTINCT ?type) = ?totaltAntallTyper)
```
I denne spørringen bruker vi en delspørring inne i det vi kan kalle hovedspørringen. Den evalueres først, og formålet er å telle totalt antall typer som vi bruker i HAVING nederst der vi modifiserer spørringen. Der teller vi `?type` for mønsteret der vi har alle `?property` for hver `u:grep-type ?type`, og bestemmer at det skal være likt med `?totaltAntallTyper` som vi fant i den indre spørringen. Siden vi vet at (i skrivende stund) har 44 grep-typer totalt, kunne vi også skrevet en enklere spørring, slik:

<SUP><a name="xd21g20g"></a>Ref.: <a href="#xd21g20g">xd21g20g</a></SUP>
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?property
WHERE {
    [] ?property [] ;
       u:grep-type ?type .
}
GROUP BY ?property
HAVING (COUNT(distinct ?type) >= 44)
```
Og for fremtiden vil denne trolig også fungere også etter at vi får flere typer enn 44, siden vi bruker `>=` (større eller lik).

<a name="xb10g49G"></a>

### Antall distinkte subjekt-noder
<SUP>Ref.: <a href="#xb10g49G">xb10g49G</a></SUP>
```sparql
SELECT (COUNT(DISTINCT ?s ) AS ?no) WHERE{
    ?s ?p []
}
```

<a name="xb10g50b"></a>

### Antall distinkte objekt-noder 
Merk negasjonsfilteret `!isLiteral` som filtrerer bort alle ?o som er tekststrenger<br>
<SUP>Ref.: <a href="#xb10g50b">xb10g50b</a></SUP>
```sparql
SELECT (COUNT(DISTINCT ?o ) AS ?antallObjektnoder) {
    ?s ?p ?o 
    filter(!isLiteral(?o)) 
}
```



</details> <!-- /details utforskende spørringer -->





<!-- ############################################################ -->
<!-- ############################################################ -->
<!-- ##                                                        ## -->
<!-- ##   S P Ø R R I N G E R    M O T    I N N H O L D E T    ## -->
<!-- ##                                                        ## -->
<!-- ############################################################ -->
<!-- ############################################################ -->



<details open>  <!-- details spørringer mot innholdet -->
  <summary><H1>Spørringer mot innholdet</H1>&nbsp;&nbsp; [åpne/lukke]</summary>







<!-- ################################################################ -->
<!-- #   S P Ø R R I N G E R    I    L Æ R E P L A N S F Æ R E N    # -->
<!-- ################################################################ -->




<details open>  <!-- details spørringer i lærpelansfæren -->
  <summary><H2>Spørringer i læreplan-sfæren</H2>&nbsp;&nbsp; [åpne/lukke]</summary>


### Viktig informasjon om læreplan i Grep
I Grep har vi to grep-typer som representerer læreplaner i Kunnskapsløftet:
<ol>
  <li><b>'laereplan'</b>: Læreplaner i Kunnskapsløftet LK06 som var gyldige fra 2006, og til og med overgangen til "fagfornyelsen" (våren 2023)</li>
  <li><b>'laereplan_lk20'</b>: Læreplaner i Kunnskapsløftet LK20, "fagfornyelsen" som var gyldige fra 2020 (noe overlapp med LK06 i overgangen)</li>
     <ol>
      <li>Egenskapen 'laereplanstruktur' med verdien <a href="https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_1">laereplanstruktur_1</a> angir de "vanlige" læreplanene (uri i SPARQL: <a  href="http://psi.udir.no/kl06/laereplanstruktur_1">laereplanstruktur_1</a>).</li>
      <li>Egenskapen 'laereplanstruktur' med verdien <a href="https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_2">laereplanstruktur_2</a> angir de modulstrukturerte læreplanene som blir innført høsten 2024 (uri i SPARQL: <a href="http://psi.udir.no/kl06/laereplanstruktur_2">laereplanstruktur_2</a>).</li>
    </ol>
  </li>
</ol>

Når det gjelder LK20-planer, og du vil f.eks. ignorere de modulstrukturerte, så kan du spesifisere dette i spørringen ved å angi hvilken av de to du vil ha:<br>
<SUP><a name="xb10g50T"></a>Ref.: <a href="#xb10g50T">xb10g50T</a></SUP>
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	?s a u:laereplan_lk20 ;
       u:laereplanstruktur d:laereplanstruktur_2
}
```
<SUP>_Denne spørringen spesifiserer at læreplanene som listes i resultatet skal være modulstrukturert. Hvis du vil ha de "vanlige", skriver du heller `d:laereplanstruktur_1`_

<a name="xb10g51d"></a>

### List alle av typen laereplan i default-språket
<SUP>Ref.: <a href="#xb10g51d">xb10g51d</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
    ?uri a u:laereplan_lk20 ;
         u:tittel ?tittel ;
         u:kode ?kode .
    FILTER (lang(?tittel) = "default")
} ORDER BY ?kode ?tittel
```


<a name="xb11g18K"></a>

### Samme som over, men filtrert på status publisert
<SUP>Ref.: <a href="#xb11g18K">xb11g18K</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?tittel ?kode WHERE {
    ?uri a u:laereplan_lk20 ;
         u:tittel ?tittel ;
         u:status ?status ;
         u:kode ?kode .
    FILTER REGEX(str(?status), "publisert", "i")
    FILTER (lang(?tittel) = "default")
} ORDER BY ?kode
```

<a name="xd11g22k"></a>

### Hvilke predikater har LK06- og LK20-læreplaner felles?
Læreplaner av LK06-typen og LK20-typen har mange egenskaper som er ulike, men også en del som er like. Her er en spørring som viser hvilke (hvis vi holder oss til RDF-terminologien) "predikater" de begge har:<br>
<SUP>Ref.: <a href="#xd11g22k">xd11g22k</a></SUP>
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?predikat WHERE { 
    {
        SELECT DISTINCT ?predikat WHERE {
            ?s a u:laereplan ;
               ?predikat ?o.
        }
    }
    FILTER EXISTS {
        ?s2 a u:laereplan_lk20 ;
            ?predikat ?o2.
    }
}
ORDER BY ?predikat
```
Vi kan også nevne at i listen over predikater som både LK06 og LK20 har, så er `u:fastsatt-spraak` en god kandidat å ta utgangspunkt i for å liste alle læreplaner uansett "reform":

<a name="xd11g27i"></a>

### List læreplaner uansett om de er fra LK06 eller LK20:
<SUP>Ref.: <a href="#xd11g27i">xd11g27i</a></SUP>
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
    ?laereplan u:fastsatt-spraak  [] .
}
```


<a name="xb10g51N"></a>

### Alle publiserte "laereplaner" for grunnskolen i default-språket
<SUP>Ref.: <a href="#xb10g51N">xb10g51N</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
    ?laereplan a u:laereplan ;
               u:tittel ?tittel ;
               u:kode ?kode ;
               u:opplaeringsnivaa ?nivaa ;
               u:status ?status .
    FILTER regex(str(?status), "publisert", "i")
    FILTER regex(str(?nivaa), "grunnskole", "i")
    FILTER (lang(?tittel) = "default")
} ORDER BY ?kode
# endring: "u:har-opplaeringsnivaa" har byttet navn til "u:opplaeringsnivaa" for å forenkle, eller bedre matche navngivning i JSON-endepunktet
```

> **Merk:** Alle LK06-læreplaner (`u:laereplan`) har nå status utgått, så denne spørringen gir ingen treff i dag. Bytt `u:laereplan` med `u:laereplan_lk20` for å prøve den på LK20.



### <a name="xb11g20M"></a>Publiserte "laereplaner" uten erstatter-relasjon ved hjelp av negasjon
<SUP>Ref.: <a href="#xb11g20M">xb11g20M</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
    ?laereplan a u:laereplan ;
               u:tittel ?tittel ;
               u:kode ?kode ;
               u:status ?status .
    MINUS { ?laereplan u:erstatter ?erstatter. }
    FILTER regex(str(?status), "publisert", "i")
    FILTER (lang(?tittel) = "default")
} ORDER BY ?kode
```

> **Merk:** Alle LK06-læreplaner (`u:laereplan`) har nå status utgått, så denne spørringen gir ingen treff i dag. Bytt `u:laereplan` med `u:laereplan_lk20` for å prøve den på LK20.

### <a name="xb11g20z">Engelsk oversettelse av angitt "tittel"</a>
<SUP>Ref.: <a href="#xb11g20z">xb11g20z</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT *
 WHERE { 
    ?laereplan u:tittel  "Læreplan i norsk"@nob ;
               u:tittel  ?tittel .
    FILTER langMatches(lang(?tittel), "eng" )
}
```
### <a name="xb10g53b">Tekstsøk i flere tekstfelt i LK06-planer</a> (LP-tittel. formålkapittelet, kompetansemål)
<SUP>Ref.: <a href="#xb10g53b">xb10g53b</a></SUP>
```sparql
PREFIX u:<http://psi.udir.no/ontologi/kl06/>
PREFIX d:<http://psi.udir.no/kl06/>
SELECT DISTINCT ?soeketekst ?data ?type ?lptittel WHERE {
    {
        ?kompetansemaal a u:kompetansemaal ;
                        u:tittel ?soeketekst ;
                        u:kode ?kode ;
                        u:url-data ?data ;
                        u:grep-type ?type ;
                        u:tilhoerer-laereplan ?lp ;
                        u:tilhoerer-kompetansemaalsett ?kms .
        ?lp u:tittel ?lptittel .
        FILTER (lang(?lptittel) = "default")
        FILTER (lang(?soeketekst) = "default")
    }
    UNION
    {
        ?laereplan a u:laereplan .
        ?laereplan u:tittel ?soeketekst ;
                   u:tittel ?lptittel ;
                   u:kode ?kode ;
                   u:url-data ?data ;
                   u:status ?status ;
                   u:grep-type ?type .
        FILTER regex(str(?status), "publisert", "i")
        FILTER (lang(?lptittel) = "default")
        FILTER (lang(?soeketekst) = "default")
    }
    UNION
    {
        ?laereplan a u:laereplan .
        ?laereplan u:formaal ?soeketekst ;
                   u:kode ?kode ;
                   u:tittel ?lptittel ;
                   u:url-data ?data ;
                   u:grep-type ?type ;
                   u:status ?status .
        FILTER regex(str(?status), "publisert", "i")
        FILTER (lang(?lptittel) = "default")
        FILTER (lang(?soeketekst) = "default")
    }
    FILTER regex(str(?soeketekst), "i forhold til", "i")
} ORDER BY ?type ?data
```

### <a name="xb10g53q">Tekstsøk i flere tekstfelt, en litt mer generisk versjon</a>
<SUP>Ref.: <a href="#xb10g53q">xb10g53q</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?s ?tittel ?type ?soeketekst ?tekstFor ?tilhoererLaereplan ?laereplanTittel where { 
	?s ?tekstFor ?soeketekst ;
       u:grep-type ?type ;
       u:tittel ?tittel ;
       u:status ?status .
    OPTIONAL {
        ?s u:tilhoerer-laereplan ?tilhoererLaereplan .
        ?tilhoererLaereplan u:tittel ?laereplanTittel .
    FILTER (lang(?laereplanTittel) = "default")
    }
    FILTER (isLiteral(?soeketekst) 
        && (lang(?tittel) = "default") 
        && (regex(?soeketekst, "digital dømmekraft", "i")
        && (regex(str(?status), "publisert", "i")
        )))
} ORDER BY ?tilhoererLaereplan ?s
```


### <a name="xb10g53C"></a>Tekstsøk i kompetansemål (både LK06 og LK20) for å finne læreplan
<SUP>Ref.: <a href="#xb10g53C">xb10g53C</a></SUP>
```sparql
prefix u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?s ?kmKode ?kmTekst ?laereplanTittel ?laereplan WHERE {
    [] ^u:tilhoerer-kompetansemaalsett ?kompetansemaal . # triks for å få både LK06 og LK20 versjoner
    ?kompetansemaal u:tittel ?kmTekst ;
                    u:kode ?kmKode ;
                    u:tilhoerer-kompetansemaalsett/u:etter-fag/u:laereplan-referanse ?laereplan .
    ?laereplan u:tittel ?laereplanTittel ;
               u:status ?lpStatus .
    FILTER (regex(?kmTekst, "i forhold til", "i")
        && (lang(?kmTekst) = "default")
        && (lang(?laereplanTittel) = "default")
        && (regex(str(?lpStatus), "publisert", "i")))
 } ORDER BY ?laereplan ?kmKode
```

### <a name="xb10g53Y"></a>Tekstsøk: Kompetansemål i LK20 som er likelydende
<SUP>Ref.: <a href="#xb10g53Y">xb10g53Y</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select DISTINCT ?tittel1 (concat(group_concat(distinct ?km2;separator=', ')) as ?kompArray) (COUNT (distinct ?k2 ) as ?antLike) where {
# (concat('[',group_concat(distinct ?km2;separator=','),']') as ?komp2) # Hvis du vil vise ?komp2 som array    
    ?k1 a u:kompetansemaal_lk20 ;
       u:kode ?km1 ;
       u:tittel ?tittel1;
       u:tilhoerer-laereplan ?lp1 ;
       u:tittel ?tittel2 .
    FILTER (lang(?tittel1) = "default")
    FILTER (lang(?tittel2) = "default")
    ?k2 u:tittel ?tittel2 ;
        u:kode ?km2 ;
        u:tilhoerer-laereplan ?lp2 .
    ?lp1 u:grep-type u:laereplan_lk20 ; u:kode ?lpKode1 ;
         u:tittel ?lpTittel1 . FILTER (lang(?lpTittel1) = "default")
    ?lp2 u:grep-type u:laereplan_lk20 ; u:kode ?lpKode2 ;
         u:tittel ?lpTittel2 . FILTER (lang(?lpTittel2) = "default")
    
    FILTER (?tittel2 = ?tittel1)
    FILTER (?k1 != ?k2)
#    FILTER (?lp1 != ?lp2)
} 
GROUP BY ?tittel1 
ORDER BY DESC(?antLike)
```

### <a name="xb10g54n"></a>Tekstsøk: Kompetansemål i LK06 som er likelydende med kompetansemål i LK20
<SUP>Ref.: <a href="#xb10g54n">xb10g54n</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select DISTINCT ?tittel1 (concat(group_concat(distinct ?km1;separator=', ')) as ?kompArray1) (concat(group_concat(distinct ?km2;separator=', ')) as ?kompArray2) (COUNT (distinct ?k1 ) as ?antLike1)  (COUNT (distinct ?k2 ) as ?antLike2) where {
#  Hvis du vil vise ?komp2 som array    (concat('[',group_concat(distinct ?km2;separator=','),']') as ?komp2)
    ?k1 a u:kompetansemaal ;
       u:kode ?km1 ;
       u:tittel ?tittel1;
       u:tilhoerer-laereplan ?lp1 ;
       u:tittel ?tittel2 .
    FILTER (lang(?tittel1) = "default")
    FILTER (lang(?tittel2) = "default")
    ?k2 u:tittel ?tittel2 ;
        u:kode ?km2 ;
        u:tilhoerer-laereplan ?lp2 .
    ?lp1 u:grep-type u:laereplan ; u:kode ?lpKode1 ;
         u:tittel ?lpTittel1 . FILTER (lang(?lpTittel1) = "default")
    ?lp2 u:grep-type u:laereplan_lk20 ; u:kode ?lpKode2 ;
         u:tittel ?lpTittel2 . FILTER (lang(?lpTittel2) = "default")
    
    FILTER ((?tittel2 = ?tittel1) && (?k1 != ?k2))
#    FILTER (?lp1 != ?lp2)
} 
GROUP BY ?tittel1 
ORDER BY DESC(?antLike2) DESC(?antLike1)
```

### <a name="xb10g54B"></a>Kompetansemål som er koblet til flere oppgitte grunnleggende ferdigheter, listet i linje 9 (LK20)
<SUP>Ref.: <a href="#xb10g54B">xb10g54B</a></SUP>
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?lp ?lpTittel ?kmsKode ?kmsTittel ?km ?tittel  where { 
?KM a u:kompetansemaal_lk20 ;
    u:kode ?km ;
    u:tittel ?tittel ;
    u:tilhoerer-kompetansemaalsett ?kms ;
    u:tilhoerer-laereplan ?lp ;
    u:tilknyttede-grunnleggende-ferdigheter d:GF1, d:GF2, d:GF3, d:GF4, d:GF5 .
    FILTER (lang(?tittel) = "default")

#    MINUS { ?KM u:tilknyttede-grunnleggende-ferdigheter [] . }
?lp u:tittel ?lpTittel ;
    u:kode ?lpKode .
    FILTER (lang(?lpTittel) = "default")
?kms u:tittel ?kmsTittel ;
     u:kode ?kmsKode . 
    FILTER (lang(?kmsTittel) = "default")

} ORDER BY ?lp ?kms ?km
```

### <a name="xb10g54U"></a>List kompetansemål (LK20), vis default-språk, men tving nordsamisk til å vise bokmål
Legg spesielt merke til avsnittet der vi binder nordsamisk (@sme) til bokmål (@nob). I denne spørringen har vi i tillegg listet opp tilgjengelige språk som tilhørende læreplan har (kolonnen helt til høyre i resultatet). Av kapasitetshensyn har vi også satt en LIMIT på 1000, men denne kan fjernes ved faktisk bruk (15 240 rader per 30. november 2026).<br>
<SUP>Ref.: <a href="#xb10g54U">xb10g54U</a></SUP>
```sparql
# Alle kompetansemål (LK20) sortert etter læreplan, kompetansemålsett og rekkefølgen til kompetansemålet innenfor hvert  kompetansemålsett
# Har også lagt inn liste over hvilke tilgjengelige språk som læreplanen har
# Linje 17: Kan tas med ved behov (fjern da "#"). Tar da kun med publiserte læreplaner
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>
PREFIX d: <http://psi.udir.no/kl06/>
select ?lpKode ?lpTittel ?status ?kmsKode ?kmsTittel ?kompKode ?kompTtittel ?urlData ?fastsattSpr (concat(group_concat(distinct ?sprk;separator=', ')) as ?spraak) where { 
	?komp a u:kompetansemaal_lk20 ;
          u:url-data ?urlData ;
          u:kode ?kompKode ;
          u:tittel ?kompTtittel ;
          u:rekkefoelge ?rekkefoelge ;
          u:tilhoerer-kompetansemaalsett ?kms ;
          u:tilhoerer-laereplan ?lp .
    ?lp u:kode ?lpKode ;
        u:status ?st ;
#        u:status st:publisert ;
        u:fastsatt-spraak ?fastsattSpr ;
        u:tilgjengelige-spraak ?spr ;
        u:tittel ?lpTittel .
    ?kms u:kode ?kmsKode ;
         u:kortform ?kmsTittel .
    ?spr u:kode ?sprk .
    BIND (
  IF(?st = st:publisert, str("publisert"), "utgått")
  	AS ?status
)
# BIND nedenfor (kombinert med filtrene nedenfor) tvinger nordsamiske titler til å vises i bokmål
 BIND (
        IF(?fastsattSpr = d:sme, "nob" , "default"
            ) AS ?spraak
    )   
    FILTER (lang(?kompTtittel) = ?spraak)
    FILTER (lang(?lpTittel) = ?spraak)
    FILTER (lang(?kmsTittel) = ?spraak)
} 
GROUP BY ?lpKode ?lpTittel ?status ?kmsKode ?kmsTittel ?kompKode ?kompTtittel ?urlData ?fastsattSpr
ORDER BY ?lpKode ?kms ?rekkefoelge
LIMIT 1000
```



### <a name="xb10g55d"></a>List læreplaner (LK06) som er fastsatt av Kunnskapsdepartementet
<SUP>Ref.: <a href="#xb10g55d">xb10g55d</a></SUP>
```sparql
prefix u: <http://psi.udir.no/ontologi/kl06/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT * WHERE {
?uri rdf:type u:laereplan ;
u:tittel ?tittel ;
u:kode ?kode ;
u:fastsettelsestekst ?fastsatt_av .
    FILTER regex(str(?fastsatt_av), "av K", "i")
    FILTER (lang(?tittel) = "default")
    FILTER (lang(?fastsatt_av) = "default")
}
```
### <a name="xb10g55o"></a>Antall publiserte læreplaner
<SUP>Ref.: <a href="#xb10g55o">xb10g55o</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT (count (?telleobjekt) as ?antall) WHERE {
    ?telleobjekt a u:laereplan_lk20 ;
        u:status ?status .
    FILTER regex(str(?status), "publisert","i")
}
```
### <a name="xb10g55A"></a>Antall læreplaner på et oppgitt språk/målform
<SUP>Ref.: <a href="#xb10g55A">xb10g55A</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select (count (?telleobjekt) as ?antall) where {
    ?telleobjekt a u:laereplan_lk20;
                 u:tittel ?tittel ;
                 u:status ?status .
    FILTER regex(str(?status), "publisert","i")
FILTER (lang(?tittel) = "nob")
}
```

### <a name="xb10g55B"></a>Læreplan (LK20) og fastsatt språk: Bokmåls- og nynorskandel
Antall læreplaner fastsatt på enten bokmål eller nynorsk (nordsamisk er trukket fra)
<br><SUP>Ref.: <a href="#xb10g55B">xb10g55B</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  (COUNT(?nob) as ?antallBokmål) (COUNT(?nno) as ?antallNynorsk) (COUNT(*)as ?totBokmålOgNynorsk) where { 
    ?lp a u:laereplan_lk20 ;
    OPTIONAL{?lp u:fastsatt-spraak ?nob FILTER(?nob = d:nob)}
    OPTIONAL{?lp u:fastsatt-spraak ?nno FILTER(?nno = d:nno)}
    MINUS{?lp u:fastsatt-spraak ?sme FILTER(?sme = d:sme)}
}
```

### <a name="xb10g56f"></a>Læreplan (LK20) og fastsatt språk: Andel fastsatt på bokmål nynorsk og nordsamisk
Antall læreplaner fastsatt på enten bokmål, nynorsk  eller nordsamisk
<br><SUP>Ref.: <a href="#xb10g56f">xb10g56f</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  (COUNT ( ?nob ) as ?antallBokmål) (COUNT ( ?nno ) as ?antallNynorsk) (COUNT (*) as ?totBokmålNynorskogNordsamisk) where { 
    ?lp a u:laereplan_lk20 ;
    OPTIONAL{?lp u:fastsatt-spraak ?nob FILTER(?nob = d:nob)}
    OPTIONAL{?lp u:fastsatt-spraak ?nno FILTER(?nno = d:nno)}
    OPTIONAL{?lp u:fastsatt-spraak ?sme FILTER(?sme = d:sme)}
}
```

### <a name="xb10g56K"></a>Læreplan (LK06 og LK20) og fastsatt språk: Bokmåls- nynorsk og  nordsamisk-andel
Antall læreplaner fastsatt på enten bokmål, nynorsk eller nordsamisk (filtrert på publiserte)
<br><SUP>Ref.: <a href="#xb10g56K">xb10g56K</a></SUP>
```sparql
# Fordeling av fastsatt-språk alle læreplaner (kun status publisert)
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select (COUNT(?nob) as ?antallBokmål) (COUNT(?nno) as ?antallNynorsk) (COUNT(?sme) as ?antallNordsamisk) (COUNT(?lp) as ?totBokmålNynorskOgNordsamisk) where { 
	{?lp a u:laereplan_lk20 ; u:status ?status } 
    UNION 
    { ?lp a u:laereplan ; u:status ?status}
    OPTIONAL{?lp u:fastsatt-spraak ?nob FILTER(?nob = d:nob)}
    OPTIONAL{?lp u:fastsatt-spraak ?nno FILTER(?nno = d:nno)}
    OPTIONAL{?lp u:fastsatt-spraak ?sme FILTER(?sme = d:sme)}
    FILTER REGEX(str(?status), "publisert", "i")
}
```


### <a name="xb10g56T"></a>Hvilke læreplaner (LK06) har merkelappen "valgfag"?
<SUP>Ref.: <a href="#xb10g56T">xb10g56T</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?laereplan ?tittel WHERE {
    ?laereplan a u:laereplan ;
               u:tittel ?tittel ;
               u:merkelapper ?merkelapp .
    FILTER regex(str(?merkelapp), "valg", "i")
    FILTER (lang(?tittel) = "default")
} ORDER BY  ?laereplan
```


### <a name="xb10g57g"></a>Liste over publiserte læreplaner (LK06) som har merkelapp
<SUP>Ref.: <a href="#xb10g57g">xb10g57g</a></SUP>
```sparql
prefix u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?laereplan ?tittel ?merkelappTittel WHERE {
    ?laereplan a u:laereplan ;
               u:tittel ?tittel ;
               u:status ?status ;
               u:merkelapper ?merkelapp .    
    ?merkelapp u:tittel ?merkelappTittel .
    FILTER (regex(str(?status), "publisert")
        && (lang(?tittel) = "default")
        && (lang(?merkelappTittel) = "default"))
} ORDER BY ?laereplan ?merkelapp
```

> **Merk:** Alle LK06-læreplaner (`u:laereplan`) har nå status utgått, så denne spørringen gir ingen treff i dag. Bytt `u:laereplan` med `u:laereplan_lk20` for å prøve den på LK20.

### <a name="xb10g57u"></a>Hvilke trinn gjelder læreplanen for?
<SUP>Ref.: <a href="#xb10g57u">xb10g57u</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?trinn WHERE {
    d:SAS1-04 u:kompetansemaalsett/u:etter-aarstrinn ?aarstrinn .
    ?aarstrinn u:rekkefoelge ?trinnOrder ;
               u:tittel ?trinn .
    FILTER (lang(?trinn) = "default")
} ORDER BY ?trinnOrder
```

### <a name="xb10g57K"></a>Fra kompetansemål til læreplan
<SUP>Ref.: <a href="#xb10g57K">xb10g57K</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT ?kmkode ?kompetansemaal ?kmstittel ?laereplan ?lpkode
WHERE {
    d:KM1256 u:tittel ?kompetansemaal ;  # prøv også d:K15426 for et LK06-kompetansemål
             u:kode ?kmkode ;
             u:tilhoerer-laereplan ?lp ;
             u:tilhoerer-kompetansemaalsett ?kms .
    ?kms u:tittel ?kmstittel .
    ?lp u:tittel ?laereplan ;
        u:kode ?lpkode .
    FILTER (
        (lang(?kompetansemaal) = "default")
        && (lang(?kmstittel) = "default")
        && (lang(?laereplan) = "default")
    )
}
```

### <a name="xb11g19k"></a>Fra kompetansemål til trinn
<SUP>Ref.: <a href="#xb11g19k">xb11g19k</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT ?tittel ?etterAarstrinn ?benyttesPaaAarstrinn WHERE {
    d:KM1 u:tittel ?tittel ;
             u:tilhoerer-kompetansemaalsett/u:etter-aarstrinn ?etterTrinn ;
             u:tilhoerer-kompetansemaalsett/u:benyttes-paa-aarstrinn ?benyttesPaa .
    ?etterTrinn u:tittel ?etterAarstrinn .
    ?benyttesPaa u:tittel ?benyttesPaaAarstrinn ;
                 u:rekkefoelge ?trinnOrder .
    FILTER (
        (lang(?tittel) = 'default')
        && (lang(?etterAarstrinn) = 'default')
        && (lang(?benyttesPaaAarstrinn) = 'default')
    )
} ORDER BY ?trinnOrder
```

### <a name="xb10g58n"></a>Fra fagområde til læreplan
<SUP>Ref.: <a href="#xb10g58n">xb10g58n</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?lp ?type ?tittel ?status WHERE {
    [] a u:opplaeringsfag;
        u:fagomraade-referanser d:FOMR404 ;
        u:laereplan-referanse ?lp .
    ?lp u:tittel ?tittel ;
        u:status ?st ;
        u:grep-type ?type .
    BIND(STRAFTER(str(?st), "/status/status_") as ?status)
    FILTER (lang(?tittel) = "default")
} ORDER BY ?type ?lp  ?status 
```




### <a name="xb11g19E"></a>Liste over læreplaner som foreligger både på bokmål og nynorsk (LK06 og LK20)
<SUP>Ref.: <a href="#xb11g19E">xb11g19E</a></SUP>
```sparql
prefix u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?lp ?nobTittel ?nnoTittel ?fastsattSpraak WHERE {
    [] a u:opplaeringsfag ; u:laereplan-referanse ?lp .
    ?lp u:tittel ?nobTittel ;
        u:tittel ?nnoTittel ;
        u:fastsatt-spraak ?fastsattSpraak .
    FILTER (
        (lang(?nobTittel) = "nob")
        && (lang(?nnoTittel) = "nno")
    )
} ORDER BY ?lp ?fastsattSpraak 
```

### <a name="xb10g58P"></a>Antall kompetansemål pr. publiserte læreplan (LK20)
<SUP>Ref.: <a href="#xb10g58P">xb10g58P</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?lp ?lpTittel (COUNT(?km) AS ?antKm)  where { 
	?km a u:kompetansemaal_lk20 ;
     u:tilhoerer-laereplan ?lp .
    ?lp u:tittel ?lpTittel ;
        u:status ?status .
    FILTER (
        (lang(?lpTittel) = "default")
        && regex(str(?status), "publisert", "i")
    )     
} GROUP BY ?lp ?lpTittel
ORDER BY DESC(?antKm)
```


</details> <!-- /details Læreplan-sfæren -->






<!-- #########################################################  -->
<!-- S P Ø R R I N G E R    M O T    F A G K O D E S F Æ R E N  -->
<!-- #########################################################  -->





<details open>  <!-- Spørringer mor fagkode-sfæren -->
  <summary><H2>Spørringer mot fagkode-sfæren</H2>&nbsp;&nbsp; [åpne/lukke]</summary>



### <a name="xb10g59a"></a>Hvilke fag har merkelappen "avviksfag"?
<SUP>Ref.: <a href="#xb10g59a">xb10g59a</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?fagkode ?tittel WHERE {
    ?fagkode a u:fagkode ;
             u:tittel ?tittel ;
             u:merkelapper ?merkelapp .
    FILTER regex(str(?merkelapp), "avvik", "i")
    FILTER (lang(?tittel) = "default")
} ORDER BY ?fagkode
```


### <a name="xb10g59n"></a>Liste over fagkoder som har merkelapp
<SUP>Ref.: <a href="#xb10g59n">xb10g59n</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT * WHERE {
    ?fagkode a u:fagkode ;
             u:tittel ?fagkodeTittel ;
             u:merkelapper ?merkelapp .
    FILTER (lang(?fagkodeTittel) = "default")
} ORDER BY ?fagkode ?merkelapp 
```

### <a name="xb10g59z"></a>Gitt en fagkode, list gjeldende opplaeringsfag
<SUP>Ref.: <a href="#xb10g59z">xb10g59z</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT ?fagkodetittel ?opplFag ?opplaeringsfag WHERE {
    d:NOR0214 u:tittel ?fagkodetittel ;
              u:opplaeringsfag ?opplFag .
    ?opplFag u:status ?opplFagStatus ;
             u:tittel ?opplaeringsfag.
    FILTER (regex(str(?opplFagStatus), "publisert")
    && (lang(?fagkodetittel) = "default")
    && (lang(?opplaeringsfag) = "default"))    
}
```


### <a name="xb10g59J"></a>List aarstrinn, sortert etter rekkefoelge-statementet
<SUP>Ref.: <a href="#xb10g59J">xb10g59J</a></SUP>
```sparql
prefix u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?rekkefoelge ?aarstrinn ?tittel WHERE {
    ?aarstrinn a u:aarstrinn;
         u:rekkefoelge ?rekkefoelge;
         u:tittel ?tittel .
    FILTER (lang(?tittel) = "default")
} ORDER BY ?rekkefoelge
```


### <a name="xb10g59U"></a>I hvilke fag (fagkoder) gis det undervisning første semester 2022?
<SUP>Ref.: <a href="#xb10g59U">xb10g59U</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?fagkode ?tittel WHERE {
    ?fagkode a u:fagkode ;
             u:tittel ?tittel ;
             u:naar-gis-det-undervisning-foerste-semester ?foerstesemester .
    FILTER regex(str(?foerstesemester), "semester_hoest_2022", "i")
    FILTER (lang(?tittel) = "default")
} ORDER BY ?fagkode
```

### <a name="xb11g00d"></a>I hvilke programområder gis det undervisning første semester 2022?
<SUP>Ref.: <a href="#xb11g00d">xb11g00d</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?po ?tittel WHERE {
    ?po a u:programomraade ;
             u:tittel ?tittel ;
             u:url-data ?kode ;
             u:foerste-semester ?foerstesemester .
    FILTER (
        REGEX(str(?foerstesemester), "2022", "i")
        && (lang(?tittel) = "default")
        )
} ORDER BY ?po
```

### <a name="xb11g00v"></a>I hvilke utdanningsprogram gis det undervisning første semester 2016?
<SUP>Ref.: <a href="#xb11g00v">xb11g00v</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?up ?tittel WHERE {
    ?up a u:utdanningsprogram ;
         u:tittel ?tittel ;
         u:foerste-semester ?foersteSemester .
    FILTER (
        (lang(?tittel) = "default")
        && regex(str(?foersteSemester), "2016", "i")
    )
} ORDER BY ?up
```

### <a name="xb11g00F"></a>Liste utdanningsprogram, fagtype, sluttkompetanse og yrkestittel
<SUP>Ref.: <a href="#xb11g00F">xb11g00F</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?up ?po ?poTittel ?lp ?fagtype ?sluttkompetanse ?yrkesTittel WHERE {
    ?opplaeringsfag a u:opplaeringsfag ;
                    u:status ?ofstatus ;
                    u:programomraader-referanse ?po ;
                    u:fagtype ?fagtype ;
                    u:status ?poStatus ;
                    u:laereplan-referanse ?lp .
    ?po u:tittel ?poTittel ;
        u:utdanningsprogram-referanse ?up ;
        u:sluttkompetanse ?sluttkompetanse ;
        u:yrkestittel ?yrkesTittel ;
        u:status ?upStatus .
    FILTER (
        regex(str(?fagtype), "program", "i")
        && regex(str(?poStatus), "publisert", "i")
        && (lang(?poTittel) = "default")
        && (lang(?yrkesTittel) = "default")
    )
}
ORDER BY ?up ?po ?lp ?poStatus
```

### Gyldige kryssløp det kan søkes på i et gitt tidspunkt (et-litt-vrient-SPARQL-case)
Se artikkelen [[Gyldige-kryssløp-det-kan-søkes-på-i-et-gitt-tidspunkt-(et-litt-vrient-SPARQL-case)]]

### <a name="xb11g00Z"></a>Liste over læreplaner for kun yrkesfag (uten fellesfag)
<SUP>Ref.: <a href="#xb11g00Z">xb11g00Z</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?up ?po ?lpKode ?tittel WHERE {
    ?opplaeringsfag a u:opplaeringsfag ;
                    u:fagtype ?fagtype ;
                    u:programomraader-referanse ?po ;
                    u:status ?ofStatus ;
                    u:tilhoerende-kompetansemaalsett ?sett ;
                    u:laereplan-referanse ?lp .
    ?po u:utdanningsprogram-referanse ?up .
    ?up u:type-utdanningsprogram ?uptype .
    ?lp u:kode ?lpKode ;
        u:status ?status ;
        u:tittel ?tittel .
    FILTER (
        regex(str(?ofStatus), "publisert", "i")
        && regex(str(?fagtype), "program", "i")
        && regex(str(?uptype), "yrke", "i")
        && regex(str(?status), "publisert", "i")
        && (lang(?tittel) = "default")
    )
} ORDER BY ?up ?po ?lpKode ?lpTittel
```







</details> <!-- /details Spørringer mor fagkode-sfæren -->

<!-- F A G K O D E R    O G    L Æ R E P L A N E R  -->

<details open>  <!-- lærpelaner og fagkoder -->
  <summary><H2>Læreplaner og fagkoder</H2>&nbsp;&nbsp; [åpne/lukke]</summary>

### <a name="xb11g01v"></a>Gitt en fagkode, gi meg gjeldende læreplan (LK06)
<SUP>Ref.: <a href="#xb11g01v">xb11g01v</a></SUP>
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?fagkodetittel ?lp ?lptittel  WHERE {
    d:NOR0214 u:opplaeringsfag/u:laereplan-referanse ?lp ;
              u:tittel ?fagkodetittel .
    ?lp u:tittel ?lptittel ;
        u:status ?lpStatus .
    FILTER (regex(str(?lpStatus), "publisert") 
        &&(lang(?lptittel) = "default") 
        && (lang(?fagkodetittel) = "default"))
} ORDER BY ?lp
```

### <a name="xb11g01F"></a>Fra opplæringsfag til trinn via kompetansemålsett v.1
<SUP>Ref.: <a href="#xb11g01F">xb11g01F</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?opplaeringsfag ?kmstittel ?ksett ?opplaeringsfagtittel ?trinn WHERE {
    d:NOR1Z37 u:tittel ?opplaeringsfagtittel ;
              u:kode ?opplaeringsfag ;
              u:tilhoerende-kompetansemaalsett ?ksett .
    ?ksett u:etter-aarstrinn ?trinn ;
           u:tittel ?kmstittel .
    FILTER (
        (lang(?opplaeringsfagtittel) = 'default')
        && (lang(?kmstittel) = 'default')
    )
}
```
### <a name="xb11g01G"></a>Fra opplæringsfag til trinn via kompetansemålsett v.2
<SUP>Ref.: <a href="#xb11g01G">xb11g01G</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?trinn WHERE {
d:NOR1Z37 u:tilhoerende-kompetansemaalsett/u:etter-aarstrinn ?trinn .
}
```
### <a name="xb11g02n"></a>List kompetansemål for en gitt læreplan (sortert på trinn og kompetansemålsett)
<SUP>Ref.: <a href="#xb11g02n">xb11g02n</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX kode: <http://psi.udir.no/kl06/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?trinn ?kms ?km ?kmtittel WHERE {
    ?km u:tilhoerer-laereplan d:NOR01-08 ;
        u:tittel ?kmtittel ;
        u:rekkefoelge ?kmOrder ; # denne linjen fjernes hvis LK06-plan
        u:tilhoerer-kompetansemaalsett ?kms .
    ?kms u:etter-aarstrinn ?trinn .
    ?trinn u:rekkefoelge ?trinnOrder .
    FILTER (lang(?kmtittel) = "default")
} ORDER BY ?trinnOrder ?kms ?kmOrder # ?kmOrder byttes til ?km hvis LK06-plan
```












</details> <!-- /details læreplaner og fagkoder  -->


<details open>  <!-- andre spørringer -->
  <summary><H2>Andre spørringer</H2>&nbsp;&nbsp; [åpne/lukke]</summary>


### <a name="xb11g02I"></a>Hva skjuler seg bak en UUID-referanse?
<SUP>Ref.: <a href="#xb11g02I">xb11g02I</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?psi ?tittel ?type WHERE {
    ?psi u:id "uuid:01b784dd-aebc-46ec-9dfd-a0ad38fe8225" ;
         u:tittel ?tittel ;
         u:url-data ?kode ;
         a ?type .
    FILTER (lang(?tittel) = "default")
}
```
</details> <!-- /details andre spørringer -->



</details> <!-- /details Spørringer mot innholdet -->

-----




<!-- ############################################################ -->
<!-- ############################################################ -->
<!-- ##                                                        ## -->
<!-- ##   S P E S I A L S P Ø R R I N G E R    I    R E S T    ## -->
<!-- ##                                                        ## -->
<!-- ############################################################ -->
<!-- ############################################################ -->



<details open>  <!-- SPARQL-spørringer som tilsvarer "spesialspørringene" i REST -->
  <summary><H1>SPARQL-spørringer som tilsvarer "spesialspørringene" i REST</H1>&nbsp;&nbsp; [åpne/lukke]</summary>


### <a name="xb11g03h"></a>Henter ut alle programområder for en fagkode
<SUP>Ref.: <a href="#xb11g03h">xb11g03h</a></SUP>
```sparql
PREFIX u:<http://psi.udir.no/ontologi/kl06/>
PREFIX d:<http://psi.udir.no/kl06/>
SELECT  ?po ?poStatus ?poTittel WHERE {
    d:AMB2002 u:opplaeringsfag/u:programomraader-referanse ?po .
    ?po u:tittel ?poTittel ;
        u:status ?st ;
        u:kode ?kode ;
        u:url-data ?url_data .
    BIND(STRAFTER(str(?st), "/status/status_") as ?poStatus)
    FILTER (lang(?poTittel) = "default")
} ORDER BY ?poStatus ?po
```

### <a name="xb11g03r"></a>Henter ut alle programområder for et opplæringsfag
<SUP>Ref.: <a href="#xb11g03r">xb11g03r</a></SUP>
```sparql
PREFIX u:<http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT ?opplaeringsfagTittel ?programomraader ?programomraadeTittel WHERE {
    d:AMB2Z02 u:tittel ?opplaeringsfagTittel ;
              u:programomraader-referanse ?programomraader .
    ?programomraader u:tittel ?programomraadeTittel .
    FILTER (
        (lang(?opplaeringsfagTittel) = "default")
        && (lang(?programomraadeTittel) = "default")
    )
}
```

### <a name="xb11g03C"></a>Henter ut alle læreplaner for et programområde
<SUP>Ref.: <a href="#xb11g03C">xb11g03C</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT ?laereplan ?lpTittel WHERE {
    ?laereplan a u:laereplan ;
               u:tittel ?lpTittel ;
               u:kompetansemaalsett/u:etter-fag/u:programomraader-referanse ?programomraade .
    ?programomraade u:uri d:DHTRB3---- .
    FILTER (lang(?lpTittel) = "default")
} ORDER BY  ?laereplan
```

### <a name="xb11g03P"></a>Hent alle opplæringsfag for programområde med presisering av fagtype
<SUP>Ref.: <a href="#xb11g03P">xb11g03P</a></SUP>
```sparql
PREFIX u:<http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?of ?ofTittel ?fagtypeTittel  WHERE {
    ?of a u:opplaeringsfag ;
        u:programomraader-referanse d:DHTRB3---- ;
        u:tittel ?ofTittel ;
        u:fagtype ?fagtype .
    ?fagtype u:tittel ?fagtypeTittel .
    FILTER (
        (lang(?ofTittel) = "default")
        && REGEX(str(?fagtype), "felles_programfag")
        && (lang(?fagtypeTittel) = "default")
    ) 
}
```
### <a name="xb11g20g"></a>Hent alle opplaeringsfag for fagkode med presisering av fagtype
<SUP>Ref.: <a href="#xb11g20g">xb11g20g</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?opplaeringsfag ?tittel WHERE {
    ?fagkode u:uri d:AMB2002 ;
             u:opplaeringsfag ?opplaeringsfag ;
             u:fagtype ?fagtype .
    ?opplaeringsfag u:tittel ?tittel .
    FILTER (
        regex(str(?fagtype), "fagtype_felles_programfag")
        && (lang(?tittel) = "default")
    )
}
```

### <a name="xb11g04g"></a>Hent alle fagkoder for programområde med presisering av fagtype
<SUP>Ref.: <a href="#xb11g04g">xb11g04g</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?fagkode ?tittel WHERE {
    ?fagkode a u:fagkode ;
             u:tittel ?tittel  ;
             u:fagtype d:fagtype_fellesfag ;
             u:opplaeringsfag/u:programomraader-referanse d:BABAT1---- .
    FILTER (lang(?tittel) = "default")
}
ORDER BY ?fagkode
```

### <a name="xb11g04u"></a>Hent forskjeller i kompetansemål for læreplan A og B
<SUP>Ref.: <a href="#xb11g04u">xb11g04u</a></SUP>
```sparql
prefix u: <http://psi.udir.no/ontologi/kl06/>
prefix d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?lptittel ?lpA ?lpB ?kode ?kmtekst ?kompetansemaalsett WHERE {
    {
        ?kompetansemaal a u:kompetansemaal ;
                        u:tittel ?kmtekst ;
                        u:kode ?kode ;
                        u:url-data ?data ;
                        u:grep-type ?type ;
                        u:tilhoerer-laereplan ?lpA ;
                        u:tilhoerer-kompetansemaalsett ?kms .
        ?kms u:tittel ?kompetansemaalsett .
        ?lpA u:uri d:NOR1-04 ;
             u:tittel ?lptittel .
        FILTER (
            (lang(?kompetansemaalsett) = "default")
            && (lang(?lptittel) = "default")
            && (lang(?kmtekst) = "default")
        )
        }
    UNION
    {
        ?kompetansemaal a u:kompetansemaal ;
                        u:tittel ?kmtekst ;
                        u:kode ?kode ; 
                        u:url-data ?data ;
                        u:grep-type ?type ;
                        u:tilhoerer-laereplan ?lpB ;
                        u:tilhoerer-kompetansemaalsett ?kms .
        ?kms u:tittel ?kompetansemaalsett ;
             u:tilhoerer-laereplan ?lpB .
        ?lpB u:uri d:NOR1-05 ;
             u:tittel ?lptittel .
        FILTER (
            (lang(?kompetansemaalsett) = "default")
            && (lang(?lptittel) = "default")
            && (lang(?kmtekst) = "default")
        )
    }
}
ORDER BY ?kmtekst ?kompetansemaalsett ?lpA ?lpB
```

### <a name="xb11g04K"></a>Som over, men sammenligner en LK06-plan med en LK20-plan
<SUP>Ref.: <a href="#xb11g04K">xb11g04K</a></SUP>
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
prefix u: <http://psi.udir.no/ontologi/kl06/>
prefix d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?lptittel ?lpA ?lpB ?kode ?kmtekst ?kompetansemaalsett WHERE {
    {
        ?kompetansemaal rdf:type u:kompetansemaal ;
                        u:tittel ?kmtekst ;
                        u:kode ?kode ; 
                        u:url-data ?data ;
                        u:grep-type ?type ;
                        u:tilhoerer-laereplan ?lpA ;
                        u:tilhoerer-kompetansemaalsett ?kms .
        ?kms u:tittel ?kompetansemaalsett .
        ?lpA u:uri d:NOR1-05 ;
             u:tittel ?lptittel .
        FILTER (
            (lang(?kompetansemaalsett) = "default")
            && (lang(?lptittel) = "default")
            && (lang(?kmtekst) = "default")
        )
    }
    UNION
    {
        ?kompetansemaal a u:kompetansemaal_lk20 ;
                        u:tittel ?kmtekst ;
                        u:kode ?kode ; 
                        u:url-data ?data ;
                        u:grep-type ?type ;
                        u:tilhoerer-laereplan ?lpB ;
                        u:tilhoerer-kompetansemaalsett ?kms .
        ?kms u:tittel ?kompetansemaalsett .
        ?lpB u:uri d:NOR01-06 ;
             u:tittel ?lptittel .
        FILTER (
            (lang(?kompetansemaalsett) = "default")
            && (lang(?lptittel) = "default")
            && (lang(?kmtekst) = "default")
        )
    }
}
ORDER BY ?kmtekst ?kompetansemaalsett ?lpA ?lpB
```

### <a name="xb11g04Z"></a>Liste over siste publiserte endringer
<SUP>Ref.: <a href="#xb11g04Z">xb11g04Z</a></SUP>
```sparql
PREFIX u:<http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/> 
SELECT DISTINCT ?uri ?kode ?type ?tittel ?sistEndret WHERE {
    ?uri u:kode ?kode ;
         u:tittel ?tittel ;
         u:grep-type ?type ;
         u:sist-endret ?sistEndret ;
         u:url-data ?restUrl .
    FILTER (lang(?tittel) = "default")
} 
ORDER BY DESC(?sistEndret) 
LIMIT 100
```


</details>  <!-- details SPARQL-spørringer som tilsvarer "spesialspørringene" i REST -->








