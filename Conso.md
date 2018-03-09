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
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "eclairage": {
    "net": { "reel": "4", "cible": "6" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "auxiliaire": {
    "net": { "reel": "40", "cible": "10" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "eauChaudeSanitaire": {
    "net": { "reel": "400", "cible": "450" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "chauffage": {
    "net": { "reel": "400", "cible": "450" },
    "ecarts": [{"key": "autre", "value": "2" }]
  },
  "refroidissement": {
    "net": { "reel": "40", "cible": "10" },
    "ecarts": [{"key": "autre", "value": "2" }]
  },
  "usageSpecifique": {
    "net": { "reel": "100", "cible": "100" },
    "ecarts": [{"key": "facteurX", "value": "2" }]
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.

La figure suivante illustre le mapping de la ressource consoLotMois sur l'onglet _Consommation par lot_.

[[/images/consoLotMois_mapping_conso.png]]

Pour chaque usage (`toutUsage`, `eclairage`, `auxiliaire`, `etc.`), le backend renvoie un tableau des facteurs d'écarts. Un facteur d'écart est répésenté par une clé et une valeur. Par exemple: `"meteo": "1"`. Le backend pourra renvoyer différents facteurs d'écart types par usage. En revanche, pour un mois donné et un type d'usage donné (exemple: "eauChaudeSanitaire"), tous les lots disposeront des mêmes facteurs d'écarts.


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
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "eclairage": {
    "net": { "reel": "4", "cible": "6" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "auxiliaire": {
    "net": { "reel": "40", "cible": "10" },
    "ecarts": [{"key": "facteurX", "value": "2" }]
  },
  "eauChaudeSanitaire": {
    "net": { "reel": "400", "cible": "450" },
    "ecarts": [{"key": "facteurX", "value": "2" }]
  },
  "chauffage": {
    "net": { "reel": "400", "cible": "450" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "refroidissement": {
    "net": { "reel": "40", "cible": "10" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "usageSpecifique": {
    "net": { "reel": "100", "cible": "100" },
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  }
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.

Pour chaque usage (`toutUsage`, `eclairage`, `auxiliaire`, `etc.`), le backend renvoie un tableau des facteurs d'écarts. Un facteur d'écart est répésenté par une clé et une valeur. Par exemple: `"meteo": "1"`. Le backend pourra renvoyer différents facteurs d'écart types par usage. En revanche, pour une année donnée et un type d'usage donné (exemple: "eauChaudeSanitaire"), tous les lots disposeront des mêmes facteurs d'écarts.

