## instantMesure

`instantMesure` décrit une mesure instanée de la puissance réelle observée sur le projet. Cette ressource est utilisée :

- pour l'onglet _Mix Exnergetique > Instantané_ sur le graphe de "ligne".

Il s'agit d'une vision "light", sans le mix énergétique et le breakdown par type d'usage de la ressource [instantMix](#instantMix).

La structure attende pour cette ressource est la suivante:

```
{
  "measureTime": "2018-04-05T13:50:00.000Z",
  "reel": "2000",
  "cible": "2190",
  "temperature": "15",
  "meteoUrlIcon": "http://icons.wunderground.com/graphics/conds/nt_rain.GIF",
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.

## instantMix

`instantMix` décrit le mix énergétique instantané sur le projet. Il fournit les puissances observées à l'instant t pour les différents types de production et les différents usages de consommations. Les valeurs de ces puissances sont fournies par "type": Tout type, Electrique ou Thermique et par lot. Cette ressource est utilisée :

- pour l'onglet _Mix Energetique > Instantané_
- pour l'onglet _Dashboard_

La structure attendue pour cette ressource est la suivante:

```
{
  "measureTime": "2018-04-05T13:50:00.000Z",
  "reel": "2000",
  "cible": "2190",
  "temperature": "15",
  "meteoUrlIcon": "http://icons.wunderground.com/graphics/conds/nt_rain.GIF",
  "productions": {
    "toutType": [
      {
        "key": "prodNonENR",
        "label": "Prod. non-EnR",
        "icon": "prodNonENRIcon",
        "toutLot": "1300",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "600" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "400" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "300" }
        ]
      },
      {
        "key": "enrElectrique",
        "label": "EnR Réseau Elect",
        "icon": "enrElectriqueIcon",
        "toutLot": "550",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "300" },
          { "lot": "5 Log", "numeroLot": "5", "categorie": "Logements", "valeur": "150" }
        ]
      },
      {
        "key": "geothermie",
        "label": "Géothermie",
        "icon": "geothermieIcon",
        "toutLot": "240",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "40" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "100" }
        ]
      },
      {
        "key": "cogeneration",
        "label": "Cogénération",
        "icon": "cogenerationIcon",
        "toutLot": "100",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "photovoltaique",
        "label": "Photovoltaïque",
        "icon": "photovoltaiqueIcon",
        "toutLot": "90",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "30" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "30" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "30" }
        ]
      },
      {
        "key": "enrExportee",
        "label": "Energie exportée",
        "icon": "enrExporteeIcon",
        "toutLot": "280",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "80" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "200" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "2280",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "1500" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "600" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "180" }
        ]
      }
    ],
    "electrique": [
      {
        "key": "prodNonENR",
        "label": "Prod. non-EnR",
        "icon": "prodNonENRIcon",
        "toutLot": "600",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "200" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "200" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "200" }
        ]
      },
      {
        "key": "enrElectrique",
        "label": "EnR Réseau Elect",
        "icon": "enrElectriqueIcon",
        "toutLot": "550",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "200" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "150" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "200" }
        ]
      },
      {
        "key": "geothermie",
        "label": "Géothermie",
        "icon": "geothermieIcon",
        "toutLot": "0",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "cogeneration",
        "label": "Cogénération",
        "icon": "cogenerationIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "10" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "30" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "10" }
        ]
      },
      {
        "key": "photovoltaique",
        "label": "Photovoltaïque",
        "icon": "photovoltaiqueIcon",
        "toutLot": "90",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "30" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "30" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "30" }
        ]
      },
      {
        "key": "enrExportee",
        "label": "Energie exportée",
        "icon": "enrExporteeIcon",
        "toutLot": "180",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "60" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "60" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "60" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "1470",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "400" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "70" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1000" }
        ]
      }
    ],
    "thermique": [
      {
        "key": "prodNonENR",
        "label": "Prod. non-EnR",
        "icon": "prodNonENRIcon",
        "toutLot": "700",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "200" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "200" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "100" }
        ]
      },
      {
        "key": "enrElectrique",
        "label": "EnR Réseau Elect",
        "icon": "enrElectriqueIcon",
        "toutLot": "0",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "geothermie",
        "label": "Géothermie",
        "icon": "geothermieIcon",
        "toutLot": "240",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "80" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "80" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "80" }
        ]
      },
      {
        "key": "cogeneration",
        "label": "Cogénération",
        "icon": "cogenerationIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "50" }
        ]
      },
      {
        "key": "photovoltaique",
        "label": "Photovoltaïque",
        "icon": "photovoltaiqueIcon",
        "toutLot": "0",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "enrExportee",
        "label": "Energie exportée",
        "icon": "enrExporteeIcon",
        "toutLot": "100",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "30" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "70" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "1090",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "900" }
        ]
      }
    ]
  },
  "consommations": {
    "toutType": [
      {
        "key": "residences",
        "label": "residences",
        "icon": "residencesIcon",
        "toutLot": "75",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "15" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "40" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "20" }
        ]
      },
      {
        "key": "espacesPublics",
        "label": "espacesPublics",
        "icon": "espacesPublicsIcon",
        "toutLot": "76",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "76" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "commerces",
        "label": "commerces",
        "icon": "commercesIcon",
        "toutLot": "110",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "10" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "10" }
        ]
      },
      {
        "key": "cinema",
        "label": "cinema",
        "icon": "cinemaIcon",
        "toutLot": "185",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "85" }
        ]
      },
      {
        "key": "bureaux",
        "label": "bureaux",
        "icon": "bureauxIcon",
        "toutLot": "1454",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "400" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "50" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1004" }
        ]
      },
      {
        "key": "autres",
        "label": "autres",
        "icon": "autresIcon",
        "toutLot": "100",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "10" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "2000",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "800" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1110" }
        ]
      }
    ],
    "electrique": [
      {
        "key": "residences",
        "label": "residences",
        "icon": "residencesIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "50" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "espacesPublics",
        "label": "espacesPublics",
        "icon": "espacesPublicsIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "50" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "commerces",
        "label": "commerces",
        "icon": "commercesIcon",
        "toutLot": "90",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "cinema",
        "label": "cinema",
        "icon": "cinemaIcon",
        "toutLot": "150",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "60" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "bureaux",
        "label": "bureaux",
        "icon": "bureauxIcon",
        "toutLot": "1054",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "1000" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "4" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "50" }
        ]
      },
      {
        "key": "autres",
        "label": "autres",
        "icon": "autresIcon",
        "toutLot": "100",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "2000",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "800" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1110" }
        ]
      }
    ],
    "thermique": [
      {
        "key": "residences",
        "label": "residences",
        "icon": "residencesIcon",
        "toutLot": "25",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "25" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "espacesPublics",
        "label": "espacesPublics",
        "icon": "espacesPublicsIcon",
        "toutLot": "26",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "26" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "commerces",
        "label": "commerces",
        "icon": "commercesIcon",
        "toutLot": "20",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "20" }
        ]
      },
      {
        "key": "cinema",
        "label": "cinema",
        "icon": "cinemaIcon",
        "toutLot": "35",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "35" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "bureaux",
        "label": "bureaux",
        "icon": "bureauxIcon",
        "toutLot": "400",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "40" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "260" }
        ]
      },
      {
        "key": "autres",
        "label": "autres",
        "icon": "autresIcon",
        "toutLot": "506",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "306" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "506",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "306" }
        ]
      }
    ]
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.

