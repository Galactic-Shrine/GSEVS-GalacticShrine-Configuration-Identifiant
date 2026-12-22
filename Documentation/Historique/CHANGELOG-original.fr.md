# Changelog

Toutes les modifications notables du dépôt `GSEVS-GalacticShrine-Configuration-Identifiant` doivent être documentées dans ce fichier.

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/).
Ce projet utilise une logique de versionnement alignée sur les versions d'assembly du projet `.csproj`.

---

## [1.0.0.2] - 2026-07-04

### Résumé

Cette version initialise l’intégration entre `GalacticShrine.Configuration` et `GalacticShrine.Identifiant` pour configurer `GsId` depuis `GsC` ou `GsCc`.

### Dépôt

- Projet `GalacticShrine.Configuration.Identifiant` : dépôt `GSEVS-GalacticShrine-Configuration-Identifiant`.
- Modèle cible : une DLL = un dépôt GitHub dédié.

### Dépendances projet

- `GalacticShrine.Configuration`
- `GalacticShrine.Identifiant`
- `GalacticShrine`

### Ajouté

- Ajout de `OptionsDepuisGsC`.
- Lecture des options `GsId` depuis des fichiers `.GsC` ou `.GsCc`.
- Séparation de cette intégration dans un dépôt dédié.

### Notes

- Première entrée de changelog créée à partir de l’état réel de l’archive récente.
- Les changements antérieurs éventuels ne sont pas détaillés dans ce dépôt.
