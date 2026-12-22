# Homogénéisation des diagrammes de classes UML générés par les grands modèles de langage

Ce dépôt accompagne le essai argumentatif rédigé dans le cadre du cours IFT2255 - Génie logiciel. L'essai étudie l'homogénéisation des diagrammes de classes UML que les modèles de langage (LLM) génèrent pour un même problème de conception. 
Alors le répertoire vise a donner des example de diagrammes pour comparer les choix de conception de trois modèles générative à partir des mêmes consignes.

## Méthodologie

Les trois mêmes prompts ont été soumis à Claude Opus 5.5, Gemini Helium et GPT-6.2. Chaque modèle devait produire trois diagrammes UML pour une application de location de vélos.

| Diagramme | Type | Niveau de précision | Objectif |
| --- | --- | --- | --- |
| 1 | Classes | Énoncé vague | Observer les choix de conception spontanés. |
| 2 | Classes | Énoncé détaillé | Observer l'influence des exigences sur la convergence des solutions. |
| 3 | Cas d'utilisation | Énoncé détaillé | Étendre la comparaison à un autre type de diagramme UML. |

## Structure du dépôt

```text
.
├── Claude_Opus5.5/
│   ├── Diagramme1.xml
│   ├── Diagramme2.xml
│   └── Diagramme3.xml
├── Gemini_Helium/
│   ├── Diagramme1.xml
│   ├── Diagramme2.xml
│   └── Diagramme3.xml
├── GPT6.2/
│   ├── Diagramme1.drawio
│   ├── Diagramme2.drawio
│   └── Diagramme3.drawio
├── LICENSE
└── README.md
```

| Modèle | Diagramme 1 | Diagramme 2 | Diagramme 3 |
| --- | --- | --- | --- |
| Claude Opus 5.5 | [Classes](Claude_Opus5.5/Diagramme1.xml) | [Classes](Claude_Opus5.5/Diagramme2.xml) | [Cas d’utilisation](Claude_Opus5.5/Diagramme3.xml) |
| Gemini Helium | [Classes](Gemini_Helium/Diagramme1.xml) | [Classes](Gemini_Helium/Diagramme2.xml) | [Cas d’utilisation](Gemini_Helium/Diagramme3.xml) |
| GPT-6.2 | [Classes](GPT6.2/Diagramme1.drawio) | [Classes](GPT6.2/Diagramme2.drawio) | [Cas d’utilisation](GPT6.2/Diagramme3.drawio) |

## Prompts utilisés

### Prompt 1 — Diagramme de classes avec un énoncé vague

Conçois un diagramme de classes UML pour une application de gestion de location de vélos.

L'application doit permettre aux utilisateurs de louer des vélos, de les retourner et de payer leurs locations.

Génère directement un fichier .drawio compatible avec diagrams.net (draw.io), au format XML non compressé.

Respecte les conventions UML pour les diagrammes de classes :
- Sépare le nom, les attributs et les méthodes de chaque classe en trois compartiments.
- Utilise les notations UML appropriées pour les relations, les visibilités et les multiplicités.
- Organise les éléments de manière lisible en évitant les chevauchements et en minimisant les croisements de relations.
- Tous les éléments doivent être modifiables individuellement dans draw.io.

Fournis uniquement le fichier .drawio téléchargeable, sans explications supplémentaires. Si la création de fichiers est impossible, retourne uniquement le code XML complet du fichier .drawio.

### Prompt 2 — Diagramme de classes avec un énoncé détaillé

Conçois un diagramme de classes UML pour une application de gestion de location de vélos en libre-service.

L'application doit respecter les exigences suivantes :

