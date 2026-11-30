> For Norwegian, see [[SPARQL – Noen utvalgte tips og triks|SPARQL-–-Noen-utvalgte-tips-og-triks]]

# SPARQL – Some selected tips and tricks

> See also our own course in SPARQL: [Searching Grep with SPARQL](SPARQL%E2%80%90kurs) (in Norwegian). It is meant to be suitable even if you have no prior knowledge of the subject.<br>

The best way to use this page is to test the queries below yourself in our SPARQL solution. Go to https://sparql-beta-data.udir.no/#/dataset/repositories/query and run the queries there, and you will see the results. It is then also easier to follow and understand the explanations. On the page [How to use Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHvordan-bruke-Greps-SPARQL-tjeneste#workbench-for-humans) you can learn how to get started.

The queries use the Norwegian names of types, properties and variables, as in the data. The examples use LK20 curriculum NOR01-06 (Læreplan i norsk, the curriculum for Norwegian), which was the current curriculum when the page was written.

### Contents:
- [The most basic](#the-most-basic)
- [The second most basic](#the-second-most-basic)
- [Property Paths - about skipping stones with SPARQL](#property-paths)
- [Sort code for curricula, regardless of revision](#sort-code-for-curricula-regardless-of-revision)
- [Handling dates (turning a date into a year)](#handling-dates-turning-a-date-into-a-year)
- [From a list of types, retrieve data from an arbitrary instance of each type using the SAMPLE function](#from-a-list-of-types-retrieve-data-from-an-arbitrary-instance-of-each-type-using-the-sample-function)
- [Valid cross-area specializations that can be applied for at a given time (a slightly tricky SPARQL case)](#valid-cross-area-specializations-that-can-be-applied-for-at-a-given-time-a-slightly-tricky-sparql-case)


A kind of YouTube version of some of what you will find on this page (in Norwegian): https://www.youtube.com/watch?v=4U1qRC4AUAE

## The most basic
If you know query languages for ordinary relational databases, for example SQL, you know that they are about tables, their content and the relationships between the tables. RDF and SPARQL do not work in the same way, even though they are very much about relationships. A simple way to explain a SPARQL endpoint is to see it as a database with one single large table with only three columns, each of which has a semantic function – subject, predicate and object respectively. With these three columns you can in principle express the same as any database.

Illustration:
For example, the statement "I (with this ID) am called Are" can be expressed like this:<br>
| \<https://www.eksempel.no/personnummer/14046512345<nocode>></nocode> | \<http://xmlns.com/foaf/0.1/name<nocode>></nocode> | "Are" |

It is cumbersome to write these long URLs all the time, which is why you will see that we often use so-called prefixes at the start of the queries. The statement above can then be expressed like this:

PREFIX pnr:  \<https://www.eksempel.no/personnummer/<nocode>></nocode> <br>
PREFIX foaf: \<http://xmlns.com/foaf/0.1/<nocode>></nocode> <br>
| Subject | Predicate | Object |
|---------|----------|-------:|
| [pnr:14046512345](https://www.eksempel.no/personnummer/14046512345) | [foaf:name](http://xmlns.com/foaf/0.1/name) | "Are" |



> SPARQL stands for "SPARQL Protocol and RDF Query Language" (RDF stands for Resource Description Framework).<br>

<br>

<a name="q1"></a>The most basic query you can write is:<br>
<a href="#q1"><sup>Query 1</sup></a><br>
```sparql
# spørring 1
select * where { 
	?s ?p ?o .
} limit 500 
```
<a href="#q1"><sup>Query 1</sup></a><br>
Here the subject, the predicate and the object are all variables (variables always start with "?"), and the query will then return everything in the database you run the query against. That is why I have added `limit 500`, to limit the result to 500.<br>
`#` at the very top of the query is the comment character. Everything after "#" on the line is removed from the evaluation, but it is nice to use for explanations. ("spørring" means "query".)

<a name="q2"></a>Looking up an element:
<br><a href="#q2"><sup>Query 2</sup><br></a>
```sparql
# Spørring 2
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:NOR01-06 ?p ?o .
}
```
Here we know the code of an element, `http://psi.udir.no/kl06/NOR01-06`, which we shorten to `d:NOR01-06` using the prefix `d:`.<br>`?p` and `?o` give us the properties (?p) and the values of the properties (?o) respectively.

<a name="q3"></a>If you do not know any curriculum code, you can look them up by, for example, writing
<br><a href="#q3"><sup>Query 3</sup><br></a>
```sparql
# Spørring 3
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	?laereplan rdf:type u:laereplan_lk20 .
}
```
Here the variable is in the subject position, and we know the values of the predicate and the object. This query gives a list of all curricula of the LK20 type.

<a name="q4"></a>We can also let both the subject and the predicate be variables, while we specify the object, for example like this:
<br><a href="#q4"><sup>Query 4</sup><br></a>
```sparql
# Spørring 4
select * where { 
	?s ?p "Læreplan i norsk"@nob .
}
```
We then get a list of all curricula that have the string "Læreplan i norsk". (`@nob` indicates the language – in this case Bokmål.) And in the result we see that this string in the object position is the value of the predicate `u:tittel`, while the subject lists the curricula that have exactly this title. 


<a name="q5"></a>The object can be all sorts of data types, such as string, date, IRI, integer, boolean etc. In the next example the object is an IRI:
<br><a href="#q5"><sup>Query 5</sup></a>
```sparql
# Spørring 5
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	d:NOR01-06 u:grep-type ?o .
}
```
So "NOR01-06" is a curriculum of the LK20 type. `u:grep-type` is a property of all elements that indicates which type/class they are in Grep's data model.
<a name="q6"></a>So if, in <a href="#q3">query 3</a>, you do not know the types either, you can list all the grep types like this:
<br><a href="#q6"><sup>Query 6</sup></a>
```sparql
# Spørring 6
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?type where { 
    ?s u:grep-type ?type
}
```
Here you see that we have written `distinct` in the select part of the query, and in addition we ask that only `?type` is shown in the result ("type" then becomes the heading of the column in the table you get in the result). Distinct, because we do not want all elements of the different types (that is, the content of the array), but only the different types once each (distinct).

<a name="q7"></a>Speaking of arrays – the next query can also be written like this:
<br><a href="#q7"><sup>Query 7</sup></a>
```sparql
# Spørring 7
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?type where { 
    [] u:grep-type ?type
}
```
We use the symbol for an array (`[]`) when we do not care which elements are in the array, and in this particular query we only ask for what we have called ?type anyway. In this context it is not an empty array, but a symbol for an array that represents a set given by the other parts of the graph pattern we describe in the query.


<a name="q8"></a>So the previous query gives everything that is defined as grep types in the Grep database, but there are also two universal methods that work for all RDF/SPARQL repositories, either:
<br><a href="#q8"><sup>Query 8</sup></a>
```sparql
# Spørring 8
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
select distinct ?type where { 
    ?s rdf:type ?type
}
```

<a name="q9"></a>or even simpler:
<br><a href="#q9"><sup>Query 9</sup></a>
```sparql
# Spørring 9
select distinct ?type where { 
    ?s a ?type
}
```
`a` here is just a built-in way, according to the SPARQL standard, of writing `rdf:type` without using the prefix rdf:. `a` is always a predicate in the query. The letter "a" is simply the English indefinite article, as in "?s is a ?type".


## The second most basic
Now we can extend the queries to find what you want to bring out in the query, but also traverse and query further into objects that are related to the object we are looking at. We also look at how to handle language versions of text strings.

<a name="q10"></a>We start from <a href="#q2">query 2, "looking up an element"</a>. Here we replace the variable `?p` with something we found in the result, namely `u:tittel`, and we call the object variable `?tittel`:
<br><a href="#q10"><sup>Query 10</sup></a>
```sparql
# Spørring 10
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:NOR01-06 u:tittel ?tittel .
}
```
We then get this result:
| | tittel |
|:---:|:---:|
|1|"Læreplan i norsk"@default|
|2|"Læreplan i norsk"@nob|
|3|"Læreplan i norsk"@nno|
|4|"Curriculum for Norwegian"@eng|

<a name="q11"></a>But we can also choose to fetch a title in only one specific language:
<br><a href="#q11"><sup>Query 11</sup></a>
```sparql
# Spørring 11
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel .
    FILTER(lang(?tittel) = "default")
}
```
We then get the following result:
| | tittel |
|:---:|:---:|
|1|"Læreplan i norsk"@default|

In Grep we have made up a language we have called @default, so that we can get the text value in the language the curriculum was adopted in (the language of the regulation). Curricula can be adopted in either Bokmål, Nynorsk or Northern Sámi. 
<a name="q12"></a>If you wonder which language the curriculum was adopted in, you can add this to the query:
<br><a href="#q12"><sup>Query 12</sup></a>
```sparql
# Spørring 12
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel ;
            u:fastsatt-spraak ?fastsattSpraak .
    FILTER(lang(?tittel) = "default")
}
```
Result:
| | tittel | fastsattSpraak |
|:---:|:---:|:---:|
|1|"Læreplan i norsk"@default| d:nob |

Note the semicolon and the full stop in the query above. We can keep querying on `d:NOR01-06` by using `;` at the end of each line until we are done. We then finish with `.`.
<a name="q13"></a>But the following query is actually exactly the same:
<br><a href="#q13"><sup>Query 13</sup></a>
```sparql
# Spørring 13
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel .
        d:NOR01-06 u:fastsatt-spraak ?fastsattSpraak .
    FILTER(lang(?tittel) = "default")
}
```
But then we have to end each line with `.`. There is no doubt that the method with `;` is simpler and clearer.

<a name="q14"></a>Furthermore – we can retrieve which curriculum `NOR01-06` replaces, and include its title at the same time:
<br><a href="#q14"><sup>Query 14</sup></a>
```sparql
# Spørring 14
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel ;
            u:grep-type ?type ;
            u:fastsatt-spraak ?fastsattSpraak ;
            u:erstatter ?erstatter .
    ?erstatter u:tittel ?erstTittel ;
               u:grep-type ?erstType .
    FILTER (
               lang(?tittel) = "default" 
               && (lang(?erstTittel) = "default")
    )
}
```
Result:
| | tittel | type | fastsattSpraak | erstatter | erstTittel | erstType |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|1|"Læreplan i norsk"@default| u:laereplan_lk20 | d:nob | d:NOR1-05 | "Læreplan i norsk"@default | u:laereplan |

Note that when we bring out something from a variable, we can query further on it (as in ` ?erstatter u:tittel ?erstTittel .`), and we can drill further – for example, as here – to find which grep type we have brought out. Here we have also added a line under NOR01-06 to find its grep type for comparison. Here you see that we have two curriculum types: 'laereplan' (for the LK06 curricula) and 'laereplan_lk20' (for the LK20 curricula).

<a name="q15"></a>Also note the filter at the bottom of the query. The same can be written like this:
<br><a href="#q15"><sup>Query 15</sup></a>
```sparql
# Spørring 15
    FILTER(lang(?tittel) = "default")
    FILTER (lang(?erstTittel) = "default")
```
<a name="q16"></a>Speaking of filters – we can also use regular expressions (regex) in filters. In the query below, we ask for all curricula of the LK20 type that contain "norsk" (Norwegian) in the title:
<br><a href="#q16"><sup>Query 16</sup></a>
```sparql
# Spørring 16
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	?lp a u:laereplan_lk20 ;
        u:tittel ?tittel .
    FILTER (lang(?tittel) = "default" && REGEX(str(?tittel), "norsk", "i" ))
}
ORDER BY ?lp
```
Remember that we must specify the data type we want to treat ?tittel as, which is why we write `REGEX(str(` - that is, "str" for string (text string). The "i" flag means that we do not care about upper and lower case. We do not go further into regex this time, but there are many resources out there about it. Regex can be used in many (all?) programming and query languages.

> The sentence above about specifying the data type for regex does not apply to all SPARQL solutions. In Apache Jena Fuseki, which we use for Grep today, we have to do it. In Virtuoso, which we used earlier, this was not necessary (it may be a setting that can be changed in the back end).

<a name="q17"></a>Another thing we in Grep often use regex filters for is filtering on status – whether we should return expired or published elements. Things that have expired are not deleted. We just put an expired stamp on them.

In the example below we use two regex filters. The first one to find all revisions of "Læreplan i norsk", regardless of whether they are of the LK06 or the LK20 type, and the second one to show only curricula that are published.
<br><a href="#q17"><sup>Query 17</sup></a>
```sparql
# Spørring 17
PREFIX u:<http://psi.udir.no/ontologi/kl06/>
PREFIX d:<http://psi.udir.no/kl06/>
SELECT DISTINCT * WHERE {
    [] a u:opplaeringsfag ; u:laereplan-referanse ?lp . # lure sparql til å hente både LK06- og LK20-planer ;-)
    ?lp u:status ?status ;
        u:tittel ?lpTittel .
    FILTER (
        (REGEX(str(?lp), "NOR1-", "i") || REGEX(str(?lp), "NOR01-", "i" ))
        && REGEX(str(?status), "publisert", "i")
        && (lang(?lpTittel) = "default")
    )
}
```

> **Note:** All LK06 curricula now have the status expired, so today this query only shows the published LK20 curriculum.

> **Remember:** A curriculum can have the 'status' "publisert" (published), but not be valid (yet/any longer). Therefore use the property 'gyldig-fra' (valid from) and possibly 'gyldig-til' (valid to) to decide whether the curriculum is in use. Curricula are usually published well before they take effect, so that schools can prepare.

Also note `||` (OR) in the first regex filter. Here we say that we only want `?lp` that contains "NOR1-" **OR** "NOR01-". 

> The codes of LK06 curricula consist of three letters, followed by one digit + hyphen + two digits (e.g. NOR1-01), while LK20 curricula have this pattern: Three letters, followed by two digits + hyphen + two digits (e.g. NOR01-06). Læreplan i norsk has these revisions: NOR1-01, NOR1-02, NOR1-03, NOR1-04, NOR1-05, and then came the curriculum renewal (LK20) and we got NOR01-06. Since then, more revisions have come, such as NOR01-07 and NOR01-08.<br><br>So the last two digits are a serial number for revisions/versions of one and the same curriculum.<br><br>_We have only had to add a position after what we call the "base code" ("NOR") because for some curricula we are up to 9 different variants of a subject, e.g. MAT09-01, "Læreplan i matematikk fellesfag vg1 teoretisk (matematikk T)". If we had not had two digits after the base code, we would have had problems if a tenth variant were to appear.<br><br>This is of course one of the disadvantages of putting human semantics into codes. The advantage, on the other hand, is that teachers all over the country know the codes of their subjects, and then it is good that there is a human-readable pattern._

<a name="q17_om_status"></a>
### A little about "status":
Back to the regex filter on `?status` in the query above. We can of course write the URL of the status value directly in the object position in the query, e.g. `?lp u:status st:publisert`, where we have declared the prefix `PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>` beforehand, but that makes the query dependent on how the status address is written. Today the prefix `st:` is the same in all environments, "https://data.udir.no/kl06/v201906/status/status_" (it used to differ between Beta and Prod). The regex filter above matches regardless of what the address is, and is therefore more robust. <a name="*1"></a>In other words – the status value is not part of the ontology (which can be reached via `u:`), but a 'url-data' value <a href="#f1"><sup>*1</sup></a>. But when you have tested your query, and want to use the Prod environment in your production system, you can easily filter on published elements by writing `?lp u:status st:publisert`, provided that you include the prefix `PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>` in the query.

<br><br><br>

## Property paths
**- about skipping stones with SPARQL**<br>

<a name="q18"></a>We start from the query above, which is about one curriculum replacing another curriculum. 
<br><a href="#q18"><sup>Query 18</sup></a>
```sparql
# Spørring 18
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel ;
            u:grep-type ?type ;
            u:erstatter ?erstatter .
    ?erstatter u:tittel ?erstTittel ;
            u:gyldig-fra ?gyldigFra ;
            u:grep-type ?erstType .
    FILTER(lang(?tittel) = "default" && (lang(?erstTittel) = "default"))
} ORDER BY ?gyldigFra
```
We can follow this replaces relation between curricula all the way from NOR1-01 up to newer revisions. When this page was written, NOR01-06 was the current curriculum, and that is the one we use as the starting point in the examples.
<a name="q19"></a>NOR01-06 replaces NOR1-05, which replaces NOR1-04, which replaces NOR1-03, which replaces NOR1-02, which finally replaces NOR1-01. To bring this out in SPARQL, we only need to add one single character, namely `*` after the predicate `u:erstatter`, like this: `u:erstatter* ?erstatter .`
<br><a href="#q19"><sup>Query 19</sup></a>
```sparql
# Spørring 19
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:tittel ?tittel ;
            u:grep-type ?type ;
            u:erstatter* ?erstatter .
    ?erstatter u:tittel ?erstTittel ;
            u:gyldig-fra ?gyldigFra ;
            u:grep-type ?erstType .
    FILTER(lang(?tittel) = "default" && (lang(?erstTittel) = "default"))
} ORDER BY ?gyldigFra
```
Here we have included the valid-from date so that we can sort (`ORDER BY`) chronologically by ?gyldigFra. We then get the whole chain of replaces relations starting from NOR01-06. We have skipped stones from NOR01-06...
If you do not want to include the element you started from, replace `*` with `+` in the query.

You can do the same exercise with `u:erstattes-av` (replaced by). This is the same relation, just the other way round. We show how to use it to find the curriculum that applies now in [the SPARQL course, part 6](SPARQL%E2%80%90kurs-%E2%80%90-del-6#finn-gjeldende-l%C3%A6replan) (in Norwegian).

<a name="q20"></a>The query above uses a principle in SPARQL called "Property Path". We can write
<br><a href="#q20"><sup>Query 20</sup></a>
```sparql
# Spørring 20
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
d:NOR01-06 u:erstatter/u:erstatter/u:erstatter ?erstatter
}
```
to "bounce" three times, but the challenge is that we often do not know how many "bounces" we need to get to the end of this replaces chain. That is why `u:erstatter*` is a smart solution.

<a name="q21"></a>The example below is also a useful example of using a property path. Here we ask for the subject codes for a given curriculum:
<br><a href="#q21"><sup>Query 21</sup></a>
```sparql
# Spørring 21
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:kompetansemaalsett/u:etter-fag/u:fagkode-referanser ?fagkoder .
} ORDER BY ?fagkoder
```
Note what is marked in red in the graph below. It illustrates that the properties in a row in the predicate part (the middle) of the query, `d:NOR01-06 u:kompetansemaalsett/u:etter-fag/u:fagkode-referanser ?fagkoder`, make up a path of properties. Hence the name "Property Paths". (The labels in the graph are in Norwegian: "Læreplan-graf" is the curriculum graph, and "Graf for administrativt kodeverk" is the graph for administrative code lists.)
![From curriculum to subject codes](bilder/lp-graf-lp-til-fagkode.png)

<a name="q22"></a>If you were to ask for the same without using a Property Path, the query would look like this:
<br><a href="#q22"><sup>Query 22</sup></a>
```sparql
# Spørring 22
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select  * where { 
	d:NOR01-06 u:kompetansemaalsett ?kms .
        ?kms u:etter-fag ?opplaeringsfag .
        ?opplaeringsfag u:fagkode-referanser ?fagkoder .
} ORDER BY ?fagkoder
```
<br><br><br><br>


## Sort code for curricula, regardless of revision
> _Here you get two tips in one:_<br>
> _Both how you can bind both curriculum types to one variable, <br>and how you can sort the list you then get by the revisions of each curriculum_<br>

Let us say you have a query that lists all curricula, regardless of "reform" (that is, both LK06 and LK20 curricula). You then want to sort them by code, so that, for example, the revisions of the curriculum in Norwegian come after each other chronologically like this: 
- NOR1-01
- NOR1-02
- NOR1-03
- NOR1-04
- NOR1-05
- NOR01-06
> _Each of these codes represents a separate revision of the curriculum in Norwegian_<br>

But the problem is that the LK20 curricula have an extra position after the letter part of the code (in this case "NOR"), so the newest in the series (NOR01-06 and later) will come first in the sorting.

The solution can be to combine the functions ```BIND```, ```BIND(IF``` and concatenation ```CONCAT```. We simply construct our own code that we can sort on.

<a name="q23"></a>For example like this:
<br><a href="#q23"><sup>Query 23</sup></a>
```sparql
# Spørring 23
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?kode ?tittel where { 
        [] a u:opplaeringsfag ; u:laereplan-referanse ?lp .
    ?lp u:kode ?kode ;
        u:tittel ?tittel ;
        u:grep-type ?grepType.
    BIND(SUBSTR(?kode, 1, 3 ) as ?grunnkode )
        BIND(
            IF(
               ?grepType = u:laereplan_lk20, ?kode,
               (CONCAT(?grunnkode, "0",(SUBSTR(?kode, 4, 5)) ))
            ) AS ?sorteringskode
        )
    FILTER (lang(?tittel) = "default")
} ORDER BY ?sorteringskode
```
Explanation:
1. In the first line after the SELECT line, we ask for the value of the property 'u:laereplan-referanse' in the array (`[]`) of 'opplaeringsfag' (teaching subject). These values are then bound to the variable ?lp.<br>Since 'opplaeringsfag' may refer to both LK06 and LK20 curricula, this is a good method for retrieving all curricula, regardless of whether they are of the LK06 or the LK20 type.
2. In the next three lines we retrieve `?kode`, `?tittel` and `?grepType` (the last one so that we can distinguish between LK06 and LK20 below)
3. ```BIND(SUBSTR(?kode, 1, 3 ) as ?grunnkode )``` Here we retrieve the first three characters of the curriculum code and call them ```?grunnkode``` (base code).
4. The first line under ```BIND(IF```: If the curriculum's 'grep-type' is 'u:laereplan_lk20', we retrieve ```?kode```, but:
5. If the curriculum is not of the LK20 type in the line above (implicitly, `u:laereplan`), we concatenate so that we get ?grunnkode + "0", followed by the rest of the code (?kode), so that for example "NOR1-01" becomes "NOR01-01", and thus gets the same form as the LK20 curriculum "NOR01-06".
6. The result of the IF statement is bound to ?sorteringskode (sort code), and we can use it in the last line of the query: ```ORDER BY ?sorteringskode```


## Handling dates (turning a date into a year)
First we look at a method using variable assignment with string manipulation and regular expressions (regex). What we want is to turn a date such as "2020-06-15T14:53:36.0809377" into "2020". In the query below, this means that we want to get the year out of the string we get from the property "sist-endret" (last changed) for curricula:
<a name="q24"></a>
<br><a href="#q24"><sup>Query 24</sup></a>
```sparql
# Spørring 24
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?lp ?dato (substr((?dato), 1, 4) AS ?aarstall) where  {
    ?lp a u:laereplan_lk20 ;
          u:sist-endret ?dato .
} ORDER BY DESC(?aarstall)
LIMIT 100
```
In the query above, all of this happens in the select part of the query. Then we do not need to write "BIND(" etc. – the binding happens implicitly. But we can also put the variable assignment inside the query itself. We then have to put "BIND(" in front of the expression, like this:
<a name="q25"></a>
<br><a href="#q25"><sup>Query 25</sup></a>
```sparql
# Spørring 25
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?lp ?dato ?aarstall where  {
    ?lp a u:laereplan_lk20 ;
          u:sist-endret ?dato .
    BIND (substr((?dato), 1, 4) AS ?aarstall)
} ORDER BY DESC(?aarstall)
LIMIT 100
```

Here is another variant that does not consist of variable assignment in the same way as in the two previous queries, but still gives the same result. We use functions tied to date as a data format (here from the schema xsd:dateTime combined with the YEAR function):
<a name="q26"></a>
<br><a href="#q26"><sup>Query 26</sup></a>
```sparql
# Spørring 26
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
select ?lp ?dato ?aarstall
where {
    ?lp a u:laereplan_lk20 ;
        u:sist-endret ?dato
    BIND (xsd:dateTime(?dato) AS ?sistEndretDato) 
    BIND (YEAR(?sistEndretDato) as ?aarstall)    
} 
ORDER BY DESC(?aarstall)
limit 100 
```
Here we make sure that `?sistEndretDato` comes out in a valid date format (xsd:dateTime). We can then treat `?sistEndretDato` in the next line as an actual date, and then turn what we get from `?aarstall` into precisely a year (with the `BIND(YEAR` function). These two BIND operations can be combined like this:
<a name="q27"></a>
<br><a href="#q27"><sup>Query 27</sup></a>
```SPARQL
# Spørring 27
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
select ?lp ?dato ?aarstall
where {
    ?lp a u:laereplan_lk20 ;
        u:sist-endret ?dato
    BIND (YEAR(xsd:dateTime(?dato)) AS ?aarstall) 
} 
ORDER BY DESC(?aarstall)
limit 100 
```
<a name="q28"></a>
<br><a href="#q28"><sup>Query 28</sup></a>
## From a list of types, retrieve data from an arbitrary instance of each type using the SAMPLE function
Let us say you want to see how 'url-data' values are formed for each of the grep types. First we must make a query that distinctly (see 'DISTINCT' in the query below) lists all the types in Grep. In Grep we have a separate property called 'grep-type', so we can use it as the predicate instead of 'a' or 'rdf:type':

```SPARQL
# Spørring 28
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?type WHERE { 
    ?s u:grep-type ?type .
}
```
At the time of writing, this query gives 44 types. That is partly because in the SELECT part we only ask for '?type', and partly because we have written 'DISTINCT' in front (that is, we ask distinctly for type). Without ```DISTINCT```, each ?type will be repeated as many times as there are instances of the type. If we add ?s to the SELECT part in addition to ?type (still without DISTINCT), we get to see all the instances, and in this query that is the whole database, which we do not want.

> The subject ?s in this query represents the instances of what we have specified as ?type

We want to extend this query further to retrieve 'url-data' values from each type. We cannot write it like this:
<a name="q29"></a>
<br><a href="#q29"><sup>Query 29</sup></a>
```SPARQL
# Spørring 29
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?type WHERE { 
    ?s u:grep-type ?type ;
       u:url-data ?urlData .
}
ORDER BY ?type
```
Then we get the same problem as if we wrote ?s in the SELECT part. We get the 'url-data' value listed for each and every instance of ?s. Therefore we have to take another approach, namely the SAMPLE function:
<a name="q30"></a>
<br><a href="#q30"><sup>Query 30</sup></a>
```SPARQL
# Spørring 30
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?type (SAMPLE(?urlData) AS ?sampleData) WHERE { 
    ?s u:grep-type ?type ;
       u:url-data ?urlData .
}
GROUP BY ?type
ORDER BY ?type
```
Then we get exactly what we are after, namely an arbitrary example of ?urlData for each ?type in the query.<br>
Important keywords here are
- DISTINCT (makes sure we only get one of each ?type)
- ORDER BY (see the explanation below)

### Explanation of the SAMPLE function in SPARQL
The SAMPLE function returns an arbitrary value from the specified set of values.

**SAMPLE syntax:**<br>
Use the following syntax when you incorporate the SAMPLE function in queries:
```SPARQL
SAMPLE(expression/uttrykk)
```
Note: A **GROUP BY** clause is necessary for queries that contain SAMPLE functions if the result clause shows non-aggregated variables. Include all non-aggregated variables in the GROUP BY clause.



## Valid cross-area specializations that can be applied for at a given time (a slightly tricky SPARQL case)
Every spring we get questions about which valid cross-area specializations (kryssløp) pupils, apprentices and trade certificate candidates can apply for, either from a Vg1 or Vg2 programme area to Vg3. As often as the question comes, it creates some challenges for those of us who are to help. [See the separate article that describes this in detail](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Gyldige-kryssløp-det-kan-søkes-på-i-et-gitt-tidspunkt-(et-litt-vrient-SPARQL-case)) (in Norwegian), which is meant as a "note to self" and documentation we can fall back on the next time the question comes.


<br><br><br>
----
> <a name="f1">Footnote 1:</a><br><sup>(<a href="#*1">See "*1" in the text</a>)</sup><br> _Note that the status values are in the same namespace as when we ask for 'url-data' for all elements in Grep, that is, either_
> - _https\:\/\/data.udir.no/kl06/v201906/status/status_publisert or_
> - _https\:\/\/data.udir.no/kl06/v201906/status/status_utgaatt._
>
> _The prefix `PREFIX d: <https://data.udir.no/kl06/v201906/>` means that one could imagine writing `d:status/status_`, but since SPARQL does not allow a slash in the prefixed name, we have chosen to make our own prefix for status:_
> - _`PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>`_
>
> _We can then call the two statuses by writing either `st:publisert` or `st:utgaatt`._ <br>
