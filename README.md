# NEURAL MIND — V0.1

Phase 1 — Etape 1.1 : Application shell & main dashboard.
Interface Web interactive (Next.js 14 / App Router / React / TypeScript), sans backend ni service externe.

## 1. Structure des dossiers

```
neural-mind-v0.1/
├── app/
│   ├── layout.tsx                 # Structure generale (header, footer, metadonnees)
│   ├── page.tsx                   # Tableau de bord (point d'entree)
│   ├── globals.css                # Design system complet (palette, composants, responsive)
│   ├── not-found.tsx              # Page 404
│   ├── profile/
│   │   └── page.tsx               # Zone profil (nom local, sans authentification)
│   └── modules/
│       └── [slug]/
│           └── page.tsx           # Ecrans des 6 modules (routes statiques)
├── components/
│   ├── SiteHeader.tsx             # Barre de navigation principale (client)
│   ├── MobileMenu.tsx             # Menu mobile ouvrable/fermable
│   ├── ProfileMenu.tsx            # Menu profil (dropdown)
│   ├── DashboardClient.tsx        # Tableau de bord interactif (recherche, filtres)
│   ├── ModuleCard.tsx             # Carte de module reutilisable
│   ├── ModuleScreen.tsx           # Coquille d'ecran de module reutilisable
│   ├── EmptyState.tsx             # Etat vide explicite
│   └── icons.tsx                  # Bibliotheque d'icones SVG legere (aucune dependance)
├── data/
│   └── modules.ts                 # Donnees des 6 modules (types inclus)
├── package.json
├── next.config.mjs
├── tsconfig.json
└── next-env.d.ts
```

## 2. Installation et lancement

Prerequis : Node.js 18.17+ et npm.

```bash
cd neural-mind-v0.1
npm install
npm run dev
```

Ouvrir ensuite http://localhost:3000

Autres commandes :

```bash
npm run build   # build de production
npm run start   # serveur de production (apres build)
```

## 3. Tests a effectuer

1. Dashboard : le message de bienvenue, la barre de recherche, les 6 cartes et les 3 sections s'affichent.
2. Recherche : taper "learning" -> Learning Engine reste visible, les autres cartes disparaissent ; taper "xyz" -> etat vide "Aucun module ne correspond" ; le bouton Effacer vide le champ.
3. Navigation : cliquer chaque carte ouvre l'ecran du module ; l'onglet actif est visible dans la barre de navigation ; le logo revient au tableau de bord.
4. Retour : sur un ecran module, "Retour au tableau de bord" fonctionne.
5. Menu mobile (largeur < 1080 px) : le bouton burger ouvre/ferme le menu ; chaque lien navigue et ferme le menu.
6. Profil : le menu "Profil" s'ouvre/se ferme ; la page profil permet de modifier le nom affiche (persiste via localStorage).
7. Responsive : verifier ordinateur, tablette (~768 px), smartphone (~390 px) : aucun debordement horizontal, cartes lisibles.
8. 404 : ouvrir /modules/inconnu -> page introuvable avec retour au tableau de bord.

## 4. Limitations connues (voulues a cette etape)

- Aucun backend, aucune authentification reelle, aucune base de donnees distante.
- Neural Space 2D/3D, moteur de connexions, Deep Exploration, Neural Cards : non developpes (etapes suivantes).
- Learning Engine, Neural AI Core, import documentaire, paiements : non developpes.
- Les sections "Reprendre mon apprentissage", "Mes espaces de connaissances" et "Activite recente" affichent un etat vide explicite : aucune statistique inventee.
- Le nom du profil est stocke localement (localStorage) et reste sur l'appareil.

## 5. Version

NEURAL MIND V0.1 — Phase 1, Etape 1.1 (application shell & main dashboard).
