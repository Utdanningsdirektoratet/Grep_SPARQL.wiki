# Welcome to Grep's SPARQL wiki!
> For Norwegian, see [[Home]]

> <img align="left" width="150" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/Grep_SPARQL/bilder/udir-logo_med_undertekst_w150.png">
> This wiki is about Grep's SPARQL service. For Grep in general and Grep's REST API, see <a href="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/engHome">Grep's REST wiki</a>.
>
> Grep is the national database for subjects, curricula and educational offerings in primary and secondary education. All established curricula in the Knowledge Promotion (Kunnskapsløftet) are entered into Grep. Additionally, it contains code lists ("kodeverk") and information about subjects in primary and secondary education (vgo), including assessment schemes, as well as subject and diploma remarks used in the documentation of the education.
>
> Grep is not a standalone website, but a database from which web services and others can retrieve data and present it further to end users. Examples of this are [the directorate's own presentation of the content](https://www.udir.no/laring-og-trivsel/lareplanverket/), and [vilbli.no](https://www.vilbli.no), which is an external service. In this way, we are our own data consumer on par with any of our external users.

## Get started in five minutes
1. **Open the Workbench in Beta** (the recommended environment for testing): https://sparql-beta-data.udir.no/#/dataset/repositories/query. You do not need to log in, and you do not need an API key (the key applies to the REST API).
2. **Paste and run a first query** (▶ or `Ctrl`+`Enter`). It lists five LK20 curricula:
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
3. **Move on.** Try the example queries in [[Collection of SPARQL queries|Samling-av-SPARQL-spørringer]] (in Norwegian), or take the [SPARQL course](SPARQL%E2%80%90kurs) (in Norwegian). If you want to query from your own code, see [[Endpoint for machines|engHvordan-bruke-Greps-SPARQL-tjeneste#endpoint-for-machines]].

> Use Beta for testing. Production and other environments are listed in [[Access to environments|engTilgang-til-miljøer]].

## Which way should I choose?
All the ways give the same data. Choose according to what you want to do:

| You want to … | Use | Start here |
|---|---|---|
| ask questions across the data and find connections (semantic graph search) | **SPARQL** (this wiki) | [[How to use Grep's SPARQL service|engHvordan-bruke-Greps-SPARQL-tjeneste]] |
| build a web service or app that fetches curricula and code lists | **REST (json)** | [Grep's REST wiki](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/engREST-(json)) |
| load the whole dataset into your own database | **Dump** (zip, updated every night) | [Dump](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/engDump) |

The documentation is divided into two GitHub wikis: **this one** deals with the same data as in REST, but as RDF/SPARQL, and the **[REST wiki](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/engHome)** deals with the regular API. If you come from the REST wiki and want to see what a JSON property is called in RDF, you will find it in [Types and properties in Grep; REST vs SPARQL](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/engTyper-og-egenskaper-i-Grep;-REST-vs-SPARQL).

In this wiki we want to give information about [[how you can use Grep's SPARQL service|engHvordan-bruke-Greps-SPARQL-tjeneste]], and [[inform you about changes to the service along the way|Videreutvikling]] (in Norwegian).

We also publish some articles on selected topics and issues, which you will find in the menu on the right. Many articles in the [REST wiki](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/engHome) are also relevant for those who use SPARQL. The data is the same, and so, for the most part, is the data model.

You are also welcome to join our small [[Slack community|https://join.slack.com/t/data-udir-no-kl06/shared_invite/zt-4gyicqzjm-exGfMhF0R7P5gZg1zvn8wA]], where you can communicate directly with us (and other users), or follow [[#varslinger|https://data-udir-no-kl06.slack.com/archives/CEK0XT708]] (notifications). There we also have a separate channel called [[#sparql_og_ontologi|https://data-udir-no-kl06.slack.com/archives/CEGU1PHPU]].

If you are curious about SPARQL, feel free to take a look at this course: [Searching Grep with SPARQL](SPARQL%E2%80%90kurs) (in Norwegian)
