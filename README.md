# 📋 Team ToDo — gestionnaire de tâches d'équipe

> Outil interne de suivi des tâches développé pendant mon alternance, utilisé au quotidien par une équipe d'une quinzaine de personnes.
> **Le code source est privé** : ce repo présente le projet, ses fonctionnalités et ses choix techniques.

![Aperçu de l'application](screenshots/98373374-04c8-42f1-8816-2f307dd54c4f.png)

## 🎯 Le problème

L'équipe suivait ses tâches de façon dispersée (mails, oral, fichiers partagés). Il fallait un outil simple pour :
- attribuer une tâche à quelqu'un, ou la prendre soi-même en un clic,
- voir d'un coup d'œil ce qui est à faire, en cours, en retard ou terminé,
- garder un historique sans encombrer la vue principale.

## ✨ Fonctionnalités (V2 — web app)

- **Tableau Kanban** en 3 colonnes : *À prendre* / *En cours* / *Terminées*, avec une vue *Cartes* et une vue *Tableau*
- **Actions rapides** sur chaque carte : « Je prends », « Terminé », assignation, priorisation
- **Indicateurs** en en-tête : tâches à faire, en retard, sans personne assignée
- **Alertes de retard** calculées à partir des deadlines (ex. « En retard (-6) »)
- **Priorité** (faible / moyenne / haute) et **difficulté** notée en étoiles
- **Tri** par numéro, deadline, priorité, difficulté ou date
- Pages **Archives**, **Stats**, **Équipe** et **Journal** (historique des actions)
- **Affichage mural** pour un écran dans l'open space
- Authentification et rôles utilisateurs

## 🛠️ Évolution du projet

### V1 — Google Sheets + Apps Script
- Feuille de tâches avec listes déroulantes (priorité, statut, difficulté, assignation)
- Notifications par mail à l'attribution et à la clôture d'une tâche, avec envoi différé et annulation possible
- Archivage et suppression par case à cocher
- Web App d'affichage mural avec compteurs façon split-flap, rafraîchissement calé sur les heures ouvrables
- Robustesse : `LockService` contre les exécutions concurrentes, nettoyage des triggers orphelins, feuilles de logs et de stats
- Limite rencontrée : les **quotas d'envoi Gmail** → motivation pour passer à une vraie application

### V2 — Web app Next.js
Reprise complète du tableur sous forme d'application web dédiée : interface plus fluide, données structurées en base, plus aucune dépendance aux quotas Google.

## 🧰 Stack

`Next.js` · `React` · `Prisma` — *V1 : Google Apps Script, Google Sheets*

## 📈 Ce que j'en retiens

- Concevoir un outil pour de vrais utilisateurs, non techniques, et l'itérer avec leurs retours
- Gérer les limites d'une plateforme (quotas, triggers, concurrence) puis savoir quand en changer
- Faire évoluer un prototype de tableur vers une application à part entière

---

*Projet réalisé dans un cadre professionnel. Code non public.*
