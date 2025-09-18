# Projet : Application de rencontre innovante

## Objectif

Créer une application de rencontre qui combine plusieurs mécanismes existants :

* **Swipe et matching** à la Tinder : possibilité de liker ou passer les profils.
* **Localisation et rencontre fortuite** à la Happn : montrer les utilisateurs croisés à proximité.
* **Mini-jeux ou challenges sociaux** à la Hoop ou Fruit, pour briser la glace et favoriser l’interaction.

L’objectif est de proposer une expérience interactive, sécurisée et moderne, avec un focus sur la rencontre “dans la vraie vie” et l’engagement par le jeu.

---

## Fonctionnalités principales

1. **Création et gestion de profil**

   * Nom, âge, photo(s), description.
   * Centres d’intérêt et préférences pour le matching.
   * Paramètres de confidentialité (distance maximale, visibilité).

2. **Matching et swiping**

   * Parcours des profils disponibles via un système de swipe.
   * Si deux utilisateurs se “likent” mutuellement, un chat privé est ouvert.
   * Possibilité de “super like” ou de mettre en avant un profil.

3. **Découverte locale**

   * Localisation des utilisateurs à proximité.
   * Historique des croisements avec possibilité de “liker” quelqu’un rencontré dans la vraie vie.
   * Filtre par distance et horaires.

4. **Mini-jeux ou challenges sociaux**

   * Proposer des défis ou jeux courts entre deux utilisateurs qui se sont matchés.
   * Exemple : deviner le fruit préféré de l’autre, quiz sur centres d’intérêt, petits challenges interactifs.
   * Favorise la conversation et rend l’application ludique.

5. **Messagerie et notifications**

   * Chat intégré avec notifications push pour nouveaux matchs ou messages.
   * Système de notifications pour les mini-jeux ou événements spéciaux.

6. **Sécurité et modération**

   * Vérification des comptes (email, téléphone ou photo).
   * Système de signalement et blocage.
   * Protection des données personnelles et communication chiffrée.

---

## Technologies possibles

* **Frontend mobile** : Flutter ou React Native (iOS + Android).
* **Backend** : Node.js (Express) ou Django/Flask.
* **Base de données** : PostgreSQL ou MongoDB.
* **Géolocalisation** : API GPS native du smartphone, Google Maps API pour affichage.
* **Notifications** : Firebase Cloud Messaging ou équivalent.
* **Optionnel** : hébergement cloud (AWS, GCP, ou VPS) pour gérer utilisateurs et matching en temps réel.

---

## Architecture simplifiée

1. **Application mobile** : interface utilisateur, swipe, chat et mini-jeux.
2. **Backend/API** : gestion des utilisateurs, profils, matches, mini-jeux et notifications.
3. **Base de données** : stockage des profils, historique des croisements, résultats de mini-jeux.
4. **Services de localisation et notifications** : géolocalisation en temps réel, push notifications.

---

## Plan de travail

1. Conception du cahier des charges et maquettes UX/UI.
2. Développement de la base de données et du backend.
3. Création de l’application mobile et intégration du swipe et chat.
4. Intégration de la géolocalisation et des fonctionnalités de rencontre fortuite.
5. Développement des mini-jeux et challenges sociaux.
6. Tests, corrections, déploiement et préparation du rapport.

---

## Valeur ajoutée du projet

* Combinaison originale de trois mécaniques connues pour proposer une expérience nouvelle.
* Démonstration de compétences en développement mobile, backend, gestion de base de données et intégration de services externes (localisation, notifications).
* Possibilité de faire un projet démontrable et interactif, facilement présentable au jury.