# De auto in de stad

Visualise intresting insights about how The Netherlands deals with cars in different regions. Research data about parkinglots and parkingspaces, look for changes about this subject and compare differences for time, location and/or prices.  
Find these insignts by exploring the datasets provided by [opendata.rdw.nl](https://opendata.rdw.nl).

-   [De auto in de stad](#de-auto-in-de-stad)
    -   [Creating a Concept](#creating-a-concept)
        -   [Mindmaps](#mindmaps)
        -   [Research](#research)
            -   [Subjects mentioned in the kick-off by `De Volkskrant`.](#subjects-mentioned-in-the-kick-off-by-de-volkskrant)
            -   [Intresting Subjects](#intresting-subjects)
            -   [Possibible Research Questions](#possibible-research-questions)
-   [Concept: P&R](#concept-pr)
    -   [Relevant API's & Datasets](#relevant-apis--datasets)
        -   [Geo PenR](#geo-penr)
    -   [Datasets Open Parkeerdata](#datasets-open-parkeerdata)
        -   [The data I need](#the-data-i-need)
-   [Concept: Parkeermogelijkheden](#concept-parkeermogelijkheden)

## Creating a Concept

### Mindmaps

<details>
  <summary>Stakeholders</summary>
    <img src="assets/stakeholders.jpg">
</details>

<details>
  <summary>Auto's in de Stad</summary>
    <img src="assets/mindmap.jpg">
</details>

### Research

#### Subjects mentioned in the kick-off by `De Volkskrant`.

-   `opendata.rdw.nl` parkeerplaatsen & Parkeergarages
-   Cijfers over prijzen
-   Verschil in prijzen
-   Verschillen tussen locaties
-   Verschillen in prijzen
-   Verschillen in tijd nu en paar jaar geleden.

#### Intresting Subjects

-   `Parkeeren` `Garages` `Betaal Methodes` `Tab & Go` `Moderner geworden?` `Verschil in regio's` `Parkeerkosten` `Capaciteit voor gehandicapten?` `P+R`

-   `Milieu(zone?)` `Uitstoot` `Verschil in uitstoot door Corona` `Minder uitstoot door millieu zones?` `Verschil parkeerkosten?` `Opgelopen kosten door milleuzone.`

#### Possibible Research Questions

-   Wat zijn de modernste parkeergebieden in nederland?
    -   In welk gebied/stad zijn de meeste oplaadpalen voor electrische auto's?
    -   Bij welke parkeerplaatsen kan je alleen met je pinpas naar binnen?
-   Welke parkeerplaatsen zijn het beste toegankelijk voor mensen met een beperking?
-   Wat zijn de beste momenten om in een stad te parkeren?
    -   Welke parkeerplaatsen zijn 365 dagen per jaar open?
    -   Welke dagen is het goedkoopst/duurte om in de stad te parkeren?
    -   Wat zijn de parkeerkosten op een feestdag?
-   Heeft het aantal parkeerplaatsen invloed op de prijs?
-   Welke betaalmogelijkheden zijn er?
-   Op welke speciale dag kun je het beste in een stad parkeren?
-   Op welke momentent is parkeren in een gebied het goedkoopst?
-   Wat voor soorten parkeermogelijkheden zijn er?
    -   Wat is het verschil in capaciteit bij deze mogelijkheden?
    -   Wat is het verschil per provincie.

# Concept: P&R

> Park & Ride

-   Wat zijn de mogelijkheden voor P&R in verschillende steden?
    -   Hoeveel P&R parkeerplaatsen zijn er in een regio?
    -   Zijn de P&R Parkeerplaatsen toegenomen?
    -   Hoeveel capaciteit heeft een P&R parkeerplaats?
    -   Is de capaciteit van P&R parkeerplaatsen toegenomen?

## Relevant API's & Datasets

### Geo PenR

GEO Data laag met Park en Ride locaties.

```url
https://opendata.rdw.nl/resource/6wzd-evwu.json
```

`areamanagerid` `number` AreaManagerId  
 `areaid` `text` AreaId  
 `location` `location` Location  
 `areadesc` `text` AreaDesc  
 `startdataarea` `number` StartDataArea  
 `enddataarea` `number` EndDataArea  
 `usageid` `text` UsageId

```javascript
[
  {
    areadesc: "Park & Ride Stationsplein (Duivendrecht)",
    areaid: "437_STAT",
    areamanagerid: "2448",
    enddataarea: "29991231",
    location: {
      latitude: "52.322572742",
      longitude: "4.935731258"
    },
    startdataarea: "20131128",
    usageid: "PARKRIDE"

  },
  {...}
]
```

## Datasets Open Parkeerdata

### The data I need

Endpoint: Speciale Dag

```html
https://opendata.rdw.nl/resource/hpi4-mynq.json
```

`AreaManagerId`

`DateSpecialDay`

`NameSpecialDay`

Endpoint: Parking Open

# Concept: Parkeermogelijkheden

> Parkeermogelijkheden

-   Wat voor soorten parkeermogelijkheden zijn er?
    -   Wat is het verschil in capaciteit bij deze mogelijkheden?
    -   Wat is het verschil per provincie.
