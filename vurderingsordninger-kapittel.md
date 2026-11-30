> For English, see [The examination and assessment chapter](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/engvurderingsordninger-kapittel) (in the REST wiki)

> **Merk (2026-11-30):** Denne artikkelen viser strukturen slik den var før [[GREPF-1228]] (27. mai 2024). Da ble kapittelet forflatet, og `u:vurderingsordninger-kapittel` finnes ikke lenger i RDF. I dag ligger tekstene i egenskapene `u:vurderingsordning-standpunkt`, `u:vurderingsordning-eksamen-elev`, `u:vurderingsordning-eksamen-privatist`, `u:vurderingsordning-eksamen-deltaker`, `u:vurderingsordning-sluttvurdering` og `u:vurderingsordning-modulvurdering` direkte på læreplanen. Se [vurderingsordninger-kapittel i REST-wikien](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/vurderingsordninger-kapittel), som har en egen del om RDF.

# Vurderingsordninger-kapittel i laereplan_lk20
---
> Oppsummering:<br>- Ikke bruk "vurderingsordning", bruk heller "vurderingsordninger-kapittel" i denne versjonen av Grep<br>- "vurderingsordning" forsvinner ved neste versjon av Grep<br>- Ved neste versjon av Grep kan det hende vi restrukturerer hele dette kapittelet<br>- Artikkelen handler også om hvordan vi kan takle flere lag av blanke noder for json-ld-dokumenter som ikke er "[forflatet](Forflatning-av-objekter-og-oppløfting-av-attributter,-JSON-VS-JSON-LD)"

> Se også tilsvarende artikkel i [REST-wikien](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/vurderingsordninger-kapittel)


Dette dokumentet beskriver hvordan kapittelet under overskriften "Vurderingsordning" i lærpelanen er løst i Grep, og for å gå rett på sak – det er to egenskaper for grep-typen laereplan_lk20 som handler om dette:
- "vurderingsordninger-kapittel" og 
- "vurderingsordning" (samme som "vurderingsordning-kapittel" i REST)

![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/1d5fc366-544b-4b6e-8803-79ddbf410caa)<br>
_Utsnitt av kapittelet i læreplanen_

Da de første læreplanene ble skrevet, ble hele dette kapittelet samlet i ett tekstobjekt, knyttet til egenskapen "vurderingsordning" (eller "vurderingsordning-kapittel" i REST). Senere ble læreplanforvalterne instruert til å fordele denne teksten over i den nye egenskapen "vurderingsordninger-kapittel". Dette i hovedsak for å tilfredsstille WCAG-krav for overskrifter som "standpunktvurdering", "Eksamen for elever" og "Eksamen for privatister".

Vi kunne legge til den nye egenskapen "vurderingsordninger-kapittel" uten å bryte kontrakt (Grep-versjon), men vi kunne ikke slette "vurderingsordning".  Derfor er begge disse egenskapene fortsatt tilstede i datagrunnlaget. I de aller fleste tilfeller finner du data i begge disse, men du skal altså kun bruke "vurderingsordninger-kapittel". Ved neste versjon av Grep (neste etter v201906) kan det hende vi restrukturerer hele dette kapittelet. Vi avventer derfor å forflate denne delen.

Objektet "vurderingsordninger-kapittel" kom i 2019, og etter mars 2021 er det i skrivende stund 17 læreplaner (LK20) som ikke har data under "vurderingsordning" (alle disse er fastsatt etter 19.03.2021):
- ANG03-02
- BAN03-02
- BET03-02
- IMF03-02
- ISL03-01
- MFF03-01
- MOT03-01
- TAK03-02
- TMF03-02
- VBL03-02
- VOA03-02
- SNE03-01
- TLT03-01
- DRF02-01
- DRO02-01
- FSP01-03
- PSP01-03

