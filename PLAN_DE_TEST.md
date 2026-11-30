# Plan de test Recto

Ce plan reprend les 14 familles de contrôles des consignes Recto. Les protocoles sont répartis par phase dans le dossier `pentest/`. Le [compte rendu](COMPTE_RENDU.md) présente les essais et les résultats déjà établis.

Les critères **Attendu** ne sont pas des résultats acquis. Le tableau ci-dessous distingue la couverture partielle, les points à approfondir et les contrôles sans résultat présenté.

## Ordre de lecture

| Fichier | Contenu |
| --- | --- |
| [Périmètre et règles communes](pentest/00-perimetre.md) | Périmètre des deux environnements, méthode commune et conditions d’arrêt. |
| [Préparation des accès](pentest/01-preparation.md) | Accès HTTP Basic, comptes de test, marquage et journalisation. |
| [Reconnaissance de l’application](pentest/02-reconnaissance.md) | Repérage des pages, routes, paramètres et fonctions accessibles. |
| [Accès et authentification](pentest/03-acces-authentification.md) | T01 et T02 : autorisations, rôles, TOTP et sessions. |
| [Collecte injections et logique métier](pentest/04-collecte-injections-metier.md) | T03 à T05 : SSRF, SQL, XSS, courriels et circuit de validation. |
| [API publique et actions du navigateur](pentest/05-api-actions-url.md) | T06 à T08 : données publiques, stockage, CSRF et redirections. |
| [Rejeu paramètres et signatures](pentest/06-rejeu-parametres-signatures.md) | T09 à T11 : concurrence, champs réservés, jetons et anti-automatisation. |
| [Cache extension et composants](pentest/07-cache-extension-composants.md) | T12 à T14 : CORS, cache, Host, extension, versions et fichiers exposés. |
| [Vérifications manuelles en production](pentest/08-production.md) | Contrôles limités en visiteur anonyme, sans automatisation ni modification. |
| [Test de charge optionnel](pentest/09-charge-optionnelle.md) | Protocole séparé en recette, soumis aux conditions de coordination. |
| [Journal et restitution des résultats](pentest/10-restitution.md) | Fiche de test, qualification des résultats et références de méthode. |

## Correspondance avec le compte rendu

Le plan et le compte rendu portent sur le même périmètre. Le plan est plus large que les essais présentés : une observation de configuration ou une tentative ciblée ne valide pas toute une famille de tests.

- **Partiel** : le compte rendu contient des résultats sur une partie du contrôle.
- **À approfondir** : le compte rendu identifie ce sujet comme une suite, sans présenter de validation complète.
- **Non couvert** : aucun résultat spécifique n’est présenté dans le compte rendu ; ce statut ne permet pas d’affirmer qu’un test a été exécuté.

| Étape ou test | Correspondance avec le compte rendu | État de couverture |
| --- | --- | --- |
| Préparation et reconnaissance | Protection HTTP Basic vérifiée, cinq comptes activés, parcours courriel et TOTP observé, vues par rôle et routes repérées. | Réalisé sur les points décrits. |
| [T01 Accès aux objets et aux fonctions](pentest/03-acces-authentification.md) | Les essais d’accès direct aux pages réservées n’ont donné aucun accès indu. Les IDOR, l’isolation entre comptes et territoires et les privilèges des RPC restent à approfondir. | Partiel. |
| [T02 Authentification et sessions](pentest/03-acces-authentification.md) | Activation des comptes, présence du TOTP et de cookies HttpOnly observées. Aucun résultat détaillé sur le contournement TOTP, la fixation, la révocation ou l’expiration des sessions. | Partiel. |
| [T03 SSRF dans le collecteur](pentest/04-collecte-injections-metier.md) | Lecture de statuts de collecte sans session applicative. Aucun déclenchement de collecte ni SSRF démontré. Le test actif des destinations reste à approfondir. | À approfondir. |
| [T04 Injection SQL XSS et courriels](pentest/04-collecte-injections-metier.md) | Tentatives SQL sans exploitation réussie et rejet d’un paramètre de domaine malformé. La CSP autorise les scripts inline ; cela ne prouve pas une XSS. Aucun résultat de test XSS ou d’injection d’en-têtes de courriel présenté. | Partiel. |
| [T05 Circuit de validation métier](pentest/04-collecte-injections-metier.md) | Pas de résultat présenté sur l’auto-validation, le second avis ou les transitions de dossier. | Non couvert. |
| [T06 Données publiques configuration et stockage](pentest/05-api-actions-url.md) | Réponses publiques examinées, erreurs de validation observées, routes internes ciblées et fichiers de configuration testés, en-têtes relevés. Quotas et droits sur les fichiers à approfondir. | Partiel. |
| [T07 CSRF et actions serveur](pentest/05-api-actions-url.md) | Pas de résultat présenté sur une action déclenchée depuis une origine tierce. | Non couvert. |
| [T08 Redirections et normalisation des URL](pentest/05-api-actions-url.md) | Pas de résultat présenté sur le paramètre de retour ou le contournement d’accès par variantes d’URL. | Non couvert. |
| [T09 Conditions de course et rejeu](pentest/06-rejeu-parametres-signatures.md) | Le rejeu fait partie des suites à examiner. Aucun résultat présenté sur des requêtes concurrentes. | À approfondir. |
| [T10 Affectation de masse et paramètres ambigus](pentest/06-rejeu-parametres-signatures.md) | Pas de résultat présenté sur l’ajout de champs réservés, les doublons de paramètres ou les types inattendus. | Non couvert. |
| [T11 Jetons liens signés et anti automatisation](pentest/06-rejeu-parametres-signatures.md) | Sessions, rejeu et liens de téléchargement à approfondir. Aucun résultat de falsification de jeton, de signature ou de preuve ALTCHA présenté. | À approfondir. |
| [T12 Cache CORS et en-tête Host](pentest/07-cache-extension-composants.md) | CORS de l’API publique et directives de cache observés. Cache privé, accès interorigine authentifié et confiance dans Host restent à vérifier. | Partiel. |
| [T13 Extension de navigateur](pentest/07-cache-extension-composants.md) | Aucun résultat de revue ou de test spécifique de l’extension présenté. | Non couvert. |
| [T14 Versions et chemins exposés](pentest/07-cache-extension-composants.md) | `/.env` et `/.git/config` ont renvoyé `404`. Aucune analyse de versions ou de CVE présentée. | Partiel. |
| Vérifications en production | Le compte rendu définit les limites de ce parcours, mais n’attribue pas de résultats techniques détaillés à la production. Les constats de recette ne sont pas transposés à la production. | Périmètre décrit ; couverture détaillée non établie. |
| Charge optionnelle | Aucun test de charge présenté dans le compte rendu. Le protocole reste conditionné à une organisation séparée avec la coordination. | Hors du bilan actuel. |

La conclusion du compte rendu reste limitée aux essais présentés : **aucune exploitation réussie ni aucun accès non autorisé obtenu**, avec des points à approfondir. Ni le compte rendu ni ce plan ne constituent une certification globale de sécurité.
