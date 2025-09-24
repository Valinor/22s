# Valentin Birthday Game - Docker Setup

## Description
Jeu de shoot'em up "23 Septembre" créé pour l'anniversaire de Valentin, avec effets 3D, animations et musique.

## Démarrage rapide

### Option 1: Avec Docker Compose (recommandé)
```bash
docker-compose up -d --build
```

### Option 2: Avec Docker directement
```bash
# Construire l'image
docker build -t valentin-game .

# Lancer le conteneur
docker run -d -p 4000:4000 --name valentin-birthday-game valentin-game
```

## Accéder au jeu
Une fois le conteneur démarré, ouvrez votre navigateur à l'adresse :
**http://localhost:4000**

## Contrôles du jeu
- **WASD** ou **Flèches** : Déplacer le vaisseau
- **SPACE** : Tirer
- **B** : Combat de boss direct (depuis le menu)

## Fonctionnalités
- ✅ Effet de perspective 3D sur le vaisseau
- ✅ Animation alternée sur l'écran de victoire
- ✅ Musique de fond en boucle
- ✅ 5 vagues d'ennemis + combat de boss
- ✅ 3 types de balles (Simple, Spread, Homing)
- ✅ Système de score et leaderboard

## Arrêter le jeu
```bash
docker-compose down
```

## Ressources utilisées
- **Image**: nginx:alpine (~5MB)
- **RAM**: ~10-20MB
- **CPU**: Très faible utilisation
