> Denne siden er en del av [SPARQL-kurs](SPARQL%E2%80%90kurs#Innhold)

<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-6"><-- del 6</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-8">del 8 --></a></div>

---

# Del 7: Blanke noder og valgfrie mønstre (OPTIONAL)
> Denne delen handler om to forskjellige ting; blanke noder og valgfrie mønstre (`OPTIONAL`). Disse to tingene har ikke noe med hverandre å gjøre, men vi kom tilfeldigvis til å trenge OPTIONAL i en av spørringene underveis.

> **Varsel om mulig feil i dataene:** Det ser ut til å være en feil i SPARQL-tjenestene, både i Beta og i Prod, slik at hver blank node for gyldighet finnes flere ganger med samme innhold. Kildedataene er riktige, så feilen oppstår trolig i overføringen til SPARQL-motoren. Derfor kan noen av spørringene i denne delen gi flere rader enn forklaringene beskriver, for eksempel to eller tre blanke noder (`_:b0`, `_:b1` og så videre) i stedet for én. Vi har opprettet en sak på dette, og teksten oppdateres når saken er løst. Skjermbildene i denne delen er dessuten tatt med en tidligere versjon av SPARQL-tjenesten, der blanke noder vises som lange `_:genid-…`-referanser. I Fuseki vises de som `_:b0`, `_:b1` og så videre. Forklaringene gjelder uansett.

Grunnen til at vi kaller dataene i en triple store for en graf, er at når vi gjør spørringer, så beveger vi oss fra node til node via noen kanter (engelsk "node" og "edge"). Dette er begreper vi kanskje kjenner igjen fra grafteori i matematikk. Faktisk er det slik at SPARQL i stor grad er bygd på grafteori, så om dette er et tema du er god på, er det en god ballast når vi i SPARQL går fra node til node i grafen til Grep. 

> For de som virkelig trenger et kaninhull å dykke ned i, vil jeg anbefale Professur fur Wissensbasierte Systeme, Markus Krötzsch fra Technische Universität Dresden som blant annet har delt denne spillelisten: [Knowledgde Graphs (lecture)](https://www.youtube.com/playlist?list=PLar5iR7mhb4dJHDSjmeo6W7HomHBSZf9t) (33 videoer, februar 2021). Her er det mye SPARQL-algebra. Nok om grafteori generelt – nå handler det om blanke noder:

<img width="600" src="bilder/graf_lp-fagkode.png">

Rundingene i illustrasjonen over representerer noen noder i en del av den store grafen som utgjør Grep. Strekene imellom dem representerer kantene (pilene er bare noe ekstrainformasjon vi har lagt på for å vise hvilken retning relasjonen mellom de ulike nodene har (ikke dvel ved det foreløpig). La oss ta grafen `u:fagkode u:opplaeringsfag u:opplaeringsfag` (tilfeldigvis har predikatet og objektet samme navn her). Her er nodene og kantene i grafen godt synlig. Men i realiteten er det slik at relasjonen mellom en gitt fagkode og et opplæringsfag har det vi kaller "gyldighet for koblingen". Koblingen er gyldig fra/til en gitt dato. Det er ikke mulig å uttrykke med bare en triple. Derfor må vi ty til noe som i RDF kalle blanke noder.

Her er et eksempel på en blank node i Grep:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/928ac5ad-8808-4814-a781-4e845e61e935)<br>
<SUP>Vi ser at det er en blank node fordi den begynner med `_:`. Les den som en "tom prefiks".</SUP>

La oss rygge tilbake noen steg:

## Hva er blanke noder?
Blanke noder, også kjent som "anonyme noder", er noder i RDF som ikke har en URI eller et litteral som identifikator. De er unike innenfor en bestemt graf, men kan ikke refereres direkte utenfor den konteksten. Til nå har vi kunnet bevege oss fritt mellom noder i Grafen Grep.

Ta denne grafen (utenfor Grep):
```SPARQL
    ?person ex:harADresse [ ex:gate "Hovedgata" ] .
```

Det SPARQL ser, siden den kun håndterer tripler, er i første omgang:
```SPARQL
    ?person ex:harAdresse [ ] .
```

Men i praksis, siden dataene finnes der bak klammene, slik:
```SPARQL
    ?person ex:harAdresse _:address .
    _:bNode123 ex:gate "Hovedgata" .
```
Men likevel ikke slik, fordi vi ikke kan bruke den blanke node-IDen som en referanse i en spørring (se subjektet i 2. linje).

Legg spesielt merke til prefiksen `_:`. Det er måten RDF lager et midlertidig holdepunkt, som ikke er en URI, men som likevel kan holde på informasjonen bak den blanke noden under kjøringen av spørringen.

Vi kan se disse referansene i et spørre-resultat. Kjør denne spørringen:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:AKT2002 u:gyldighet-opplaeringsfag-AKT2Z02 ?o
}
```
Da får vi noe sånt som resultat:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/2b3e50d4-6a9f-4239-8f79-85cdf41e4457)<br>

Så det betyr at vi faktisk kan lure fram informasjonen bak `?o` siden vi ikke bruker `_:b0`-adressen direkte, men bruker variabelen `?o`:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:AKT2002 u:gyldighet-opplaeringsfag-AKT2Z02 ?o .
    ?o ?what ?next
} 
```
Som faktisk gir:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/3941c1ea-0d25-404c-b325-42e507a90934)<br>

