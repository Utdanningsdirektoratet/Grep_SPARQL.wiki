> - Denne siden er en del av [[videreutvikling]]<br>

---
Hendelsesdato: 2024.06.24

# Numerisk verdi for aarstrinn tatt i bruk
Egenskapen "numerisk-verdi" for grep-typen "aarstrinn" har lenge ligget med verdien 0, men er endelig forsynt med verdier for hvert årstrinn. Datatypen for verdier er integer.

Tanken bak denne egenskapen, er å tilby en rekkefølge, basert på nivå. Denne skiller seg fra egenskapen "rekkefoelge" som kun handler om rekkefølge ved opplisting av årstrinn uten nødvendigvis å handle om nivå. I hvert fall prinsipielt.

Her er alle årstrinn, først sortert etter "numerisk verdi", deretter "rekkefoelge":<br>
![image](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/assets/716899/24b11d0a-f1e9-4850-9dc3-f1efbf038d8c)

Her er spørringen som gir tabellen over:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?kode ?tittel ?kortform ?numeriskVerdi ?rekkefølge where { 
	?tr u:numerisk-verdi ?numeriskVerdi ;
        u:tittel ?tittel ;
        u:kortform ?kortform ;
        u:kode ?kode ;
       u:rekkefoelge ?rekkefølge
    FILTER(
        (LANG(?tittel)="nob") &&
        (LANG(?kortform) ="nob")
    )
}ORDER BY ?numeriskVerdi ?rekkefølge
```