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

### Hors ligne
- L'app s'ouvre sans réseau (copie gardée par le service worker) et tout ce qui est écrit est enregistré sur l'appareil.
- Le bouton GitHub affiche « Hors ligne » ; les changements restent en attente (un envoi raté n'est jamais considéré comme fait).
- Au retour du réseau, et à chaque ouverture de l'app : l'app récupère le Gist, garde la version la plus récente de chaque fichier, puis renvoie ce que le Gist n'a pas encore.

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

### Fichiers et épisodes
- Un **fichier** = un thème. Il s'ouvre sur une grille de **cartes**, une par épisode (titre, date, début du texte, nombre de mots).
- Un clic sur une carte ouvre l'épisode seul dans l'éditeur ; **+** crée un nouvel épisode. Un épisode laissé vide est supprimé en revenant aux cartes.
- La barre de recherche filtre les cartes du fichier (titre et texte, sans tenir compte des accents) et surligne le passage trouvé.
- Tri : plus récents d'abord, ou ordre d'écriture.
- Le nom du fichier se modifie directement en haut de la grille.
- Chaque épisode peut porter une **étiquette** (Livre, Podcast, Pensée) ; des filtres en haut de la grille n'affichent qu'un type.
- **Estimations** : ~250 mots par page de livre, ~150 mots par minute à l'oral (affichées sur les cartes, en haut du fichier et en bas de l'éditeur).
- **Historique** (bouton dans l'éditeur) : anciennes versions de l'épisode, gardées sur l'appareil (à l'ouverture, toutes les 10 min d'écriture, avant un gros remplacement) et retrouvables dans l'historique du Gist GitHub. Un clic restaure une version ; le texte actuel reste dans l'historique.
- **Collage protégé** : le collage garde les paragraphes et s'annule avec Ctrl+Z. Si un collage (ou une frappe) remplace 30 mots ou plus, un bouton « Annuler » permet de tout remettre.
- **Mode concentration** (bouton ou Ctrl+Maj+F, Échap pour sortir) : plein écran, il ne reste que le texte.

### Apparence
Thème « Encre & papier » (fond papier, encre, accent bleu, texte en Literata). Le thème se choisit en haut à droite : **Clair**, **Sombre** ou **Auto** (suit le réglage de l'appareil, par défaut).

L'accueil affiche un résumé (fichiers, épisodes, mots), les fichiers et livres en grille, et une recherche (nom du fichier ou titre d'un épisode).

Les anciens fichiers (un seul long texte) sont découpés automatiquement en cartes au premier lancement : chaque titre H1 ou ligne entièrement en gras commence un épisode (les H2 restent à l'intérieur ; un texte sans H1 ni gras est découpé sur ses H2). Le texte d'origine est conservé : un lien en bas de la grille permet de le récupérer dans une carte.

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
| Ctrl+Maj+F | Mode concentration |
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
