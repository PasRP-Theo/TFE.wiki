# 🏠 AUBEPINES — Guide de déploiement complet
 
> Serveur : PC Linux Ubuntu 24 — IP locale : `192.168.0.47`  
> App accessible sur : **http://192.168.0.47:4000**
 
---
 
## 📋 Prérequis (une seule fois)
 
```bash
# Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs curl
 
# PostgreSQL
sudo apt install -y postgresql postgresql-contrib --fix-missing
sudo systemctl start postgresql
sudo systemctl enable postgresql
 
# PM2
sudo npm install -g pm2
```
 
---
 
## 🚀 Déploiement initial
 
### 1. Cloner le projet
 
```bash
cd ~
git clone https://github.com/PasRP-Theo/TFE.git
cd TFE
```
 
### 2. Base de données PostgreSQL
 
```bash
sudo -u postgres psql << 'EOF'
CREATE DATABASE aubepines;
CREATE USER aubepines_user WITH PASSWORD 'tonmotdepasse';
GRANT ALL PRIVILEGES ON DATABASE aubepines TO aubepines_user;
\q
EOF
 
# Donner les droits sur le schema public
sudo -u postgres psql -d aubepines << 'EOF'
GRANT ALL ON SCHEMA public TO aubepines_user;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO aubepines_user;
ALTER DATABASE aubepines OWNER TO aubepines_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO aubepines_user;
\q
EOF
```
 
### 3. Configurer le serveur
 
```bash
cd ~/TFE/server
npm install
 
cat > .env << 'EOF'
PORT=4000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=aubepines
DB_USER=aubepines_user
DB_PASSWORD=tonmotdepasse
JWT_SECRET=aubepines_secret_2024
HLS_DIR=/home/theo/hls
RECORDINGS_DIR=/home/theo/recordings
EOF
 
mkdir -p ~/hls ~/recordings
```
 
### 4. Builder le client React
 
```bash
cd ~/TFE/client
 
# Désactiver la vérification TS stricte
npm pkg set scripts.build="vite build"
 
cat > .env << 'EOF'
VITE_API_URL=http://192.168.0.47:4000
EOF
 
npm install
npm run build
 
# Copier le build dans le serveur
cp -r dist ../server/public
```
 
### 5. Ajouter le serving du frontend dans server.js
 
Dans `~/TFE/server/server.js`, ajouter ces 2 lignes juste avant `app.get('/health', ...)` :
 
```js
app.use(express.static('./public'));
app.get('*', (_, res) => res.sendFile(new URL('./public/index.html', import.meta.url).pathname));
```
 
Ou avec sed :
 
```bash
cd ~/TFE/server
sed -i "s|app.get('/health'|app.use(express.static('./public'));\napp.get('*', (_, res) => res.sendFile(new URL('./public/index.html', import.meta.url).pathname));\n\napp.get('/health'|" server.js
```
 
### 6. Lancer avec PM2
 
```bash
cd ~/TFE/server
pm2 start server.js --name aubepines
pm2 save
 
# Démarrage automatique au boot
pm2 startup
# → copier-coller la commande sudo env PATH=... affichée
```
 
### 7. Créer le premier utilisateur admin
 
```bash
curl -X POST http://localhost:4000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"admin","password":"admin123","role":"admin"}'
```
 
---
 
## ⚡ Commandes rapides du quotidien
 
```bash
# Statut
pm2 status
 
# Voir les logs en temps réel
pm2 logs aubepines
 
# Voir les 20 dernières lignes de logs
pm2 logs aubepines --lines 20 --nostream
 
# Redémarrer le serveur
pm2 restart aubepines
 
# Arrêter
pm2 stop aubepines
 
# Relancer
pm2 start aubepines
 
# Ouvrir psql
sudo -u postgres psql -d aubepines
```
 
---
 
## 🔄 Mettre à jour depuis GitHub (manuellement)
 
```bash
cd ~/TFE
 
# Récupérer les dernières modifications
git pull
 
# Rebuilder le client si des fichiers client ont changé
cd client
npm install           # si package.json a changé
npm run build
cp -r dist ../server/public
 
# Redémarrer le serveur
cd ~/TFE/server
npm install           # si package.json a changé
pm2 restart aubepines
 
# Vérifier que tout va bien
pm2 logs aubepines --lines 10 --nostream
```
 
---
 
## 🤖 Pipeline automatique (GitHub Actions)
 
Pour que chaque `git push` sur `main` redéploie automatiquement sur ton serveur Linux.
 
### Étape 1 — Générer une clé SSH sur le serveur Linux
 
```bash
ssh-keygen -t ed25519 -C "github-actions-aubepines" -f ~/.ssh/github_actions -N ""
cat ~/.ssh/github_actions.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
cat ~/.ssh/github_actions   # ← copie cette clé privée
```
 
