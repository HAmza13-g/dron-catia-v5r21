# Drone CATIA V5R21

Projet de conception mécanique d'un drone quadricoptère réalisé avec **CATIA V5R21**.

Ce dépôt rassemble l'assemblage complet, toutes les pièces individuelles et les formats d'échange STEP/IGES du projet.

![Assemblage du drone - vue du dessus](docs/images/catia-v5r21-assembly-top.png)

![Assemblage du drone - vue du dessous](docs/images/catia-v5r21-assembly-bottom.png)

## Structure du dépôt

```text
drone-catia-v5r21/
├── catia/
│   └── Drone Assembly.CATProduct
├── parts/
│   └── pièces individuelles *.CATPart
├── exports/
│   ├── Drone Assembly.stp
│   └── Drone Assembly.igs
└── docs/
    └── images/
```

## Contenu

- [`catia/`](catia/) : assemblage principal CATIA V5R21
- [`parts/`](parts/) : pièces CATIA individuelles
- [`exports/`](exports/) : modèles STEP et IGES importables dans d'autres logiciels CAO
- [`docs/images/`](docs/images/) : vues d'assemblage du drone

## Ouvrir le projet

1. Installer **CATIA V5R21** ou une version compatible.
2. Conserver tous les dossiers et leur structure.
3. Ouvrir [`catia/Drone Assembly.CATProduct`](catia/Drone%20Assembly.CATProduct).
4. En cas de pièces manquantes, sélectionner le dossier `parts/` lors de la résolution des liens.

Pour utiliser le modèle sans CATIA, importer [`exports/Drone Assembly.stp`](exports/Drone%20Assembly.stp) ou [`exports/Drone Assembly.igs`](exports/Drone%20Assembly.igs) dans un logiciel compatible STEP/IGES.

## Pièces principales

| Élément | Fichier |
|---|---|
| Structure principale | [`Main Frame.CATPart`](parts/Main%20Frame.CATPart) |
| Bras | [`Arm.CATPart`](parts/Arm.CATPart) |
| Bras modifiés | [`Modified Arm.CATPart`](parts/Modified%20Arm.CATPart) |
| Moteurs | [`Motor.CATPart`](parts/Motor.CATPart) |
| Hélices | [`Propeller.CATPart`](parts/Propeller.CATPart) |
| Unité de contrôle | [`Controller Unit.CATPart`](parts/Controller%20Unit.CATPart) |
| Plaque de couverture | [`Cover Plate.CATPart`](parts/Cover%20Plate.CATPart) |
