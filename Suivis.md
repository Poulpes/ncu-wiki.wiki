## suiviMois

`suiviMois` décrit les informations de suivi des objectifs par mois en termes d'ENR par quartier, ENR par réseau de chaleur, de production d'énergie et de consommation d'énergie. Cette ressource est utilisée:

- dans la carte de suivi des objectifs mensuels de l'onglet _Tableau de Bord_
- dans les cartes de suivi des objectifs mensuels des 4 onglets de _Suivi des Objectifs_ (_Taux ENR quartier_, _Taux énergie réseau de chaleur_, _Production par lot_, _Consommation par lot_)
- pour les barres des graphiques en vue Mois des onglets _Taux ENR quartier_ et _Taux énergie réseau de chaleur_

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2017",
  "mois": "4",
  "objectif": "70",
  "enrQuartier": {
    "taux": {"reel": "32", "cible": "34"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "enrReseau": {
    "taux": {"reel": "32", "cible": "34"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "conso": {
    "net": {"reel": "239", "cible": "1367"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "prod": {
    "net": {"reel": "239", "cible": "1367"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "factureLogement": { "reel": "42", "cible": "45" },
  "factureCommerceM2": { "reel": "13", "cible": "15" },
  "factureBureauM2": { "reel": "5", "cible": "5" },
  "picElectrique": { "value": "146", "date": "2017-05-11T09:00:00.000Z"},
  "picThermique": { "value": "266", "date": "2017-05-11T09:00:00.000Z"},
  "tauxOccupation": "85"
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes. Par exemple:

```
{
  "annee": "2017",
  "mois": "4",
  "objectif": "70",
  "enrQuartier": {
    "taux": {"reel": "-", "cible": "34"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "enrReseau": {
    "taux": {"reel": "32", "cible": "34"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "conso": {
    "net": {"reel": "239", "cible": "-"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "prod": {
    "net": {"reel": "-", "cible": "-"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "factureLogement": { "reel": "42", "cible": "45" },
  "factureCommerceM2": { "reel": "13", "cible": "15" },
  "factureBureauM2": { "reel": "5", "cible": "5" },
  "picElectrique": { "value": "146", "date": "2017-05-11T09:00:00.000Z"},
  "picThermique": { "value": "266", "date": "2017-05-11T09:00:00.000Z"},
  "tauxOccupation": "85"
}
```

**Cette remarque s'applique notamment aux ressource dans le future.** Par exemple, en février 2018, les données réelles de suivis pour le mois de Juin 2020 ne sont pas encore disponibles mais les données cibles, elles, le sont. La ressource suiviMois pour Juin 2020 sera donc retournée telle que décrite ci-dessous:

```
{
  "annee": "2020",
  "mois": "6",
  "objectif": "70",
  "enrQuartier": {
    "taux": {"reel": "-", "cible": "34"},
    "ecarts": { "meteo": "-", "occupation": "-", "performance": "-" }
  },
  "enrReseau": {
    "taux": {"reel": "-", "cible": "34"},
    "ecarts": { "meteo": "-", "occupation": "-", "performance": "-" }
  },
  "conso": {
    "net": {"reel": "-", "cible": "45"},
    "ecarts": { "meteo": "-", "occupation": "-", "performance": "-" }
  },
  "prod": {
    "net": {"reel": "-", "cible": "23"},
    "ecarts": { "meteo": "-", "occupation": "-", "performance": "-" }
  },
  "factureLogement": { "reel": "-", "cible": "45" },
  "factureCommerceM2": { "reel": "-", "cible": "15" },
  "factureBureauM2": { "reel": "-", "cible": "5" },
  "picElectrique": { "value": "-", "date": "-"},
  "picThermique": { "value": "-", "date": "-"},
  "tauxOccupation": "-"
}
```



Les figures suivantes illustrent le mapping de la ressource suiviMois sur les onglets _Tableau de bord_, _Consommation par lot_ et _Taux ENR Quartier_.

[[/images/suiviMois_mapping_dashboard.png]]
[[/images/suiviMois_mapping_conso.png]]
[[/images/suiviMois_mapping_enr.png]]



## suiviAnnee

De façon analogue, à `suiviMois`, `suiviAnnee` décrit les informations de suivi des objectifs annuels en termes d'ENR par quartier, ENR par réseau de chaleur, de production d'énergie et de consommation d'énergie. Cette ressource est utilisée:

- dans la carte de suivi des objectifs annuels de l'onglet _Tableau de Bord_
- dans les cartes de suivi des objectifs annuels des 4 onglets de _Suivi des Objectifs_ (_Taux ENR quartier_, _Taux énergie réseau de chaleur_, _Production par lot_, _Consommation par lot_)
- pour les barres des graphiques en vue Annee des onglets _Taux ENR quartier_ et _Taux énergie réseau de chaleur_

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2017",
  "objectif": "70",
  "arbreSauves": "15.4"
  "emissionCO2Evitee": "-6"
  "economieLogement": "54",
  "enrQuartier": {
    "taux": {"reel": "32", "cible": "34"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "enrReseau": {
    "taux": {"reel": "32", "cible": "34"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "conso": {
    "net": {"reel": "239", "cible": "1367"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "prod": {
    "net": {"reel": "239", "cible": "1367"},
    "ecarts": [{ "key": "meteo", "value": "1"}, {"key": occupation", "value": "0"}, {"key": "performance", "value": "1" }]
  },
  "factureLogement": { "reel": "42", "cible": "45" },
  "factureCommerceM2": { "reel": "13", "cible": "15" },
  "factureBureauM2": { "reel": "5", "cible": "5" },
  "picElectrique": { "value": "146", "date": "2017-05-11T09:00:00.000Z"},
  "picThermique": { "value": "266", "date": "2017-05-11T09:00:00.000Z"},
  "tauxOccupation": "85"
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retournées et des valeurs "-" sont affectées aux données indisponibles ou incomplètes.
