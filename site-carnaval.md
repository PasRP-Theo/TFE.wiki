# Cahier des charges – Système embarqué pour le Carnaval

## 1. Contexte et objectifs

Le carnaval du village souhaite mettre en place un système permettant :

- La géolocalisation en temps réel des chars du cortège.
- La diffusion vidéo embarquée pour une immersion dans le défilé.
- L’accès pour le public via un site web interactif avec carte et flux vidéo.
- La collecte et l’archivage des données pour analyse post-événement.

Ce projet vise à moderniser le carnaval, améliorer la sécurité et l’expérience des spectateurs.

## 2. Objectifs fonctionnels

### 2.1. Fonctionnalités principales

1. **Géolocalisation des chars**
   - Suivi GPS temps réel ou quasi temps réel.
   - Affichage sur une carte interactive (web).
   - Différenciation des chars (icônes, couleurs, noms).
   - Historique des positions pour analyse post-carnaval.

2. **Diffusion vidéo embarquée**
   - Caméra installée sur un ou plusieurs chars.
   - Transmission vidéo en direct vers le serveur central (ou stockage local si live impossible).
   - Affichage vidéo associé à la position du char sur la carte.

3. **Interface web pour le public**
   - Carte interactive avec les positions des chars.
   - Lecture du flux vidéo du char sélectionné.
   - Affichage des informations du char : nom, groupe, description.
   - Gestion multi-utilisateurs et affichage temps réel.

4. **Interface administrateur**
   - Gestion des chars et caméras.
   - Consultation des statistiques en temps réel (nombre de chars actifs, position, vitesse).
   - Historique des données et export CSV ou JSON.
   - Gestion des alertes (ex. char hors parcours, perte de signal).

### 2.2. Fonctionnalités secondaires / optionnelles

- Notification au public (“Le char arrive près de la place centrale”).
- Vote pour le meilleur char directement depuis l’interface.
- Synchronisation des vidéos et positions pour créer un replay interactif après l’événement.
- Tableau de bord analytique pour les organisateurs : vitesse moyenne, temps de parcours, fréquentation.
- Support multi-plateforme (desktop et mobile via PWA).

## 3. Architecture technique

### 3.1. Matériel embarqué

- Microcontrôleur / microordinateur : Raspberry Pi ou ESP32.
- Module GPS (ex. NEO-6M ou NEO-M9N).
- Module de communication longue portée (LoRa) ou 4G selon la disponibilité du réseau.
- Caméra embarquée (optionnelle si transmission en direct).
- Alimentation autonome (batterie ou connexion au char).
- Boîtier de protection pour conditions extérieures.

### 3.2. Communication et réseau

- LoRa pour la transmission des positions GPS en quasi temps réel.
- 4G si streaming vidéo en direct est souhaité.
- Passerelle centrale (Raspberry Pi ou serveur) recevant les données LoRa.
- Stockage temporaire des vidéos sur SD ou microcontrôleur si transmission directe impossible.
- Serveur web central pour traitement, stockage et diffusion.

### 3.3. Serveur et backend

- API REST pour réception des données GPS.
- Base de données pour positions, utilisateurs et caméras (MySQL, PostgreSQL ou MongoDB).
- WebSocket ou MQTT pour diffusion temps réel vers le site.
- Authentification sécurisée pour les administrateurs (JWT).
- Gestion des droits et rôles (admin / spectateur).

### 3.4. Frontend web

- Carte interactive (Leaflet ou Google Maps).
- Visualisation des positions GPS.
- Lecture vidéo en direct ou lecture différée.
- Interface responsive pour mobile et desktop.
- Possibilité de filtrer par char, groupe ou type d’animation.

## 4. Contraintes

### 4.1. Contraintes techniques

- Couverture réseau suffisante pour tout le parcours.
- Autonomie des appareils (batterie) suffisante pour la durée du défilé.
- Protection contre les intempéries (pluie, poussière).
- Sécurité des flux : JWT pour API, HTTPS pour site web.
- Gestion de la charge serveur en cas de forte affluence sur le site web.

### 4.2. Contraintes légales et éthiques

- Respect de la vie privée : vidéos uniquement des chars et non des spectateurs sans autorisation.
- Conformité RGPD pour la collecte de données personnelles.
- Consentement pour diffusion vidéo et enregistrement de participants si nécessaire.

## 5. Livrables

- Prototype complet embarqué : microcontrôleur + GPS + caméra.
- Serveur central fonctionnel avec base de données.
- Site web interactif pour le public.
- Documentation technique complète.
- Guide d’installation et manuel utilisateur.
- Rapport TFE détaillé (architecture, choix techniques, tests, améliorations futures).

## 6. Tests et validation

- Test en environnement contrôlé pour la géolocalisation.
- Test de transmission LoRa / 4G sur le parcours du carnaval.
- Test de l’interface web sur plusieurs navigateurs et mobiles.
- Simulation de perte de signal et récupération.
- Vérification des droits d’accès et sécurité JWT.

## 7. Améliorations possibles

- Ajouter plusieurs caméras par char avec multi-angle.
- Algorithme de détection de vitesse et alertes automatiques.
- Application mobile dédiée avec notifications.
- Historique complet des parcours pour analyse statistique.
- Intégration d’un système de vote pour le public.

## 8. Planning prévisionnel

| Étape | Durée estimée |
|-------|---------------|
| Étude du cahier des charges | 1 semaine |
| Choix matériel et achat | 1 semaine |
| Développement backend / API | 2–3 semaines |
| Développement frontend web | 2–3 semaines |
| Développement embarqué (GPS / caméra) | 3 semaines |
| Tests et intégration | 2 semaines |
| Documentation et finalisation | 1 semaine |

## 9. Budget prévisionnel

- Modules GPS + LoRa : 30–100 € / char
- Caméra embarquée : 30–80 € / char
- Microcontrôleur / Raspberry Pi : 40–100 € / char
- Serveur VPS / hébergement : 20–50 €
- Divers (câbles, batteries, boîtiers) : 50–100 €
- Total estimé : 150–400 € par char selon configuration

https://www.amazon.com.be/-/en/gp/product/B0BZN2DNR9/ref=sw_img_1?smid=A2R18JK90QTW4&psc=1

https://claude.ai/chat/f743e49e-8fca-4a4a-88b7-afd0f0326c24
theo2
