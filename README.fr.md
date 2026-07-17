[English](README.md) · **Français**

# Pipeline de photographie plasticienne par IA : notes de terrain (mi-2026)

Notes de terrain d'un praticien sur la fabrication d'**images fixes qualité tirage avec l'IA** qui se lisent comme de la vraie photographie argentique moyen / grand format, à l'aide d'un **pipeline ComfyUI local d'abord** (modèles à poids ouverts), complété par des modèles frontière sur abonnement quand ils apportent un vrai plus.

Instantané : **juin 2026.** Ce domaine bouge chaque semaine ; chaque nom de modèle et chaque date ici est « vrai à cette date », pas pour toujours.

## Sommaire
- [`model-landscape-2026.md`](model-landscape-2026.md) : comparatif daté des modèles image / édition-inpaint-outpaint / upscale / relight / émulation film.
- [`pipeline-and-finishing.md`](pipeline-and-finishing.md) : la chaîne de production ordonnée, la couche de finition en émulation caméra, et les principes qui comptent.

## En bref : les cinq principes
1. **Le modèle est secondaire.** Ce qui fait qu'une image se lit comme une vraie photographie, c'est la *chaîne* : la résolution pour le tirage, une vraie profondeur de bits, une optique/un grain cohérents, et une micro-cohérence à l'agrandissement.
2. **Upscaling déterministe d'abord pour des noirs propres.** Les upscalers génératifs (à diffusion) hallucinent de la texture et des « étoiles » dans les zones sombres/plates, exactement là où une image de nuit doit rester lisse.
3. **Une image 8 bits réétiquetée 16 bits n'est pas de la latitude.** La vraie latitude tonale vient d'une chaîne de génération entraînée en HDR ou d'une vraie base RAW ; le simple conteneur n'ajoute rien.
4. **Choisir une caméra cohérente** (une pellicule + un objectif + une exposition) et faire concorder chaque attribut de finition avec ce choix. L'incohérence (bokeh de smartphone + coins parfaits + grain lourd) est la marque de fabrique numéro un de l'IA.
5. **Déclencher l'esthétique par des attracteurs denses du dataset** (pellicule + format + références de photographes) dans le prompt ; imposer la physique *exacte* de la caméra (ouverture, optique, calibration du grain) en **finition**, pas dans le prompt. Un jargon technique rare qu'un modèle n'a jamais vu n'est que du bruit.

## Pourquoi local d'abord
Les modèles à poids ouverts qu'on fait tourner soi-même offrent : aucun refus lié à une politique de contenu sur des sujets créatifs légitimes, aucun coût à l'usage, un contrôle complet de la chaîne de finition, et de la reproductibilité. Les modèles frontière sur abonnement sont excellents pour une base propre en haute résolution ou une étude de composition, mais ils tendent vers une signature « éditorial propre » et ont des filtres de contenu.

## Avertissement
Notes de terrain indépendantes. Aucune affiliation avec un éditeur. Noms de modèles et dates issus de sources publiques à la mi-2026. **Respectez la licence de chaque modèle** pour votre propre usage (plusieurs modèles ouverts solides sont non commerciaux), et **déclarez l'usage de l'IA** selon les règles de chaque exposition ou concours : l'IA dans les prix de photographie plasticienne reste une question contestée, en évolution.

Texte sous licence **CC-BY-4.0**.

Par [Ismaël Joffroy Chandoutis](https://ismaeljoffroychandoutis.com).
