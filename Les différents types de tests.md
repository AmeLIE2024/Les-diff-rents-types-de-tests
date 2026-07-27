# Les types de tests

## Tests unitaires
Ils permettent de tester individuellement des sections de code (unités) qui peuvent être des fonctions, des méthodes ou même des classes.
L'objectif principal est de s'assurée sue chaque section fonctionne comme prévu, indépendamment d'autres parties de l'application. Les test unitaires doivent être automatisés, reproductibles et rapides à exécuter.
**Les tests unitaires sont faits par les développeurs.**
Outils: 
- JAVA : JUnit 5+ Mockito
- React/TS: Jest ou Vitest + React Testing Library
## Tests d'intégration
Ils permettent de vérifier que toutes les unités d'une application fonctionnent correctement ensemble. 
**Les tests d'intégration contrôlent la communication entre les modules.**
==~~<u>Outils</u>==~~ : @SpringBootTest, DataJpaTest
## Tests end-to-end
Ils simulent un parcours utilisateur complet, de bout en bout, à travers toute la pile applicative (frontend + backend + base de données), comme si un vrai utilisateur cliquait dans le navigateur.
<u>Outils:</u> Cypress, Playwrigth
## Tests de performance
ils mesurent le comportement de l'application sous charfe: temps de réponse, débit (nombre de requêtes traitées par seconde), stabilité quand le nombre d'utilisateurs augmente.
<u>Outils:</u> JMeter, Gatling
## Tests de sécurité
Ils cherchent des failles ou des vulnérabilités: injection SQL, XSS, mauvaise gestion des droits, fuite de données sensibles, mauvaise configuration de l'authentification.
<u>Outils:</u> OWASP ZAP, SonarQube (analyse statique de code), Dependency-check (failles dans les dépandences Maven/npm).
## Tests d'ergonomie et d'accessibilité
### Ergonomie
L'application  est-elle agréable et intuitive à utiliser ? Est ce que l'utilisateur comprend facilement comment naviguer, remplir un formulaire, trouver une info?  On test souvent avec des vrais utilisateurs ou des heuristiques d'utilisabilité.
### Accessibilité
L'application est-elle utilisable par des personnes en situation de handicap (malvoyants avec lecteur d'écran, personnes ne pouvant pas utiliser une souris, daltonien, etc.)?
On se base sur les normes WCAG et en France le RGAA.
<u>Outils:</u> axe DevTools, Lighthouse, WAVE
# Tests fonctionnels et non fonctionnels
## Tests fonctionnels
Ils vérifient que l'application fat bien ce qu'elle est censé faire du point de vue métier, c'est à dire qu'elle respecte les exigences fonctionnelles définies dans le cahier des charges ou les users stories. 
*Ce qui en fait partie : tests unitaires, tests d'intégration et les testes end-to-end*

## Tests non fonctionnels
Ils vérifient comment l'application se comporte, indépendamment de ce qu'elle fait fonctionnellement. Ils portent sur des critères  de qualités transversaux: rapidité, robustesse, sécurité, facilité d'utilisation, capacité à monter ne charge, etc. 
*Ce qui en fait partie: tests de performance, tests de sécurité, tests d'ergonomie et d'accessibilité*
# Les évolutions techniques et les problématiques de sécurité liées aux tests logiciels

Assurer une veille sur les tests de sécurité en s'abonnant à des flux RSS.
Exemple d'agrégateur de flux RSS: https://feedly.com/

https://www.intrinsec.com/
https://testguild.com/
https://thehackernews.com/
https://www.darkreading.com/

