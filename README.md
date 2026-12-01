# Recto Hackathon

Compte rendu et méthode de test de sécurité de l’application Recto. Le travail porte sur les accès, l’authentification, les entrées utilisateur et l’exposition des données, dans les limites définies par le sujet.

## Documents principaux

- [Sujet officiel du hackathon (PDF)](scope-ctf.pdf) : consignes Recto et périmètre de l’exercice.
- [Compte rendu](COMPTE_RENDU.md) : travail effectué, résultats et points à approfondir.
- [Plan de test et avancement](PLAN_DE_TEST.md) : ordre des phases et correspondance entre les protocoles et les résultats présentés.
- [Périmètre et règles communes](pentest/00-perimetre.md) : séparation recette et production, limites et conditions d’arrêt.

## Protocoles par phase

| Phase | Fichier |
| --- | --- |
| 01 | [Préparation des accès](pentest/01-preparation.md) |
| 02 | [Reconnaissance de l’application](pentest/02-reconnaissance.md) |
| 03 | [Accès et authentification](pentest/03-acces-authentification.md) |
| 04 | [Collecte injections et logique métier](pentest/04-collecte-injections-metier.md) |
| 05 | [API publique et actions du navigateur](pentest/05-api-actions-url.md) |
| 06 | [Rejeu paramètres et signatures](pentest/06-rejeu-parametres-signatures.md) |
| 07 | [Cache extension et composants](pentest/07-cache-extension-composants.md) |
| 08 | [Vérifications manuelles en production](pentest/08-production.md) |
| 09 | [Test de charge optionnel](pentest/09-charge-optionnelle.md) |
| 10 | [Journal et restitution des résultats](pentest/10-restitution.md) |

## Bilan actuel

Les essais présentés n’ont permis aucune exploitation réussie ni aucun accès non autorisé. Des protections ont été observées et des contrôles restent à approfondir, notamment la CSP, les autorisations et la collecte. La couverture de chaque famille est précisée dans le [plan de test](PLAN_DE_TEST.md#correspondance-avec-le-compte-rendu).

Les fiches décrivent les méthodes de vérification ; elles ne signifient pas que tous les tests ont été réalisés. La production est limitée aux vérifications manuelles prévues par le sujet. Aucun test de charge ne figure dans le bilan actuel.

## Référence

Recto, *Consignes de l’exercice de test d’intrusion*, 12 novembre 2026. Les références OWASP de méthode sont regroupées dans la [fiche de restitution](pentest/10-restitution.md#références-de-méthode).
