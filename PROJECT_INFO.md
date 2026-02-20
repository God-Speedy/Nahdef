# Plateforme NAHDEF - Documentation

## À propos du projet

Plateforme web de gestion pédagogique et administrative pour la fondation scolaire NAHDEF.

Cette application comprend:
- **Site vitrine** avec pages Accueil, À propos et Contact
- **Dashboard** avec gestion basée sur les rôles (CEO, Professeur, Étudiant)
- **Authentification** sécurisée avec validation des inscriptions
- **Gestion complète** des étudiants, professeurs, présences et paiements

## Comptes de démonstration

### CEO
- **Email:** ceo@nahdef.ma
- **Mot de passe:** ceo123
- **Accès:** Validation des inscriptions, gestion des étudiants/professeurs, suivi des paiements

### Professeur
- **Email:** prof@nahdef.ma
- **Mot de passe:** prof123
- **Accès:** Emploi du temps, gestion des présences, validation des séances

### Étudiant
- **Email:** student@nahdef.ma
- **Mot de passe:** student123
- **Accès:** Profil personnel, emploi du temps, suivi des paiements

## Fonctionnalités principales

### Site Vitrine
- Page d'accueil avec présentation de la fondation
- Page À propos avec vision et valeurs
- Page Contact avec formulaire et coordonnées
- Navigation responsive

### Dashboard CEO
- Vue d'ensemble des statistiques (étudiants, professeurs, inscriptions, paiements)
- Validation/rejet des inscriptions en attente
- Gestion CRUD des étudiants (création, modification, suppression)
- Gestion CRUD des professeurs avec affectation aux niveaux
- Suivi global des paiements (payés, en attente, en retard)

### Dashboard Professeur
- Statistiques personnelles (séances, validations)
- Consultation de l'emploi du temps
- Gestion des présences par séance
- Validation des séances effectuées
- Historique des cours

### Dashboard Étudiant
- Informations personnelles et profil
- Taux de présence et statistiques
- Emploi du temps avec statut de présence
- Historique et statut des paiements
- Modes de paiement disponibles

## Architecture

- **Frontend:** React avec TypeScript
- **Routing:** React Router (Data Mode)
- **Styling:** Tailwind CSS v4
- **UI Components:** shadcn/ui (Radix UI)
- **Notifications:** Sonner
- **Icons:** Lucide React

## Navigation

- **/** - Page d'accueil (site vitrine)
- **/login** - Connexion
- **/register** - Inscription (nécessite validation CEO)
- **/dashboard** - Tableau de bord (contenu basé sur le rôle)

## Notes techniques

- Les données sont simulées avec des mocks (localStorage pour l'authentification)
- Interface entièrement en français
- Design responsive (mobile et desktop)
- Système de rôles avec contrôle d'accès
- Validation côté client

---

**Important:** Cette version utilise des données mockées. Pour un déploiement en production, une base de données backend (Supabase, PostgreSQL, etc.) est nécessaire.
