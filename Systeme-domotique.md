
---

## Projet : Système domotique connecté avec interface web/app

### Objectif

Concevoir un système domotique de sécurité qui permet de :

* Détecter des intrusions grâce à des capteurs (mouvements, son, image).
* Transmettre les données en temps réel à un serveur central.
* Afficher les rendus (flux vidéo, alertes, capteurs) sur une application web ou mobile.
* Sonette connécté au systeme
* Serrure inteligente

---

### Composants techniques

#### Matériel (IoT/électronique)

* ESP32-CAM : caméra IP low-cost, prend des photos ou envoie un flux vidéo.
* Capteur PIR : détecteur de mouvements.
* Microphone analogique ou I2S : détection de bruit ou surveillance audio.
* (Optionnel) Capteurs supplémentaires : température, luminosité, ouverture de porte (contact magnétique).

#### Communication

* Protocole MQTT (léger et efficace) ou HTTP REST pour envoyer les données.
* ESP32/ESP8266 comme clients, qui envoient les données au serveur.
* Serveur MQTT/HTTP (Mosquitto + Node.js ou Python Flask/Django).

#### Interface utilisateur

* Site web (React/Angular/Vue) ou application mobile (React Native/Flutter).
* Tableau de bord avec :

  * Flux vidéo de la caméra.
  * État des capteurs (mouvement détecté, bruit, porte ouverte).
  * Historique des événements (logs).
  * Notifications en temps réel (web push ou application mobile).

---

### Sécurité

* Authentification (admin et utilisateurs).
* Chiffrement (HTTPS et éventuellement TLS pour MQTT).
* Gestion des logs (qui s’est connecté et quand).

---

### Architecture simplifiée

1. Capteurs ESP32 qui collectent les informations (image, son, mouvement).
2. Serveur backend (Node.js ou Django) qui centralise et stocke en base de données (PostgreSQL ou MySQL).
3. Frontend (React ou Flutter) qui affiche un tableau de bord en temps réel.
4. Notifications envoyées via Firebase ou système maison (email ou SMS).

---

### Plan de travail

1. Mise en place du matériel (ESP32-CAM, capteurs PIR, microphone).
2. Développement de la communication (MQTT ou HTTP) et du backend pour le stockage des données.
3. Développement du site web (tableau de bord).
4. Ajout du flux vidéo en streaming et de l’historique des événements.
5. (Optionnel) Notifications push et contrôle d’actionneurs (allumage d’une LED ou d’une alarme).

---

### Améliorations possibles

* Reconnaissance faciale (OpenCV ou intelligence artificielle légère côté serveur).
* Système d’alarme sonore ou lumineux déclenché à distance depuis l’application.
* Intégration avec Google Home ou Alexa pour un contrôle vocal.