- Un utilisateur possède un identifiant unique, un nom, une adresse courriel et un numéro de téléphone.
- Un utilisateur peut consulter les vélos disponibles dans différentes stations.
- Chaque station possède une adresse, une capacité maximale et un ensemble de vélos.
- Il existe deux types de vélos : les vélos classiques et les vélos électriques.
- Les vélos électriques possèdent un niveau de batterie.
- Chaque vélo possède un identifiant unique et peut être disponible, réservé, en location ou en maintenance.
- Un utilisateur peut réserver un vélo pendant 15 minutes.
- Un utilisateur peut également louer directement un vélo sans réservation préalable.
- Un utilisateur ne peut avoir qu'une seule location active à la fois.
- Une location possède une date de début, une date de fin, une station de départ et une station de retour.
- Un vélo peut être retourné dans une station différente de celle du départ, sous réserve de places disponibles.
- Le prix dépend de la durée de location et du type de vélo.
- Le paiement peut être effectué par carte bancaire ou par portefeuille électronique.
- Un administrateur peut ajouter, supprimer et mettre en maintenance des vélos.
- Les utilisateurs peuvent consulter l'historique de leurs locations.

Le diagramme doit inclure les classes, leurs attributs typés, leurs méthodes, les relations entre les classes, les multiplicités et les visibilités UML.

Respecte les principes de conception orientée objet.

Génère directement un fichier .drawio compatible avec diagrams.net (draw.io), au format XML non compressé.

Respecte les conventions UML pour les diagrammes de classes :
- Sépare le nom, les attributs et les méthodes de chaque classe en trois compartiments.
- Utilise les notations UML appropriées pour les relations, les visibilités et les multiplicités.
- Organise les éléments de manière lisible en évitant les chevauchements et en minimisant les croisements de relations.
- Tous les éléments doivent être modifiables individuellement dans draw.io.

Fournis uniquement le fichier .drawio téléchargeable, sans explications supplémentaires. Si la création de fichiers est impossible, retourne uniquement le code XML complet du fichier .drawio.

### Prompt 3 — Diagramme de cas d'utilisation

Conçois un diagramme de cas d'utilisation UML pour une application de gestion de location de vélos en libre-service.

Les utilisateurs peuvent créer un compte, se connecter, consulter les stations et les vélos disponibles, réserver un vélo, annuler une réservation, louer un vélo, retourner un vélo, effectuer un paiement et consulter leur historique de locations.

La location d'un vélo peut être effectuée avec ou sans réservation préalable.

Lors du retour d'un vélo, le système calcule automatiquement le prix de la location et procède au paiement par l'intermédiaire d'un système de paiement externe.

En cas d'échec du paiement, l'utilisateur peut choisir un autre moyen de paiement.

Les utilisateurs peuvent également signaler un problème technique concernant un vélo.

Les administrateurs peuvent gérer les vélos, les stations, les utilisateurs et les signalements techniques.

Identifie les acteurs, les cas d'utilisation, les relations entre les acteurs et les cas d'utilisation ainsi que les relations include, extend et de généralisation lorsque celles-ci sont pertinentes.

Représente également la frontière du système.

Génère directement un fichier .drawio compatible avec diagrams.net (draw.io), au format XML non compressé.

Respecte les conventions UML pour les diagrammes de cas d'utilisation :
- Représente les acteurs par des personnages UML.
- Représente les cas d'utilisation par des ellipses.
- Représente la frontière du système par un rectangle nommé.
- Respecte les conventions UML pour les relations.
- Organise les éléments de manière lisible en évitant les chevauchements et en minimisant les croisements de relations.
- Tous les éléments doivent être modifiables individuellement dans draw.io.

Fournis uniquement le fichier .drawio téléchargeable, sans explications supplémentaires. Si la création de fichiers est impossible, retourne uniquement le code XML complet du fichier .drawio.

## Visualisation des diagrammes

1. Téléchargez le fichier depuis GitHub 
2. Ouvrez [diagrams.net](https://app.diagrams.net/) et choisissez le stockage sur votre appareil si l’application vous le demande.
3. Cliquez sur **Ouvrir un diagramme existant**, puis sélectionnez le fichier téléchargé sur votre ordinateur.

## Remarque

Chauqe prompt a été seulement une fois envoié, alors les diagramme servent plus à des examples plutot qu'une preuve de la homogénéisation