Les valeurs champs "total" ou "enrExportee" devraient être dérivables du restes des valeurs avec les égalités ci-dessous. Pour autant, le frontend ne réalise pas ces calculs, le backend fournit directement les valeurs.
```
productions.total = productions.prodNonENR + productions.enrElectrique + productions.geothermie + productions.cogeneration + productions.photovoltaique + productions.enrExportee

consommations.total = consommations.residences + consommations.espacesPublics + consommations.commerces + consommations.cinema + consommations.bureaux + consommations.autres

productions.enrExportee = productions.total - consommations.total
```


## bilanMixMois

`bilanMixMois` décrit le mix énergétique aggrégé sur un mois sur le projet. Il fournit les energies observées intégrées sur un mois pour les différents types de production et les différents usages de consommations. Les valeurs de ces énergies sont fournies par "type": Tout type, Electrique ou Thermique et par lot. Cette ressource est utilisée :

- pour l'onglet _Mix Energetique > Bilan_

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2018",
  "mois": "4",
  "productions": {
    "toutType": [
      {
        "key": "prodNonENR",
        "label": "Prod. non-EnR",
        "icon": "prodNonENRIcon",
        "toutLot": "1300",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "600" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "400" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "300" }
        ]
      },
      {
        "key": "enrElectrique",
        "label": "EnR Réseau Elect",
        "icon": "enrElectriqueIcon",
        "toutLot": "550",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "300" },
          { "lot": "5 Log", "numeroLot": "5", "categorie": "Logements", "valeur": "150" }
        ]
      },
      {
        "key": "geothermie",
        "label": "Géothermie",
        "icon": "geothermieIcon",
        "toutLot": "240",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "40" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "100" }
        ]
      },
      {
        "key": "cogeneration",
        "label": "Cogénération",
        "icon": "cogenerationIcon",
        "toutLot": "100",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "photovoltaique",
        "label": "Photovoltaïque",
        "icon": "photovoltaiqueIcon",
        "toutLot": "90",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "30" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "30" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "30" }
        ]
      },
      {
        "key": "enrExportee",
        "label": "Energie exportée",
        "icon": "enrExporteeIcon",
        "toutLot": "280",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "80" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "200" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "2280",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "1500" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "600" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "180" }
        ]
      }
    ],
    "electrique": [
      {
        "key": "prodNonENR",
        "label": "Prod. non-EnR",
        "icon": "prodNonENRIcon",
        "toutLot": "600",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "200" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "200" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "200" }
        ]
      },
      {
        "key": "enrElectrique",
        "label": "EnR Réseau Elect",
        "icon": "enrElectriqueIcon",
        "toutLot": "550",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "200" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "150" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "200" }
        ]
      },
      {
        "key": "geothermie",
        "label": "Géothermie",
        "icon": "geothermieIcon",
        "toutLot": "0",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "cogeneration",
        "label": "Cogénération",
        "icon": "cogenerationIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "10" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "30" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "10" }
        ]
      },
      {
        "key": "photovoltaique",
        "label": "Photovoltaïque",
        "icon": "photovoltaiqueIcon",
        "toutLot": "90",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "30" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "30" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "30" }
        ]
      },
      {
        "key": "enrExportee",
        "label": "Energie exportée",
        "icon": "enrExporteeIcon",
        "toutLot": "180",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "60" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "60" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "60" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "1470",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "400" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "70" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1000" }
        ]
      }
    ],
    "thermique": [
      {
        "key": "prodNonENR",
        "label": "Prod. non-EnR",
        "icon": "prodNonENRIcon",
        "toutLot": "700",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "200" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "200" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "100" }
        ]
      },
      {
        "key": "enrElectrique",
        "label": "EnR Réseau Elect",
        "icon": "enrElectriqueIcon",
        "toutLot": "0",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "geothermie",
        "label": "Géothermie",
        "icon": "geothermieIcon",
        "toutLot": "240",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "80" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "80" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "80" }
        ]
      },
      {
        "key": "cogeneration",
        "label": "Cogénération",
        "icon": "cogenerationIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "50" }
        ]
      },
      {
        "key": "photovoltaique",
        "label": "Photovoltaïque",
        "icon": "photovoltaiqueIcon",
        "toutLot": "0",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "enrExportee",
        "label": "Energie exportée",
        "icon": "enrExporteeIcon",
        "toutLot": "100",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "30" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "70" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "1090",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "900" }
        ]
      }
    ]
  },
  "consommations": {
    "toutType": [
      {
        "key": "residences",
        "label": "residences",
        "icon": "residencesIcon",
        "toutLot": "75",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "15" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "40" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "20" }
        ]
      },
      {
        "key": "espacesPublics",
        "label": "espacesPublics",
        "icon": "espacesPublicsIcon",
        "toutLot": "76",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "76" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "commerces",
        "label": "commerces",
        "icon": "commercesIcon",
        "toutLot": "110",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "10" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "10" }
        ]
      },
      {
        "key": "cinema",
        "label": "cinema",
        "icon": "cinemaIcon",
        "toutLot": "185",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "85" }
        ]
      },
      {
        "key": "bureaux",
        "label": "bureaux",
        "icon": "bureauxIcon",
        "toutLot": "1454",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "400" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "50" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1004" }
        ]
      },
      {
        "key": "autres",
        "label": "autres",
        "icon": "autresIcon",
        "toutLot": "100",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "10" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "2000",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "800" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1110" }
        ]
      }
    ],
    "electrique": [
      {
        "key": "residences",
        "label": "residences",
        "icon": "residencesIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "50" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "espacesPublics",
        "label": "espacesPublics",
        "icon": "espacesPublicsIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "50" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "commerces",
        "label": "commerces",
        "icon": "commercesIcon",
        "toutLot": "90",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "cinema",
        "label": "cinema",
        "icon": "cinemaIcon",
        "toutLot": "150",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "60" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "bureaux",
        "label": "bureaux",
        "icon": "bureauxIcon",
        "toutLot": "1054",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "1000" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "4" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "50" }
        ]
      },
      {
        "key": "autres",
        "label": "autres",
        "icon": "autresIcon",
        "toutLot": "100",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "2000",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "800" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1110" }
        ]
      }
    ],
    "thermique": [
      {
        "key": "residences",
        "label": "residences",
        "icon": "residencesIcon",
        "toutLot": "25",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "25" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "espacesPublics",
        "label": "espacesPublics",
        "icon": "espacesPublicsIcon",
        "toutLot": "26",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "26" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "commerces",
        "label": "commerces",
        "icon": "commercesIcon",
        "toutLot": "20",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "20" }
        ]
      },
      {
        "key": "cinema",
        "label": "cinema",
        "icon": "cinemaIcon",
        "toutLot": "35",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "35" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "bureaux",
        "label": "bureaux",
        "icon": "bureauxIcon",
        "toutLot": "400",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "40" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "260" }
        ]
      },
      {
        "key": "autres",
        "label": "autres",
        "icon": "autresIcon",
        "toutLot": "506",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "306" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "506",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "306" }
        ]
      }
    ]
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.