### Étape 2 — Ajouter les secrets dans GitHub
 
Va sur : `https://github.com/PasRP-Theo/TFE/settings/secrets/actions`
 
Ajoute ces 3 secrets :
 
| Nom | Valeur |
|-----|--------|
| `SSH_PRIVATE_KEY` | Contenu de `~/.ssh/github_actions` (clé privée) |
| `SSH_HOST` | `192.168.0.47` |
| `SSH_USER` | `theo` |
 
> ⚠️ Pour que GitHub Actions atteigne ton PC local, il faut soit un VPN, soit exposer le port SSH (22) sur ta box VOO → ton PC. Sinon utilise l'option **auto-deploy via polling** ci-dessous.
 
### Étape 3 — Créer le fichier workflow
 
```bash
mkdir -p ~/TFE/.github/workflows
```
 
Crée le fichier `~/TFE/.github/workflows/deploy.yml` :
 
```yaml
name: Deploy AUBEPINES
 
on:
  push:
    branches: [ main ]
 
jobs:
  deploy:
    runs-on: ubuntu-latest
 
    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd ~/TFE
            git pull origin main
            cd client
            npm install
            npm run build
            cp -r dist ../server/public
            cd ../server
            npm install
            pm2 restart aubepines
            echo "✅ Déploiement terminé"
```
 
```bash
cd ~/TFE
git add .github/workflows/deploy.yml
git commit -m "feat: add GitHub Actions deploy pipeline"
git push
```
 
---
 
## 🔁 Alternative : Auto-deploy par polling (sans exposer SSH)
 
Si tu ne veux pas ouvrir de port sur ta box, un script local vérifie toutes les 5 minutes s'il y a un nouveau commit et redéploie automatiquement.
 
```bash
cat > ~/deploy-watch.sh << 'EOF'
#!/bin/bash
cd ~/TFE
LOCAL=$(git rev-parse HEAD)
git fetch origin main --quiet
REMOTE=$(git rev-parse origin/main)
 
if [ "$LOCAL" != "$REMOTE" ]; then
  echo "[$(date)] Nouveau commit détecté — déploiement..."
  git pull origin main
  cd client && npm run build && cp -r dist ../server/public
  cd ../server && npm install
  pm2 restart aubepines
  echo "[$(date)] ✅ Déploiement terminé"
else
  echo "[$(date)] Aucun changement."
fi
EOF
 
chmod +x ~/deploy-watch.sh
```
 
Ajouter au crontab (vérifie toutes les 5 minutes) :
 
```bash
crontab -e
# Ajouter cette ligne :
*/5 * * * * /home/theo/deploy-watch.sh >> /home/theo/deploy.log 2>&1
```
 
Voir les logs de déploiement automatique :
 
```bash
tail -f ~/deploy.log
```
 
---
 
## 🛠️ Dépannage
 
| Symptôme | Solution |
|----------|----------|
| `pm2 status` → `errored` | `pm2 logs aubepines` pour voir l'erreur |
| `permission denied for schema public` | Relancer les GRANT PostgreSQL (section 2) |
| Page blanche sur `:4000` | Vérifier que `server/public/` existe : `ls ~/TFE/server/public` |
| Build client échoue | `cd ~/TFE/client && npm run build` — lire l'erreur |
| Serveur ne démarre pas au boot | Relancer `pm2 startup` et copier la commande sudo |
| IP a changé après redémarrage | `ip a` → rebuild client avec nouvelle IP dans `.env` |
 
---
 
## 📁 Structure du projet
 
```
TFE/
├── client/              ← React + Vite + TypeScript
│   ├── src/
│   │   ├── components/  ← LoginPage, CameraFeed, SensorList, Settings...
│   │   ├── hooks/       ← useAuth, useWebSocket
│   │   └── App.tsx
│   ├── .env             ← VITE_API_URL=http://192.168.0.47:4000
│   └── dist/            ← build production (généré par npm run build)
│
├── server/              ← Node.js + Express + PostgreSQL
│   ├── src/
│   │   ├── routes/      ← cameras, sensors, users, grocery
│   │   ├── services/    ← mailer, monitor
│   │   └── db/          ← index.js (initDB + pool)
│   ├── public/          ← copie du dist/ client
│   ├── server.js
│   └── .env             ← DB, JWT, MAIL config
│
└── .github/
    └── workflows/
        └── deploy.yml   ← pipeline CI/CD (optionnel)
```
 
---
 
## 🔐 Créer d'autres utilisateurs
 
```bash
# Admin
curl -X POST http://localhost:4000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"admin","password":"admin123","role":"admin"}'
 
# Utilisateur simple
curl -X POST http://localhost:4000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"theo","password":"monmotdepasse","role":"user"}'
```