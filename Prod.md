## prodLotMois

`prodLotMois` décrit les informations de production mensuelle d'un lot par type de production. Cette ressource est utilisée:

- dans la carte de détail de production d'un lot de l'onglet _Production par lot_ en vue mois
- pour les barres des graphiques en vue Mois de l'onglet _Production par lot_

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2017",
  "mois": "4",
  "lot": "3 Log",
  "numeroLot": "3",
  "categorie": "Logement",
  "toutType": {
    "net": { "reel": "984", "cible": "1026" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "electrique": {
    "net": { "reel": "480", "cible": "500" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "thermique": {
    "net": { "reel": "504", "cible": "526" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.

Pour chaque type d'énergie (`toutType`, `electrique`, `thermique`), le backend renvoie un tableau des facteurs d'écarts. Un facteur d'écart est répésenté par une clé et une valeur. Par exemple: `"meteo": "1"`. Le backend pourra renvoyer différents facteurs d'écart types par type d'énergie. En revanche, pour un mois donné et un type d'énergie donné (exemple: "thermique"), tous les lots disposeront des mêmes facteurs d'écarts.

## prodLotAnnee

`prodLotAnnee` décrit les informations de consommation annuelle d'un lot par usage. Elle est "identique" à la ressource `prodLotMois` mais les données sont aggrégées sur l'année. Cette ressource est utilisée:

- dans la carte de détail de consommation d'un lot de l'onglet _Production par lot_ en vue Année
- pour les barres des graphiques en vue Année de l'onglet _Production par lot_

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2017",
  "lot": "3 Log",
  "numeroLot": "3",
  "categorie": "Logement",
  "toutType": {
    "net": { "reel": "984", "cible": "1026" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "electrique": {
    "net": { "reel": "480", "cible": "500" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "thermique": {
    "net": { "reel": "504", "cible": "526" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.

Pour chaque type d'énergie (`toutType`, `electrique`, `thermique`), le backend renvoie un tableau des facteurs d'écarts. Un facteur d'écart est répésenté par une clé et une valeur. Par exemple: `"meteo": "1"`. Le backend pourra renvoyer différents facteurs d'écart types par type d'énergie. En revanche, pour une année donnée et un type d'énergie donné (exemple: "thermique"), tous les lots disposeront des mêmes facteurs d'écarts.


