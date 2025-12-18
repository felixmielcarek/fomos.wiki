# Development research and documentation

## Environment

* `TypeScript`: typed language above JavaScript
* `Node.js`: JavaScript environment (standard)
* `npm`: Node.js package manager (standard)
* `npx`: npm package runner
* `Nest.js`: TypeScript framework for web apps (standard)
* `PostgreSQL`: RDBMS so useful for project without high availability constraints
* `TypeORM`: ORM for TypeScript, creates DB schemas (standard)

## Rest APIs notions

* `Module`: gather business functionalities
* `Controller`: handle API calls by redirecting to the proper resolver
* `Service`: handle business logic and relation between app and ORM
* `DTO`: represent incoming data and data inside the app
* `Entities`: represent DB data

## Modules configuration

### Providers

Ce que le module crée

Contient :
* Services
* Guards
* Interceptors
* Pipes
* Factories
* Repositories (via TypeOrmModule.forFeature)

> Un provider non exporté est privé au module

### Exports 

Tout ce que d’autres modules peuvent injecter

> Si A exporte B, et B dépend de C, alors A doit exporter C

### Imports 

Ce que le module consomme

## Passport

Librairie pour l'authentification.

Ordre d'appels (exemple avec LocalAuthStrategy) :

- 1 Controlleur
- 2 PassportStrategy injecté dans LocalStrategy (identifié avec LocalAuthGuard dans le décorateur)
- 3 LocalStrategy.validate
- 4 AuthService.validateUser

---

- 4 Renvoie un UserDto
- 3 Renvoie un UserDto
- 2 PassportStrategy ajoute le UserDto récupéré dans Request.user

---

- 5 Controlleur.login
- 6 AuthService.login

---

- 6 Renvoie le payload (id+role) encodé dans access_token
- 5 Renvoie access_token



