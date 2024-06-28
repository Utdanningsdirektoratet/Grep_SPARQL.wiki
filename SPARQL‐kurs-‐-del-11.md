> Denne siden er en del av [SPARQL-kurs](SPARQL%E2%80%90kurs#Innhold)

<div align="center"><a href="SPARQL%E2%80%90kurs-%E2%80%90-del-10"><-- del 10</a>&nbsp;&nbsp;&nbsp;<a href="SPARQL%E2%80%90kurs-%E2%80%90-del-12">del 12 --></a></div>
<br><br>

---

# Del 11: Eksportere til Excel
Denne delen handler ikke om SPARQL generelt, men verktøyet vi i Grep har valgt for å kunne gjøre SPARQL-spørringer mot Grep, "GrpahDB, workbench". Dette er grensesnittet vi til nå har brukt for å gjøre spørringer i dette kurset. I GraphDB finnes det en orange-farget knapp, "Download as", som gir oss mulighet til å laste ned resultatet til egen datamaskin.

Vi går rett på sak, og kjører en tilfeldig spørring (hvilke læreplaner er tilgjengelig på bokmål og nynorsk?):
```SPARQL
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
Klikk "Run"-knappen, så ser du på høyre side at "Download as"-knappen dukker opp mellom spørre-vinduet og resultatet. Klikk på denne, så får du opp en meny med flere valg. Vi velger "CSV", og klikker på den.<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/28fa0ac3-c753-42d0-8a74-cc33e292287d)<br>

Da vil du se at fila lastes ned (på det området på maskina di nedlastingsfiler pleier å havne typeik "Download" eller "Nedlastinger"). Hvordan dette vises, er litt plattform- og nettleseravhengig. Vi skal nå ikke klikke direkte på fila (ellers åpner fila i et "rått" csv-format.

Neste steg er å åpne Excel, og åpne et nytt, tomt ark.

Klikk så på "Data" øverst, for å frigjøre Data-båndet:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/2bb5b8ea-db02-47e9-8207-7649cd0db103)<br>
Og i dette båndet, finner du valget "Fra tekst/SCV", som du så klikker på:<br>
Så popper filvelgeren opp, og du klikker på den nedlastede fila og velger "Importer":<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/6ee4d362-426e-431b-96b0-bf58d23452a5)<br>
Da får du opp felgende "dialogboks":<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/283e5103-3491-4c8e-a245-e3a36c39be61)<br>
Før du klikker "Last inn", husk å velge "65001: Unicode (UTF-8)" for "Filopprinnelse" øverst til venstre (så får du æÆøØåÅ og de samiske tegnene med i resultatet).

Når du har lastet inn dataene, dukker ...





