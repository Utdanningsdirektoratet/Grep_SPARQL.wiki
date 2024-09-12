> - Denne siden er en del av [[videreutvikling]]<br>


---
Vår referanse: GREPF-2268, release-dato: 2024.09.12

# Feil i blanke noder i vurderingsuttrykk og deres kobling til tillatte karakterer uten gyldighet

## Beskrivelse
> OBS: Denne saken har vi valgt å gjengi slik den fremstår internt i Udir.

Vurderingsuttrykk som har koblinger til tillatte karakterer der det ikke er gyldighet på koblingen, kommer ut i GraphDB-importen.

Lignende sak er beskrevet mer i detalj i [[GREPF-2196]] (så den kan brukes som mal/erfaring) men i dette tilfellet kan det variere om det finnes gyldighetsinformasjon eller ikke for koblingen.

Dersom det ikke finnes gyldighet for koblingen, skal det som er beskrevet i [[GREPF-2196]] følges. Dersom det finnes gyldighet for koblingen, skal det ikke gjøres noe. Da ønsker vi den blanke noden som kommer av seg selv (se radene 4-6 i bildet nedenfor).

**Altså:**
Ved kjøring av spørringen i akseptansekravet nedenfor skal rad 1, 2 og 3 nedenfor ikke kunne gi treff fordi de ikke har gyldighetsinformasjon (gyldig-fra eller gyldig-til) i kolonnen p1 (se "?p1" i optional-statementet i spørringen)<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/ab6c5250-2965-4ed8-aaeb-5cbc142c4406)<br>
I bildet over har vi for testens skyld diktet opp et fiktivt vurderingsuttrykk, "terningkast"

### Test-forberedelser
Pkt. 1-4 gjøres internt i Udir.
1. Opprett et nytt vurderingsuttrykk i det miljøet du vil teste, og lag koblinger til en bunke karakterer. Variér mellom å ha gyldighet på koblingen eller ikke (gjerne noen uten, noen med kun "gyldig-fra" og noen med kun "gyldig-til", og til slutt noen med både gyldig fra- og til.
1. Lagre og publiser
1. Kjør en tanking (grep3/grep4?)
1. Og kjør script for å importere til GraphDB
1. Følg deretter akseptansekrav nedenfor

(Pkt 3 og 4 kan erstattes med å vente på nattlig tanking og import)

## Akspetansekrav
AK.1 - 
<u>Som</u> bruker av GraphDB for det miljøet jeg skal teste
<u>Når</u> jeg kjører følgende spørring:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
    ?s a u:vurderingsuttrykk ;
       ?p ?o .
    FILTER (regex(str(?p), "gyldighet-tillatte-uttrykk-karakter", "i")) 
 OPTIONAL { ?o ?p1 ?o1}
```

<ol type="a">
<li><u>Så</u> skal jeg kun få treff på de koblingene der det finnes gyldighetsimformasjon (samsvar mellom resultatet og det du har publisert.</li>
<li><u>og</u> jeg skal kunne se at i kolonnene "p1" og "o1", forekommer det ikke tomme celler.</li>
</ol>