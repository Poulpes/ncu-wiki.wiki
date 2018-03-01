#Ressources Conso

## consoLotMois

`consoLotMois` décrit les informations de consommation mensuelle d'un lot par usage. Cette ressource est utilisée:

- dans la carte de détail de consommation d'un lot de l'onglet _Consommation par lot_ en vue mois
- pour les barres des graphiques en vue Mois de l'onglet _Consommation par lot_

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2017",
  "mois": "4",
  "lot": "3 Log",
  "numeroLot": "3",
  "categorie": "Logement",
  "toutUsage": {
    "net": { "reel": "984", "cible": "1026" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "eclairage": {
    "net": { "reel": "4", "cible": "6" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "auxiliaire": {
    "net": { "reel": "40", "cible": "10" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "eauChaudeSanitaire": {
    "net": { "reel": "400", "cible": "450" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "chauffage": {
    "net": { "reel": "400", "cible": "450" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "refroidissement": {
    "net": { "reel": "40", "cible": "10" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "usageSpecifique": {
    "net": { "reel": "100", "cible": "100" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "null" sont affectées aux données indisponibles ou incomplètes.

La figure suivante illustre le mapping de la ressource consoLotMois sur l'onglet _Consommation par lot_.

[[/images/consoLotMois_mapping_conso.png]]


## consoLotAnnee

`consoLotAnnee` décrit les informations de consommation annuelle d'un lot par usage. Elle est "identique" à la ressource `consoLotMois` mais les données sont aggrégées sur l'année. Cette ressource est utilisée:

- dans la carte de détail de consommation d'un lot de l'onglet _Consommation par lot_ en vue Année
- pour les barres des graphiques en vue Année de l'onglet _Consommation par lot_

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2017",
  "lot": "3 Log",
  "numeroLot": "3",
  "categorie": "Logement",
  "toutUsage": {
    "net": { "reel": "984", "cible": "1026" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "eclairage": {
    "net": { "reel": "4", "cible": "6" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "auxiliaire": {
    "net": { "reel": "40", "cible": "10" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "eauChaudeSanitaire": {
    "net": { "reel": "400", "cible": "450" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "chauffage": {
    "net": { "reel": "400", "cible": "450" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "refroidissement": {
    "net": { "reel": "40", "cible": "10" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "usageSpecifique": {
    "net": { "reel": "100", "cible": "100" },
    "ecart": { "meteo": "1", "occupation": "0", "performance": "1" }
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "null" sont affectées aux données indisponibles ou incomplètes.

