AOUDERAS MIKROGEST — Prototype initial v0.1

CONTENU
- index.html : prototype web responsive en français.
- Interface de démonstration : tableau de bord, routeurs, clients, tickets, vendeurs, ventes/paiements et paramètres.
- Les formulaires permettent de tester localement l'ajout de routeurs (fiche non connectée), la création de tickets de démonstration, l'ajout de vendeurs et l'impression d'une liste de tickets.

OUVRIR
1. Décompresser le dossier.
2. Ouvrir index.html dans Chrome, Firefox ou Edge.

IMPORTANT — LIMITES DE CETTE VERSION
Ce prototype est une interface locale de démonstration. Il ne se connecte pas encore aux routeurs MikroTik, ne crée aucun utilisateur Hotspot sur un routeur, n'envoie aucun WhatsApp/SMS, et n'effectue aucun paiement Nita/Amanata. Les données saisies restent dans la mémoire de la page et ne sont pas sauvegardées après fermeture/actualisation.

ÉTAPES TECHNIQUES AVANT PRODUCTION
- Construire le backend et l'API avec authentification, rôles et journal d'audit.
- Ajouter PostgreSQL et chiffrement des secrets.
- Établir des tunnels VPN sortants sécurisés vers les sites distants; ne pas exposer directement les ports d'administration MikroTik à Internet.
- Développer l'adaptateur RouterOS API et tester séparément RouterOS v6 et v7.
- Ajouter les contrôles d'idempotence pour empêcher les doubles ventes et doubles attributions de tickets.
- Intégrer les API officielles Nita/Amanata et les fournisseurs WhatsApp/SMS après obtention des accès marchands.
- Déployer le frontend comme PWA puis empaqueter Android (par exemple avec Capacitor) après validation.
