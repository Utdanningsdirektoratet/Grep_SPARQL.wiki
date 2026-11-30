> For Norwegian, see [[Blanke noder for gyldighetsinformasjon i referanseobjekter|Blanke-noder-for-gyldighetsinformasjon-i-referanseobjekter]]

# Blank nodes for validity information in reference objects

> **Explanation of a couple of terms used in this article:**
> * Validity information: The properties "gyldig-fra" (valid from) and "gyldig-til" (valid to) with their date values (which in JSON are found under the property "gyldighet", validity)
> * Reference objects: a JSON object `{...}` that refers to another object. 
> * Blank nodes: "values" in a SPARQL result that start with `_:`. See the more detailed explanation below

> **Warning about an error in the data in Prod:** In the production environment, each blank node for validity exists several times with the same content (five copies as of 30 November 2026). Beta has been fixed and has one copy. The source data is correct, so the error occurs when the data is loaded into the SPARQL engine. In Prod, the queries in this article may therefore give more rows than described, for example several blank nodes (`_:b0`, `_:b1` and so on) instead of one, and a larger number of hits in the heavy query below. Feel free to use Beta. See [[GREPF-3047]] (in Norwegian). The examples are described as they should be, with one copy per blank node.


In the article [Flattening of objects and lifting of attributes, JSON vs JSON-LD](engForflatning-av-objekter-og-oppløfting-av-attributter,-JSON-VS-JSON-LD) we say that in JSON-LD, and thus also in RDF/SPARQL, we only show the URI of a reference. The rest of the information is in the object referred to anyway. But we have one exception, and that is when the validity information of the reference object is a property of the link, and not of the linked objects themselves. We are talking about the validity of the link.

