# Cahier des Charges : Système de Surveillance "SafeHome Local"

## 1. Présentation du Projet

Le projet consiste à concevoir un système de sécurité résidentiel autonome, hébergé localement, permettant la surveillance vidéo, la détection de mouvements et la gestion centralisée via une interface physique et web.

## 2. Objectifs du Système

* **Indépendance Cloud :** Toutes les données (vidéos, logs) restent sur le réseau local.
* 
**Réactivité :** Communication en temps réel entre les capteurs, le serveur et l'utilisateur.


* **Modularité :** Possibilité d'ajouter des caméras ou des capteurs sans modifier l'architecture de base.
* **Contrôle Physique :** Permettre l'armement/désarmement via un boîtier dédié sans dépendre d'un smartphone.

---

## 3. Architecture Matérielle (Hardware)

### 3.1 Unité Centrale (Serveur)

* **Support :** PC Portable (Hôte).
* **Rôle :** Serveur backend, gestion de la base de données, traitement des flux vidéo (FFmpeg) et stockage des enregistrements.

### 3.2 Terminaux de Capture (Caméras)

* **Option Haute Performance :** Caméras IP compatibles **RTSP** (ex: TP-Link Tapo, Reolink) pour une résolution 1080p/4K et vision nocturne.
* **Option DIY :** Raspberry Pi Zero 2 W avec module caméra pour un contrôle total du flux.

### 3.3 Nœuds de Détection (Capteurs)

* **Microcontrôleur :** **ESP32** (Low power, Wi-Fi intégré).
* **Capteur :** Infrarouge passif (PIR HC-SR501) pour la détection de chaleur humaine.

### 3.4 Boîtier de Contrôle Central

* **Cerveau :** ESP32.
* **Affichage :** Écran OLED 1.3" ou TFT 2.4".
* **Input :** Lecteur RFID (RC522) pour badges ou boutons poussoirs.
* **Indicateurs :** LED RGB (Vert = Désarmé, Rouge = Armé).

---

## 4. Architecture Logicielle (Stack Technique)

S'appuyant sur ton expertise existante, le système réutilise les technologies suivantes :

* 
**Backend :** **Node.js** avec le framework **Express** pour la logique métier.


* 
**Base de données :** **PostgreSQL** pour l'historique des détections et la configuration.


* 
**Communication Temps Réel :** **Socket.io** pour la mise à jour instantanée du boîtier et du dashboard web.


* **Protocole IoT :** **MQTT** (via Mosquitto) pour la communication légère entre les ESP32 et le serveur.
* 
**Frontend :** Application Web en **React.js** (Vite) pour la visualisation.



---

## 5. Fonctionnalités Détaillées

### 5.1 Module de Gestion des États

* **Mode "HOME" (OFF) :**
* Streaming live disponible.
* Détection de mouvement active (pour les stats) mais sans alertes ni enregistrements.


* **Mode "AWAY" (ON) :**
* Enregistrement automatique des flux vidéo sur détection.
* Envoi de notifications push/messages (Telegram).
* Alerte visuelle sur le boîtier central.



### 5.2 Interface du Boîtier Central (ESP32)

* Affichage en temps réel du statut du système.
* Affichage de la dernière zone de mouvement (ex: "Mouvement : Garage").
* Alerte "Watchdog" : Affiche un message si une caméra ou un capteur tombe hors-ligne.

### 5.3 Module Vidéo (NVR Local)

* **Flux Direct :** Visualisation multi-caméras sur le dashboard web.
* **Snapshot :** Capture d'image automatique envoyée par messagerie lors d'une intrusion.
* **Auto-Cleanup :** Suppression automatique des vieilles vidéos après X jours pour gérer l'espace disque du PC portable.

### 5.4 Intelligence Additionnelle

* **Reconnaissance Faciale :** Utilisation de la puissance du PC portable pour identifier les visages connus et éviter les fausses alertes.
* **Journal d'Audit :** Historique complet de qui a armé/désarmé le système et quand (via badge RFID).

---

## 6. Sécurité et Protection des Données

* 
**Conformité :** Application des principes du RGPD (Minimisation des données et droit à l'oubli).


* **Localhost :** Accès extérieur possible uniquement via un tunnel sécurisé (VPN local ou SSH) pour garantir qu'aucune vidéo ne transite sur des serveurs tiers.
* 
**Authentification :** Accès au dashboard web protégé par JWT (JSON Web Token).
