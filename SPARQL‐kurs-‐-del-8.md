> Denne siden er en del av [SPARQL-kurs](SPARQL%E2%80%90kurs#Innhold)

Denne delen er bare påbegynt, og jeg har foreløpig bare samlet opp og laget noen spørringer som handler om COUNT, altså ulike måter å telle ting i SPARQL. 

Antall tripler i hele Grep
```SPARQL
SELECT (COUNT(*) AS ?tripler) WHERE {
    ?s ?p ?o
}
```

Antall entiteter (ting)
```SPARQL
SELECT (COUNT(distinct ?s) AS ?entiteter) WHERE{
    ?s a []
}
```

Antall grep-typer
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT (COUNT(distinct ?o) AS ?typer) WHERE{
    [] u:grep-type ?o
}
```

Antall kompetansemål for hvert kompetansemålsett i en gitt læreplan:
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kms ?kmsTittel (COUNT(DISTINCT ?km) AS ?antallKm) 
WHERE { 
    d:NOR01-06 u:kompetansemaalsett ?kms .
    ?kms u:kompetansemaal ?km ;
         u:tittel ?kmsTittel ;
         u:rekkefoelge ?kmsR .
    FILTER(LANG(?kmsTittel)="default")
} 
GROUP BY ?kms ?kmsR ?kmsTittel
ORDER BY ?kmsR
```


Gjennomsnittlig antall kompetansemål pr kompetansemplsett for LK20-læreplaner
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?lp (ROUND(COUNT(DISTINCT ?km) / (COUNT(DISTINCT ?kms))) as ?kmPrKms)
WHERE { 
    ?lp a u:laereplan_lk20 ;
        u:kompetansemaalsett ?kms .
    ?kms u:kompetansemaal ?km .  
} 
GROUP BY ?lp
ORDER BY DESC(?kmPrKms) ASC(?lp)
```


```
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT distinct ?lpType (COUNT(DISTINCT ?km) / (COUNT(DISTINCT ?kms)) as ?kmPrKms)
WHERE { 
    [] a u:opplaeringsfag ;
       u:laereplan-referanse ?lp .
    ?lp u:grep-type ?lpType ;
        u:kompetansemaalsett ?kms .
    ?kms u:kompetansemaal ?km .  
} 
GROUP BY ?lpType
ORDER BY ?lpType
```


```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT distinct ?lpType (COUNT(DISTINCT ?km) / (COUNT(DISTINCT ?kms)) as ?kmPrKms)
WHERE { 
    [] a u:opplaeringsfag ;
       u:laereplan-referanse ?lp .
    ?lp u:grep-type ?lpType ;
        u:fagtype d:fagtype_grunnskolefag ; # vi legger på krav om grunnskolefag
        u:kompetansemaalsett ?kms .
    ?kms u:kompetansemaal ?km .  
} 
GROUP BY ?lpType
ORDER BY ?lpType
```