Her er en sparql-spørring som viser de 17 læreplanene som ikke har data under "vurderingsordning":
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	?s a u:laereplan_lk20 ;
           u:fastsatt-dato ?fastsatt .
    FILTER NOT EXISTS {
        ?s a u:laereplan_lk20 ;
           u:vurderingsordning [] .
           }    
} ORDER BY ?fastsatt
```


## Spesielt for RDF-brukere
Siden vi anser dagens "vurderingsordninger-kapittel" som en relativt kortlivet sak i påvente av noe varig, har vi ikke "[forflatet](Forflatning-av-objekter-og-oppløfting-av-attributter,-JSON-VS-JSON-LD)" denne delen av læreplanen. Det fører til flere lag av blanke noder i graf-sammenheng for å få tak i tekstene under dette kapittelet.

Det er jsonld-versjonen av filene som danner grunnlaget for RDF-SPARQL-søk, og her gjengir vi et utsnitt av jsonld-versjonen av læreplanen vg2 Aktivitør, AKT02-04:
<details open>
  <summary>
Klikk her for å lukke/åpne json-ld-koden
</summary>

```json-ld
{
  "@context": {
    "@vocab": "http://psi.udir.no/ontologi/kl06/",
    "uriId": "@id",
    "uri": {
      "@type": "@id"
    },
    "url-data": {
      "@type": "@id"
    },
    "grepType": "@type",
    "grep-type": {
      "@type": "@id"
    },
    "verdi": "@value",
    "spraak": "@language",
    "status": {
      "@type": "@id"
    }
  },
  "grepType": "http://psi.udir.no/ontologi/kl06/laereplan_lk20",
  "uriId": "http://psi.udir.no/kl06/AKT02-04",
  "id": "21436307-b5cd-46aa-b8b8-01508678683b",
  "kode": "AKT02-04",
  "uri": "http://psi.udir.no/kl06/AKT02-04",
  "url-data": "https://qa-data.udir.no/kl06/v201906/laereplaner-lk20/AKT02-04",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Læreplan i vg2 aktivitør"
    },
    {
      "spraak": "nno",
      "verdi": "Læreplan i vg2 aktivitør"
    }
  ],
  "vurderingsordninger-kapittel": {
    "overskrift": {
      "tekst": [
        {
          "spraak": "default",
          "verdi": "Vurderingsordning"
        },
        {
          "spraak": "nno",
          "verdi": "Vurderingsordning"
        }
      ],
      "forskrift": true
    },
    "vurderingsordninger": [
      {
        "overskrift": {
          "tekst": [
            {
              "spraak": "default",
              "verdi": "Standpunktvurdering"
            },
            {
              "spraak": "nno",
              "verdi": "Standpunktvurdering"
            }
          ],
          "forskrift": true
        },
        "beskrivelse": {
          "tekst": [
            {
              "spraak": "default",
              "verdi": "<p>Administrasjon: Eleven skal ha éin standpunktkarakter.</p><p>Kommunikasjon og samhandling: Eleven skal ha éin standpunktkarakter.</p><p>Yrkesliv i aktivitørfag: Eleven skal ha éin standpunktkarakter. </p>"
            },
            {
              "spraak": "nno",
              "verdi": "<p>Administrasjon: Eleven skal ha éin standpunktkarakter.</p><p>Kommunikasjon og samhandling: Eleven skal ha éin standpunktkarakter.</p><p>Yrkesliv i aktivitørfag: Eleven skal ha éin standpunktkarakter. </p>"
            }
          ],
          "forskrift": true
        },
        "forklaring": []
      },
      {
        "overskrift": {
          "tekst": [
            {
              "spraak": "default",
              "verdi": "Eksamen for elevar"
            },
            {
              "spraak": "nno",
              "verdi": "Eksamen for elevar"
            }
          ],
          "forskrift": true
        },
        "beskrivelse": {
          "tekst": [
            {
              "spraak": "default",
              "verdi": "<p>Administrasjon, kommunikasjon og samhandling og yrkesliv i aktivitørfaget: Eleven skal opp til ein tverrfagleg praktisk eksamen der dei felles programfaga inngår. Eksamen blir utarbeidd og sensurert lokalt. Eksamen skal ha førebuingsdel. </p>"
            },
            {
              "spraak": "nno",
              "verdi": "<p>Administrasjon, kommunikasjon og samhandling og yrkesliv i aktivitørfaget: Eleven skal opp til ein tverrfagleg praktisk eksamen der dei felles programfaga inngår. Eksamen blir utarbeidd og sensurert lokalt. Eksamen skal ha førebuingsdel. </p>"
            }
          ],
          "forskrift": true
        },
        "forklaring": []
      },
      {
        "overskrift": {
          "tekst": [
            {
              "spraak": "default",
              "verdi": "Eksamen for privatistar"
            },
            {
              "spraak": "nno",
              "verdi": "Eksamen for privatistar"
            }
          ],
          "forskrift": true
        },
        "beskrivelse": {
          "tekst": [
            {
              "spraak": "default",
              "verdi": "<p>Administrasjon: Privatisten skal opp til éin skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Kommunikasjon og samhandling: Privatisten skal opp til ein skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Yrkesliv i aktivitørfag: Privatisten skal opp til ein skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Administrasjon, kommunikasjon og samhandling og yrkesliv i aktivitørfag: Privatisten skal opp til ein tverrfagleg praktisk eksamen i desse felles programfaga. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p>"
            },
            {
              "spraak": "nno",
              "verdi": "<p>Administrasjon: Privatisten skal opp til éin skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Kommunikasjon og samhandling: Privatisten skal opp til ein skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Yrkesliv i aktivitørfag: Privatisten skal opp til ein skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Administrasjon, kommunikasjon og samhandling og yrkesliv i aktivitørfag: Privatisten skal opp til ein tverrfagleg praktisk eksamen i desse felles programfaga. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p>"
            }
          ],
          "forskrift": true
        },
        "forklaring": []
      }
    ]
  },
  "vurderingsordning": [
    {
      "spraak": "default",
      "verdi": "<p><strong>Standpunktvurdering</strong></p><p>Administrasjon: Eleven skal ha éin standpunktkarakter.</p><p>Kommunikasjon og samhandling: Eleven skal ha éin standpunktkarakter.</p><p>Yrkesliv i aktivitørfag: Eleven skal ha éin standpunktkarakter.</p><p><strong>Eksamen for elevar</strong></p><p>Administrasjon, kommunikasjon og samhandling og yrkesliv i aktivitørfaget: Eleven skal opp til ein tverrfagleg praktisk eksamen der dei felles programfaga inngår. Eksamen blir utarbeidd og sensurert lokalt. Eksamen skal ha førebuingsdel.</p><p><strong>Eksamen for privatistar</strong></p><p>Administrasjon: Privatisten skal opp til éin skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Kommunikasjon og samhandling: Privatisten skal opp til ein skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Yrkesliv i aktivitørfag: Privatisten skal opp til ein skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Administrasjon, kommunikasjon og samhandling og yrkesliv i aktivitørfag: Privatisten skal opp til ein tverrfagleg praktisk eksamen i desse felles programfaga. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p>"
    },
    {
      "spraak": "nno",
      "verdi": "<p><strong>Standpunktvurdering</strong></p><p>Administrasjon: Eleven skal ha éin standpunktkarakter.</p><p>Kommunikasjon og samhandling: Eleven skal ha éin standpunktkarakter.</p><p>Yrkesliv i aktivitørfag: Eleven skal ha éin standpunktkarakter.</p><p><strong>Eksamen for elevar</strong></p><p>Administrasjon, kommunikasjon og samhandling og yrkesliv i aktivitørfaget: Eleven skal opp til ein tverrfagleg praktisk eksamen der dei felles programfaga inngår. Eksamen blir utarbeidd og sensurert lokalt. Eksamen skal ha førebuingsdel.</p><p><strong>Eksamen for privatistar</strong></p><p>Administrasjon: Privatisten skal opp til éin skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Kommunikasjon og samhandling: Privatisten skal opp til ein skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Yrkesliv i aktivitørfag: Privatisten skal opp til ein skriftleg eksamen i programfaget. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p><p>Administrasjon, kommunikasjon og samhandling og yrkesliv i aktivitørfag: Privatisten skal opp til ein tverrfagleg praktisk eksamen i desse felles programfaga. Eksamen blir utarbeidd og sensurert lokalt. Fylkeskommunen avgjer om privatistar skal få førebuingsdel ved lokalt gitt eksamen.</p>"
    }
  ]
}
```
</details>
Her har vi i tillegg til de innledende linjene, kun tatt med det som denne artikkelen handler om.
Det dette viser, er at denne delen av læreplanen er løst likt som vanlig json – den er ikke "[forflatet](Forflatning-av-objekter-og-oppløfting-av-attributter,-JSON-VS-JSON-LD)". 

I RDF-sammenheng ville det mest naturlige være å forflate dette slik at vi for eksempel får en egenskap `"vurderingsordning-eksamen-for-elever"` som direkte gir verdien  `"<p>Administrasjon, kommunikasjon og samhandling og yrkesliv i aktivitørfaget: Eleven skal opp til ein tverrfagleg praktisk eksamen der dei felles programfaga inngår. Eksamen blir utarbeidd og sensurert lokalt. Eksamen skal ha førebuingsdel. </p>"`. I stedet må vi grave helt ned i det fjerde laget med blanke noder for å få fram denne teksten.

#### Spørring 1
Denne spørringen illustrerer dette:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
    d:AKT02-04 u:vurderingsordninger-kapittel ?o1 .
    ?o1 ?p2 ?o2 .
    ?o2 ?p3 ?o3 .
    ?o3 ?p4 ?o4
}
```
som i skrivende stund gir:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/8ad8e84c-b112-40eb-b091-060830401398)<br>
Som vi ser, er det først når vi har en `?o4` at vi får fram tekstene.

