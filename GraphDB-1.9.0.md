> Denne siden er en del av [[Endringer-i-Greps-RDF-SPARQL-grensesnitt]]

---
Releasen GraphDB 1.9.0 (dato ikke satt), inneholder følgende saker:<br>
* "Typing" av en rekke objekter som ikke er typer i dag


# "Typing" av en rekke objekter som ikke er typer i dag
Dette gjelder (lista fungerer som innholdsfortegnelse):
* [dokumenttype](#dokumenttype)
* [loepstype](#loepstype)
* [merknadstype](#merknadstype)
* [oppgave](#oppgave)
* [opplaeringssted](#opplaeringssted)
* [programomraadetype](#programomraadetype)
* [sensur](#sensur)
* [sluttkompetanse](#sluttkompetanse)
* [utdanningsprogramtype](#utdanningsprogramtype)


# Testkriterier (etter release)
Gitt at jeg går til SPARQL miljøet https://sparql-data.udir.no/sparql:


## dokumenttype
<!-- GREPF-1960 -->
Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    d:dokumenttype_vitnemaal ?p ?o
}
```
Så skal jeg kunne finne alle egenskaper (?p) og deres verdier (?o) (sammenlign med json) for den gitte forekomsten, med unntak av egenskaper som i json ikke har verdier.


Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    ?s a u:dokumenttype
}
```
Så skal spørringen returnere liste over begge forekomster av typen 



## loepstype <!-- GREPF-1961 -->
Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    d:loepstype_kryssloep ?p ?o
}
```
Så skal jeg kunne finne alle egenskaper (?p) og deres verdier (?o) (sammenlign med json) for den gitte forekomsten, med unntak av egenskaper som i json ikke har verdier.


Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    ?s a u:loepstype
}
```
Så skal spørringen returnere den ene forekomsten i kolonne "s".



## merknadstype
<!-- GREPF-1962 -->
Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    d:merknadstype_fagmerknad ?p ?o
}
```
Så skal jeg kunne finne alle egenskaper (?p) og deres verdier (?o) (sammenlign med json) for den gitte forekomsten, med unntak av egenskaper som i json ikke har verdier.


Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    ?s a u:merknadstype
}
```
Så skal spørringen returnere liste over begge forekomster av typen 


## oppgave
<!-- GREPF-1963 -->
Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    d:oppgave_sentral ?p ?o
}
```
Så skal jeg kunne finne alle egenskaper (?p) og deres verdier (?o) (sammenlign med json) for den gitte forekomsten, med unntak av egenskaper som i json ikke har verdier.


Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    ?s a u:oppgave
}
```
Så skal spørringen returnere liste over begge forekomster av typen 


## opplaeringssted
<!-- GREPF-1964 -->
Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    d:opplaeringssted_skole ?p ?o
}
```
Så skal jeg kunne finne alle egenskaper (?p) og deres verdier (?o) (sammenlign med json) for den gitte forekomsten, med unntak av egenskaper som i json ikke har verdier.


Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    ?s a u:opplaeringssted
}
```
Så skal spørringen returnere liste over begge forekomster av typen 



## programomraadetype
<!-- GREPF-1965 -->
Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    d:programomraadetype_skole ?p ?o
}
```
Så skal jeg kunne finne alle egenskaper (?p) og deres verdier (?o) (sammenlign med json) for den gitte forekomsten, med unntak av egenskaper som i json ikke har verdier.


Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    ?s a u:programomraadetype
}
```
Så skal spørringen returnere liste over begge forekomster av typen 



## sensur
<!-- GREPF-1966 -->
Når jeg kjører følgende spørring;
```sparqlPREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    d:sensur_lokal ?p ?o
}
```
Så skal jeg kunne finne alle egenskaper (?p) og deres verdier (?o) (sammenlign med json) for den gitte forekomsten, med unntak av egenskaper som i json ikke har verdier.


Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    ?s a u:sensur
}
```
Så skal spørringen returnere liste over begge forekomster av typen 


## sluttkompetanse
<!-- GREPF-1967 -->
Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    d:sluttkompetanse_fagbrev ?p ?o
}
```
Så skal jeg kunne finne alle egenskaper (?p) og deres verdier (?o) (sammenlign med json) for den gitte forekomsten, med unntak av egenskaper som i json ikke har verdier.


Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    ?s a u:sluttkompetanse
}
```
Så skal spørringen returnere liste over alle de fire forekomstene av typen  


## utdanningsprogramtype
<!-- GREPF-1968 -->
Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    d:utdanningsprogramtype_yrkesfaglig ?p ?o
}
```
Så skal jeg kunne finne alle egenskaper (?p) og deres verdier (?o) (sammenlign med json) for den gitte forekomsten, med unntak av egenskaper som i json ikke har verdier.


Når jeg kjører følgende spørring;
```sparql
PREFIX d: <http://psi.udir.no/kl06/> 
PREFIX u: <http://psi.udir.no/ontologi/kl06/> 
select * where { 
    ?s a u:utdanningsprogramtype
}
```
Så skal spørringen returnere liste over begge forekomster av typen 


