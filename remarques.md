# Remarques Générales

## URL de base et version

Tous les calls sont réalisés sous la forme:

```
base_url/endpoint?params
```

Avec:

- `base_url`: Composée d'une racine `root_url` et d'un numéro de version du backend `vX`, sous la forme `root_url/vX`. Ces éléments sont paramétrables dans l'app dans le fichier `backendService.js`.
- `endpoint?params`: Les endpoints sont décrits ci-dessous et sont regroupés dans le fichier `backendService.js`.


Les paramètres de la `base_url` (`root_url` et `vX`) pourront facilement être modifiés lors de la mise en production et des évolutions du backend.

## Formats

- Les calls sont réalisés en Ajax et attendent des réponses de `Content-type` `application/json`.
- Les dates sont manipulées au format ISO8601 (2013-09-01T22:04:28.000Z)
- Les numéros de mois renvoyés par le backend sont indexés à partir de 1
- Les données de prix sont toutes exprimées en €

Les données d'énergie sont exprimées en KWh, MWh avec une vurgule ou non. Tous ces formats ont été définis par Embix dans les maquettes [Invision](https://projects.invisionapp.com/d/main#/projects/12375710) du projet.


**Les absences de données, les erreurs pour certains point de mesures ou pour certains attributs sont affichés `null`**. Autrement dit, si le backend ne dispose pas de data ou que la data est incomplète, il répond avec les ressources demandées mises à `null`.

## Période de calcul, période en cours

- Les calculs “agrégés” sont réalisés par batch en fin de mois. **Au mois M, les dernières valeurs disponibles sont les données calculés du mois M-1.**

- Pour l’année en cours, les données disponibles vont jusqu’au dernier mois disponible, à savoir le mois M-1.

## Gestion des erreurs

L'application de front gère les erreurs de la façon suivante:

- Erreur `401` (Unauthorized)
> Cette erreur est renvoyée par le backend lorsqu'une requête nécessitant une authorization est envoyée par l'app de front avec un token erroné ou null. <br> Lors d'une erreur 400, l'utilisateur est redirigé vers la page de Login.

- Erreur `400` (Bad Request) au Login
> Dans le cas d'une erreur 400 retournée par le backend suite à une requête d'[authentification](#endpoints_base_url-auth-login), l'utilisateur est redirigé vers la page de Login.

- Autres cas (`400`, `500`, `404`, etc.)
> Les autres types d'erreurs renvoient l'utilisateur sur une page d'erreur. Cette page d'erreur invite l'utilisateur à recharger la page et contacter une adresse mail en cas de persistance du problème.


## Usage, Energie, Lots

Les données de production peuvent être affichées :

- pour tout type d'énergie `toutType`
- pour la production d'énergie électrique `electrique`
- pour la production d'énergie thermique `thermique`

Les clés `toutType`, `electrique` et `thermique` sont utilisées dans le code et les échanges backend.


Les données de consommation peuvent être affichées :

- pour tout type d'usage `toutUsage`
- pour un usage Eclairage `eclairage`
- pour un usage Auxiliaire `auxiliaire`
- pour un usage Eau Chaude Sanitaire `eauChaudeSanitaire`
- pour un usage Chauffage `chauffage`
- pour un usage Refroidissement `refroidissement`
- pour un usage spécifique `usageSpecifique`

Les clés `toutUsage`, `eclairage`, `auxiliaire`, `eauChaudeSanitaire`, `chauffage`, `refroidissement` et `usageSpecifique` sont utilisées dans le code et les échanges backend.

A compléter avec le mix énergétique
