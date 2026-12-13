# Cartouche

![Aperçu du cartouche en mise en plan](preview.png)

Cartouche de mise en plan : échelle, unités, projection, auteur, date, page, titre ; français ou anglais ; en bas à droite.

## Installation

1. Téléchargez `cartouche.zip` depuis la dernière release.
2. Dans SolidCraft, ouvrez **Plugins › Install plugin…**.
3. Sélectionnez `cartouche.zip`.

## Utilisation

1. Ouvrez votre conception ou votre mise en plan dans SolidCraft.
2. Cliquez sur **Cartouche** dans le ruban (onglet **Model**) ou lancez la commande depuis le menu **Plugins**.
3. Renseignez les informations du cartouche et son emplacement, puis cliquez sur **Insérer le cartouche**.

## Paramètres disponibles

### Contenu du cartouche

| Champ | Description | Valeur par défaut |
| --- | --- | --- |
| **Titre du plan** | Titre affiché (vide = nom de la mise en plan) | Vide |
| **Nom du créateur du plan** | Auteur du dessin | Vide |
| **Date de création** | Date au format `JJ/MM/AAAA` | Vide |
| **Version** | Indice ou version du plan (ex. `A`, `1.0`) | Vide |
| **Langue du cartouche** | **Français** ou **English** | Français |
| **Dimensions en** | Unité affichée (`mm`, `cm`, `m`, `in`) | `mm` |
| **Projection (symbole)** | **Garder celle de la mise en plan**, **Premier dièdre (européenne)** ou **Troisième dièdre (américaine)** | Garder celle de la mise en plan |

### Emplacement

- **Toutes les pages** : insère le cartouche sur l'ensemble des feuilles (activé par défaut).
- **Page n°** : numéro de la feuille ciblée si *Toutes les pages* est décoché (`1` par défaut).
- **Mise en plan** : nom de la mise en plan cible (vide = celle actuellement ouverte).

## Licence

MIT
