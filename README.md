# Fitness Log : suivi de séances de sport (Flutter)

Application mobile pour **enregistrer ses séances de sport et suivre sa progression** : durée, calories brûlées, statistiques de la semaine et graphiques. Les données restent sur l'appareil (SQLite), l'app fonctionne entièrement hors ligne.

## Fonctionnalités

- **Séances** : ajout, liste, filtres (type de sport, date), duplication et suppression avec confirmation.
- **5 types de sport** : Course, Marche, Cardio, Musculation, Yoga, chacun avec son icône et son estimation de calories.
- **Tableau de bord** : calories et durée totales, statistiques hebdomadaires, progression par sport, objectif de 3 500 kcal par semaine.
- **Graphiques** : courbes et camemberts avec `fl_chart`.
- **Thème clair / sombre**.

## Architecture

```
lib/
├── core/        constantes, thème (couleurs, styles), utilitaires de dates
├── models/      Workout, Stats
├── services/    SqliteService (persistance), StatsService (calculs)
├── providers/   état Riverpod (séances, thème)
├── views/       accueil, liste, ajout, tableau de bord, réglages
└── widgets/     cartes de séance, barres de progression, graphiques
```

- **Gestion d'état** : Riverpod (`flutter_riverpod`).
- **Persistance locale** : `sqflite`, table `workouts` (type de sport, durée, calories, date, notes).
- **Séparation des responsabilités** : les vues ne lisent que des providers ; les calculs sont isolés dans `StatsService`.

## Lancer le projet

```bash
flutter pub get
flutter run
```

## Stack

Flutter · Dart · Riverpod · SQLite (sqflite) · fl_chart · intl

## Auteur

**Oumar Bah Touré**, Software & AI Engineer : [Portfolio](https://bahoumartoure.vercel.app) · [LinkedIn](https://www.linkedin.com/in/bahoumartoure)
