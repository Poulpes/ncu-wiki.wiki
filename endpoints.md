# Endpoints

Les différents endpoints sont listés et détaillés ci-dessous. Ils permettent d'accéder aux ressources suivantes:

- [suiviMois](suivis#suivimois)
- [suiviAnnee](suivis#suiviannee)
- [consoLotMois](Conso#consolotmois)
- [consoLotAnnee](Conso#consolotannee)
- [prodLotMois](Prod#prodlotmois)
- [prodLotAnnee](Prod#prodlotannee)
- Ressources de mix énergétiques (_à définir_)


## Liste des enpoints utilisés


| Endpoint | Description |
| -------- | ----------- |
| [`base_url/auth/login`](#endpoints_base_url-auth-login) | Envoi de l'`email` et `password` pour la connexion à l'app. |
| [`base_url/suiviMois`](#endpoints_base_url-suivimois) | Retourne une ressource `suiviMois` pour un mois spécifié via les `params` |
| [`base_url/suiviMois/annee`](#endpoints_base_url/suivimois-annee) | Retourne les ressources `suiviMois` d'une année spécifiée via les `params` |
| [`base_url/suiviAnnee`](#endpoints_base_url-suiviannee) | Retourne une ressource `suiviAnnee` pour une année spécifiée via les `params` |
| [`base_url/suiviAnnees`](#endpoints_base_url-suiviannees) | Retourne les ressources `suiviAnnee` pour les années de 2018 à 2018 |
| [`base_url/consoLotMois`](#endpoints_base_url-consolotmois) | Retourne les ressources `consoLotMois` de tous les lots du projet pour un mois spécifié via les `params` |
| [`base_url/consoLotAnnee`](#endpoints_base_url-consolotannee) | Retourne les ressources `consoLotAnnee` de tous les lots du projet pour une année spécifiée via les `params` |
| [`base_url/prodLotMois`](#endpoints_base_url-prodlotmois) | Retourne les ressources `prodLotMois` de tous les lots du projet pour un mois spécifié via les `params` |
| [`base_url/prodLotAnnee`](#endpoints_base_url-prodlotannee) | Retourne les ressources `prodLotAnnee` de tous les lots du projet pour une année spécifiée via les `params` |

## Gestion des erreurs

L'application de front gère les erreurs de la façon suivante:

- Erreur `401` (Unauthorized)
> Cette erreur est renvoyée par le backend lorsqu'une requête nécessitant une authorization est envoyée par l'app de front avec un token erroné ou null. <br> Lors d'une erreur 400, l'utilisateur est redirigé vers la page de Login.

- Erreur `400` (Bad Request) au Login
> Dans le cas d'une erreur 400 retournée par le backend suite à une requête d'[authentification](#endpoints_base_url-auth-login), l'utilisateur est redirigé vers la page de Login.

- Autres cas (`400`, `500`, `404`, etc.)
> Les autres types d'erreurs renvoient l'utilisateur sur une page d'erreur. Cette page d'erreur invite l'utilisateur à recharger la page et contacter une adresse mail en cas de persistance du problème.


## base_url/auth/login

|  |  |
| --- | --- |
| **Endpoint** | `base_url/auth/login` |
| **Authorization** | NO |
| **Method** | `POST` |
| **Body** | ```{ 'email': 'thomas@poulpe.co', 'password': '123456' }``` |
| **Description** | Envoi de l'`email` et `password` pour la connexion à l'app. |

**Exemple de réponse**

```
{
  "user": {
    "firstName": "poulpe",
    "lastName": "ncu",
    "email": "thomas@poulpe.co",
    "apiKey": "MDA0***MDBm",
  },
  "config": {
    "objectif": "70"
    "firstDate": "2018-05-11T09:00:00.000Z"
  }
}
```

**Notes**

- La clé `user` retournée correspond aux infos de l'utilisateur. Elle contient une clé `apiKey` qui sera utilisé comme `token` de tous les autres calls aux backend. Voir [Authentification](authentification)
- la clé `conig` permet de récupérer des paramètres globaux pour l'application.
  - `objectif` correspond à l'objectif d'ENR global du projet.
  - `firstDate` renvoie la première date disponible. C'est à dire la plus ancienne date pour laquelle le backend dispose de valeurs. Pour les dates antérieures à cette date, il ne sert à rien de requêter le backend. De la même manière, l'app de front ne propose pas de "naviguer" au dela de cette date.


## base_url/suiviMois

|  |  |
| --- | --- |
| **Endpoint** | `base_url/suiviMois` |
| **Authorization** | `'Authorization': 'Bearer $token'` |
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


## base_url/suiviMois/annee

|  |  |
| --- | --- |
| **Endpoint** | `base_url/suiviMois/annee` |
| **Authorization** | `'Authorization': 'Bearer $token'` |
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
    "taux": {"reel": "null", "cible": "34"},
    "ecarts": { "meteo": "null", "occupation": "null", "performance": "null" }
  },
  "enrReseau": {
    "taux": {"reel": "null", "cible": "34"},
    "ecarts": { "meteo": "null", "occupation": "null", "performance": "null" }
  },
  "conso": {
    "net": {"reel": "null", "cible": "1367"},
    "ecarts": { "meteo": "null", "occupation": "null", "performance": "null" }
  },
  "prod": {
    "net": {"reel": "null", "cible": "1367"},
    "ecarts": { "meteo": "null", "occupation": "null", "performance": "null" }
  },
  "factureLogement": { "reel": "null", "cible": "45" },
  "factureCommerceM2": { "reel": "null", "cible": "15" },
  "factureBureauM2": { "reel": "null", "cible": "5" },
  "picElectrique": { "value": "null", "date": "null"}
  "picThermique": { "value": "null", "date": "null"}
  "tauxOccupation": "null",
}
```

Lorsque l'année correspond à l'année de la `firstDate`, certains mois ne sont effectivement pas disponibles. Par exemple, si les premmières collectes de données démarrent le 12 avril 2018  (`firstDate = "2018-04-12T09:00:00.000Z"`), le premier mois disponible sera Mai 2018. La requête `base_url/suiviMois/annee?annee=2018` renvoie alors toutes les ressources `suiviMois` de Mai 2018 à Décembre 2018.


## base_url/suiviAnnee

|  |  |
| --- | --- |
| **Endpoint** | `base_url/suiviAnnee` |
| **Authorization** | `'Authorization': 'Bearer $token'` |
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


## base_url/suiviAnnees

|  |  |
| --- | --- |
| **Endpoint** | `base_url/suiviAnnees` |
| **Authorization** | `'Authorization': 'Bearer $token'` |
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
  "arbreSauves": "null"
  "emissionCO2Evitee": "null"
  "economieLogement": "null",
  "enrQuartier": {
    "taux": {"reel": "null", "cible": "34"},
    "ecarts": { "meteo": "null", "occupation": "null", "performance": "null" }
  },
  "enrReseau": {
    "taux": {"reel": "null", "cible": "34"},
    "ecarts": { "meteo": "null", "occupation": "null", "performance": "null" }
  },
  "conso": {
    "net": {"reel": "null", "cible": "1367"},
    "ecarts": { "meteo": "null", "occupation": "null", "performance": "null" }
  },
  "prod": {
    "net": {"reel": "null", "cible": "1367"},
    "ecarts": { "meteo": "null", "occupation": "null", "performance": "null" }
  },
  "factureLogement": { "reel": "null", "cible": "45" },
  "factureCommerceM2": { "reel": "null", "cible": "15" },
  "factureBureauM2": { "reel": "null", "cible": "5" },
  "picElectrique": { "value": "null", "date": "null"}
  "picThermique": { "value": "null", "date": "null"}
  "tauxOccupation": "null",
}
```

## base_url/consoLotMois

|  |  |
| --- | --- |
| **Endpoint** | `base_url/consoLotMois` |
| **Authorization** | `'Authorization': 'Bearer $token'` |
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
| **Authorization** | `'Authorization': 'Bearer $token'` |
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
| **Authorization** | `'Authorization': 'Bearer $token'` |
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
| **Authorization** | `'Authorization': 'Bearer $token'` |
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

