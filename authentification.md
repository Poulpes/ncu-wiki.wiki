# Authentification

## Login

L'app prévoit uniquement une action de Login. La création d'utilisateurs, le recouvrement de mot de passe, etc. se fait en back office Embix. Le schéma d'authentification se fait de la façon suivante:

- l'utilisateur se rend sur l'app et arrive sur le composant de Log In
- Il renseigne son `username` et son `password`
- L'app de front post une requête `base_url/auth/login` avec `username` et `password` en corps de requête
- En cas d'échec, le serveur répond avec une erreur
- En cas de success, le serveur répond avec la ressource `User` et une `apiKey`.

Cette apiKey est stockée dans le `localStorage` du navigateur de l'utilisateur et ré-utilisée pour tous les autres calls au Backend.

## Calls Authentifiés

En dehors du call de Login, tous les call au Backend NCU doivent être authentifiés. Pour cela, tous les calls intégreront l'apiKey en header de la requête.

**Request Headers**
```
{
  'Authorization': 'apiKey $apiKey'
}
```
Par exemple:
```
{
  'Authorization': 'Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9'
}
```

Cette `apiKey` permettra au backend NCU de réaliser les opérations nécessaires pour récupérer la Data en DB, sur l'API Urban Power, etc. Si l'apiKey envoyée n'est pas valable (apiKey non valide, apiKey expirée, etc.), le backend NCU répondra une erreur 401 Unauthorized.


## Logout

La déconnexion de l'utilisateur se traduit par une "simple" action front:

- suppression de l'apiKey sauvée dans le localStorage du navigateur
- redirection de l'utilisateur vers le composant de Login
