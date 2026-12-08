---
layout: default
nav_order: 4
title: Études et choix techniques
---

# Études et choix techniques

{: .a_supprimer }
> Le cahier des charges dit *quoi* faire, cette page explique *comment* et **pourquoi** :
> d'abord ce qui existe déjà, puis les tests rapides, puis les choix retenus.
> Si vous avez beaucoup de choix à documenter, faites une sous-page par choix
> (ajoutez `has_children: true` ici et `parent: Études et choix techniques` dans les sous-pages).

## Recherche de l'existant

{: .a_modifier }
> Projets du MakerSpace des années précédentes, projets en ligne (Hackaday,
> Instructables, GitHub…), produits du commerce : qu'est-ce qui fait déjà quelque
> chose de proche, et qu'est-ce que vous en retenez ? Citez vos sources.
> Voir [Rechercher l'existant et étudier la faisabilité](https://doc.makerspace-amiens.fr/workshops/methodologie-de-projet/concepts/rechercher-existant-faisabilite/).

| Solution étudiée | Source | Avantages | Inconvénients | Ce qu'on retient |
|---|---|---|---|---|
| Arduino | Projet  | Simple, bien documenté | Pas de connectivité Bluetooth et WIFI | Trouver une solution simple avec WIFI et BLE |
| ESP32 | Projet microcontroleur | Bien documenté, puissant, WIFI, BLE | Logique 3,3 V et configuration parfois complexe | Bonne solution |
| Sable Quartz fin | [INRAE](https://mots-agronomie.inrae.fr/index.php), [Siliskum](http://siliskum.com.tr/fr/kullanim-alanlari/kinetik-kumu/) | Granulométrie fine permettant d'obtenir des tracés détaillés, matériau modulable | Il peut etre trop mou | Solution intéressante à tester expérimentalement |
| Sable Kinetic | Matéreil Makerspace | Bonne tenue de forme, matériau facilement manipulable | Texture trop compacte ; manque de souplesse et absence de marquage lors du passage de la bille | Solution écartée |
| Aimant | [DATASHEET](https://www.aimant-boutique.fr/datasheets/SM-50x20-N_FR_01_Fiche-technique.pdf) https://www.supermagnete.fr/faq/Quels-sont-les-facteurs-qui-influent-sur-la-force-d-adherence-et-la-puissance-d-un-aimant | Puissant, compact | Peut etre trop puissant | A tester |


## Pré-étude de faisabilité

{: .a_modifier }
> Quels points techniques vous inquiétaient, et comment les avez-vous testés
> rapidement (montage sur platine d'essai, pièce imprimée de test…) ? Résultats ?
> Vous pouvez résumer ici et détailler les protocoles et mesures dans la page
> [Tests et résultats](tests.md), avec un lien vers la section concernée.

Exemple : test du capteur de couleur sous l'éclairage réel sur 30 déchets :
27 correctement identifiés.

## Choix techniques

{: .a_modifier }
> Pour chaque choix difficile à remettre en cause (composant central, architecture,
> procédé de fabrication), répondez aux quatre questions ci-dessous. Appuyez-vous
> sur des arguments **techniques** : résultats de tests, performances, contraintes
> du cahier des charges.
> Voir [Tracer ses choix techniques](https://doc.makerspace-amiens.fr/workshops/methodologie-de-projet/concepts/tracer-choix-techniques/).

Un diagramme **FAST** aide à passer d'une fonction du cahier des charges aux
solutions possibles :

```mermaid
graph LR
    A[FP1 : trier les déchets] --> B[Détecter le type de déchet]
    B --> C1[Capteur de couleur]
    B --> C2[Vision par caméra]
    B --> C3[Tri par poids]
    C1 --> D[Solution retenue]
```

### Choix : titre du choix

**Contexte :** …

**Options envisagées :** …

**Choix retenu et pourquoi :** …

**Compromis acceptés :** …
