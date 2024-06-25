> Denne siden er en del av [SPARQL-kurs](SPARQL%E2%80%90kurs)

<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-6"><-- del 6</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-8">del 8 --></a></div>

---

# Del 6: Blanke noder
Grunnen til at vi kaller dataene i en triple store for en graf, er at når vi gjør spørringer, så beveger vi oss fra node til node via noen kanter (engelsk "node" og "edge").<br>
<img width="600" src="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/blob/main/Dokumentasjon/wiki-img/graf_lp-fagkode.png"><br>
Rundingene i illustrasjonen representerer noen noder i en del av den store grafen som utgjør Grep. Strekene imellom dem representerer kantene (pilene er pare noe ekstainformasjon vi har lagt på for å vise hvilken retning relasjonen mellom de ulike nodene har. La oss ta grafen `u:opplaeringsfag u:fagkode-referanser u:fagkode`. Her er nodene og kantene i grafen godt synlig. Men i realiteten er det slik at relasjonen mellom et gitt kompetansemålsett og et opplæringsfag har det vi kaller "gyldiget for koblingen". Koblingen er gyldig fra en gitt dato til en gitt dato. Det er ikke mulig å uttrykke med bare en triple. Derfor må vi ty til noe som i RDF kalle blanke noder.

Her er et eksempel på en blank node i Grep:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/9a90740e-a032-47ac-9c23-34f48010f5d3)<br>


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
Men likevel ikke slik, fordi vi ikke kan bruke den blanke node-IDen (se subjektet i 2. linje) i en spørring

Legg spesielt merke til prefiksen `_:`. Det er måten RDF lager et midlertidig holdepunkt, som ikke er en URI, men som likevel kan holde på informasjonen bak den blanke noden under kjøringen av spørringen.

Vi kan se disse referansene i et spørre-resultat. Kjør denne spørringen:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:KMS354 u:gyldighet-etter-fag-ADI2Z01 ?o
}
```
Da får vi noe sånt som resultat:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/381ce782-e792-44d4-ac5a-f601bb934f01)<br>

Så det betyr at vi faktisk kan lure fram informasjonen bak `?o` siden vi ikke bruker _:genid-adressen direkte, men bruker variabelen `?o`:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:KMS354 u:gyldighet-etter-fag-ADI2Z01 ?o .
    ?o ?what ?next
} 
```
Som faktisk gir:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/0b53e4d4-4e2f-4aaf-9849-af0739dcc12d)<br>

Med andre ord – KMS354 sin kobling til ADI2Z01 er gyldig til 31.07.2018.

Vi har skrevet en egen artikkel i wikien som handler om dette: [[Blanke noder for gyldighetsinformasjon i referanseobjekter]]. Les denne og kom tilbake.












































<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-6"><-- del 6</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-8">del 8 --></a></div>