#### Spørring 2
Men ved hjelp av en av property path-funksjonene (vist med skråstrekene i Predikat-delen av triplene) i SPARQL, kan vi gjøre dette litt penere og litt mer oversiktelig slik:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select ?vurderingsordning ?tekst where { 
    d:AKT02-04 u:vurderingsordninger-kapittel/u:vurderingsordninger ?vurdOrdning .
    ?vurdOrdning u:overskrift/u:tekst ?vurderingsordning ;
                 u:beskrivelse/u:tekst ?tekst .
    FILTER (LANG(?vurderingsordning) = "default" && LANG(?tekst) = "default")
}
```
Som gir<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/aad497ff-25ed-4a3a-bff2-46a8bfefb8a5)<br>

Vi kan se på de to spørringene opp mot hverandre slik:<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/3264700d-d68a-4b8d-8064-f3bc42e3478c)<br>

Dette kan eventuelt også illustreres slik<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/a6dea131-ce65-4a4f-a31c-df6d7c985f89)<br>
_skriftfargen i spørring 1 korresponderer med skriftfargen i spørring 2 for å angi hva som er hva i de ulike spørringene_

Trinn for trinn kan spørring 2 i illustrasjonen over forklares slik:

```sparql
d:AKT02-04 u:vurderingsordninger-kapittel/u:vurderingsordninger ?vurdOrdning .
```
AKT02-04 sitt vurderingsordninger-kapittel sine vurderingsordninger binder vi til variabelen ?vurdOrdning

videre:
```sparql
?vurdOrdning u:overskrift/u:tekst ?vurderingsordning ;
```
Vi slår opp variabelen ?vurdOrdning, og ser på dennes overskrift, og videre overskriftens tekst som vi binder til variabelen ?vurderingsordning

semikolon; 
Vi er fortsatt på ?vurdOrdning...
```sparql
             u:beskrivelse/u:tekst ?tekst .
```
men nå ser vi på dennes beskrivelse, og beskrivelsens tekst binder vi til variabelen ?tekst

Til slutt:
```sparql
FILTER (LANG(?vurderingsordning) = "default" && LANG(?tekst) = "default")
```
Her filtrerer vi de to variablene ?vurderingsordning og ?tekst slik at vi kun får ut "default"-språket for disse.

Vi kan også bemerke at hvis vi i spørring 1 ikke hadde hatt dette språkfilteret, ville vi i ?p4 i tillegg til u:tekst, fått u:forskrift med ?o4 "true"<sup>^^boolean</sup> (altså at den aktuelle teksten er del av forskriften).<br>
![image](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/assets/716899/b6724848-adcd-42a8-b47b-a81f2858164d)
