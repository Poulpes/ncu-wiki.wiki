Nous proposons de manipuler les ressources suivantes:

- [suiviMois](#suiviMois)
- [suiviAnnee](#suiviAnnee)

### suiviMois

`suiviMois` décrit les informations de suivi des objectifs par mois en termes d'ENR par quartier, ENR par réseau de chaleur, de production d'énergie et de consommation d'énergie. Cette ressource est utilisée:

- dans la carte de suivi des objectifs mensuels de l'onglet Tableau de Bord
- dans les cartes de suivi des objectifs mensuels des 4 onglets de Suivi des Objectifs (Taux ENR quartier, Taux énergie réseau de chaleur, Production par lot, Consommation par lot)
- pour les barres des graphiques en vue Mois des onglets Taux ENR quartier et Taux énergie réseau de chaleur

La structure attendue pour cette ressource est la suivante:

```
{
  "annee": "2017",
  "mois": "4",
  "objectif": "70",
  "enrQuartier": {
    "taux": {"reel": "32", "cible": "34"},
    "ecarts": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "enrReseau": {
    "taux": {"reel": "32", "cible": "34"},
    "ecarts": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "conso": {
    "net": {"reel": "239", "cible": "1367"},
    "ecarts": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "prod": {
    "net": {"reel": "239", "cible": "1367"},
    "ecarts": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "factureLogement": { "reel": "42", "cible": "45" },
  "factureCommerceM2": { "reel": "13", "cible": "15" },
  "factureBureauM2": { "reel": "5", "cible": "5" },
  "picElectrique": { "value": "146", "date": "2017-05-11T09:00:00.000Z"}
  "picThermique": { "value": "266", "date": "2017-05-11T09:00:00.000Z"}
  "tauxOccupation": "85-90%",
}
```

Lorsque des données sont indisponibles ou incomplètes, toutes les clés sont retrounées et des valeurs "null" sont affectées aux données indisponibles ou incomplètes. Par exemple:

```
{
  "annee": "2017",
  "mois": "4",
  "objectif": "70",
  "enrQuartier": {
    "taux": {"reel": "null", "cible": "34"},
    "ecarts": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "enrReseau": {
    "taux": {"reel": "32", "cible": "34"},
    "ecarts": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "conso": {
    "net": {"reel": "239", "cible": "null"},
    "ecarts": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "prod": {
    "net": {"reel": "null", "cible": "null"},
    "ecarts": { "meteo": "1", "occupation": "0", "performance": "1" }
  },
  "factureLogement": { "reel": "42", "cible": "45" },
  "factureCommerceM2": { "reel": "13", "cible": "15" },
  "factureBureauM2": { "reel": "5", "cible": "5" },
  "picElectrique": { "value": "146", "date": "2017-05-11T09:00:00.000Z"}
  "picThermique": { "value": "266", "date": "2017-05-11T09:00:00.000Z"}
  "tauxOccupation": "85-90%",
}
```

### suiviAnnee

`suiviAnnee` décrit les infos de suivi par année en termes d'ENR par quartier, ENR par réseau de chaleur, de production d'énergie et de consommation d'énergie:
```
{
  annee: 2017, // Integer
  objectif: 70, // Integer [0..100]
  arbreSauves: 15.4, // Réel positif
  tauxCO2: -6, // Reel
  economieLogement: 54,
  enrQuartier: {
    taux: {reel: 32, cible: 34}, // Entiers compris entre [0..100],
    rt2012: {reel: 32, cible: 34}, // Entiers compris entre [0..100] même chose que le taux ?,
    prod: { reel: 660, cible: 657 }, // Entiers positifs
    ecarts: { meteo: 1, occupation: 0, performance: 1 } // Entiers relatifs
  },
  enrReseau: {
    taux: {reel: 32, cible: 34}, // Entiers compris entre [0..100],
    rt2012: {reel: 32, cible: 34}, // Entiers compris entre [0..100] même chose que le taux ?,
    prod: { reel: 660, cible: 657 }, // Entiers positifs
    ecarts: { meteo: 1, occupation: 0, performance: 1 } // Entiers relatifs
  },
  conso: {
    toutUsage: {reel: 239, cible: 1367}, // Entiers positifs
    parUsage: {
      eclairage: {reel: 239, cible: 1367}, // Entiers positifs
      auxiliaire: {reel: 139, cible: 1357}, // Entiers positifs
      eauChaude: {reel: 139, cible: 1357}, // Entiers positifs
      chauffage: {reel: 139, cible: 1357}, // Entiers positifs
      refroidissement: {reel: 139, cible: 1357}, // Entiers positifs
      usage_spec: {reel: 139, cible: 1357} // Entiers positifs
    }
  },
  prod: { reel: 660, cible: 657 }, //Entiers positifs
  factureLogement: { reel: 42, cible: 45 }, // Entiers positifs
  factureCommerceM2: { reel: 13, cible: 15 }, // Entiers positifs
  factureBureauM2: { reel: 5, cible: 5 }, // Entiers positifs
  picElectrique: { value: 146, date: "2017-05-11T09:00:00.000Z"},// Entier positif et DateTime
  picThermique: { value: 266, date: "2017-05-11T09:00:00.000Z"},// Entier positif et DateTime
  tauxOccupation: '85-90%', // String
}
```

**La data incomplète est présentée sous forme `null` et non pas comme une absence de data**. (cf. [enrQuartierMois](#enrquartiermois)).

### consoMois

`consoMois` décrit les infos de consommation par lot et par usage. En fait non, il faudrait mettre en clé principale les lots ! Et ventilés par usage 'en dessous'
```
{
  annee: 2017, // Integer
  mois: 4, // Integer, mois indexé à partir de 1
  conso: {
    toutUsage: {
      toutLot: {reel: 239, cible: 1367, reel_n_1: 22},
      parLot: [
       {label: '3 log', reel: 23, cible: 34, ecart: {meteo: 12, occupation: 5, performance: 6}},
       {label: '3 Com', reel: 23, cible: 34, ecart: {meteo: 12, occupation: 5, performance: 6}},
       {label: '4 Bur', reel: 23, cible: 34, ecart: {meteo: 12, occupation: 5, performance: 6}},
       etc
      ]
    },
    parUsage: {
      eclairage: {
        toutLot: {reel: 239, cible: 1367, reel_n_1: 22},
        parLot: [
         {label: '3 log', reel: 23, cible: 34, ecart: {meteo: 12, occupation: 5, performance: 6}},
         {label: '3 Com', reel: 23, cible: 34, ecart: {meteo: 12, occupation: 5, performance: 6}},
         {label: '4 Bur', reel: 23, cible: 34, ecart: {meteo: 12, occupation: 5, performance: 6}},
         etc
        ]
      },
      eclairage: {
        toutLot: {reel: 239, cible: 1367, reel_n_1: 22},
        parLot: [
         {label: '3 log', reel: 23, cible: 34, ecart: {meteo: 12, occupation: 5, performance: 6}},
         {label: '3 Com', reel: 23, cible: 34, ecart: {meteo: 12, occupation: 5, performance: 6}},
         {label: '4 Bur', reel: 23, cible: 34, ecart: {meteo: 12, occupation: 5, performance: 6}},
         etc
        ]
      },
    }
  },
  prod: { reel: 660, cible: 657 }, //Entiers positifs
  factureLogement: { reel: 42, cible: 45 }, // Entiers positifs
  factureCommerceM2: { reel: 13, cible: 15 }, // Entiers positifs
  factureBureauM2: { reel: 5, cible: 5 }, // Entiers positifs
  picElectrique: { value: 146, date: "2017-05-11T09:00:00.000Z"},// Entier positif et DateTime
  picThermique: { value: 266, date: "2017-05-11T09:00:00.000Z"},// Entier positif et DateTime
  tauxOccupation: '85-90%', // String
}
```

**La data incomplète est présentée sous forme `null` et non pas comme une absence de data**. (cf. [enrQuartierMois](#enrquartiermois)).
