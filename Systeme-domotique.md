# Cahier des Charges : Système de Surveillance "SafeHome Local" (Full ESP32)

## 1. Présentation du Projet

L'objectif est de créer un système de sécurité domestique "Low-Cost" et autonome, hébergé sur un serveur local (PC portable). Le système utilise des microcontrôleurs **ESP32-CAM** pour la capture vidéo et des **ESP32** classiques pour la détection et le contrôle physique.

## 2. Architecture Matérielle (Hardware)

### 2.1 Serveur Central (PC Portable)

* 
**Hébergement :** Serveur local (Localhost).


* 
**Rôle :** Centralise les flux vidéo des ESP32, gère la logique d'alerte, stocke les images en base de données et héberge l'interface web.



### 2.2 Terminaux de Capture (Caméras)

* **Modèle :** **ESP32-CAM** (AI-Thinker).
* 
**Fonctionnalités :** * Streaming vidéo via HTTP/WebSockets vers le serveur Node.js.


* Capture de clichés (Snapshots) en cas de détection.
* Utilisation de la LED flash intégrée pour la vision nocturne basique.



### 2.3 Nœuds de Détection (Capteurs)

* **Microcontrôleur :** ESP32 DevKit V1.
* **Capteur :** Détecteur de mouvement PIR (HC-SR501).
* 
**Communication :** Envoie un signal au serveur dès qu'un mouvement est détecté.



### 2.4 Boîtier de Contrôle Central

* 
**Interface Physique :** ESP32 avec écran OLED (0.96" ou 1.3").


* **Contrôle :** Bouton ON/OFF physique ou lecteur RFID pour changer le statut du système.
* 
**Affichage :** Affiche en temps réel le statut ("ARMÉ" ou "PRÉSENT") et les alertes.



---

## 3. Architecture Logicielle (Stack Technique)

Le système réutilise l'architecture client-serveur détaillée dans ton analyse:

* 
**Backend :** **Node.js** avec **Express** pour le traitement des requêtes et de la vidéo.


* 
**Base de données :** **PostgreSQL** pour l'historique des détections, les utilisateurs et les chemins des fichiers images.


* 
**Temps Réel :** **Socket.io** pour la communication instantanée entre le serveur, l'interface web et le boîtier de contrôle.


* 
**Frontend :** **React.js** avec **Vite** pour un tableau de bord permettant de voir les caméras en direct.



---

## 4. Fonctionnalités Principales

### 4.1 Gestion des Modes de Sécurité

* 
**Mode HOME (Désactivé) :** * Le streaming direct reste accessible sur l'application React.


* Les capteurs de mouvement n'enregistrent aucune alerte en base de données.
* Le boîtier ESP32 affiche "STATUT : DÉSARMÉ".


* 
**Mode AWAY (Activé) :** * Toute détection de mouvement par un ESP32 déclenche une alerte sonore sur le boîtier.


* Le serveur Node.js ordonne à l'ESP32-CAM de capturer une image et de l'enregistrer sur le PC.


* Le boîtier affiche "ALERTE : MOUVEMENT SALON".



### 4.2 Interface de Contrôle (Boîtier ESP32)

* Permet de basculer entre les modes sans utiliser d'ordinateur ou de smartphone.


* Affiche la "santé" du système (vérifie si toutes les caméras ESP32 sont connectées au Wi-Fi).



### 4.3 Dashboard Web (React)

* Visualisation des flux des caméras ESP32-CAM en grille.


* Consultation de l'historique des mouvements stockés dans PostgreSQL.


* Bouton logiciel pour forcer l'enregistrement ou le flash de la caméra.

---

## 5. Sécurité et Protection des Données

* 
**Hébergement Local :** Aucune donnée n'est envoyée sur un cloud externe, garantissant la confidentialité.


* 
**RGPD :** Les principes de minimisation des données sont appliqués (seules les images de détection sont conservées).


* 
**Accès Sécurisé :** L'accès à l'interface de contrôle est protégé par un code ou un badge RFID.
