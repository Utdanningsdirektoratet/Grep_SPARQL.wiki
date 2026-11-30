# Velkommen til Greps SPARQL-wiki!
> For English, see [[Welcome to Grep's SPARQL wiki|engHome]]

> <img align="left" width="150" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/Grep_SPARQL/bilder/udir-logo_med_undertekst_w150.png">
> Denne wikien handler om Greps SPARQL-tjeneste. Om Grep generelt og Greps REST-API, se <a href="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki">Greps REST-wiki</a>.
>
> Grep er den nasjonale databasen for fag, læreplaner og opplæringstilbud i grunnopplæringen. Alle fastsatte læreplaner i Kunnskapsløftet legges inn i Grep. I tillegg finnes kodeverk og informasjon om fag i grunnskole og videregående opplæring (vgo), inkludert vurderingsordninger, samt fag- og vitnemålsmerknader til bruk i dokumentasjon av opplæringen.
>
> Grep er ikke et eget nettsted, men en database som nettjenester og andre kan hente data fra og presentere videre for sluttbrukere. Eksempler på dette er [direktoratets egne presentasjon av innholdet](https://www.udir.no/laring-og-trivsel/lareplanverket/), og [vilbli.no](https://www.vilbli.no), som er en ekstern tjeneste. På den måten er vi vår egen datakonsument på linje med hvem som helst av våre eksterne brukere.

## Kom i gang på fem minutter
1. **Åpne Workbench i Beta** (anbefalt miljø for testing): https://sparql-beta-data.udir.no/#/dataset/repositories/query. Du trenger ikke å logge inn, og du trenger ikke API-nøkkel (nøkkelen gjelder REST-APIet).
2. **Lim inn og kjør en første spørring** (▶ eller `Ctrl`+`Enter`). Den lister fem LK20-læreplaner:
   ```sparql
   prefix u: <http://psi.udir.no/ontologi/kl06/>
   prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
   SELECT ?kode ?tittel WHERE {
     ?lp rdf:type u:laereplan_lk20 ;
         u:kode ?kode ;
         u:tittel ?tittel .
     FILTER(lang(?tittel) = "default")
   } ORDER BY ?kode LIMIT 5
   ```
3. **Gå videre.** Prøv eksempelspørringene i [[Samling av SPARQL-spørringer]], eller ta [SPARQL-kurset](SPARQL%E2%80%90kurs). Skal du spørre fra egen kode, se [[Endepunkt for maskiner|Hvordan-bruke-Greps-SPARQL-tjeneste#endepunkt-for-maskiner]].

> Bruk Beta til testing. Produksjon og andre miljøer står i [[Tilgang til miljøer]].

## Hvilken vei skal jeg velge?
Alle veiene gir de samme dataene. Velg etter hva du skal gjøre:

| Du vil … | Bruk | Start her |
|---|---|---|
| stille spørsmål på tvers av data og finne sammenhenger (semantisk graf-søk) | **SPARQL** (denne wikien) | [[Hvordan bruke Greps SPARQL-tjeneste\|Hvordan-bruke-Greps-SPARQL-tjeneste]] |
| bygge en nettjeneste eller app som henter læreplaner og kodeverk | **REST (json)** | [Greps REST-wiki](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/REST-(json)) |
| laste hele datasettet til din egen database | **Dump** (zip, oppdatert hver natt) | [Dump](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Dump) |

Dokumentasjonen ligger i to GitHub-wikier: **denne** handler om de samme dataene som i REST, men som RDF/SPARQL, og **[REST-wikien](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/)** handler om det vanlige APIet. Kommer du fra REST-wikien og vil se hvordan en JSON-egenskap heter i RDF, finner du det i [Typer og egenskaper i Grep; REST vs SPARQL](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Typer-og-egenskaper-i-Grep;-REST-vs-SPARQL).

I denne wikien vil vi gi informasjon om [[hvordan du kan bruke Greps SPARQL-tjeneste|Hvordan-bruke-Greps-SPARQL-tjeneste]], og [[informere om endringer i tjenesten underveis|Videreutvikling]].

Vi legger også ut noen artikler om utvalgte temaer og problemstillinger som du finner i menyen til høyre. Mange artikler i [REST-wikien](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki) er også aktuelle for de som bruker SPARQL. Dataene er de samme, og stort sett også datamodellen.

Delta gjerne også i vårt lille [[Slack-samfunn|https://join.slack.com/t/data-udir-no-kl06/shared_invite/zt-4gyicqzjm-exGfMhF0R7P5gZg1zvn8wA]], der du kan kommunisere direkte med oss (og andre brukere), eller følge med på [[#varslinger|https://data-udir-no-kl06.slack.com/archives/CEK0XT708]]. Der har vi også en egen kanal vi har kalt [[#sparql_og_ontologi|https://data-udir-no-kl06.slack.com/archives/CEGU1PHPU]].

Er du nysgjerrig på SPARQL, ta gjerne en titt på dette kurset: [Søk i Grep med hjelp av SPARQL](SPARQL%E2%80%90kurs)