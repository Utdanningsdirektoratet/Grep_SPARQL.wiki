> For Norwegian, see [[Hvordan bruke Greps SPARQL-tjeneste|Hvordan-bruke-Greps-SPARQL-tjeneste]]

# How to use Grep's SPARQL service

# What is SPARQL?
The term SPARQL is an acronym for "SPARQL Protocol and RDF Query Language". In other words, a query language for RDF, or more precisely a semantic query language for databases, used to retrieve (and manipulate) data stored in the Resource Description Framework (RDF) format. Such databases are often called "triple stores", because all data comes as "statements" made up of the three semantic parts _subject_, _predicate_ and _object_ (in that order).

Feel free to take a look at the article "[[What is SPARQL?|https://www.ontotext.com/knowledgehub/fundamentals/what-is-sparql/]]" (external link) from Ontotext to learn the basics of SPARQL. Also have a look at [the tips in the introduction to the SPARQL collection](Samling-av-SPARQL-sp%C3%B8rringer#f%C3%B8rst-noen-tips) (in Norwegian) or the page "[Some selected SPARQL tips and tricks](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/SPARQL-%E2%80%93-Noen-utvalgte-tips-og-triks)" (in Norwegian) if you need help getting started or want to read more about SPARQL in depth. We have also tried to make a course in SPARQL: [Searching Grep with SPARQL](SPARQL%E2%80%90kurs) (in Norwegian).

# What can I find in Grep's SPARQL service?
In principle, you will find the same data as in the "regular" Grep API (REST/json), but here it is adapted to the RDF format. We have described this in more detail in the article _[[Flattening of objects and lifting of attributes, JSON vs JSON-LD|engForflatning-av-objekter-og-oppløfting-av-attributter,-JSON-VS-JSON-LD]]_ (for those with a special interest :nerd_face:).
You will also find more information about the "regular" API at https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/engHome.

# Where do I find Grep's SPARQL service?
See the article [[Access to environments|engTilgang-til-miljøer]]

# Two interfaces to the content of Grep's SPARQL service
We have two interfaces for "SPARQLing" Grep content. One for humans (Workbench), and one for machines (a dedicated SPARQL endpoint):
1. [[Workbench (for humans)|engHvordan-bruke-Greps-SPARQL-tjeneste#workbench-for-humans]]
2. [[Endpoint for machines|engHvordan-bruke-Greps-SPARQL-tjeneste#endpoint-for-machines]]

In addition, we have an endpoint where you can download a [full dump of JSON-LD files in a zip file, updated every day](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/engDump) (link to the REST wiki), which you can, for example, import into your own SPARQL endpoint.

## Workbench (for humans)
Before you consider using SPARQL in your own code or service, it can be practical to test your queries more exploratively in the Workbench interface (Apache Jena Fuseki). Here you can check whether your queries return the expected result, or you can share the result with others, who can read it in a table.
### How to do it:
Go to https://sparql-data.udir.no/#/dataset/repositories/query if you want to use the production environment, or https://sparql-beta-data.udir.no/#/dataset/repositories/query (preferably use Beta for testing). See also the article about the [[environments|engTilgang-til-miljøer]] you can use.

You will then see this screen. You do not need to log in or choose a repository (the labels in the image are in Norwegian):
![The query window in Apache Jena Fuseki](bilder/fuseki-sporrevindu.png)<br>
This is Fuseki as it comes out of the box, and it has more menu options than you need. Stick to the query window ("Spørrevinduet"), the run button ("Kjør-knappen"), the Table and Response tabs, and the download button ("Nedlasting"), as marked in the image. In [part 2 of the SPARQL course](SPARQL%E2%80%90kurs-%E2%80%90-del-2) (in Norwegian) we go through in more detail what you can ignore.
Write the query by replacing the text in the large editing field with the example query in the box below.
```sparql
prefix u: <http://psi.udir.no/ontologi/kl06/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT DISTINCT ?kmkode ?kmtekst ?laereplantittel ?laereplan WHERE {
?kompetansemaal rdf:type u:kompetansemaal_lk20 ;
    u:tittel ?kmtekst ;
    u:kode ?kmkode ;
    u:tilhoerer-kompetansemaalsett ?kms .
?kms u:etter-fag ?opplaeringsfag .
?opplaeringsfag u:laereplan-referanse ?laereplan .
?laereplan u:tittel ?laereplantittel .
    FILTER regex(?kmtekst, "brøk", "i")
    FILTER (lang(?kmtekst) = "default")
    FILTER (lang(?laereplantittel) = "default")
 } ORDER BY ?laereplan ?kmkode
```
Run the query with the run button (▶, or `Ctrl`+`Enter`), and you get the result in a table below the query window. The query finds competence aims whose text contains "brøk" (Norwegian for "fraction").
![The result in the Table tab](bilder/fuseki_resultat_broek.png)<br>

Scroll back up to the query window. Note that the regex filter says "brøk". Replace the word "brøk" with another word you want to search for, and run the query again. The data is in Norwegian, so search with Norwegian words.

You can also see the result as a raw response: the "Response" tab shows the response as the service delivers it, and with the download icon you can download the result as CSV (see [part 11 of the SPARQL course](SPARQL%E2%80%90kurs-%E2%80%90-del-11), in Norwegian). You can also see what a JSON result looks like in the section below about the endpoint for machines.
![The result in the Response tab](bilder/fuseki_resultat_broek_response.png)<br>

## Endpoint for machines
First, some main principles:
1. The URL of the SPARQL endpoint for machines is https://sparql-data.udir.no/repositories/201906 in the production environment, and https://sparql-beta-data.udir.no/repositories/201906 in the Beta environment (preferably use Beta for testing). See also the article about the [[environments|engTilgang-til-miljøer]] you can use.
2. Choose the format with the Accept header, for example `application/json`. Without an Accept header you get JSON (`application/sparql-results+json`). Other formats that work are `text/csv`, `text/tab-separated-values` and `application/sparql-results+xml`. (In our previous solution, the format could be given as a parameter directly in the URL.)

### Testing in Beta – examples:

#### Using Postman:
- Use the GET method, and enter the request URL: "https://sparql-beta-data.udir.no/repositories/201906"
- In the "Params" tab: Add the key "query", where the value is a URL-encoded version of the query itself (for example, copy the query you have tested in the [Workbench](https://sparql-beta-data.udir.no/#/dataset/repositories/query))
- In the "Headers" tab: Add the key "Accept" with the value "application/json"

#### Using Insomnia:
- Create a new request (call it whatever you like), and choose GET as the method
- GET: Enter the URL: "https://sparql-beta-data.udir.no/repositories/201906"
- The Query tab: add "query", click the arrow to the right of "value" and choose "Text Multi-line". Then click "Click to Edit", and paste a query you have copied from the [Workbench](https://sparql-beta-data.udir.no/#/dataset/repositories/query) (not encoded)
- The "Header" tab: Add
	- Accept with the value "application/json"
	- Content-Type with the value "application/x-www-form-urlencoded"
- Click "Send" (to the right of the GET URL)

#### Using curl:
The principle is the same as in the Postman example above: send a URL request with a URL-encoded query, with the header "Accept:application/json", for example like this:
```
 $ curl -H "Accept:application/json" https://sparql-beta-data.udir.no/repositories/201906?query=prefix%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%20%0Aprefix%20rdf%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0ASELECT%20%20%2A%20WHERE%20%7B%0A%3Furi%20rdf%3Atype%20u%3Alaereplan_lk20%20%0A%7D%20LIMIT%2010
```

Tip: In the Workbench you will find a share button next to the run button. It gives you a ready-made curl command for the query you have written.

<br>
See also [[Running large SPARQL queries with POST (curl)|engKjøring-av-store-SPARQL-spørringer-med-POST-(curl)]].
<br><br>
Also check out this [[YouTube video of Prof. Dr. Harald Sack, where he talks about, among other things, different "SPARQL Output Formats"|https://youtu.be/73c0if13l-4?t=72]] (1:12–7:10). So not just JSON...
