# Write

Une application minimaliste de prise de notes. Simple, rapide, et fonctionne entièrement hors ligne.

Version 1.0.0

## Description

Write est une Progressive Web App (PWA) conçue pour prendre des notes de manière simple et efficace. L'application fonctionne entièrement dans le navigateur, stocke vos notes localement, et peut être installée sur n'importe quel appareil comme une application native.

### Philosophie

- Minimalisme : interface épurée noir et blanc, sans distraction
- Simplicité : aucune configuration, aucun compte requis
- Confidentialité : toutes vos notes restent sur votre appareil
- Accessibilité : fonctionne sur desktop, mobile et tablette
- Offline-first : aucune connexion Internet nécessaire après installation

## Fonctionnalités

### Notes
- Créer des notes avec titres personnalisés
- Éditeur de texte riche avec formatage (gras, italique, souligné)
- Aperçu du contenu dans la liste (150 premiers caractères)
- Organisation chronologique (les plus récentes en premier)
- Date et heure de dernière modification
- Suppression avec confirmation

### Interface
- Page d'accueil avec liste de toutes les notes
- Bouton flottant pour créer une nouvelle note
- Modal pour saisir le titre avant création
- Éditeur plein écran pour se concentrer sur l'écriture
- Icône minimaliste pour supprimer les notes

### Sauvegarde
- Enregistrement manuel via bouton dédié
- Stockage local dans le navigateur (localStorage)
- Aucune perte de données tant que le cache n'est pas vidé
- Aucune synchronisation cloud (toutes les données restent locales)

### PWA
- Installable comme application native
- Fonctionne entièrement hors ligne
- Icône sur l'écran d'accueil
- Lancement rapide sans navigateur

## Installation

### Utilisation directe

1. Téléchargez tous les fichiers du projet
2. Ouvrez `write.html` dans votre navigateur
3. Commencez à prendre des notes

### Installation comme PWA

#### Sur Mobile (Android/iOS)

1. Ouvrez Write dans Chrome ou Safari
2. Appuyez sur le menu du navigateur
3. Sélectionnez "Ajouter à l'écran d'accueil"
4. L'application apparaît comme une app native

#### Sur Desktop (Chrome/Edge)

1. Ouvrez Write dans Chrome ou Edge
2. Cliquez sur l'icône d'installation dans la barre d'adresse
3. Confirmez l'installation
4. L'application s'ouvre dans sa propre fenêtre

### Hébergement

Pour héberger Write localement :

```bash
# Clonez ou téléchargez le projet
cd write

# Lancez un serveur HTTP local
python -m http.server 8000

# Ou utilisez npx
npx serve

# Puis ouvrez http://localhost:8000
```

Pour déployer en ligne, hébergez les fichiers sur n'importe quel serveur web statique (GitHub Pages, Netlify, Vercel, etc.).

## Structure du projet

```
write/
├── write.html              Application principale
├── manifest.json           Configuration PWA
├── service-worker.js       Cache et fonctionnement offline
├── icon-192.png           Icône 192x192
├── icon-512.png           Icône 512x512
├── generate-icons.html    Générateur d'icônes
└── README.md              Ce fichier
```

## Génération des icônes

Si vous n'avez pas les icônes :

1. Ouvrez `generate-icons.html` dans votre navigateur
2. Téléchargez `icon-192.png` et `icon-512.png`
3. Placez-les dans le dossier du projet

Les icônes sont générées avec un design minimaliste cohérent avec l'application.

## Utilisation

### Créer une note

1. Cliquez sur le bouton "+" en bas à droite
2. Entrez un titre pour votre note
3. Cliquez sur "Créer"
4. Commencez à écrire dans l'éditeur

### Modifier une note

1. Cliquez sur la note dans la liste
2. Modifiez le contenu
3. Cliquez sur "Enregistrer" pour sauvegarder
4. Cliquez sur "Retour" pour revenir à la liste

### Formater le texte

- Sélectionnez du texte
- Cliquez sur B pour gras
- Cliquez sur I pour italique
- Cliquez sur U pour souligné

Ou utilisez les raccourcis clavier :
- Ctrl/Cmd + B : Gras
- Ctrl/Cmd + I : Italique
- Ctrl/Cmd + U : Souligné
- Ctrl/Cmd + S : Enregistrer

### Supprimer une note

- Depuis la liste : cliquez sur l'icône poubelle
- Depuis l'éditeur : cliquez sur le bouton poubelle dans la toolbar
- Confirmez la suppression

## Technologies

- HTML5 : structure de l'application
- CSS3 : design minimaliste avec variables CSS
- JavaScript Vanilla : logique applicative sans framework
- localStorage : stockage local des notes
- contenteditable : éditeur de texte riche
- Service Worker : cache et fonctionnement offline
- Web App Manifest : configuration PWA

## Compatibilité

### Navigateurs supportés

- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Systèmes d'exploitation

- Windows 10/11
- macOS 10.15+
- Linux (toutes distributions récentes)
- Android 8+
- iOS 14+

## Confidentialité et sécurité

- Aucune donnée n'est envoyée à un serveur distant
- Aucun tracking, analytics ou cookies tiers
- Toutes les notes sont stockées localement dans votre navigateur
- Aucun compte utilisateur requis
- Code source ouvert et auditable

## Limitations

- Les notes sont stockées localement uniquement (pas de synchronisation entre appareils)
- La capacité de stockage dépend du navigateur (généralement 5-10 MB)
- Vider le cache du navigateur supprime toutes les notes
- Pas de sauvegarde automatique (enregistrement manuel requis)

## Sauvegarde des données

Pour sauvegarder vos notes :

1. Ouvrez les outils de développement (F12)
2. Allez dans l'onglet "Application" ou "Stockage"
3. Trouvez "Local Storage"
4. Copiez la valeur de la clé "write-notes"
5. Sauvegardez ce texte dans un fichier

Pour restaurer :

1. Ouvrez les outils de développement
2. Allez dans "Local Storage"
3. Modifiez la clé "write-notes" avec votre sauvegarde
4. Rechargez la page

## Développement

### Prérequis

Aucun outil de build nécessaire. L'application est écrite en HTML/CSS/JavaScript pur.

### Modification

1. Ouvrez `write.html` dans un éditeur de texte
2. Modifiez le code selon vos besoins
3. Testez dans un navigateur
4. Pour la PWA, testez avec un serveur local HTTPS

### Structure du code

Le fichier `write.html` contient :
- HTML : structure de la page
- CSS : styles dans la balise `<style>`
- JavaScript : logique dans la balise `<script>`

Tout est contenu dans un seul fichier pour simplifier le déploiement.

## Contribution

Les contributions sont bienvenues. Pour contribuer :

1. Forkez le projet
2. Créez une branche pour votre fonctionnalité
3. Committez vos changements
4. Poussez vers votre fork
5. Ouvrez une Pull Request

## Roadmap

Fonctionnalités envisagées pour les versions futures :

- Mode sombre
- Recherche dans les notes
- Export en Markdown/PDF
- Import/Export de toutes les notes
- Catégories ou tags
- Tri personnalisable
- Sauvegarde automatique optionnelle
- Synchronisation cloud optionnelle

## Auteur

Nathan VOGLOSSOU

## Support

Pour signaler un bug ou demander une fonctionnalité, ouvrez une issue sur le dépôt GitHub.

## Remerciements

Merci à tous ceux qui utilisent Write et contribuent à son amélioration.

---

Write - Prenez des notes simplement
