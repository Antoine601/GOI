# ANTOINE GOI

**Entreprendre · Développer · Construire**

Portfolio personnel d’Antoine Goi — identité, parcours, passions et projets.

[![Site](https://img.shields.io/badge/site-goi.vitagroup.fr-1f6f5b?style=for-the-badge)](https://goi.vitagroup.fr/)
[![GitHub](https://img.shields.io/badge/GitHub-Antoine601-181717?style=for-the-badge&logo=github)](https://github.com/Antoine601)
[![VitaGroup](https://img.shields.io/badge/VitaGroup-vitagroup.fr-3d5a80?style=for-the-badge)](https://vitagroup.fr)
[![Public](https://img.shields.io/badge/repo-GOI-3d816f?style=for-the-badge)](https://github.com/Antoine601/GOI)
[![Source](https://img.shields.io/badge/sources-GOI--Source-6b4f3a?style=for-the-badge)](https://github.com/Antoine601/GOI-Source)

Site en ligne : **[https://goi.vitagroup.fr](https://goi.vitagroup.fr/)**

Le dépôt public [Antoine601/GOI](https://github.com/Antoine601/GOI) présente le projet.  
Les sources sont dans [Antoine601/GOI-Source](https://github.com/Antoine601/GOI-Source).

---

## À propos

Je suis Antoine, élève en première **STI2D**, originaire d’**Issy-les-Moulineaux**. Je m’intéresse à l’entrepreneuriat, à la technologie et à tout ce qui se construit concrètement.

Je suis curieux, spontané et sociable. J’aime rassembler, décider et apprendre en faisant — sur l’eau, en montagne, ou autour d’un projet. Je réfléchis aussi à un **BPJEPS Motonautisme** plutôt qu’à une terminale classique. Ce n’est pas encore décidé.

En dehors du code : ski, surf, nautisme, street workout, voyages, musique, et l’envie de rencontrer des gens qui maîtrisent vraiment leur sujet.

**La meilleure façon d’apprendre, c’est d’agir, de rencontrer, et de construire.**

---

## Le site

Ce projet est le portfolio publié sur [goi.vitagroup.fr](https://goi.vitagroup.fr/). Il présente qui je suis, mon parcours, mes passions, mes projets et ma vision.

### Fonctionnalités

- Accueil immersif : hero, boot screen, animations, curseur et fond ambiant
- Parcours bilingue français / anglais
- Pages projet dédiées, avec un aperçu de la hero du site du projet lorsqu’un lien est renseigné
- Réseaux sociaux configurables depuis l’administration
- Formulaire de contact relié à l’API
- Administration privée pour modifier le contenu du site, avec traduction français → anglais
- SEO soigné : meta description, mots-clés, sitemap détaillé, JSON-LD `ProfilePage` / `mainEntity`, `llms.txt`

### Projets présentés

| Projet | Ce que c’est |
|---|---|
| **VitaGroup** | Cadre entrepreneurial pour faire grandir plusieurs projets. [vitagroup.fr](https://vitagroup.fr) |
| **TradePulse** | Projet autour de la lecture des marchés. [tradepulse.fr](https://tradepulse.fr) |
| **Revamply** | Outil pour repérer des sites vieillissants, puis les rénover. |
| **Twoine** | Outil open source pour gérer et déployer des sites. [GitHub](https://github.com/Antoine601/Twoine) |
| **Bal’Top** | Jeu multijoueur en ligne pour classer ses amis. [baltop.vitagroup.fr](https://baltop.vitagroup.fr) |
| **Briance** | Projet de l’écosystème VitaGroup, encore à présenter. |
| **En Lumière** | Podcast autour des jeunes entrepreneurs et de leurs expériences. |

---

## Technologies

| Couche | Stack |
|---|---|
| Frontend | React 19, Vite 8, Tailwind CSS 4, Framer Motion, Lenis, Lucide |
| Backend | Node.js 20, Express 5, Helmet, Zod, Nodemailer, JWT |
| Admin | React 19, Vite 8, Tailwind CSS 4 |
| SEO | prerender, sitemap, robots.txt, JSON-LD, Open Graph |

---

## Structure

```text
GOI-Source/
├── frontend/          # Portfolio public
│   ├── public/        # favicon, sitemap, robots, llms.txt, og-image
│   ├── scripts/       # prerender SEO après le build
│   └── src/           # UI, animations, contenu, SEO
├── backend/           # API Express
│   └── src/
│       ├── data/      # site-config.json
│       ├── routes/    # site, contact, metrics, admin
│       └── services/  # config, mail, stockage, aperçu hero
├── admin/             # Interface d’administration
├── .gitignore
└── README.md
```

Ports locaux :

| Service | Port |
|---|---|
| Frontend | `5189` |
| Backend | `3089` |
| Admin | `4089` |

---

## Prérequis

- **Node.js** >= 20
- **npm** (ou pnpm)
- Un fichier `backend/.env` créé à partir de `.env.example`

---

## Installation

```bash
git clone https://github.com/Antoine601/GOI-Source.git
cd GOI-Source

cd backend && npm install && cp .env.example .env
cd ../frontend && npm install && cp .env.example .env
cd ../admin && npm install && cp .env.example .env
```

Dans `backend/.env`, renseigne au minimum :

- `ADMIN_PASSWORD` et `JWT_SECRET` avant toute exposition publique
- `SMTP_*` et `CONTACT_TO` si le formulaire de contact doit envoyer des e-mails

Ne jamais committer `backend/.env`.

---

## Utilisation

Dans trois terminaux :

```bash
# API
cd backend && npm run dev

# Portfolio
cd frontend && npm run dev

# Administration
cd admin && npm run dev
```

Puis ouvrir :

- Portfolio : [http://localhost:5189](http://localhost:5189)
- Admin : [http://localhost:4089](http://localhost:4089)
- Santé de l’API : [http://localhost:3089/api/health](http://localhost:3089/api/health)

### Build

```bash
cd frontend && npm run build
cd ../admin && npm run build
cd ../backend && npm start
```

Le build frontend lance aussi `scripts/prerender-seo.mjs` pour générer les pages SEO, le sitemap et les métadonnées.

---

## API

| Méthode | Route | Rôle |
|---|---|---|
| `GET` | `/api/health` | Vérifier que l’API répond |
| `GET` | `/api/site/config` | Contenu public du site |
| `GET` | `/api/site/hero-embed` | Savoir si le site d’un projet peut être intégré |
| `GET` | `/api/site/hero-shot` | Aperçu de la hero d’un site projet |
| `POST` | `/api/contact` | Envoyer un message |
| `POST` | `/api/metrics` | Enregistrer une visite |
| `POST` | `/api/admin/login` | Connexion admin |
| `POST` | `/api/admin/translate` | Traduire un texte du français vers l’anglais |
| `GET` / `PUT` | `/api/admin/config` | Lire ou mettre à jour le contenu |
| `GET` | `/api/admin/messages` | Messages reçus |
| `GET` | `/api/admin/metrics` | Statistiques et erreurs |

---

## SEO

Le site public est pensé pour être trouvé sur **Antoine Goi**, **STI2D**, **BPJEPS**, **BPJEPS Motonautisme**, **Issy-les-Moulineaux**, **VitaGroup**, **Twoine**, **TradePulse**, **Revamply**, **Bal’Top**, ainsi que les passions et projets associés.

Fichiers utiles :

- `frontend/public/sitemap.xml`
- `frontend/public/robots.txt`
- `frontend/public/llms.txt`
- `frontend/src/lib/seo.js`

---

## Auteur

**Antoine Goi**

- Site : [goi.vitagroup.fr](https://goi.vitagroup.fr/)
- GitHub : [Antoine601](https://github.com/Antoine601)
- VitaGroup : [vitagroup.fr](https://vitagroup.fr)
- E-mail : [antoine.goi.pro@gmail.com](mailto:antoine.goi.pro@gmail.com)

Building things, one project at a time.