Med andre ord – fagkoden AKT2002 sin kobling til opplæringsfaget AKT2Z02 er gyldig fra 01.08.2007 og til 31.07.2015.

Merk deg strengen som begynner med `_:`, for eksempel `_:b0`. Det er bare en midlertidig "referanse" i resultatet av akkurat denne spørringen. Navnet kan bli noe annet, for eksempel `_:b3`, i en annen spørring eller en senere kjøring. Det er altså ikke noe vi kan lagre og bruke senere, men en referanse som oppstår når du vil ha fram det som er bak den blanke noden.

Jeg har skrevet en egen artikkel i wikien som handler om blanke noder i Grep: [[Blanke noder for gyldighetsinformasjon i referanseobjekter]]. Les denne og kom tilbake. Se på det som en del av kurset.

Et annet triks, er å putte inni et klammeparentes det vi vet er egenskaper som vi forventer bak de blanke nodene, slik:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
    d:AKT2002 ?p [u:gyldig-fra ?gyldigFra]
    FILTER REGEX(str(?p), "gyldighet-", "i")
} 
```

## Valgfrie mønstre (OPTIONAL)
Hvis vi ikke vet om det enten finnes en gyldig-fra eller gyldig til, både og, eller ingen av delene, kan vi sikre oss med noe vi ikke har vært innom ennå, nemlig det som kalles "valgfri mønster", eller en "valgfri klause" (engelsk: optional pattern). Den ser slik ut:
```SPARQL
    OPTIONAL{
        ... # her kommer mønsteret som skal være valgfritt i spørringen
    }
```
eller enklere: `OPTIONAL{ }`. I vårt tilfelle, vet vi kanskje ikke at d:AKT2002 har noe gyldig fra/til på koblinger som har med gyldighet å gjøre. Derfor skriver vi slik:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
    OPTIONAL{ d:AKT2002 ?p [u:gyldig-fra ?gyldigFra] }
    OPTIONAL{ d:AKT2002 ?p [u:gyldig-til ?gyldigtil] }
    FILTER REGEX(str(?p), "gyldighet-", "i")
} 
```
<SUP>Regex-filteret er med for å sikre at ?p handler om de gyldighet-koblingene vi er på jakt etter</SUP>

Prøv den samme spørringen som over, men bytt ut d:AKT2002 med d:MAT0016 i begge de valgfrie mønstrene. Da ser vi at OPTIONAL virker. Hadde vi skrevet slik:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
    d:MAT0016 ?p [u:gyldig-fra ?gyldigFra] .
    d:MAT0016 ?p [u:gyldig-til ?gyldigTil] .
    FILTER REGEX(str(?p), "gyldighet-", "i")
} 
```
...eller slik (som er det samme som over):
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
    d:MAT0016 ?p [
        u:gyldig-fra ?gyldigFra ;
        u:gyldig-til ?gyldigTil 
        ]
    FILTER REGEX(str(?p), "gyldighet-", "i")
} 
```

...ville vi ikke fått treff, fordi begge mønstrene må tilfredsstilles for at vi skal få treff. Det slipper vi å ta hensyn til når vi bruker valgfrie mønstre. Vi bruker dem kun når vi må, for spørringene kan fort bli unødvendig tunge å kjøre om vi overdriver bruken. 

Men prøv den med `d:MAT1001`. Da får du flere treff. Dette illustrerer viktigheten av å tenke på hva vi faktisk ber om i en spørring.
<br><br><br>
## Oppsummering
I denne delen har vi sett på hva blanke noder er, og hvordan disse brukes i Grep. Vi har også brukt andre deler av wikien vår for å dykke ned i temaet.

Deretter, i jakten på noen blanke noder, fikk vi bruk for "valgfrie mønstre" i SPARQL, og vi gikk igjennom hvordan disse brukes.

Når du bruker data fra Grep via SPARQL, kan det være en grei huskeregel å sjekke om referansen fra et element til et annet har en predikat som heter noe med "gyldighet-..." og som berører den referansen du bruker. F.eks. har fagkoden "AKT2002" et predikat som heter `u:opplaeringsfag`, men så ser vi også at den har et predikat som heter `u:gyldighet-opplaeringsfag-AKT2Z02` (altså det samme som selve koblingen, bare med `-` etterfulgt av koden til det koblede elementet. Da vet vi at koblingen `d:AKT2002 u:opplaeringsfag d:AKT2Z02` er en kobling som som har gyldighetsinformasjon som vi kanskje må ta hensyn til.

Denne delen har ingen oppgaver, men prøv de ulike spørringene på denne siden (og de i artikkelen om blanke noder og gyldighetsinformasjon) selv, og studer dem.


<br><br><br>


<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-6"><-- del 6</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-8">del 8 --></a></div>