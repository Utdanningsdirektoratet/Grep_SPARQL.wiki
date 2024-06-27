> Denne siden er en del av [SPARQL-kurs](SPARQL%E2%80%90kurs#Innhold)

<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-8"><-- del 8</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-10">del 10 --></a></div>

---

# Del 9 UNION og delspørringer
## Hva er UNION og delspørringer, og hva er forskjellen? 
### UNION
<img width="400" src="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/blob/main/Dokumentasjon/wiki-img/union.png"><br>
Operatoren `UNION` kombinerer resultatene av to eller flere alternative mønstre i en spørring. Det returnerer alle resultater som matcher noen av de spesifiserte mønstrene. UNION opererer på lik linje og inkluderer alle resultater fra hvert mønster, inkludert overlappende og unike resultater.

Dette krever et eksempel for å gjøre det klarere:
```SPARQL
PREFIX ex: <http://eksempel.no/>

SELECT ?ting
WHERE {
  {
    ?ting ex:egenskap1 "verdi1" .
  }
  UNION
  {
    ?ting ex:egenskap2 "verdi2" .
  }
}
```
I denne spørringen:

- Den første delen matcher alle ?ting som har ex:egenskap1 lik "verdi1".
- Den andre delen matcher alle ?ting som har ex:egenskap2 lik "verdi2".
- `UNION` kombinerer resultatene fra begge mønstrene til ett samlet resultatsett.

### Delspørring (subquery)
<img width="300" src="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/blob/main/Dokumentasjon/wiki-img/delspoerring.png"><br>
En delspørring i SPARQL er en spørring innenfor en større spørring. Den brukes til å beregne midlertidige resultater som deretter kan brukes i hovedspørringen. Delspørringer kan brukes til å filtrere eller gruppere data før de endelige resultatene blir returnert.

Her er et eksempel:
```SPARQL
PREFIX ex: <http://eksempel.no/>

SELECT ?ting ?avgPris   # gjennomsnittspris
WHERE {
  {
    SELECT ?item (AVG(?pris) AS ?avgPris)
    WHERE {
      ?item ex:egenskap1 "verdi1" ;
            ex:pris ?pris .
    }
    GROUP BY ?ting
  }
  ?item ex:kategori "kategori1" .
}

```
Delspørringen beregner gjennomsnittsprisen (`?avgPris`) for hver `?ting` som har `ex:egenskap1 lik "verdi1".
Hovedspørringen filtrerer resultatene ytterligere for å inkludere bare de `?ting` som også tilhører "kategori1".

<!-- 
```
  +-------------------------------------+
  | Hovedspørring                       |
  |                                     |
  |  +-----------------------------+    |
  |  | Delspørring                 |    |
  |  |                             |    |
  |  +-----------------------------+    |
  |                                     |
  +-------------------------------------+
             |
             v
       Resultatene
```
-->

## De viktigste forskjellene mellom UNION og delspørringer
### Kombinering av data
- UNION kombinerer data fra to eller flere alternative mønstre og returnerer et samlet resultatsett.
- En delspørring lager midlertidige resultater som brukes til videre filtrering eller beregning i hovedspørringen.

### Bruksområder
- UNION brukes når du vil hente data som matcher forskjellige mønstre.
- Delspørringer brukes når du trenger å utføre mellomliggende beregninger eller filtrering før du bestemmer de endelige resultatene.

### Resultatsett
- UNION returnerer alle unike resultater fra alle alternative mønstre.
- Delspørringer lager et midlertidig resultatsett som hovedspørringen kan operere på.


## Oppsummert
- UNION brukes til å kombinere resultater fra flere mønstre og inkluderer alle resultater fra disse mønstrene.
- Delspørringer brukes til å lage midlertidige resultater for videre bruk i en større spørring, ofte for filtrering eller beregning.

Begge teknikkene er nyttige i SPARQL for å hente og manipulere data på forskjellige måter, avhengig av hva du ønsker å oppnå med spørringen din.


## Vi bruker UNION i Grep




## Oppsummering del 9

<br><br><br>
<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-8"><-- del 8</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-10">del 10 --></a></div>


<br><br><br>




## Fasit oppgaver
### Fasit oppgave 1




<br><br><br>
<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-8"><-- del 8</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-10">del 10 --></a></div>