Les valeurs champs "total" ou "enrExportee" devraient être dérivables du restes des valeurs (cf. [instantMix](#instantmix)). Pour autant, le frontend ne réalise pas ces calculs, le backend fournit directement les valeurs.

## bilanMixAnnee

`bilanMixAnnee` décrit le mix énergétique aggrégé sur une année pour le projet. Il fournit les énergies observées intégrées sur un an pour les différents types de production et les différents usages de consommations. Les valeurs de ces énergies sont fournies par "type": Tout type, Electrique ou Thermique et par lot. Cette ressource est utilisée :

- pour l'onglet _Mix Energetique > Bilan_

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2018",
  "productions": {
    "toutType": [
      {
        "key": "prodNonENR",
        "label": "Prod. non-EnR",
        "icon": "prodNonENRIcon",
        "toutLot": "1300",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "600" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "400" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "300" }
        ]
      },
      {
        "key": "enrElectrique",
        "label": "EnR Réseau Elect",
        "icon": "enrElectriqueIcon",
        "toutLot": "550",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "300" },
          { "lot": "5 Log", "numeroLot": "5", "categorie": "Logements", "valeur": "150" }
        ]
      },
      {
        "key": "geothermie",
        "label": "Géothermie",
        "icon": "geothermieIcon",
        "toutLot": "240",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "40" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "100" }
        ]
      },
      {
        "key": "cogeneration",
        "label": "Cogénération",
        "icon": "cogenerationIcon",
        "toutLot": "100",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "photovoltaique",
        "label": "Photovoltaïque",
        "icon": "photovoltaiqueIcon",
        "toutLot": "90",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "30" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "30" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "30" }
        ]
      },
      {
        "key": "enrExportee",
        "label": "Energie exportée",
        "icon": "enrExporteeIcon",
        "toutLot": "280",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "80" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "200" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "2280",
        "partLot": [
          { "lot": "3 Log", "numeroLot": "3", "categorie": "Logements", "valeur": "1500" },
          { "lot": "4 Log", "numeroLot": "4", "categorie": "Logements", "valeur": "600" },
          { "lot": "5 Bur", "numeroLot": "5", "categorie": "Bureaux", "valeur": "180" }
        ]
      }
    ],
    "electrique": [
      {
        "key": "prodNonENR",
        "label": "Prod. non-EnR",
        "icon": "prodNonENRIcon",
        "toutLot": "600",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "200" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "200" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "200" }
        ]
      },
      {
        "key": "enrElectrique",
        "label": "EnR Réseau Elect",
        "icon": "enrElectriqueIcon",
        "toutLot": "550",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "200" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "150" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "200" }
        ]
      },
      {
        "key": "geothermie",
        "label": "Géothermie",
        "icon": "geothermieIcon",
        "toutLot": "0",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "cogeneration",
        "label": "Cogénération",
        "icon": "cogenerationIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "10" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "30" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "10" }
        ]
      },
      {
        "key": "photovoltaique",
        "label": "Photovoltaïque",
        "icon": "photovoltaiqueIcon",
        "toutLot": "90",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "30" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "30" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "30" }
        ]
      },
      {
        "key": "enrExportee",
        "label": "Energie exportée",
        "icon": "enrExporteeIcon",
        "toutLot": "180",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "60" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "60" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "60" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "1470",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "400" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "70" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1000" }
        ]
      }
    ],
    "thermique": [
      {
        "key": "prodNonENR",
        "label": "Prod. non-EnR",
        "icon": "prodNonENRIcon",
        "toutLot": "700",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "200" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "200" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "100" }
        ]
      },
      {
        "key": "enrElectrique",
        "label": "EnR Réseau Elect",
        "icon": "enrElectriqueIcon",
        "toutLot": "0",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "geothermie",
        "label": "Géothermie",
        "icon": "geothermieIcon",
        "toutLot": "240",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "80" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "80" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "80" }
        ]
      },
      {
        "key": "cogeneration",
        "label": "Cogénération",
        "icon": "cogenerationIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "50" }
        ]
      },
      {
        "key": "photovoltaique",
        "label": "Photovoltaïque",
        "icon": "photovoltaiqueIcon",
        "toutLot": "0",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "enrExportee",
        "label": "Energie exportée",
        "icon": "enrExporteeIcon",
        "toutLot": "100",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "30" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "70" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "1090",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "900" }
        ]
      }
    ]
  },
  "consommations": {
    "toutType": [
      {
        "key": "residences",
        "label": "residences",
        "icon": "residencesIcon",
        "toutLot": "75",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "15" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "40" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "20" }
        ]
      },
      {
        "key": "espacesPublics",
        "label": "espacesPublics",
        "icon": "espacesPublicsIcon",
        "toutLot": "76",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "76" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "commerces",
        "label": "commerces",
        "icon": "commercesIcon",
        "toutLot": "110",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "10" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "10" }
        ]
      },
      {
        "key": "cinema",
        "label": "cinema",
        "icon": "cinemaIcon",
        "toutLot": "185",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "85" }
        ]
      },
      {
        "key": "bureaux",
        "label": "bureaux",
        "icon": "bureauxIcon",
        "toutLot": "1454",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "400" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "50" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1004" }
        ]
      },
      {
        "key": "autres",
        "label": "autres",
        "icon": "autresIcon",
        "toutLot": "100",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "10" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "2000",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "800" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1110" }
        ]
      }
    ],
    "electrique": [
      {
        "key": "residences",
        "label": "residences",
        "icon": "residencesIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "50" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "espacesPublics",
        "label": "espacesPublics",
        "icon": "espacesPublicsIcon",
        "toutLot": "50",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "50" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "commerces",
        "label": "commerces",
        "icon": "commercesIcon",
        "toutLot": "90",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "cinema",
        "label": "cinema",
        "icon": "cinemaIcon",
        "toutLot": "150",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "60" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "bureaux",
        "label": "bureaux",
        "icon": "bureauxIcon",
        "toutLot": "1054",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "1000" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "4" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "50" }
        ]
      },
      {
        "key": "autres",
        "label": "autres",
        "icon": "autresIcon",
        "toutLot": "100",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "2000",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "800" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "1110" }
        ]
      }
    ],
    "thermique": [
      {
        "key": "residences",
        "label": "residences",
        "icon": "residencesIcon",
        "toutLot": "25",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "25" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "espacesPublics",
        "label": "espacesPublics",
        "icon": "espacesPublicsIcon",
        "toutLot": "26",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "90" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "26" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "commerces",
        "label": "commerces",
        "icon": "commercesIcon",
        "toutLot": "20",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "0" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "20" }
        ]
      },
      {
        "key": "cinema",
        "label": "cinema",
        "icon": "cinemaIcon",
        "toutLot": "35",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "35" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "0" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "0" }
        ]
      },
      {
        "key": "bureaux",
        "label": "bureaux",
        "icon": "bureauxIcon",
        "toutLot": "400",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "40" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "260" }
        ]
      },
      {
        "key": "autres",
        "label": "autres",
        "icon": "autresIcon",
        "toutLot": "506",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "306" }
        ]
      },
      {
        "key": "total",
        "label": "total",
        "icon": "totalIcon",
        "toutLot": "506",
        "parLot": [
          { "lot": "3 Log", "numero": "3", "categorie": "Logements", "valeur": "100" },
          { "lot": "4 Log", "numero": "4", "categorie": "Logements", "valeur": "100" },
          { "lot": "5 Bur", "numero": "5", "categorie": "Bureaux", "valeur": "306" }
        ]
      }
    ]
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.

Les valeurs champs "total" ou "enrExportee" devraient être dérivables du restes des valeurs (cf. [instantMix](#instantmix)). Pour autant, le frontend ne réalise pas ces calculs, le backend fournit directement les valeurs.
