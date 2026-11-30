> For Norwegian, see [[Prefikser]]

# Prefixes

## The three most common prefixes we use in our queries:

```sparql
prefix u: <http://psi.udir.no/ontologi/kl06/>
prefix d: <http://psi.udir.no/kl06/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
```

### Why u: and d:?
`<http://psi.udir.no/ontologi/kl06/[name_of_type]>` and `<http://psi.udir.no/kl06/[some_code]>` are URIs used in Grep's SPARQL universe. The first one represents types. The second one represents instances of types. The prefixes we use internally are:

* "u:", which stands for "uri for the _type_" (that is, properties with "grep-type:" in the dataset (as in REST))
* "d:", which stands for "uri for _data_" (properties with "uri:" in the dataset (as in REST))
![uri and grep-type in REST](bilder/uri_og_grep-type.png)<br>
(The heading in the image says "'uri' and 'grep-type' in REST".) You are of course free to make up your own prefixes, for example:
```sparql
PREFIX ontologi: <http://psi.udir.no/ontologi/kl06/>
PREFIX data: <http://psi.udir.no/kl06/>
```
...or whatever you prefer.

## Why prefixes?
By using prefixes, you do not have to write the whole URI every time you need it in the query. So instead of writing:
```sparql
# List årstrinn:
SELECT ?url ?tittel WHERE {
?url <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://psi.udir.no/ontologi/kl06/aarstrinn>;
<http://psi.udir.no/ontologi/kl06/tittel> ?tittel
FILTER (lang(?tittel) = "default")
}
```

you can write:
```sparql
# List årstrinn:
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?url ?tittel WHERE {
?url rdf:type u:aarstrinn;
u:tittel ?tittel
FILTER (lang(?tittel) = "default")
}
```
It may not make much difference in short queries like this one, but in long and complex queries, prefixes make the query easier both to write and to read. ("List årstrinn" means "list year levels".)

"u:" then replaces `<http://psi.udir.no/ontologi/kl06/>`, and whatever is written after "u:" is added to the end of the string, so that what is actually sent in the query is `<http://psi.udir.no/ontologi/kl06/aarstrinn>` in the example above.

Remember to include the PREFIX line for "rdf:" when you run queries against Fuseki, since the endpoint does not add prefixes for you. Alternatively, you can write `a` instead of `rdf:type`, as we do in the example below. This shortcut is part of the SPARQL standard and needs no prefix.

### We also include an example with "d:"
```sparql
# Gå fra et spesifikt fagområde til læreplan
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>

SELECT DISTINCT ?lp ?tittel ?status
WHERE {
?of a u:opplaeringsfag;
    u:fagomraade-referanser d:FOMR404 ;
    u:laereplan-referanse ?lp .
?lp u:tittel ?tittel ;
    u:grep-type ?type ;
    u:status ?status
    FILTER (lang(?tittel) = "default")

} ORDER BY ?type ?lp
```
(The comment means "Go from a specific subject area to curriculum".)


>The use of "#" in the first line of the examples shows how to write comments in SPARQL. Sometimes it is practical to give a query a heading that says what it does, so you do not have to read through the whole query to see what it is about. This is particularly practical if you keep a larger collection of queries in a text file or similar._
