# ♻️ GreenMak — MVP PWA éco-responsable

> Plateforme d'économie circulaire qui **valorise les déchets recyclés en produits utiles**, en mettant en avant l'énergie renouvelable et la durabilité.
> **100 % client-side** — aucun backend, aucune base de données, aucun BaaS.

**🔗 Démo en ligne (lien cliquable) :** https://claude.ai/code/artifact/bb2bc2e3-82ab-49b0-a173-2f486d05b033

<p align="center">
  <img src="screenshots/home.png" width="220" alt="Accueil"/>
  <img src="screenshots/tri-detail.png" width="220" alt="Guide de tri"/>
  <img src="screenshots/market.png" width="220" alt="Marketplace"/>
</p>

---

## ✨ Fonctionnalités

L'application s'articule autour d'une **bottom bar fixe à 4 entrées** : **Accueil · Explication des tris · Vente & achat · Profil**.

### 🏡 Accueil
- Bannière de mission (recyclage, économie circulaire, énergie renouvelable) illustrée en SVG.
- Indicateurs d'impact (kg valorisés, CO₂ évité, membres).
- Produits recyclés **en vedette** + **annonces récentes** de matières.
- Accès rapide vers les autres sections.

### 🗂️ Explication des tris
- 7 catégories : **plastique, papier/carton, verre, métal, organique, électronique (DEEE), textile**.
- Pour chaque matière : ce qui se trie ✅, les erreurs à éviter 🚫, les bonnes pratiques 💡 et **l'impact environnemental** chiffré.
- FAQ / astuces pour un tri efficace (accordéons).

### 🛒 Vente & achat
- **Marketplace de produits recyclés** : nom, description, prix, matières valorisées, **empreinte carbone économisée**, note et **profil vendeur**.
- **Plateforme de déchets** : petites annonces (type, quantité, localisation, prix ou gratuité, retrait/livraison, statut *disponible / vendu*).
- **Panier**, **messagerie** vendeur ↔ acheteur (avec réponse simulée), filtres par catégorie, publication d'annonce.
- **Badges de durabilité** visibles partout (♻️ recyclé, −kg CO₂, gratuit…).

### 👤 Profil
- Fiche utilisateur (avatar, bio, badge éco-citoyen), statistiques.
- Historique : **mes annonces / mes achats**.
- **Paramètres** : thème (auto / clair / sombre), langue (FR / EN), notifications, géolocalisation.
- **Réservé aux membres** — un invité est redirigé vers la connexion.

### 🚪 Mode invité
Navigation libre sur **Accueil**, **Tri** et la **consultation** de la marketplace.
Les actions qui nécessitent un compte (ajouter au panier, contacter un vendeur, publier, accéder au profil) **redirigent vers une page de connexion / inscription** — gestion des utilisateurs **simulée en `localStorage`**.

---

## 🧭 Choix techniques (brefs)

| Contrainte | Décision | Pourquoi |
|---|---|---|
| PWA installable & offline | `manifest.json` + `service-worker.js` (app-shell précaché, *stale-while-revalidate*) | Fonctionne hors-ligne, installable mobile & desktop. |
| Aucun backend / BaaS | Données **MOCK** en objets JS + persistance **`localStorage`** | 100 % navigateur, zéro dépendance serveur. |
| Frontend | **Un seul fichier autonome** (`index.html`) — HTML + CSS + JS *vanilla*, rendu SPA maison | **Zéro build, zéro dépendance externe** → déployable tel quel, entièrement hors-ligne, et embarquable comme démo. Le cahier des charges suggérait React/Vue + Tailwind ; le rendu SPA maison offre ici le **même modèle par composants** (fonctions de vue + délégation d'événements) sans chaîne de build, ce qui garantit l'exigence « aucune ressource externe ». |
| Images | **SVG inline** générés par code (bannières, illustrations de tri, produits, avatars, icônes) | Aucune ressource externe, net à toute résolution, poids minimal. |
| Sécurité | Échappement systématique (`esc()`) de tout contenu saisi (messages, publication, profil) | Prévention **XSS** côté client. |
| Thème | Tokens CSS + `data-theme` piloté par l'utilisateur **et** `prefers-color-scheme` | Clair **et** sombre, tons naturels apaisants. |

---

## 📁 Structure du projet

```
GREENMAK/
├── index.html            # Application complète (HTML + CSS + JS, SPA autonome)
├── manifest.json         # Manifeste PWA (nom, icônes, thème, raccourcis)
├── service-worker.js     # Cache offline (app-shell + stale-while-revalidate)
├── icons/
│   ├── icon.svg          # Icône vectorielle (source)
│   ├── icon-192.png      # Icône PWA 192×192
│   ├── icon-512.png      # Icône PWA 512×512
│   └── icon-maskable.png # Icône maskable 512×512
├── screenshots/          # Aperçus de l'interface
└── README.md
```

### Organisation du code (`index.html`)
1. **Tokens & styles** — palette éco (vert forêt, océan, terre) + thèmes clair/sombre.
2. **Icônes & imagerie SVG** — icônes d'interface, illustrations, avatars, vignettes produits/déchets.
3. **Données MOCK** — `CATS` (catégories), `USERS`, `PRODUCTS`, `WASTE`, `FAQ`.
4. **État & persistance** — `state` + helpers `store`/`save` sur `localStorage`.
5. **Navigation** — pile d'historique, bottom-bar, garde d'authentification (`requireAuth`).
6. **Vues** — une fonction par écran (accueil, tri, marketplace, produit, panier, messagerie, profil, auth…).
7. **Actions** — panier, favoris, messagerie, auth simulée, publication.
8. **PWA** — enregistrement du service worker.

---

## 🚀 Lancer en local

Un simple serveur statique suffit (le service worker exige `http(s)`, pas `file://`) :

```bash
# Python
python3 -m http.server 8080

# ou Node
npx serve .
```
Puis ouvrez **http://localhost:8080**.

## 🌍 Déploiement (hébergement statique, gratuit)

Le projet étant **sans build**, il se déploie tel quel :

- **GitHub Pages** — *Settings → Pages → Deploy from branch* (racine du dépôt). L'app est en ligne en quelques minutes.
- **Netlify / Vercel / Cloudflare Pages** — glisser-déposer le dossier ou connecter le dépôt ; **aucune commande de build**, dossier de publication = racine (`/`).
- **Tout serveur statique** (Nginx, Apache, S3…) — copiez les fichiers ; servez `index.html` en fallback SPA.

> ℹ️ Sur un domaine `https`, l'app devient **installable** (« Ajouter à l'écran d'accueil ») et fonctionne **hors-ligne**.

---

## 🔒 Sécurité & confidentialité
- Aucune donnée n'est transmise à un serveur : la session, le panier, les favoris et les messages restent **dans le navigateur** (`localStorage`).
- Tout texte saisi par l'utilisateur est **échappé** avant affichage (protection XSS).
- L'authentification est **simulée** à des fins de démonstration (aucun mot de passe réel n'est stocké de façon exploitable).

## 🎨 Identité visuelle
Palette naturelle et apaisante — **vert forêt** `#2E7D5B`, **bleu océan** `#1E7A8C`, **terre/argile** `#C46B3D` sur des neutres sable teintés de sauge — avec un thème sombre complet. Typographie système soignée, badges de durabilité, interface **mobile-first** et accessible (focus visibles, `aria-*`, `prefers-reduced-motion`).

---

*MVP de démonstration — données fictives, 100 % front-end.* 🌱
