# Drone VATIA V5R21

Projet de conception mecanique d'un drone quadricopter realise avec **CATIA V5 R21**.

Ce depot rassemble le modele assemble, les pieces individuelles et les formats d'echange STEP et IGES du projet **Drone VATIA V5R21**.

![Assemblage - vue du dessus](docs/images/vatia-v5r21-assembly-top.png)

![Assemblage - vue dessous](docs/images/vatia-v5r21-assembly-bottom.png)

## Description

Le drone est compose d'une structure centrale quadrangulaire, de quatre bras, de quatre moteurs, de quatre helices et d'un ensemble de plaques, caches et pieces de fixation. Chaque partie est disponible comme fichier CATIA individuel afin de faciliter l'edition, l'assemblage et l'impression technique.

## Contenu du projet

- `Drone Assembly.CATProduct` : assemblage principal CATIA
- `Drone Assembly.stp` : modele echangeable STEP
- `Drone Assembly.igs` : modele echangeable IGES
- `*.CATPart` : pieces et composants individuels
- `docs/images/` : vues d'assemblage du drone

## Logiciel recommande

- **CATIA V5 R21** ou une version compatible
- Visualiseur STEP/IGES pour consulter les versions neutres sans CATIA

## Pièces principales

- Structure centrale : `Main Frame.CATPart`
- Bras : `Arm.CATPart`, `Modified Arm.CATPart`, `Symmetry of Modified Arm.CATPart`
- Moteurs : `Motor.CATPart`
- Helicopteres : `Propeller.CATPart`
- Unite de controle : `Controller Unit.CATPart`
- Plaque de couverture : `Cover Plate.CATPart`
- Supports, ecrous et boulons : fichiers `Nut-*.CATPart`, `Bolt-*.CATPart`

## Utilisation

1. Ouvrez `Drone Assembly.CATProduct` avec CATIA V5 R21.
2. Verifiez que tous les fichiers `CATPart` sont dans le meme dossier.
3. Chargez les liens de l'assemblage si CATIA demande leur resolution.
4. Pour un logiciel tiers, importez `Drone Assembly.stp` ou `Drone Assembly.igs`.

## Auteur

Projet **VATIA V5R21** realise par **VATIA**.
