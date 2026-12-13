# Suivi muscu – installation

## 1. Firebase (une fois)
1. console.firebase.google.com → Créer un projet `suivi-muscu` (sans Analytics).
2. Build → Authentication → Get started → activer **Email/Password**.
3. Authentication → Settings → Authorized domains → ajouter `martisthenic.github.io`.
4. Build → Firestore Database → Create database → **eur3 (Europe)** → mode production.
5. Firestore → onglet **Rules** → coller le contenu de `firestore.rules` (avec vos deux adresses en minuscules) → Publish.
6. Paramètres du projet → Vos applications → Web `</>` → copier `firebaseConfig` dans `config.js`.

## 2. Mise en ligne
GitHub → dépôt `suivi-muscu` → Settings → Pages → Source : *Deploy from a branch*, branche `main`, dossier `/ (root)` → Save.
Adresse : https://martisthenic.github.io/suivi-muscu/

## 3. Sur chaque iPhone
1. Ouvrir l'adresse dans **Safari** → Créer mon compte (adresse autorisée dans les règles).
2. Données → Restaurer une sauvegarde → choisir son fichier `suivi-muscu-sauvegarde-<prénom>.json`.
3. Bouton Partager → **Sur l'écran d'accueil**.

Hors réseau à la salle, la saisie fonctionne : elle se synchronise au retour du réseau.
