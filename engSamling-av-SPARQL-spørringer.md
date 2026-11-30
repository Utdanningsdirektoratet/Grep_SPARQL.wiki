> For Norwegian, see [[Samling av SPARQL-spørringer|Samling-av-SPARQL-spørringer]]

# Collection of SPARQL queries

> 2024-06-15: This is a revision after a review of all the queries following the introduction of module-structured curricula (for adults). We also took the opportunity to restructure by making chapters according to which grep type plays the main role in the query. Sometimes also according to the relationship between two types (e.g. from curricula to subject codes, and vice versa). We have also given each query a reference ([[egenkomponert UID]], a home-made UID, in Norwegian) that makes it easier to refer to a specific query.

The queries use the Norwegian names of types, properties and variables, as in the data. The examples search for Norwegian text, since the data is in Norwegian.


## Environments
This page contains examples of SPARQL queries that can be tested against the environments. See also [[Access to environments|engTilgang-til-miljøer]].
* Beta: https://sparql-beta-data.udir.no/#/dataset/repositories/query (use this for testing) (data is updated nightly)
* Production: https://sparql-data.udir.no/#/dataset/repositories/query (use this only for production purposes) (data is updated nightly)
* The Grep sandbox is an external and experimental environment outside Udir (see [[Access to environments|engTilgang-til-miljøer]])


