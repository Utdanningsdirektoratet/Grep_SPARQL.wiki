> Denne siden er en del av [[videreutvikling]]<br>
> Se også: [modulstrukturerte læreplaner for voksne](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner-for-voksne) (lenke til REST-wikien)<br>
> Merk av vi ikke vil få data (verdier) ut i Prod før etter at de første modustrukturerte læreplanene er fastsatt og publisert

---
Vår referanse: GREPF‐2142, release: (dato ikke satt)

# "laereplanstruktur" i KL06

## Brukerhistorie
Som konsument av data fra KL06, skal jeg kunne se om en læreplan er en [modulstrukturert læreplan for voksne](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner-for-voksne) eller ikke.

## Løsningsbeskrivelse
Vi oppretter en ny grep-type 'laereplanstruktur' som kan brukes som en kobling/referanse i elementer av typen 'laereplan_lk20' for å angi de har en "vanlig" struktur, eller om de er modulstruktruerte.<br>En graf for en "vanlig" plan vil være av typen:
- d:NOR01-06 u:laereplanstruktur d:laereplanstruktur_1

En graf for en modulstrukturert" plan vil være av typen:
- d:MOD01-01 u:laereplanstruktur d:laereplanstruktur_2<br>
(læreplankoden i eksempelet er fiktiv)


### Finne forekomster via SPARQL:
For å finne forekomster modulstrukturerte læreplaner, kan du kjøre følgende spørring:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
    ?laereplan u:laereplanstruktur d:laereplanstruktur_2 .
} 
```

