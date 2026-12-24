# Cartouche

![Aperçu du cartouche en mise en plan](preview.png)

**Version :** 0.16.0  
**Module :** `cartouche.wasm`

Extension de mise en plan permettant d'insérer et de configurer un cartouche normalisé (en bas à droite) comprenant l'échelle, les unités, le symbole de projection, l'auteur, la date, la pagination et le titre, en français ou en anglais.

---

## Installation

### Prérequis
* **Solidcraft** (compatible avec les extensions WebAssembly et les capacités `commands@0.2` et `forms@0.1`).

### Étapes d'installation

1. **Télécharger l'extension**  
   Récupérez l'archive de l'extension (`.zip` ou `.scx`) contenant le manifeste, le module `cartouche.wasm` et le dossier `icons/`.

2. **Importer dans Solidcraft**  
   Ouvrez le gestionnaire d'extensions/plugins de Solidcraft, cliquez sur *Installer depuis un fichier* et sélectionnez l'archive téléchargée.

3. **Activer l'extension**  
   Redémarrez Solidcraft (ou rechargez les plugins). Le bouton **Cartouche** apparaîtra automatiquement dans l'onglet **Model** du ruban.

---

## Fonctionnalités

* **Insertion rapide** depuis le ruban *Model* via l'icône dédiée (`icons/cartouche.svg`).
* **Support multilingue** : génération des libellés en Français (`fr`) ou en Anglais (`en`).
* **Gestion des normes de projection** : conservation du paramètre existant, premier dièdre (norme européenne) ou troisième dièdre (norme américaine).
* **Personnalisation par page ou globale** : application sur l'ensemble de la mise en plan ou sur une feuille spécifique.

---

## Utilisation

L'extension expose deux points d'entrée principaux :
1. **`open`** : Accessible depuis le ruban **Model** sous le libellé *Cartouche* pour ouvrir l'outil.
2. **`insert`** : Ouvre le formulaire de configuration permettant de renseigner les métadonnées et d'insérer le cartouche.

---

## Paramètres de configuration (`insert`)

### Contenu du cartouche

| Paramètre | Type | Défaut | Description |
| :--- | :--- | :--- | :--- |
| `title` | `string` | `""` | Titre du plan (si vide, utilise le nom de la mise en plan). |
| `author` | `string` | `""` | Nom du créateur du plan. |
| `date` | `string` | `""` | Date de création au format `JJ/MM/AAAA`. |
| `version` | `string` | `""` | Indice ou numéro de révision (ex. `A`, `1.0`). |

### Contenu de la page

| Paramètre | Type | Défaut | Options / Description |
| :--- | :--- | :--- | :--- |
| `designation_label` | `string` | `"empty"` | Type d'élément sur la page : `assembly` (*Ensemble*), `sub_assembly` (*Sous-ensemble*), `part` (*Pièce(s)*), `empty` (*Laisser vide*). |
| `designation` | `string` | `""` | Nom affiché sur la page (si vide, conserve le nom déjà posé). |
| `language` | `string` | `"fr"` | Langue du cartouche : `fr` (*Français*) ou `en` (*English*). |
| `units` | `string` | `"mm"` | Unité des dimensions : `mm`, `cm`, `m`, `in` (*pouces*). |
| `projection` | `string` | `"keep"` | Symbole de projection : `keep` (*Garder celle de la mise en plan*), `first` (*Premier dièdre*), `third` (*Troisième dièdre*). |

### Emplacement

| Paramètre | Type | Défaut | Description |
| :--- | :--- | :--- | :--- |
| `all_pages` | `boolean` | `true` | Applique le cartouche à toutes les pages de la mise en plan. |
| `page` | `integer` | `1` | Numéro de la page cible (minimum `1`, utilisé uniquement si `all_pages` est désactivé). |
| `drawing` | `string` | `""` | Nom de la mise en plan cible (si vide, cible la mise en plan actuellement ouverte). |

---

## Spécifications techniques

* **Capacités requises :** `commands@0.2`, `forms@0.1`
* **Commandes hôtes utilisées :** `drawing.list`, `drawing.open`, `drawing.inspect`, `drawing.set`, `drawing.sheet.set`
* **Limites d'exécution :**
  * *Fuel* : `2 000 000 000`
  * *Mémoire* : `32 MiB`
  * *Délai d'expiration (Deadline)* : `20 000 ms`
  * *Appels hôtes max* : `256`


## Licence

MIT