# Contents
- [First some introductory tips](#first-some-introductory-tips)
- [Exploratory SPARQL queries](#exploratory-sparql-queries)
- [Queries against the content](#queries-against-the-content)
  - [Queries in the curriculum sphere](#queries-in-the-curriculum-sphere)
  - [Queries against the subject code sphere](#queries-against-the-subject-code-sphere)
  - [Curricula and subject codes](#curricula-and-subject-codes)
  - [Other queries](#other-queries)
- [SPARQL queries that correspond to the "special queries" in REST](#sparql-queries-that-correspond-to-the-special-queries-in-rest)



<!-- F I R S T   S O M E   I N T R O D U C T O R Y   T I P S -->

<details closed>
  <summary>
    <H1>First some introductory tips:</H1>&nbsp;&nbsp; [click to open/close the chapter]<br>
    <i>Below (if you click on the heading above) we have collected some introductory tips. First some recommended sources you can use to familiarise yourself with SPARQL in general, then some tips about SPARQL queries against Grep in particular.</i> [<u>Click to open the section</u>]<br><br>
  </summary>
First we can mention that we have tried to make a course in SPARQL: [Searching Grep with SPARQL](SPARQL%E2%80%90kurs) (in Norwegian).

[Prof. Dr. Harald Sack](https://www.fiz-karlsruhe.de/en/forschung/lebenslauf-prof-dr-harald-sack) from FIZ Karlsruhe – Leibniz Institute for Information Infrastructure has made a couple of lecture series on YouTube that can be recommended for those who want to go into depth:
- [Linked Data Engineering (Semantic Web) OpenHPI](https://www.youtube.com/playlist?list=PLoOmvuyo5UAfY6jb46jCpMoqb-dbVewxg) (45 videos from 2019)
- [Knowledge Engineering with Semantic Web Technologies](https://www.youtube.com/playlist?list=PLoOmvuyo5UAcBXlhTti7kzetSsi1PpJGR) (70 videos from 2019)

Another one who can also be recommended in the same genre is Markus Krötzsch, Professur für Wissensbasierte Systeme at Technische Universität Dresden. Among other things, he has shared this playlist:
- [Knowledge Graphs (lecture)](https://www.youtube.com/playlist?list=PLar5iR7mhb4dJHDSjmeo6W7HomHBSZf9t) (33 videos, February 2021)

In addition to a lot of useful (in the sense of practical and concrete) material, he also offers some graph theory in this context.

Note that Harald Sack uses Virtuoso in his examples, and not Apache Jena Fuseki, which is the engine we use. There may therefore be a few differences in how queries are written. This is also good to know for those who used the first version of Grep's SPARQL service, which was based on Virtuoso. We have, for example, found that
- in Fuseki you must explicitly specify "default" in "FILTER(LANG("... to get the default language of a language-tagged string, and not an empty string ("") as we did in Virtuoso
- in Fuseki the REGEX filter requires "str" to convert to a string if you want to filter on something that is a URL - e.g. in `"FILTER REGEX(str(?status), "publisert", "i")"`, `?status` is in this case returned as a URL, unless you specify, as in the example above, that you want it as a string. You will find many examples of this filter in the collection below.
- When you concatenate in the SELECT part of queries, in Fuseki you must put the whole concatenation expression in an outer parenthesis, as in the snippet below:<br>
```sparql
SELECT DISTINCT ?s (concat(group_concat(distinct ?x;separator=', ')) as ?y) ...osv 
```

We hope the introductory lines were not off-putting. Most of what is in the videos mentioned above is built on the same principles, and can be used with our data. Below you will find many examples you can start from, and we hope they are helpful.

</details>

You may be used to seeing all variables written with `?` in front, as in `?s ?p ?o`. But in cases where we do not care what is behind the variable, we can use the variables anonymously by using the symbol for "array"/list, namely `[]`. We do not call on the content, but it must still be represented by something in the subject position and/or in the object position in the triple. Therefore, for example, `[] u:grep-type []` is a valid triple, and it means "_everything `[`anything`]` that is `u:grep-type` `[`anything`]`, we care neither about what the subject nor the object is, only that it is something...._"





<!-- E X P L O R A T O R Y   Q U E R I E S -->

<details open>  <!-- details exploratory queries -->
  <summary><H1>Exploratory SPARQL queries</H1>&nbsp;&nbsp; [open/close]</summary>
<a name="xb10g44T"></a>

### List types (the RDF way with prefix)
<SUP>Ref.: <a href="#xb10g44T">xb10g44T</a></SUP>
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
SELECT DISTINCT ?type
WHERE { 
    [] rdf:type ?type 
}
```
<a name="xb10g46s"></a>or<br>
<SUP>Ref.: <a href="#xb10g46s">xb10g46s</a></SUP>
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
SELECT DISTINCT ?type
WHERE { 
    [] rdf:type ?type 
}
```
<a name="xb10g46D"></a>or<br>
<SUP>Ref.: <a href="#xb10g46D">xb10g46D</a></SUP>
```sparql
SELECT DISTINCT ?type WHERE
{
    [] a ?type 
}
```

<a name="xb10g47m"></a>

### List types the Grep way (with grep types)
<SUP>Ref.: <a href="#xb10g47m">xb10g47m</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?type
WHERE {
[] u:grep-type ?type
}
```

<a name="xb10g47z"></a>

### List all properties
<SUP>Ref.: <a href="#xb10g47z">xb10g47z</a></SUP>
```sparql
SELECT DISTINCT ?property
WHERE {
    [] ?property [] .
    FILTER (!CONTAINS(STR(?property), "gyldighet-"))
}
```
The negation filter that removes "gyldighet-" from the result is about one of our measures to _flatten_ validity information on links/references. See the article: [[Blank nodes for validity information in reference objects|engBlanke-noder-for-gyldighetsinformasjon-i-referanseobjekter]].

<a name="xb11g16e"></a>

### More useful: Which properties are used by a particular type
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
<SUP>_Negation filters: see the explanation for the previous query_</SUP>

<a name="xb10g48s"></a>

### List what a given element has
<SUP>Ref.: <a href="#xb10g48s">xb10g48s</a></SUP>
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
SELECT * WHERE {
    d:NOR01-08 ?p ?o
}
```
## Statistics
<a name="xb10g48C"></a>

### Number of triples
<SUP>Ref.: <a href="#xb10g48C">xb10g48C</a></SUP>
```sparql
SELECT (COUNT(*) AS ?tripler) WHERE {
    ?s ?p ?o
}
```
<a name="xb10g48Q"></a>

### Number of entities
<SUP>Ref.: <a href="#xb10g48Q">xb10g48Q</a></SUP>
```sparql
SELECT (COUNT(distinct ?s) AS ?entiteter) WHERE{
    ?s a []
}
```
<a name="xb10g49&"></a>

### Number of types A (RDF types)
<SUP>Ref.: <a href="#xb10g49&">xb10g49&</a></SUP>
```sparql
SELECT (COUNT(distinct ?o) AS ?typer) WHERE{
    [] a ?o
}
```

<a name="xb10g49l"></a>

### Number of types B (grep types)
<SUP>Ref.: <a href="#xb10g49l">xb10g49l</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT (COUNT(distinct ?o) AS ?typer) WHERE{
    [] u:grep-type ?o
}
```

<a name="xb10g49w"></a>

### Number of distinct predicates
<SUP>Ref.: <a href="#xb10g49w">xb10g49w</a></SUP>
```sparql
SELECT (COUNT(distinct ?p) AS ?predikater) WHERE{
    [] ?p []
}
```

<a name="xd12g38D"></a>

### Which properties are shared by all types
A few queries ago we saw that we could count the number of grep types (<a href="#xb10g49l">xb10g49l</a>). In this query we list all predicates/properties that are used by all these types. In other words – which properties exist for all grep types?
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
In this query we use a subquery inside what we can call the main query. It is evaluated first, and its purpose is to count the total number of types, which we use in HAVING at the bottom, where we modify the query. There we count `?type` for the pattern where we have all `?property` for each `u:grep-type ?type`, and decide that it must be equal to `?totaltAntallTyper` (total number of types), which we found in the inner query. Since we know that there are (at the time of writing) 44 grep types in total, we could also have written a simpler query, like this:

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
And in the future this will probably also work after we get more types than 44, since we use `>=` (greater than or equal to).

<a name="xb10g49G"></a>

### Number of distinct subject nodes
<SUP>Ref.: <a href="#xb10g49G">xb10g49G</a></SUP>
```sparql
SELECT (COUNT(DISTINCT ?s ) AS ?no) WHERE{
    ?s ?p []
}
```

<a name="xb10g50b"></a>

### Number of distinct object nodes 
Note the negation filter `!isLiteral`, which filters out all ?o that are text strings<br>
<SUP>Ref.: <a href="#xb10g50b">xb10g50b</a></SUP>
```sparql
SELECT (COUNT(DISTINCT ?o ) AS ?antallObjektnoder) {
    ?s ?p ?o 
    filter(!isLiteral(?o)) 
}
```



</details> <!-- /details exploratory queries -->





<!-- ############################################################ -->
<!-- ##   Q U E R I E S   A G A I N S T   T H E   C O N T E N T  ## -->
<!-- ############################################################ -->



<details open>  <!-- details queries against the content -->
  <summary><H1>Queries against the content</H1>&nbsp;&nbsp; [open/close]</summary>







<!-- ################################################################ -->
<!-- #   Q U E R I E S   I N   T H E   C U R R I C U L U M   S P H E R E # -->
<!-- ################################################################ -->




<details open>  <!-- details queries in the curriculum sphere -->
  <summary><H2>Queries in the curriculum sphere</H2>&nbsp;&nbsp; [open/close]</summary>


### Important information about curricula in Grep
In Grep we have two grep types that represent curricula in the Knowledge Promotion (Kunnskapsløftet):
<ol>
  <li><b>'laereplan'</b>: Curricula in the Knowledge Promotion LK06, which were valid from 2006 up to and including the transition to the curriculum renewal (fagfornyelsen) (spring 2023)</li>
  <li><b>'laereplan_lk20'</b>: Curricula in the Knowledge Promotion LK20, the curriculum renewal, which were valid from 2020 (some overlap with LK06 in the transition)</li>
     <ol>
      <li>The property 'laereplanstruktur' with the value <a href="https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_1">laereplanstruktur_1</a> indicates the "ordinary" curricula (uri in SPARQL: <a  href="http://psi.udir.no/kl06/laereplanstruktur_1">laereplanstruktur_1</a>).</li>
      <li>The property 'laereplanstruktur' with the value <a href="https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_2">laereplanstruktur_2</a> indicates the module-structured curricula introduced in the autumn of 2024 (uri in SPARQL: <a href="http://psi.udir.no/kl06/laereplanstruktur_2">laereplanstruktur_2</a>).</li>
    </ol>
  </li>
</ol>

For LK20 curricula, if you for example want to ignore the module-structured ones, you can specify this in the query by stating which of the two you want:<br>
<SUP><a name="xb10g50T"></a>Ref.: <a href="#xb10g50T">xb10g50T</a></SUP>
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	?s a u:laereplan_lk20 ;
       u:laereplanstruktur d:laereplanstruktur_2
}
```
<SUP>_This query specifies that the curricula listed in the result must be module-structured. If you want the "ordinary" ones, write `d:laereplanstruktur_1` instead_

<a name="xb10g51d"></a>

### List all of the type laereplan in the default language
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

### Same as above, but filtered on the status published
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

### Which predicates do LK06 and LK20 curricula have in common?
Curricula of the LK06 type and the LK20 type have many properties that differ, but also some that are the same. Here is a query that shows which "predicates" (if we stick to the RDF terminology) they both have:<br>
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
We can also mention that in the list of predicates that both LK06 and LK20 have, `u:fastsatt-spraak` is a good candidate to start from to list all curricula regardless of "reform":

<a name="xd11g27i"></a>

### List curricula regardless of whether they are from LK06 or LK20:
<SUP>Ref.: <a href="#xd11g27i">xd11g27i</a></SUP>
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
    ?laereplan u:fastsatt-spraak  [] .
}
```


<a name="xb10g51N"></a>

### All published "laereplaner" for primary and lower secondary school in the default language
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

> **Note:** All LK06 curricula (`u:laereplan`) now have the status expired, so this query gives no hits today. Replace `u:laereplan` with `u:laereplan_lk20` to try it on LK20.



### <a name="xb11g20M"></a>Published "laereplaner" without a replaces relation, using negation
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

> **Note:** All LK06 curricula (`u:laereplan`) now have the status expired, so this query gives no hits today. Replace `u:laereplan` with `u:laereplan_lk20` to try it on LK20.

### <a name="xb11g20z">English translation of a given "tittel"</a>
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
### <a name="xb10g53b">Text search in several text fields in LK06 curricula</a> (curriculum title, purpose chapter, competence aims)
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

### <a name="xb10g53q">Text search in several text fields, a slightly more generic version</a>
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


### <a name="xb10g53C"></a>Text search in competence aims (both LK06 and LK20) to find the curriculum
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

### <a name="xb10g53Y"></a>Text search: Competence aims in LK20 that are identically worded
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

### <a name="xb10g54n"></a>Text search: Competence aims in LK06 that are identically worded with competence aims in LK20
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

### <a name="xb10g54B"></a>Competence aims linked to several given basic skills, listed in line 9 (LK20)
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

### <a name="xb10g54U"></a>List competence aims (LK20), show the default language, but force Northern Sámi to show Bokmål
Note in particular the section where we bind Northern Sámi (@sme) to Bokmål (@nob). In this query we have also listed the available languages that the associated curriculum has (the column furthest to the right in the result). For capacity reasons we have also set a LIMIT of 1000, but this can be removed in actual use (15,240 rows as of 30 November 2026).<br>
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



### <a name="xb10g55d"></a>List curricula (LK06) adopted by the Ministry of Education and Research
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
### <a name="xb10g55o"></a>Number of published curricula
<SUP>Ref.: <a href="#xb10g55o">xb10g55o</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT (count (?telleobjekt) as ?antall) WHERE {
    ?telleobjekt a u:laereplan_lk20 ;
        u:status ?status .
    FILTER regex(str(?status), "publisert","i")
}
```
### <a name="xb10g55A"></a>Number of curricula in a given language/written form of Norwegian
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

### <a name="xb10g55B"></a>Curriculum (LK20) and language of adoption: Bokmål and Nynorsk share
Number of curricula adopted in either Bokmål or Nynorsk (Northern Sámi is subtracted)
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

### <a name="xb10g56f"></a>Curriculum (LK20) and language of adoption: Share adopted in Bokmål, Nynorsk and Northern Sámi
Number of curricula adopted in either Bokmål, Nynorsk or Northern Sámi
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

### <a name="xb10g56K"></a>Curriculum (LK06 and LK20) and language of adoption: Bokmål, Nynorsk and Northern Sámi share
Number of curricula adopted in either Bokmål, Nynorsk or Northern Sámi (filtered on published)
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


### <a name="xb10g56T"></a>Which curricula (LK06) have the tag "valgfag" (optional subject)?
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


### <a name="xb10g57g"></a>List of published curricula (LK06) that have a tag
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

> **Note:** All LK06 curricula (`u:laereplan`) now have the status expired, so this query gives no hits today. Replace `u:laereplan` with `u:laereplan_lk20` to try it on LK20.

### <a name="xb10g57u"></a>Which year levels does the curriculum apply to?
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

### <a name="xb10g57K"></a>From competence aim to curriculum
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

### <a name="xb11g19k"></a>From competence aim to year level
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

### <a name="xb10g58n"></a>From subject area to curriculum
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




### <a name="xb11g19E"></a>List of curricula available in both Bokmål and Nynorsk (LK06 and LK20)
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

### <a name="xb10g58P"></a>Number of competence aims per published curriculum (LK20)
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


</details> <!-- /details curriculum sphere -->






<!-- ######################################################### -->
<!-- Q U E R I E S   A G A I N S T   T H E   S U B J E C T   C O D E   S P H E R E -->
<!-- ######################################################### -->





<details open>  <!-- Queries against the subject code sphere -->
  <summary><H2>Queries against the subject code sphere</H2>&nbsp;&nbsp; [open/close]</summary>



### <a name="xb10g59a"></a>Which subjects have the tag "avviksfag" (deviation subject)?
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


### <a name="xb10g59n"></a>List of subject codes that have a tag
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

### <a name="xb10g59z"></a>Given a subject code, list current teaching subjects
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


### <a name="xb10g59J"></a>List year levels, sorted by the rekkefoelge statement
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


### <a name="xb10g59U"></a>In which subjects (subject codes) is teaching given in the first semester of 2022?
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

### <a name="xb11g00d"></a>In which programme areas is teaching given in the first semester of 2022?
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

### <a name="xb11g00v"></a>In which education programmes is teaching given in the first semester of 2016?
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

### <a name="xb11g00F"></a>List education programme, subject type, final competence and professional title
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

### Valid cross-area specializations that can be applied for at a given time (a slightly tricky SPARQL case)
See the article [[Gyldige-kryssløp-det-kan-søkes-på-i-et-gitt-tidspunkt-(et-litt-vrient-SPARQL-case)]] (in Norwegian)

### <a name="xb11g00Z"></a>List of curricula for vocational subjects only (without common core subjects)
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







</details> <!-- /details Queries against the subject code sphere -->

<!-- S U B J E C T   C O D E S   A N D   C U R R I C U L A  -->

<details open>  <!-- curricula and subject codes -->
  <summary><H2>Curricula and subject codes</H2>&nbsp;&nbsp; [open/close]</summary>

### <a name="xb11g01v"></a>Given a subject code, give me the current curriculum (LK06)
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

### <a name="xb11g01F"></a>From teaching subject to year level via competence aim set v.1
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
### <a name="xb11g01G"></a>From teaching subject to year level via competence aim set v.2
<SUP>Ref.: <a href="#xb11g01G">xb11g01G</a></SUP>
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?trinn WHERE {
d:NOR1Z37 u:tilhoerende-kompetansemaalsett/u:etter-aarstrinn ?trinn .
}
```
### <a name="xb11g02n"></a>List competence aims for a given curriculum (sorted by year level and competence aim set)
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













</details> <!-- /details curricula and subject codes  -->


<details open>  <!-- other queries -->
  <summary><H2>Other queries</H2>&nbsp;&nbsp; [open/close]</summary>


### <a name="xb11g02I"></a>What is hidden behind a UUID reference?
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
</details> <!-- /details other queries -->



</details> <!-- /details Queries against the content -->

-----




<!-- ############################################################ -->
<!-- ##   S P E C I A L   Q U E R I E S   I N   R E S T          ## -->
<!-- ############################################################ -->



<details open>  <!-- SPARQL queries that correspond to the "special queries" in REST -->
  <summary><H1>SPARQL queries that correspond to the "special queries" in REST</H1>&nbsp;&nbsp; [open/close]</summary>


### <a name="xb11g03h"></a>Retrieves all programme areas for a subject code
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

### <a name="xb11g03r"></a>Retrieves all programme areas for a teaching subject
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

### <a name="xb11g03C"></a>Retrieves all curricula for a programme area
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

### <a name="xb11g03P"></a>Retrieve all teaching subjects for a programme area, specifying the subject type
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
### <a name="xb11g20g"></a>Retrieve all teaching subjects for a subject code, specifying the subject type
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

### <a name="xb11g04g"></a>Retrieve all subject codes for a programme area, specifying the subject type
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

### <a name="xb11g04u"></a>Retrieve differences in competence aims for curriculum A and B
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

### <a name="xb11g04K"></a>As above, but compares an LK06 curriculum with an LK20 curriculum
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

### <a name="xb11g04Z"></a>List of the latest published changes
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


</details>  <!-- details SPARQL queries that correspond to the "special queries" in REST -->
