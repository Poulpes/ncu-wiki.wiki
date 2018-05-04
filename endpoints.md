# Endpoints

Les différents endpoints sont listés et détaillés ci-dessous. Ils permettent d'accéder aux ressources suivantes:

- [suiviMois](suivis#suivimois)
- [suiviAnnee](suivis#suiviannee)
- [consoLotMois](Conso#consolotmois)
- [consoLotAnnee](Conso#consolotannee)
- [prodLotMois](Prod#prodlotmois)
- [prodLotAnnee](Prod#prodlotannee)
- [instantMesure](Mix#instantmesure)
- [instantMix](Mix#instantmix)
- [bilanMixMois](Mix#bilanmixmois)
- [bilanMixAnnee](Mix#bilanmixannee)


## Liste des enpoints utilisés


| Endpoint | Description |
| -------- | ----------- |
| [`base_url/auth/login`](#base_urlauthlogin) | Envoi du `username` et `password` pour la connexion à l'app. |
| [`base_url/suiviMois`](#base_urlsuivimois) | Retourne une ressource `suiviMois` pour un mois spécifié via les `params` |
| [`base_url/suiviMois/annee`](#base_urlsuivimoisannee) | Retourne les ressources `suiviMois` d'une année spécifiée via les `params` |
| [`base_url/suiviAnnee`](#base_urlsuiviannee) | Retourne une ressource `suiviAnnee` pour une année spécifiée via les `params` |
| [`base_url/suiviAnnees`](#base_urlsuiviannees) | Retourne les ressources `suiviAnnee` pour les années de 2018 à 2018 |
| [`base_url/consoLotMois`](#base_urlconsolotmois) | Retourne les ressources `consoLotMois` de tous les lots du projet pour un mois spécifié via les `params` |
| [`base_url/consoLotAnnee`](#base_urlconsolotannee) | Retourne les ressources `consoLotAnnee` de tous les lots du projet pour une année spécifiée via les `params` |
| [`base_url/prodLotMois`](#base_urlprodlotmois) | Retourne les ressources `prodLotMois` de tous les lots du projet pour un mois spécifié via les `params` |
| [`base_url/prodLotAnnee`](#base_urlprodlotannee) | Retourne les ressources `prodLotAnnee` de tous les lots du projet pour une année spécifiée via les `params` |
| [`base_url/instantMesure`](#base_urlinstantmesure) | Retourne les ressources `instantMesure` pour toutes les minutes d'un jour spécifié via les `params` |
| [`base_url/instantMix`](#base_urlinstantmix) | Retourne la dernière ressource `instantMix` disponible en backend ou les dernières ressources disponibles depuis une minute spécifiée via les `params` |
| [`base_url/bilanMixMois`](#base_urlbilanmixmois) | Retourne la ressource `bilanMixMois` pour le mois spécifié via les `params` |
| [`base_url/bilanMixAnnee`](#base_urlbilanmixannee) | Retourne la ressource `bilanMixAnnee` pour l'année spécifiée via les `params` |


## base_url/auth/login

|  |  |
| --- | --- |
| **Endpoint** | `base_url/auth/login` |
| **Authorization** | NO |
| **Method** | `POST` |
| **Body** | ```{ 'username': 'thomas', 'password': '123456' }``` |
| **Description** | Envoi du `username` et `password` pour la connexion à l'app. |

**Exemple de réponse**

```
{
  "user": {
    "firstName": "poulpe",
    "lastName": "ncu",
    "username": "ncu",
    "apiKey": "MDA0***MDBm",
  },
  "config": {
    "objectif": "70",
    "firstDate": "2018-05-11T09:00:00.000Z",
    "contacts": "http://www.poulpe.co"
  }
}
```

**Notes**

- La clé `user` retournée correspond aux infos de l'utilisateur. Elle contient une clé `apiKey` qui sera utilisé comme `apiKey` de tous les autres calls aux backend. Voir [Authentification](authentification)
- la clé `conig` permet de récupérer des paramètres globaux pour l'application.
  - `objectif` correspond à l'objectif d'ENR global du projet.
  - `firstDate` renvoie la première date disponible. C'est à dire la plus ancienne date pour laquelle le backend dispose de valeurs. Pour les dates antérieures à cette date, il ne sert à rien de requêter le backend. De la même manière, l'app de front ne propose pas de "naviguer" au dela de cette date.
  - `contacts` renvoie l'url du fichier de contacts.


## base_url/suiviMois

|  |  |
| --- | --- |
| **Endpoint** | `base_url/suiviMois` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `mois` (REQUIRED) : Numéro du mois demandé. _Les mois démarrent à 1 (Janvier)_<br>`annee` (REQUIRED) : Annee du mois demandé.<br>Exemple: `?annee=2019&mois=4` |
| **Description** | Retourne une ressource [`suiviMois`](suivis#suivimois) pour un mois spécifié via les `params` |

**Exemple de réponse**

- Request: `base_url/suiviMois?annee=2019&mois=4`

- Response: Le backend répond avec la ressource suiviMois correspondant au mois d'avril 2019. Par exemple:

```
{
  "annee": "2019",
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


## base_url/suiviMois/annee

|  |  |
| --- | --- |
| **Endpoint** | `base_url/suiviMois/annee` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `annee` (REQUIRED) : Annee demandée.<br>Exemple: `?annee=2017` |
| **Description** | Retourne les ressources [`suiviMois`](suivis#suivimois) d'une année spécifiée via les `params` |

**Exemple de réponse**

- Request: `base_url/suiviMois/annee?annee=2019`

- Response: Le backend répond avec les ressources suiviMois de chaque mois de l'année 2019.

```
{
  "annee": "2017",
  "suiviMois": [
    suiviMois(Janvier2019),
    suiviMois(Février2019),
    suiviMois(Mars2019),
    suiviMois(Avril2019),
    suiviMois(Mai2019),
    suiviMois(Juin2019),
    suiviMois(Juillet2019),
    suiviMois(Août2019),
    suiviMois(Septembre2019),
    suiviMois(Octobre2019),
    suiviMois(Novembre2019),
    suiviMois(Décembre2019)
  ]
}
```

**Notes**

Lorsque l'année est en cours, tous les mois n'ont pas été calculés mais les données cibles, elles, sont disponibles et sont à afficher sur les graphiques. Le backend répond donc bien avec les ressources suiviMois de ces mois futures. Par exemple en février 2019 une requête `base_url/suiviMois/annee?annee=2019` renvoie les ressources `suiviMois` de Janvier à Décembre 2019. La ressource `suiviMois` de Juin 2019 prend la forme suivante:

```
{
  "annee": "2019",
  "mois": "6",
  "objectif": "70",
  "enrQuartier": {
    "taux": {"reel": "-", "cible": "34"},
    "ecarts": []
  },
  "enrReseau": {
    "taux": {"reel": "-", "cible": "34"},
    "ecarts": []
  },
  "conso": {
    "net": {"reel": "-", "cible": "1367"},
    "ecarts": []
  },
  "prod": {
    "net": {"reel": "-", "cible": "1367"},
    "ecarts": []
  },
  "factureLogement": { "reel": "-", "cible": "45" },
  "factureCommerceM2": { "reel": "-", "cible": "15" },
  "factureBureauM2": { "reel": "-", "cible": "5" },
  "picElectrique": { "value": "-", "date": "-"},
  "picThermique": { "value": "-", "date": "-"},
  "tauxOccupation": "-"
}
```

Lorsque l'année correspond à l'année de la `firstDate`, certains mois ne sont effectivement pas disponibles. Par exemple, si les premmières collectes de données démarrent le 12 avril 2018  (`firstDate = "2018-04-12T09:00:00.000Z"`), le premier mois disponible sera Mai 2018. La requête `base_url/suiviMois/annee?annee=2018` renvoie alors toutes les ressources `suiviMois` de Mai 2018 à Décembre 2018.


## base_url/suiviAnnee

|  |  |
| --- | --- |
| **Endpoint** | `base_url/suiviAnnee` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `annee` (REQUIRED) : Année demandée.<br>Exemple: `?annee=2017` |
| **Description** | Retourne une ressource [`suiviAnnee`](suivis#suiviannee) pour une année spécifiée via les `params` |

**Exemple de réponse**

- Request: `base_url/suiviAnnee?annee=2019`

- Response: Le backend répond avec la ressource suiviAnnee correspondant à l'année 2019. Par exemple:

```
{
  "annee": "2019",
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


## base_url/suiviAnnees

|  |  |
| --- | --- |
| **Endpoint** | `base_url/suiviAnnees` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Description** | Retourne les ressources [`suiviAnnee`](suivis#suiviannee) pour les années de 2018 à 2018 |

**Exemple**

- Request: `base_url/suiviAnnees`

- Response: Le backend répond avec les ressources suiviAnnee de 2018 à 2028.

```
{
  "suiviAnnees": [
    suiviAnnee(2018),
    suiviAnnee(2019),
    suiviAnnee(2020),
    suiviAnnee(2021),
    suiviAnnee(2022),
    suiviAnnee(2023),
    suiviAnnee(2024),
    suiviAnnee(2025),
    suiviAnnee(2026),
    suiviAnnee(2027),
    suiviAnnee(2028)
  ]
}
```

**Notes**

En fonction de la date de requête, toutes les années n'auront pas été calculés mais les données cibles, elles, sont disponibles et sont à afficher sur les graphiques. Le backend répond donc bien avec les ressources suiviAnnee de ces années futures. Par exemple en février 2019 une requête `base_url/suiviAnnees` renvoie bien toutes les ressources `suiviAnnee` de 2018 à 2028. La ressource `suiviAnnee` de 2020 prend la forme suivante:

```
{
  "annee": "2020",
  "objectif": "70",
  "arbreSauves": "-"
  "emissionCO2Evitee": "-"
  "economieLogement": "-",
  "enrQuartier": {
    "taux": {"reel": "-", "cible": "34"},
    "ecarts": []
  },
  "enrReseau": {
    "taux": {"reel": "-", "cible": "34"},
    "ecarts": []
  },
  "conso": {
    "net": {"reel": "-", "cible": "1367"},
    "ecarts": []
  },
  "prod": {
    "net": {"reel": "-", "cible": "1367"},
    "ecarts": []
  },
  "factureLogement": { "reel": "-", "cible": "45" },
  "factureCommerceM2": { "reel": "-", "cible": "15" },
  "factureBureauM2": { "reel": "-", "cible": "5" },
  "picElectrique": { "value": "-", "date": "-"},
  "picThermique": { "value": "-", "date": "-"},
  "tauxOccupation": "-"
}
```

## base_url/consoLotMois

|  |  |
| --- | --- |
| **Endpoint** | `base_url/consoLotMois` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `mois` (REQUIRED) : Numéro du mois demandé. _Les mois démarrent à 1 (Janvier)_<br>`annee` (REQUIRED) : Annee du mois demandé.<br>Exemple: `?annee=2019&mois=4` |
| **Description** | Retourne les ressources [`consoLotMois`](conso#consolotmois) de tous les lots du projet pour un mois spécifié via les `params` |

**Exemple de réponse**

- Request: `base_url/consoLotMois?annee=2019&mois=4`

- Response: Le backend répond avec les ressources `consoLotMois` de chaque lot du projet pour le mois d'avril de l'année 2019.

```
{
  "annee": "2019",
  "mois": "4"
  "consoLotMois": [
    consoLotMois(lot 1, Avril2019),
    consoLotMois(lot 2, Avril2019),
    consoLotMois(lot 3, Avril2019),
    consoLotMois(lot 4, Avril2019),
    consoLotMois(lot 5, Avril2019),
    consoLotMois(lot 6, Avril2019),
    consoLotMois(lot 7, Avril2019),
    consoLotMois(lot 8, Avril2019),
    consoLotMois(lot 9, Avril2019),
    consoLotMois(lot 10, Avril2019),
    consoLotMois(lot 11, Avril2019),
    consoLotMois(lot 12, Avril2019),
    consoLotMois(lot 13, Avril2019),
    consoLotMois(lot 14, Avril2019),
    consoLotMois(lot 15, Avril2019)
  ]
}
```

## base_url/consoLotAnnee

|  |  |
| --- | --- |
| **Endpoint** | `base_url/consoLotAnnee` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `annee` (REQUIRED) : Année demandée.<br>Exemple: `?annee=2019` |
| **Description** | Retourne les ressources [`consoLotAnnee`](conso#consolotannee) de tous les lots du projet pour une année spécifiée via les `params` |

**Exemple de réponse**

- Request: `base_url/consoLotAnnee?annee=2019`

- Response: Le backend répond avec les ressources `consoLotAnnee` de chaque lot du projet pour l'année 2019.

```
{
  "annee": "2019",
  "consoLotAnnee": [
    consoLotAnnee(lot 1, 2019),
    consoLotAnnee(lot 2, 2019),
    consoLotAnnee(lot 3, 2019),
    consoLotAnnee(lot 4, 2019),
    consoLotAnnee(lot 5, 2019),
    consoLotAnnee(lot 6, 2019),
    consoLotAnnee(lot 7, 2019),
    consoLotAnnee(lot 8, 2019),
    consoLotAnnee(lot 9, 2019),
    consoLotAnnee(lot 10, 2019),
    consoLotAnnee(lot 11, 2019),
    consoLotAnnee(lot 12, 2019),
    consoLotAnnee(lot 13, 2019),
    consoLotAnnee(lot 14, 2019),
    consoLotAnnee(lot 15, 2019)
  ]
}
```


## base_url/prodLotMois

|  |  |
| --- | --- |
| **Endpoint** | `base_url/prodLotMois` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `mois` (REQUIRED) : Numéro du mois demandé. _Les mois démarrent à 1 (Janvier)_<br>`annee` (REQUIRED) : Annee du mois demandé.<br>Exemple: `?annee=2019&mois=4` |
| **Description** | Retourne les ressources [`prodLotMois`](prod#prodlotmois) de tous les lots du projet pour un mois spécifié via les `params` |

**Exemple de réponse**

- Request: `base_url/prodLotMois?annee=2019&mois=4`

- Response: Le backend répond avec les ressources `prodLotMois` de chaque lot du projet pour le mois d'avril de l'année 2019.

```
{
  "annee": "2019",
  "mois": "4"
  "prodLotMois": [
    prodLotMois(lot 1, Avril2019),
    prodLotMois(lot 2, Avril2019),
    prodLotMois(lot 3, Avril2019),
    prodLotMois(lot 4, Avril2019),
    prodLotMois(lot 5, Avril2019),
    prodLotMois(lot 6, Avril2019),
    prodLotMois(lot 7, Avril2019),
    prodLotMois(lot 8, Avril2019),
    prodLotMois(lot 9, Avril2019),
    prodLotMois(lot 10, Avril2019),
    prodLotMois(lot 11, Avril2019),
    prodLotMois(lot 12, Avril2019),
    prodLotMois(lot 13, Avril2019),
    prodLotMois(lot 14, Avril2019),
    prodLotMois(lot 15, Avril2019)
  ]
}
```


## base_url/prodLotAnnee

|  |  |
| --- | --- |
| **Endpoint** | `base_url/prodLotAnnee` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `annee` (REQUIRED) : Année demandée.<br>Exemple: `?annee=2019` |
| **Description** | Retourne les ressources [`prodLotAnnee`](prod#prodlotannee) de tous les lots du projet pour une année spécifiée via les `params` |

**Exemple de réponse**

- Request: `base_url/prodLotAnnee?annee=2019`

- Response: Le backend répond avec les ressources `prodLotAnnee` de chaque lot du projet pour l'année 2019.

```
{
  "annee": "2019",
  "prodLotAnnee": [
    prodLotAnnee(lot 1, 2019),
    prodLotAnnee(lot 2, 2019),
    prodLotAnnee(lot 3, 2019),
    prodLotAnnee(lot 4, 2019),
    prodLotAnnee(lot 5, 2019),
    prodLotAnnee(lot 6, 2019),
    prodLotAnnee(lot 7, 2019),
    prodLotAnnee(lot 8, 2019),
    prodLotAnnee(lot 9, 2019),
    prodLotAnnee(lot 10, 2019),
    prodLotAnnee(lot 11, 2019),
    prodLotAnnee(lot 12, 2019),
    prodLotAnnee(lot 13, 2019),
    prodLotAnnee(lot 14, 2019),
    prodLotAnnee(lot 15, 2019)
  ]
}
```

## base_url/instantMesure

|  |  |
| --- | --- |
| **Endpoint** | `base_url/instantMesure` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `jour` (REQUIRED) : Jour demandé au format 'YYYY-MM-DD'.<br>Exemple: `?jour=2018-03-28` |
| **Description** | Retourne les ressources [`instantMesure`](mix#instantmesure) pour toutes les minutes du jour spécifié via les `params` |

**Exemple de réponse**

- Request: `base_url/instantMesure?jour=2018-03-28`

- Response: Le backend répond avec les ressources `instantMesure` pour chaque minute de la journée du 28 Mars 2018, soit 24 * 60 = 1440 `instantMesure`, de 2018-03-28T00:00:00.000Z à 2018-03-28T23:59:00.000Z.

```
{
  "jour": "2018-03-28",
  "instantMesures": [
    instantMesure(2018-03-28T00:00:00.000Z),
    instantMesure(2018-03-28T00:01:00.000Z),
    instantMesure(2018-03-28T00:02:00.000Z),
    instantMesure(2018-03-28T00:03:00.000Z),
    instantMesure(2018-03-28T00:04:00.000Z),
    instantMesure(2018-03-28T00:05:00.000Z),
    instantMesure(2018-03-28T00:06:00.000Z),
    ...,
    instantMesure(2018-03-28T23:59:00.000Z)
  ]
}
```

Lorsque le jour demandé est le jour en cours (aujourd'hui !) ou un jour dans le futur, le backend répond bien avec toutes les "minutes" de la journée demandée (1440 minutes). Pour les minutes non encore disponibles (dans le future !), la valeur de puissace reelle ou la météo ne sont pas connues mais les valeurs de puissance cibles le sont.

Un exemple de réponse est fournie [ici](instant_mesures.json).

### Usage du endpoint `base_url/instantMesure`

Le endpoint `base_url/instantMesure` est utilisé de la manière suivante:

- pour charger le graphique de puissance energetique du quartier pour un jour donné dans le passé. Le backend répond alors avec tous les points de la courbe. Lorsque l'utilisateur "déplace" le curseur le long de la courbe et sélectionne ainsi un nouvel instant (minute) d'observation:
> - le graphique de puissance se met à jour sans besoin de requêtes supplémentaires
> - la partie "droite" de l'onglet, c'est à dire le "donut" du mix energetique est mis à jour en requêtant le backend sur le endpoint `base_url/instantMix` à la valeur de l'instant demandé: `base_url/instantMix?instant=instantRequired`

- pour charger le graphique de puissance energetique du quartier du jour en cours jusqu'au dernier instant disponible. Le backend répond alors avec tous les points de la courbe jusque au dernier instant calculé `lastMeasurePoint` (+/- l'instant présent). Une fois "chargé", les requêtes `base_url/instantMix?depuis=lastMeasurePoint` qui +/- partent toutes les minutes permettent:
> - de mettre à jour en temps réel le graphique de puissance
> - de mettre à jour en temps réel la partie "droite" de l'onglet, c'est à dire le "donut" du mix energetique


## base_url/instantMix

|  |  |
| --- | --- |
| **Endpoint** | `base_url/instantMix` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `depuis` (OPTIONAL) : "Minute" après laquelle les ressources sont demandées au format ISO 8601.<br>Exemple: `?depuis=2018-03-28T15:03:00.000Z`<br>`instant` (OPTIONAL) : "Minute" spécifiquement demandée au format ISO 8601.<br>Exemple: `?instant=2018-03-28T15:28:00.000Z` |
| **Description** | En fonction des `params` envoyés, retourne une ressource [`instantMix`](mix#instantmix) spécifique (`?instant=2018-03-28T15:28:00.000Z`), la dernière ressource instantMix disponible en backend ou les dernières ressources disponibles depuis la minute spécifiée via le params `depuis`. Ici, `la dernière` mesure disponible ou `les dernières` mesures disponibles sont à comprendre au sens de la ou les mesures disponibles les plus récentes. |

**Exemple de réponse avec paramètre `instant`**

- Request: `base_url/instantMix?instant=2018-03-28T15:28:00.000Z`

- Response: Le backend répond avec la ressource `instantMix` correspondant au point de mesure calculé à 15:28 le 28 Mars 2018 (UTC 0). La réponse attendue aura la forme suivante:

```
{
  "instantMix": [
    instantMix(2018-03-28T15:28:00.000Z)
  ]
}
```

**Exemple de réponse sans paramètre**

- Request: `base_url/instantMix`

- Response: Le backend répond avec la ressource `instantMix` la plus récente. Mettons que nous sommes le 7 avril 2018 à 8h10 (UTC 0) au moment où cette requête est effectuée, on peut s'attendre à ce que la dernière ressource `instantMix` disponible date de 8h09. La réponse attendue aurait dans ce cas là, la forme suivante:

```
{
  "instantMix": [
    instantMix(2018-04-07T08:09:00.000Z)
  ]
}
```

**Exemple de réponse avec paramètre `depuis`**

- Request: `base_url/instantMix?depuis=2018-04-07T08:09:00.000Z`

- Response: Le backend répond avec la ressource `instantMix` la plus récente. Mettons que nous sommes le 7 avril 2018 à 8h13 (UTC 0) au moment où cette requête est effectuée, on peut s'attendre à ce que les dernières ressources `instantMix` disponibles depuis 8h09 correspondent aux minutes 8h10, 8h11 et 8h12. La réponse attendue aurait dans ce cas là, la forme suivante:

```
{
  "instantMix": [
    instantMix(2018-04-07T08:10:00.000Z),
    instantMix(2018-04-07T08:11:00.000Z),
    instantMix(2018-04-07T08:12:00.000Z)
  ]
}
```

### Usage du endpoint `base_url/instantMix`

Le endpoint `base_url/instantMix` est utilisé de la manière suivante:

- au chargement de l'app frontend, quand l'utilisateur se connecte, une requête `base_url/instantMix` est envoyée au backend. Elle permet de récupérer le dernier point de mesure disponible, qu'on peut note `lastMeasurePoint`

- chaque minute une nouvelle requête est envoyée avec en paramètre la date du dernier point de mesure disponible dans l'app frontend `base_url/instantMix?depuis=lastMeasurePoint`. Le backend répond alors avec les dernièrs points de mesures disponibles, le frontend stockent ces derniers points et met à jour la référence `lastMeasurePoint` utilisée pour la prochaine requête.

Si "tout se passe bien", en envoyant toutes les minutes une requête `base_url/instantMix?depuis=lastMeasurePoint`, le payload ne devrait contenir qu'un point: le dernier `instantMix` calculé. Néanmoins, si "des requêtes se perdent", le renvoi des derniers points depuis la derniere minute connue devrait permettre de "réconcilier" le temps réel.

La figure suivante illustre le principe d'usage des endpoints `base_ulr/instantMix` et `base_ulr/instantMesure` pour l'onglet _Mix Energetique > Instanté_ regardé le jour en cours (prus ici au 18 mais 2017).

[[/images/mix_instant_today.png]]


## base_url/bilanMixMois

|  |  |
| --- | --- |
| **Endpoint** | `base_url/bilanMixMois` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `mois` (REQUIRED) : Numéro du mois demandé. _Les mois démarrent à 1 (Janvier)_<br>`annee` (REQUIRED) : Annee du mois demandé.<br>Exemple: `?annee=2019&mois=4` |
| **Description** | Retourne une ressource [`bilanMixMois`](mix#bilanmixmois) pour un mois spécifié via les `params` |

**Exemple de réponse**

- Request: `base_url/bilanMixMois?annee=2018&mois=3`

- Response: Le backend répond avec la ressource bilanMixMois correspondant au mois de mars 2018. Par exemple:

```
{
  "annee": "2018",
  "mois": "3",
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

## base_url/bilanMixAnnee

|  |  |
| --- | --- |
| **Endpoint** | `base_url/bilanMixAnnee` |
| **Authorization** | `'Authorization': 'apiKey $apiKey'` |
| **Method** | `GET` |
| **Params** | `annee` (REQUIRED) : Année demandée.<br>Exemple: `?annee=2018` |
| **Description** | Retourne une ressource [`bilanMixAnnee`](mix#bilanmixannee) pour une année spécifiée via les `params` |

**Exemple de réponse**

- Request: `base_url/bilanMixAnnee?annee=2018`

- Response: Le backend répond avec la ressource bilanMixAnnee correspondant à l'année 2018. Par exemple:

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

