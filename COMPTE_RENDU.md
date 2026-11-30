# Compte rendu individuel du hackathon

## Objectif et périmètre

J’ai participé à des tests de sécurité sur une application web, Recto. L’objectif était d’évaluer les contrôles d’accès, la gestion des entrées utilisateur et l’exposition des données.

Le travail concernait deux environnements :

- **Préproduction** : tests applicatifs sur des comptes et des données de test, avec un volume de requêtes limité.
- **Production** : vérifications manuelles non destructives, sans automatisation ni modification de données.

Les attaques contre le serveur, les services tiers et les actions susceptibles de perturber les projets hébergés étaient hors périmètre. Aucun test de charge n’est présenté dans ce bilan.

## Tests et résultats

### Accès et authentification

Nous avons vérifié la protection HTTP Basic de la préproduction : sans identifiants, le site renvoyait une réponse `401 Unauthorized` ; avec les identifiants fournis, l’accès était possible.

Cinq comptes de test ont été activés pour couvrir plusieurs rôles et territoires. Le parcours de connexion associait un code reçu par courriel et un second facteur TOTP. Les vues accessibles à chaque rôle ont été repérées pour préparer les comparaisons de droits.

Les tentatives d’accès direct à des pages réservées n’ont pas permis d’obtenir un accès non autorisé. Ce résultat concerne les pages testées ; l’isolation complète entre comptes et territoires reste à approfondir.

### Injection SQL et validation des entrées

Nous avons tenté des injections SQL pour chercher à détourner le traitement des entrées par la base de données. Ces essais n’ont abouti à aucune exploitation réussie.

La validation de certains paramètres de l’API a également été examinée. Sur la route de consultation des cartes, une valeur malformée de type remontée de chemin était rejetée avec une réponse `400` et l’erreur `domaine-invalide`. Un domaine inconnu renvoyait `404`, avec l’erreur `carte-inconnue`.

### Reconnaissance des routes et exposition des données

Nous avons cartographié les principales routes publiques et examiné leurs réponses :

| Surface examinée | Résultat |
| --- | --- |
| `/api/v2/domaines` | Liste publique accessible ; aucun champ personnel inattendu relevé dans la réponse examinée. |
| `/api/v2/cartes/<domaine>` | Cartes publiques accessibles ; aucune divulgation indue relevée sur les réponses examinées. |
| Routes internes ciblées | Réponses `404` sur les chemins testés. |
| `/.env` et `/.git/config` | Réponses `404` ; aucun de ces fichiers accessible par les chemins testés. |
| Routes de collecte | Certaines réponses de statut accessibles sans session applicative ; aucun déclenchement de collecte ni SSRF démontré. |

En recette, cette cartographie et l’examen des réponses publiques ont été effectués derrière l’authentification HTTP Basic, sans connexion à un compte applicatif. L’activation des comptes et l’observation des vues par rôle constituent une étape distincte.

### Protections HTTP et navigateur

L’analyse des réponses a relevé plusieurs protections : HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` et une politique CSP. Des cookies de session HttpOnly ont également été observés.

Sur l’API publique examinée, le CORS utilisait `Access-Control-Allow-Origin: *`, sans en-tête autorisant les credentials. Les réponses publiques présentaient des directives de cache ; l’accueil utilisait `Cache-Control: private, no-cache`.

## Points à approfondir

- **CSP** : la directive `script-src` autorisait `'unsafe-inline'`. Ce réglage réduit la protection contre les scripts injectés dans une page, sans démontrer à lui seul une faille XSS. Une politique utilisant des nonces ou des hashes serait à étudier.
- **Limitation de débit** : cinq appels rapprochés n’ont produit ni réponse `429` ni en-tête `RateLimit-*`. Cet échantillon ne suffit pas à conclure à l’absence de protection.
- **Autorisations** : comparer les accès aux mêmes objets entre utilisateurs, territoires et rôles pour rechercher des IDOR et des élévations de privilèges.
- **Collecte et formulaires** : vérifier les destinations autorisées, les risques de SSRF et les protections contre les soumissions abusives.
- **Sessions et fichiers** : approfondir l’expiration des sessions, le rejeu et les droits associés aux liens de téléchargement.

## Bilan personnel

Ce travail m’a permis de participer à la préparation des accès, à la reconnaissance de l’application et à l’analyse de ses protections, tout en respectant les contraintes liées à la production.

**Aucune exploitation réussie ni aucun accès non autorisé n’a été obtenu lors des essais présentés. Plusieurs protections ont été vérifiées sur des scénarios précis ; des points de durcissement et des contrôles complémentaires ont été identifiés.**
