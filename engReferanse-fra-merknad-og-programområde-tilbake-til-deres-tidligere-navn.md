> For Norwegian, see [[Referanse fra merknad og programområde tilbake til deres tidligere navn]]

# Reference from notes and programme areas back to their previous names

## Background
In Grep we have a main rule that if an element changes its name, we also change the code. In other words – we then create a new element with the new name (and possibly changed content), and set the old one to the status "utgått" (expired) with an erstatter/erstattes-av (replaces/replaced by) reference. But there are exceptions to this rule. Some elements can change their name ("tittel") but keep the code. An element of the type "tidligere_navn" (previous name) is then created (see the full list at https://data.udir.no/kl06/v201906/tidligere-navn), which contains the old name. This can only happen for the following types of elements:

- Education programme (3 instances. These have a reference back to the previous name)
- Programme area (1 instance)
- Note (11 instances)


Examples:
- [HS](https://data.udir.no/kl06/v201906/utdanningsprogram/HS) (education programme). Previous name: [tidligere-navn/tidligere_navn_1](https://data.udir.no/kl06/v201906/tidligere-navn/tidligere_navn_1)
- [HSHUD3----](https://data.udir.no/kl06/v201906/programomraader/HSHUD3----) (programme area). Previous name: [tidligere_navn_4](http://psi.udir.no/kl06/tidligere_navn_4)
- [VMM15](https://data.udir.no/kl06/v201906/merknader/VMM15) (note). Previous name: [tidligere_navn_5](https://data.udir.no/kl06/v201906/tidligere-navn/tidligere_navn_5)

## The issue itself
Only education programmes have a reference back to the previous name in the element itself. For the other types (programme area and note), you have to look up the various tidligere_navn elements and see what they are previous names for and what the previous name was. In other words, you have to query backwards, and that is what we want to show here.

## Solution
> - See the Python example at the bottom of the page

Let us start with an example where the element we are looking at is given, namely the note [VMM15 in JSON view](https://data.udir.no/kl06/v201906/merknader/VMM15). What we want first is to see whether VMM15 occurs in the list of previous names, that is, what they are previous names for. We can then run the following query (for tips on how to run SPARQL queries, see [[this guide|engHvordan-bruke-Greps-SPARQL-tjeneste]]):

```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:VMM15 ^u:tidligere-navn-for ?tidligereNavn .
}
```

We then get this result:<br>
![{01D29484-2CCF-4F54-AF02-D6B7DE2D6B1C}](https://github.com/user-attachments/assets/a43c2a31-63fa-45c8-bc7f-3e543eb90403)

First a quick explanation of this query:<br>
All triples, and thus also the triple patterns in a SPARQL query, consist of three parts: subject, predicate and object (in that order). In the query above, "d:VMM15" is the subject, "^tidligere-navn-for" is the predicate, and the variable "?tidligereNavn" is the object we are looking for.

The caret ("^") in front of the predicate in the query indicates that we are querying in reverse (backwards). What we are actually doing is asking: Which subjects in the database have the predicate "u:tidligere-navn-for" where "VMM15" is the object? It is just that we have put "VMM15" in the object position, because that is the one we know. 

We can query the right way round like this:

```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
    ?tidligereNavn u:tidligere-navn-for d:VMM15 .
}
```
and we get the same answer for the variable ?tidligereNavn as in the previous query.<br>
In other words – "tidligere_navn_5" is "u:tidligere-navn-for" "d:VMM15".

The reason we want to put d:VMM15 in the subject position in the query is that this is the one that is known at first, and it may be part of a larger query where "d:VMM15" is the subject. It is also necessary to query backwards if "d:VMM15" is just one instance among several in the variable "?s" (for subject) in the query below:

```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
select * where { 
    ?s ^u:tidligere-navn-for ?o ;
        rdf:type u:merknad.
}
```
Which gives this result, where d:VMM15 is included in the set of ?s:<br>
![{6C28C25F-1BB4-4F83-9E37-C5A8A74572F0}](https://github.com/user-attachments/assets/b7d2bda2-6b8b-43c8-bfa9-9ecdd8c8f9a9)<br>
In other words – what we are asking is the following: Which ?s of the type u:merknad have some ?o which in turn is a previous name for ?s?

## When did the old name apply?
A typical example of using this information could be making sure to get the variant of the title of, for example, a diploma remark that applied at a given time. This time information is in the tidligere_navn element, and let us first see it in JSON:<br>
![image](https://github.com/user-attachments/assets/768b299b-26eb-4687-915a-6befe12d9706)<br>
Here we see that "tidligere_navn_5" is "tidligere-navn-for" "VMM15", and that this link (between the previous name and the note) is valid from 1 August 2006 to 31 December 2024.

We also see from the JSON representation that the date information under the property "gyldighet" is an object within an object, which leads to so-called blank nodes in SPARQL (see more about bnodes [[here|engBlanke-noder-for-gyldighetsinformasjon-i-referanseobjekter]]). In practice it just takes a little extra "coaxing" to get hold of the object-within-object information:

We have _flattened_ this JSON object:
```JSON
"gyldighet": {
     "gyldig-fra": "2006-08-01T00:00:00",
     "gyldig-til": "2024-12-31T00:00:00"
   }
```

so that it looks like this in the graph database:

| Subject    | Predicate | Object |
| -------- | ------- | ------- |
| d:tidligere_navn_5  | u:gyldighet-tidligere-navn-for-VMM15    | _:b0 |

The validity information is hidden under the blank node in Object, and since a blank node is not a URI we can look up directly, we can still see what is behind it by querying like this:

```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	d:tidligere_navn_5  u:gyldighet-tidligere-navn-for-VMM15 ?o .
    
    ?o ?p2 ?o2   
}
```
Which gives: <br>
![{1E1C5609-D222-46CB-955D-25BD0E313735}](https://github.com/user-attachments/assets/a20c9300-ea9d-4e7f-9c80-72e8a25ac087)<br>

But for all practical purposes, it is cumbersome that the predicate contains a given VMM code (u:gyldighet-tidligere-navn-for-VMM15). We therefore use a few tricks to generalise:

```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	d:tidligere_navn_5  ?p ?o ;
       u:tidligere-navn-for ?tidlNavnFor .
    ?tidlNavnFor u:kode ?kode .
    FILTER regex(str(?p), ?kode)
    ?o ?p2 ?o2   
}
```
What we do here, instead of writing u:gyldighet-tidligere-navn-for-VMM15 in the predicate for d:tidligere_navn_5, is to just write a variable ?p (for predicate). Then we coax out the code of what it is a previous name for, and put it in a regex filter for ?p. We only want ?p that contains ?kode (in our example "VMM15"). ?p thus represents what was u:gyldighet-tidligere-navn-for-VMM15 in the previous query.

Using this method, we can retrieve all validity information for all previous titles (and for simplicity we stick to notes):

```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	?s a u:tidligere_navn ;
       ?p ?o ;
       u:tidligere-navn-for ?tidlNavnFor .
    ?tidlNavnFor a u:merknad;
       u:kode ?kode .
    FILTER regex(str(?p), ?kode)
    ?o ?p2 ?o2   
}
```
And we get this result (excerpt):<br>
![{073227A1-0E72-4029-8A34-13FA07F70637}](https://github.com/user-attachments/assets/7bd11ba4-d5c9-45e2-b5d0-8b908f61a093)<br>

Or like this, to get each ?s on one line (we separate gyldig-fra/til into separate variables):
```SPARQL
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?s ?tidlNavnFor ?gyldigFra ?gyldigTil where { 
	?s a u:tidligere_navn ;
       ?p ?o ;
       u:tidligere-navn-for ?tidlNavnFor .
    ?tidlNavnFor a u:merknad;
       u:kode ?kode .
    FILTER regex(str(?p), ?kode)
    ?o u:gyldig-fra ?gyldigFra ;
       u:gyldig-til ?gyldigTil .
}
```
Which gives:<br>
![{14E32A42-8BD6-4D28-88EC-E2EDD79DC219}](https://github.com/user-attachments/assets/6e0ff07d-cf7a-4c93-b51d-bc0fd43a0bc6)<br>

## Example with OPTIONAL
In the example below, we list all notes, and include previous names with validity information where this exists. We then use the OPTIONAL operator in SPARQL:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select ?s ?tittel ?tidlNavn ?tidlNavnTittel 
       (SUBSTR(STR(?TidlNavnGF), 1, 10) AS ?TidlNavnGyldigFra)
       (SUBSTR(STR(?TidlNavnGT), 1, 10) AS ?TidlNavnGyldigTil) 
where { 
	?s a u:merknad ;
       u:tittel ?tittel .
    # d:FAM32 u:tittel ?tittel .  # Evt. bytte de to foregående linjene med denne hvis merknaden er gitt
    OPTIONAL {
        ?s ^u:tidligere-navn-for ?tidlNavn ;
            u:kode ?kode .
        ?tidlNavn u:tittel ?tidlNavnTittel ;
                  ?p ?o .  # se regex-filter nedenfor (kode skal være med i ?p)
        ?o u:gyldig-fra ?TidlNavnGF ;
           u:gyldig-til ?TidlNavnGT .
        FILTER regex(str(?p), ?kode)
        FILTER(LANG(?tidlNavnTittel)="default")
    }
    
    FILTER(LANG(?tittel)="default")
}
```
which gives this result (excerpt):<br>
![{DB7AC264-FF0A-4254-ADF0-7B62B5B87E6D}](https://github.com/user-attachments/assets/c6890eb7-d5bf-4f05-96d2-0d6d0f56b317)<br>
In other words – some have and others do not have previous name information

## Solution using Python
Below is an example of a scenario where we want to list all notes but only return titles as they were on a given date (01.01.2007).
I, who am writing this, have limited knowledge of Python, but I asked ChatGPT for help to make a script that does the following:

**Fetches data:**<br>
The script fetches data from two REST endpoints: one for "merknader" (notes) and one for "tidligere navn" (previous names).

**Creates a lookup:**<br>
For each note, a lookup object is created which contains:

- kode: A unique identifier.
- tittel: The default title taken from the note.
- flag_gammelt_navn: A flag that is set to False by default.
- Updates based on the validity period:

**The script goes through all previous names and:**
- gets the code from the field url-data in the object tidligere-navn-for
- checks whether the validity period (from "gyldig-fra" to "gyldig-til") includes the date 1 January 2007
- if the date is within the validity period, the note's title is updated with the title from the previous name, and the flag is set to True.
- returns the result

Finally, all the data is converted to JSON format and printed. This makes it easy to see which notes have had their title updated based on previous names.<br>

In other words, the script checks whether a previous name was valid on a specific date (1 January 2007) and updates the title of the associated note if that is the case, before returning everything in JSON format.



```py
import requests
import datetime
import json

BASE_URL = "https://data.udir.no/kl06/v201906"
MERKNADER_URL = f"{BASE_URL}/merknader"
TIDLIGERE_NAVN_URL = f"{BASE_URL}/tidligere-navn"

# Datoen vi vil sjekke gyldighet mot
CHECK_DATE = datetime.date(2007, 1, 1)

def get_json_list(url):
    """Henter JSON fra gitt URL og antar at svaret er en liste."""
    resp = requests.get(url)
    resp.raise_for_status()
    return resp.json()

def get_default_title(json_obj):
    """
    Henter ut tittel fra et JSON-objekt.
    Dersom 'tittel' er en streng, returneres den direkte,
    ellers sjekkes en liste etter et objekt med spraak 'default'.
    """
    tittel = json_obj.get('tittel')
    if isinstance(tittel, str):
        return tittel
    elif isinstance(tittel, list):
        for t in tittel:
            if t.get('spraak') == 'default':
                return t.get('verdi')
    return None

def is_valid_for_date(gyldigFra, gyldigTil, date_to_check):
    """Returnerer True hvis date_to_check er innenfor [gyldigFra, gyldigTil]."""
    from_str = gyldigFra.replace('Z', '')
    to_str = gyldigTil.replace('Z', '')
    from_date = datetime.datetime.fromisoformat(from_str).date()
    to_date = datetime.datetime.fromisoformat(to_str).date()
    return from_date <= date_to_check <= to_date

def extract_code_from_url(url):
    """Ekstraherer koden fra en URL, dvs. den siste delen etter skråstrek."""
    return url.rstrip('/').split('/')[-1]

def main():
    # 1. Hent alle merknader
    merknader_list = get_json_list(MERKNADER_URL)
    # 2. Hent alle "tidligere navn"
    tidligere_navn_list = get_json_list(TIDLIGERE_NAVN_URL)

    # Lag et oppslagsverk for merknader (key = kode) med standardtittel
    merknader_dict = {}
    for merknad in merknader_list:
        kode = merknad.get('kode')
        merknader_dict[kode] = {
            'kode': kode,
            'title': get_default_title(merknad),  # standard "ny" tittel
            'flag_gammelt_navn': False             # settes til True om vi finner et gyldig "tidligere navn"
        }

    # 3. Gå gjennom alle "tidligere navn" og sjekk gyldighet
    for tn in tidligere_navn_list:
        ref_obj = tn.get('tidligere-navn-for')
        if not isinstance(ref_obj, dict):
            continue

        # Hent koden fra "url-data"
        rest_url = ref_obj.get('url-data')
        if not rest_url:
            continue
        ref_kode = extract_code_from_url(rest_url)

        # Hent gyldighetsdata fra objektet "gyldighet"
        gyldighet = ref_obj.get('gyldighet', {})
        gyldigFra = gyldighet.get('gyldig-fra')
        gyldigTil = gyldighet.get('gyldig-til')

        # Sjekk om 1.1.2007 faller innenfor gyldighetsintervallet
        if gyldigFra and gyldigTil and is_valid_for_date(gyldigFra, gyldigTil, CHECK_DATE):
            if ref_kode in merknader_dict:
                old_title = get_default_title(ref_obj)
                if old_title:
                    merknader_dict[ref_kode]['title'] = old_title
                    merknader_dict[ref_kode]['flag_gammelt_navn'] = True

    # 4. Returner resultatet som JSON
    # Her konverterer vi dictionary til en liste med objekter før vi dumper det som JSON
    result = list(merknader_dict.values())
    print(json.dumps(result, ensure_ascii=False, indent=2))

if __name__ == "__main__":
    main()
```

Running the script gives a result that looks like this (excerpt):<br>
![{FA28FAA6-F919-47DE-B349-83FEBF6CC80B}](https://github.com/user-attachments/assets/e2464bde-e525-4855-8b64-e1c86f33ee87)
