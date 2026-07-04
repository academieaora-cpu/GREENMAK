# ♻️ GreenMak — MVP PWA éco-responsable

> Plateforme d'économie circulaire qui **valorise les déchets recyclés en produits utiles**, en mettant en avant l'énergie renouvelable et la durabilité — avec un **accent particulier sur le plastique**.
> **100 % client-side** — aucun backend, aucune base de données, aucun BaaS.

**🔗 Démo en ligne (lien cliquable) :** https://claude.ai/code/artifact/bb2bc2e3-82ab-49b0-a173-2f486d05b033

<p align="center">
  <img src="screenshots/home.png" width="210" alt="Accueil"/>
  <img src="screenshots/tri.png" width="210" alt="Explication des tris + scanner"/>
  <img src="screenshots/transform.png" width="210" alt="Parcours de transformation"/>
  <img src="screenshots/market.png" width="210" alt="Marketplace"/>
</p>

---

## ✨ Fonctionnalités

Bottom bar fixe à **4 entrées** — **Accueil · Explication des tris · Vente & achat · Profil** — et **navigation par swipe horizontal** entre les onglets.

### 🏡 Accueil
- Bannière de mission (recyclage, économie circulaire, énergie renouvelable).
- Indicateurs d'impact + **bloc « Focus plastique »** et **accès direct au scanner**.
- Produits recyclés **en vedette** (plastique en tête) + annonces récentes.

### 🗂️ Explication des tris
- 📸 **Scanner mon déchet** : la caméra filme l'objet, l'app identifie la matière et affiche **son parcours de transformation** étape par étape (repli photo/exemple si la caméra n'est pas disponible).
- 🔎 **Barre de recherche** de matière.
- **Mise en avant du plastique** (carte « Priorité n°1 ») puis les autres matières en liste claire.
- Guides détaillés par matière (ce qui se trie ✅, à éviter 🚫, bonnes pratiques 💡, impact chiffré) + FAQ.

### 🛒 Vente & achat
- **Marketplace de produits recyclés** (prix en **FCFA**, matières valorisées, **CO₂ économisé**, vendeur).
- **Plateforme de déchets** : annonces (type, quantité, localisation, prix/gratuité, retrait/livraison, statut).
- **Panier**, **messagerie** vendeur ↔ acheteur, filtres par catégorie (plastique en premier), publication d'annonce.

### 👤 Profil
- Auth **simulée en `localStorage`**, historiques, badge éco-citoyen.
- **Paramètres** : thème (auto/clair/sombre), langue (FR/EN), notifications, géoloc, **bouton d'installation de la PWA**.
- **Réservé aux membres** — un invité est redirigé vers la connexion.

### 🚪 Mode invité
Navigation libre (Accueil, Tri, scanner, consultation de la marketplace). Les actions nécessitant un compte (panier, contact vendeur, publication, profil) redirigent vers la connexion.

### 📲 PWA
`manifest.json` + `service-worker.js` (app-shell précaché, offline), icônes générées, **installable** sur mobile & desktop. Invite d'installation native gérée (`beforeinstallprompt`) + bouton manuel dans les paramètres.

---

## 💶 Devise
Tous les prix sont affichés en **FCFA (Franc CFA / XOF)** — formatés avec séparateur de milliers, `Gratuit` pour les dons. Les localisations des annonces sont situées en Afrique de l'Ouest (Dakar, Abidjan, Cotonou, Lomé).

## 🖼️ À propos des images
Toutes les illustrations (bannières, matières, produits, avatars, étapes de transformation) sont des **SVG intégrés au projet**, générés par code — **aucune ressource externe**, net à toute résolution, offline. Ce choix respecte l'exigence « aucune dépendance externe » d'une PWA hors-ligne (un vrai fichier photo imposerait soit un CDN, soit un poids en base64 conséquent). Pour brancher de vraies photos plus tard : déposez-les dans `images/` et remplacez les appels `productArt()` / `wasteArt()` par les chemins correspondants.

---

## 🧭 Choix techniques (brefs)

| Contrainte | Décision | Pourquoi |
|---|---|---|
| PWA installable & offline | `manifest.json` + service worker | Hors-ligne, installable mobile & desktop. |
| Aucun backend / BaaS | Données **MOCK** en objets JS + **`localStorage`** | 100 % navigateur. |
| Frontend | **Fichier autonome** (HTML + CSS + JS *vanilla*, SPA maison) | Zéro build, zéro dépendance externe, déployable tel quel, embarquable comme démo. |
| Scanner déchet | `getUserMedia` (caméra) → capture canvas → analyse simulée locale | Aucune image envoyée ; repli fichier/exemple si la caméra est bloquée. |
| Sécurité | Échappement systématique (`esc()`) des saisies | Prévention **XSS**. |

---

## 📁 Structure du projet

```
GREENMAK/
├── index.html            # Application complète (HTML + CSS + JS, SPA autonome)
├── manifest.json         # Manifeste PWA
├── service-worker.js     # Cache offline
├── icons/                # Icône SVG + PNG 192/512/maskable
├── .github/workflows/    # Déploiement GitHub Pages (sans build)
├── screenshots/
└── README.md
```

---

## 🚀 Lancer en local
```bash
python3 -m http.server 8080   # ou : npx serve .
```
Ouvrez **http://localhost:8080** (le service worker et la caméra exigent `http(s)`, pas `file://`).

## 🌍 Déploiement (statique, sans build)
- **GitHub Pages** — un workflow (`.github/workflows/deploy-pages.yml`) publie automatiquement la racine. Activez-le une fois via **Settings → Pages → Source : GitHub Actions**. URL : `https://academieaora-cpu.github.io/GREENMAK/`.
- **Netlify / Vercel / Cloudflare Pages** — glisser-déposer, aucune commande de build, dossier de publication = racine.

---

## 🔒 Sécurité & confidentialité
Aucune donnée transmise à un serveur : session, panier, favoris, messages et images du scanner restent **dans le navigateur**. Les saisies sont échappées (anti-XSS). L'authentification est **simulée** pour la démonstration.

## 🎨 Identité visuelle
Palette naturelle — **vert forêt** `#2E7D5B`, **bleu océan** `#1E7A8C`, **terre** `#C46B3D` sur neutres sable-sauge — thème sombre complet, badges de durabilité, **mobile-first** accessible (focus visibles, `aria-*`, `prefers-reduced-motion`).

---

*MVP de démonstration — données fictives, 100 % front-end.* 🌱
