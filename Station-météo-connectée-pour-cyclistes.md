## Projet : Station météo connectée pour cyclistes

### Objectif

Concevoir une station météo connectée qui collecte en temps réel des données environnementales et transmet ces informations à une application mobile. L’application analyse ces données et prévient l’utilisateur lorsque les conditions sont jugées optimales pour pratiquer le vélo.

---

### Composants techniques

#### Matériel (IoT/électronique)

* Microcontrôleur ESP32 ou Raspberry Pi Pico W (connectivité Wi-Fi/Bluetooth).
* Capteurs météo :

  * Température et humidité (DHT22 ou BME280).
  * Pression atmosphérique (BME280).
  * Luminosité (BH1750 ou LDR).
  * Capteur de pluie (module pluviométrique ou capteur analogique).
* Alimentation autonome (batterie rechargeable, éventuellement panneau solaire).

#### Communication

* Transmission des données via Wi-Fi (HTTP ou MQTT).
* Possibilité d’héberger un serveur local (sur Raspberry Pi) ou d’envoyer les données vers une plateforme cloud (Firebase, ThingsBoard, Node-RED, etc.).

#### Application mobile

* Développée en Flutter ou React Native pour être multiplateforme (Android et iOS).
* Fonctionnalités principales :

  * Affichage en temps réel des conditions météo.
  * Historique des données sous forme de graphiques.
  * Système d’alertes personnalisables (par exemple : "température idéale", "pas de pluie", "vent faible").
  * Notification lorsqu’une fenêtre optimale de sortie est détectée.

---

### Sécurité

* Authentification des utilisateurs (compte personnel).
* Chiffrement des communications (HTTPS/TLS).
* Gestion des droits (un utilisateur peut connecter sa propre station ou consulter uniquement celle d’un club/partenaire).

---

### Architecture simplifiée

1. La station météo capte en temps réel les conditions extérieures.
2. Les données sont envoyées à un serveur (cloud ou local).
3. Le serveur analyse et stocke les données dans une base (PostgreSQL, Firebase Realtime Database ou InfluxDB).
4. L’application mobile interroge le serveur pour afficher les informations.
5. Des règles logiques déterminent si les conditions sont favorables, déclenchant une notification.

---

### Plan de travail

1. Définir les capteurs nécessaires et monter un prototype fonctionnel.
2. Développer la communication entre la station et le serveur (Wi-Fi + protocole choisi).
3. Créer le backend (API REST ou broker MQTT) et la base de données.
4. Développer l’application mobile avec tableau de bord et notifications.
5. Intégrer un système d’alertes et affiner les paramètres (ex. seuils de pluie, température idéale, vitesse du vent maximale).
6. Tester le système sur le terrain et optimiser l’autonomie de la station.

---

### Améliorations possibles

* Intégration avec des services météo externes pour compléter les données locales.
* Ajout d’un GPS pour situer précisément la station.
* Mise en place d’une communauté d’utilisateurs permettant de partager les conditions entre cyclistes d’une même région.
* Intégration d’une carte interactive dans l’application.
