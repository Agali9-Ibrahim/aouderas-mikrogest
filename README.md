# Aouderas MikroGest — socle de développement v0.2

Projet de plateforme de gestion multi-entreprises MikroTik RouterOS v6/v7.

## Inclus dans ce livrable

- Prototype d'interface Web existant (`frontend-prototype.html`).
- API Fastify/TypeScript avec endpoints santé, authentification, routeurs, lots de tickets et vendeurs.
- PostgreSQL et schéma Prisma multi-tenant.
- Rôles `SUPER_ADMIN`, `TENANT_ADMIN`, `OPERATOR`, `SELLER`.
- Journal d'audit des opérations sensibles.
- Démarrage local de PostgreSQL via Docker Compose.
- Les tickets créés par l'API restent `PENDING_SYNC` tant qu'un connecteur RouterOS réel n'a pas confirmé leur création. Aucun faux état « connecté » ou « vendu » n'est renvoyé.

## Prérequis

- Node.js 20 ou plus récent
- npm 10+
- Docker + Docker Compose

## Installation locale

1. Copier `.env.example` vers `.env` et remplacer les valeurs secrètes.
2. Démarrer PostgreSQL : `docker compose up -d db`
3. Installer les dépendances : `npm install`
4. Générer Prisma : `npm run db:generate`
5. Créer les tables : `npm run db:migrate`
6. Créer le premier administrateur : `npm run db:seed`
7. Lancer l'API : `npm run dev`
8. Vérifier : `http://localhost:4000/health`

L'API écoute par défaut sur le port 4000.

## Routes API initiales

- `GET /health`
- `POST /auth/login` — `{ "email": "...", "password": "..." }`
- `GET /me` — Bearer token requis
- `GET /routers`, `POST /routers`
- `GET /tickets`, `POST /tickets/batches`
- `GET /sellers`, `POST /sellers`

Les routes privées nécessitent `Authorization: Bearer <token>`.

## Sécurité et limites à connaître

Ce livrable est un socle de développement, pas encore la plateforme complète en production. Le prototype HTML est une maquette séparée de l'API. Il faut encore réaliser et tester le connecteur RouterOS v6/v7, les sessions Hotspot et déconnexions, l'import Mikhmon, l'impression/PDF, les ventes atomiques, les règles d'annulation et d'expiration, les API officielles Nita/Amanata, WhatsApp Business et SMS, ainsi que l'application Android.

Ne placez jamais les identifiants MikroTik dans le navigateur. Ne publiez pas les ports API/Winbox des routeurs sur Internet. Utilisez des tunnels VPN privés et un gestionnaire de secrets en production. Changez tous les secrets d'exemple avant tout déploiement.

Le domaine `aouderas.mikrogest.com` et un serveur VPS ne sont pas configurés par ce projet : il faudra l'accès DNS et au fournisseur VPS pour le déploiement public.