### Example
The subject code [ADI2001](https://data.udir.no/kl06/v201906/fagkoder/ADI2001) is itself 
- "gyldig-fra": "2007-08-01T00:00:00"
- "gyldig-til": "2022-12-31T00:00:00"

It also has a reference object to 'opplaeringsfag' (teaching subject), which we show as a JSON object below:
```json
"opplaeringsfag": [
   {
      "kode": "ADI2Z01",
      "uri": "http://psi.udir.no/kl06/ADI2Z01",
      "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/ADI2Z01",
      "tittel": "Nyanlegg",
      "gyldighet": {
         "gyldig-fra": null,
         "gyldig-til": "2021-07-31T00:00:00"
      },
      "id": "uuid:33ab6917-0db3-4e57-ac7e-a6eae3c2c064",
      "grep-type": "http://psi.udir.no/ontologi/kl06/opplaeringsfag",
      "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
   }
],
```
Here we can see that the link between the subject code ADI2001 and the teaching subject [ADI2Z01](https://data.udir.no/kl06/v201906/opplaeringsfag/ADI2Z01) is valid until "2021-07-31T00:00:00". But if we look up this teaching subject on its own, we will see that the object has no validity information in itself. So it is about when the link is valid, and not the objects themselves.

When we represent this JSON object in an RDF context, we therefore cannot avoid the concept of blank nodes. And now we are probably in one of the most confusing and complicated corners of SPARQL, but see these two videos by Noureddin Sadawi, which explain this phenomenon in RDF in more detail (best watched in order):
1. [Understanding Blank Nodes](https://www.youtube.com/watch?v=jnL9ZqLHJj0)
2. [Searching with Blank Nodes](https://www.youtube.com/watch?v=y2jbA2pQL44&t=2s)

In our case, we get several steps with blank nodes to reach the bottom of the structure and get the value "2021-07-31T00:00:00" for "gyldig-til".

Excerpt of the JSON object:
```json
"opplaeringsfag": [
   {
      "uri": "http://psi.udir.no/kl06/ADI2Z01",
      "gyldighet": {
         "gyldig-til": "2021-07-31T00:00:00"
      }
   }
]
```
In RDF we cannot point to both `uri` and `gyldighet` at the same time, since RDF has a flat structure based on triples. All information is (somewhat simplified) in a table with three columns, which we can illustrate like this:
- ADI2001, opplaeringsfag, ADI2Z01 ("_ADI2001 has the teaching subject ADI2Z01_")
But we cannot have six parts, like this:
- ADI2001, opplaeringsfag, ADI2Z01, gyldighet, gyldig-til, "2021-07-31T00:00:00"

We have solved this so that the information can be expressed in this way (with only three parts in each line):
- ADI2001, opplaeringsfag, ADI2Z01 
- ADI2001, gyldighet-opplaeringsfag-ADI2Z01, blankNode01
- blankNode01, gyldig-til, "2021-07-31T00:00:00"

These "triples" now make up a graph that we can, for example, query.

In other words, our solution is that we have "made up" (actually: "had generated") a separate property for the validity information of ADI2001's link to the specific teaching subject ADI2Z01, namely "gyldighet-opplaeringsfag-ADI2Z01", which in turn holds both "gyldig-fra" and "gyldig-til", stored in a blank node (in the example, "blankNode01"). In general, we can say that this property is composed like this: `"gyldighet-"+[type of linked element *]+"-"+[code of linked element]`.<br>
> \* = either the type or the flattened property for the link

This means we get away with only one step of blank nodes. Handling several layers of blank nodes is very demanding, and we have judged that even though we get a little "noise" with many new unique properties, the advantages outweigh this several times over.

#### What does this look like in practice in SPARQL?
In the SPARQL query below, we show the link to the teaching subject, but also the composed property we mentioned above. We can then query further on this blank node, and get back what is hidden there:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
    d:ADI2001 u:opplaeringsfag ?opplaeringsfag ;
              u:gyldighet-opplaeringsfag-ADI2Z01 ?bnode .
    ?bnode ?p ?o .
}
```
This query gives the following result:
|   |opplaeringsfag|bnode|p|o|
|:--|:--|:--|:--|:--|
|1|d:ADI2Z01|_:b0|u:gyldig-til|"2021-07-31T00:00:00"|

Note that the value of ?bnode in this result is not necessarily the same as the one you will get when you run the same query. This is because the value (reference) of the blank node is generated by the SPARQL engine (it is not something we maintain ourselves). Therefore we cannot refer to them directly in queries. They arise from time to time, and only point to values behind them. But – and this is the whole point of blank nodes – we get hold of the information behind the blank nodes if we coax it out via variables, as in this example "?bnode", which holds the information we are looking for: "u:gyldig-til", which here gives "2021-07-31T00:00:00".

Usually, we know that the properties we use in the predicate part of queries are shared by many instances. But with the way we have done it, we get a unique property that applies to one, and only one, link. u:gyldighet-opplaeringsfag-ADI2Z01 applies only to the link between the subject code ADI2001 and ADI2Z01. This can be a bit problematic when we look not at one subject code, but at a list of subject codes. The predicate then differs from subject code to subject code. 

The query below remedies this problem. Note that we now do not ask for one subject code, but have the subject code as a variable at the start of the query (?fagkode):
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?ofKode ?p ?o where { 
    ?fagkode a u:fagkode ;
             u:opplaeringsfag/u:kode ?ofKode;
             ?gyldighetskobling ?bnode .
    FILTER isBlank(?bnode)
    FILTER (regex(str(?gyldighetskobling), ?ofKode))
    ?bnode ?p ?o .
} LIMIT 100
```
Here we see that we have a variable ?gyldighetskobling (validity link), which the regex filter restricts to only those results that contain the code of the teaching subject. The regex filter uses the code of the teaching subject, which two lines up we have bound to the variable ?ofKode. The values you get under ?ofKode are thus what we use in the regex filter: We only want u:gyldighet-opplaeringsfag-[something], where [something] is the code of the teaching subject.

We have also included a filter: `FILTER isBlank(?bnode)`, which lets us force SPARQL to only evaluate the triple at the bottom (where subject, predicate and object are all variables) where ?bnode actually is a blank node (we then skip all named predicates, and save a little time).

> I have put "LIMIT 100" at the bottom, because this gives as many hits (today a little over 10,000) as there are links between subject codes and teaching subjects times the number of gyldig-fra and/or -til. So this is quite a heavy query, so do not run it in the production environment unless you either use LIMIT (as in the example above), paginate (a combination of LIMIT and OFFSET) or only start from a smaller selection of subject codes (e.g. subject codes that are not expired, linked to a curriculum or similar). Here the query can easily take minutes, and not fractions of a second as we like to stay within. We have not tested this with curl ourselves. You may save a few seconds that way. The moral is: Use with care!


<!---
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select (COUNT(?f) AS ?a) where { 
    ?f a u:fagkode ;
             u:opplaeringsfag/u:kode ?of ;
             ?kbl ?bn .
    FILTER (regex(str(?kbl), ?of))
    ?bn ?g [] .
} #LIMIT 10
```
-->

<!---
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select(COUNT(?f)AS ?a)where{?f a u:fagkode;u:opplaeringsfag/u:kode ?of;?kbl ?bn.FILTER (regex(str(?kbl),?of))?bn ?g [].}
-->


### Negative consequence: Noise when searching to list all properties
A possibly negative consequence of the way we have chosen to expose codes for elements in these gyldighet-... predicates is that if you want to look up all properties in the solution, you automatically also get all these predicates with "gyldighet-..." in them. But after a consultation with our users, we jointly concluded that we would do it anyway. It is more important that we can easily get hold of any validity information on links (we get away with one less layer of blank nodes). Therefore – if you want a "clean" property result when you make a query that asks for all properties, you must use negation in the query, for example like this:

```sparql
SELECT DISTINCT ?property
WHERE {
    [] ?property ?o .
    FILTER (!CONTAINS(STR(?property), "gyldighet-"))
}
```
That is why we have also included this one in the [Collection of SPARQL queries](Samling-av-SPARQL-spørringer#list-opp-alle-properties) (in Norwegian)
