# Write

App minimaliste de prise de notes — PWA, sync GitHub Gist, auto-save.

## Liens

- **App** : https://voglossou.github.io/write/write.html
- **Repo** : https://github.com/VOGLOSSOU/write
- **Gist de sauvegarde** : https://gist.github.com/VOGLOSSOU/87009a1eb55375d94b82b31d03a383a1

## Comment ça marche

### Stockage des notes

Les notes sont stockées à deux endroits :

1. **localStorage** — stockage local dans le navigateur, instantané
2. **GitHub Gist privé** — sauvegarde cloud, sync automatique

Quand tu écris :
- 2 secondes après l'arrêt de frappe → sauvegarde automatique en local
- Toutes les 30 secondes → sync silencieuse vers le Gist (si des changements sont en attente)
- Bouton "Enregistrer" → sauvegarde immédiate + sync Gist instantanée

Au démarrage de l'app, le contenu local et le Gist sont fusionnés automatiquement — la version la plus récente de chaque note gagne.

### Configurer la sync GitHub Gist

1. Va sur `github.com/settings/tokens` → **Tokens (classic)**
2. Génère un token avec la permission **`gist`** uniquement
3. Dans l'app, clique sur le bouton **GitHub** en haut à droite
4. Entre ton token → l'app crée un Gist privé et y sauvegarde toutes tes notes

### Restaurer ses notes sur un nouvel appareil

1. Ouvre l'app → clique sur **GitHub**
2. Entre ton token + le Gist ID : `87009a1eb55375d94b82b31d03a383a1`
3. Tes notes se chargent automatiquement

## Fonctionnalités

### Éditeur
- Titres H1, H2
- Gras, italique
- Listes à puces
- Blocs citation
- Compteur de mots en temps réel
- Toolbar collante (reste visible en scrollant)

### Épisodes et sommaire
Pour garder lisibles les longs fichiers thématiques :
- **+ Épisode** ajoute à la fin de la note un séparateur, un titre et la date du jour. Tu choisis le style du titre (grand titre, sous-titre ou texte en gras) ; l'app retient le dernier choix.
- **☰ Sommaire** liste tous les titres de la note (H1, H2 et lignes entièrement en gras, y compris dans les anciennes notes). Un clic sur un titre y emmène directement. Sur grand écran, le sommaire reste ouvert à côté du texte.

### Raccourcis clavier

| Raccourci | Action |
|---|---|
| Ctrl+S | Enregistrer |
| Ctrl+1 | Titre H1 |
| Ctrl+2 | Sous-titre H2 |
| Ctrl+B | Gras |
| Ctrl+I | Italique |
| Ctrl+L | Liste à puces |
| Ctrl+Q | Citation |
| Ctrl+E | Nouvel épisode (dernier style de titre utilisé) |
| Ctrl+O | Ouvrir / fermer le sommaire |
| Échap | Fermer les modals |

### PWA

L'app est installable comme une app native :
- **Android** : Chrome → menu → "Ajouter à l'écran d'accueil"
- **iOS** : Safari → partager → "Sur l'écran d'accueil"
- **Desktop** : icône d'installation dans la barre d'adresse (Chrome/Edge)

## Structure

```
write/
├── write.html          App complète (HTML + CSS + JS dans un seul fichier)
├── manifest.json       Config PWA
├── service-worker.js   Cache offline
├── icon-192.png
└── icon-512.png
```

## Lancer en local

```bash
git clone https://github.com/VOGLOSSOU/write.git
cd write
python3 -m http.server 8080
# Ouvrir http://localhost:8080/write.html
```

> Ne pas ouvrir `write.html` directement via `file://` — le Service Worker et la sync GitHub ne fonctionneront pas.

---

Nathan VOGLOSSOU
