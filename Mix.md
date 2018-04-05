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

`instantMix` décrit le mix énergétique instantané sur le projet. Il fournit les puissances observées à l'instant t pour les différents types de production et les différents usages de consommations. Les valeurs de ces puissances sont fournies par "type": Tout type, Electrique ou Thermique. Cette ressource est utilisée :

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
    "toutType": {
      "prodNonENR": "1300",
      "enrElectrique": "550",
      "geothermie": "240",
      "cogeneration": "100",
      "photovoltaique": "90",
      "enrExportee": "280",
      "total": "2280"
    },
    "electrique": {
      "prodNonENR": "600",
      "enrElectrique": "550",
      "geothermie": "0",
      "cogeneration": "50",
      "photovoltaique": "90",
      "enrExportee": "180",
      "total": "1470"
    },
    "thermique": {
      "prodNonENR": "700",
      "enrElectrique": "0",
      "geothermie": "240",
      "cogeneration": "50",
      "photovoltaique": "0",
      "enrExportee": "100",
      "total": "1090"
    }
  },
  "consommations": {
    "toutType": {
      "residences": "75",
      "espacesPublics": "76",
      "commerces": "110",
      "cinema": "185",
      "bureaux": "1454",
      "autres": "100",
      "total": "2000"
    },
    "electrique": {
      "residences": "50",
      "espacesPublics": "50",
      "commerces": "90",
      "cinema": "150",
      "bureaux": "1054",
      "autres": "100",
      "total": "1494"
    },
    "thermique": {
      "residences": "25",
      "espacesPublics": "26",
      "commerces": "20",
      "cinema": "35",
      "bureaux": "400",
      "autres": "506"
    }
  },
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

`bilanMixMois` décrit le mix énergétique aggrégé sur un mois sur le projet. Il fournit les energies observées intégrées sur un mois pour les différents types de production et les différents usages de consommations. Les valeurs de ces énergies sont fournies par "type": Tout type, Electrique ou Thermique. Cette ressource est utilisée :

- pour l'onglet _Mix Energetique > Bilan_

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2018",
  "mois": "4",
  "productions": {
    "toutType": {
      "prodNonENR": "1300",
      "enrElectrique": "550",
      "geothermie": "240",
      "cogeneration": "100",
      "photovoltaique": "90",
      "enrExportee": "280",
      "total": "2280"
    },
    "electrique": {
      "prodNonENR": "600",
      "enrElectrique": "550",
      "geothermie": "0",
      "cogeneration": "50",
      "photovoltaique": "90",
      "enrExportee": "180",
      "total": "1470"
    },
    "thermique": {
      "prodNonENR": "700",
      "enrElectrique": "0",
      "geothermie": "240",
      "cogeneration": "50",
      "photovoltaique": "0",
      "enrExportee": "100",
      "total": "1090"
    }
  },
  "consommations": {
    "toutType": {
      "residences": "75",
      "espacesPublics": "76",
      "commerces": "110",
      "cinema": "185",
      "bureaux": "1454",
      "autres": "100",
      "total": "2000"
    },
    "electrique": {
      "residences": "50",
      "espacesPublics": "50",
      "commerces": "90",
      "cinema": "150",
      "bureaux": "1054",
      "autres": "100",
      "total": "1494"
    },
    "thermique": {
      "residences": "25",
      "espacesPublics": "26",
      "commerces": "20",
      "cinema": "35",
      "bureaux": "400",
      "autres": "506"
    }
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.

Les valeurs champs "total" ou "enrExportee" devraient être dérivables du restes des valeurs (cf. [instantMix](#instantmixmois)). Pour autant, le frontend ne réalise pas ces calculs, le backend fournit directement les valeurs.

## bilanMixAnnee

`bilanMixAnnee` décrit le mix énergétique aggrégé sur une année pour le projet. Il fournit les énergies observées intégrées sur un an pour les différents types de production et les différents usages de consommations. Les valeurs de ces énergies sont fournies par "type": Tout type, Electrique ou Thermique. Cette ressource est utilisée :

- pour l'onglet _Mix Energetique > Bilan_

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2018",
  "productions": {
    "toutType": {
      "prodNonENR": "1300",
      "enrElectrique": "550",
      "geothermie": "240",
      "cogeneration": "100",
      "photovoltaique": "90",
      "enrExportee": "280",
      "total": "2280"
    },
    "electrique": {
      "prodNonENR": "600",
      "enrElectrique": "550",
      "geothermie": "0",
      "cogeneration": "50",
      "photovoltaique": "90",
      "enrExportee": "180",
      "total": "1470"
    },
    "thermique": {
      "prodNonENR": "700",
      "enrElectrique": "0",
      "geothermie": "240",
      "cogeneration": "50",
      "photovoltaique": "0",
      "enrExportee": "100",
      "total": "1090"
    }
  },
  "consommations": {
    "toutType": {
      "residences": "75",
      "espacesPublics": "76",
      "commerces": "110",
      "cinema": "185",
      "bureaux": "1454",
      "autres": "100",
      "total": "2000"
    },
    "electrique": {
      "residences": "50",
      "espacesPublics": "50",
      "commerces": "90",
      "cinema": "150",
      "bureaux": "1054",
      "autres": "100",
      "total": "1494"
    },
    "thermique": {
      "residences": "25",
      "espacesPublics": "26",
      "commerces": "20",
      "cinema": "35",
      "bureaux": "400",
      "autres": "506"
    }
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.

Les valeurs champs "total" ou "enrExportee" devraient être dérivables du restes des valeurs (cf. [instantMix](#instantmixmois)). Pour autant, le frontend ne réalise pas ces calculs, le backend fournit directement les valeurs.
