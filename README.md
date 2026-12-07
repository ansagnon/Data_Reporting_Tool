# Data Reporting Tool

## 1. Présentation

La version du **Data Reporting Tool** documentée dans ce dépôt (dossier `Rapport des enquêteurs`) a été utilisée dans deux contextes opérationnels :

- La production des rapports individuels des enquêteurs à l'issue de la collecte de données de la MSNA 2025 ;
- La correction et l'évaluation des tests des enquêteurs dans le cadre de la préparation de la MSNA 2026.

Dans le cadre de certaines études, les données collectées à travers **KoboToolbox** doivent être compilées et présentées sous forme de rapports PDF simples, lisibles et synthétiques. L'objectif est de faciliter la consultation des résultats par les différents membres de l'équipe, à travers une présentation structurée et visuellement accessible des réponses collectées.

Le Data Reporting Tool permet ainsi d'automatiser la génération de ces rapports à partir des données collectées et du questionnaire XLSForm associé.

## 2. Structure et formats de présentation

La présentation des rapports repose sur plusieurs éléments paramétrables :

### 2.1. Éléments généraux

- **Titre (`title`)** : définit le titre affiché dans le rapport.
- **Logo (`logo`)** : permet d'intégrer le logo de l'organisation dans le document PDF.

### 2.2. Formats de réponse

Le format de présentation de chaque question est défini à travers une colonne `format`, ajoutée à la feuille `survey` du fichier XLSForm.

Cinq formats de réponse sont disponibles :

| Format | Description | Utilisation |
|---|---|---|
| `none` | La question n'est pas affichée dans le rapport. | Questions à exclure du rapport. |
| `court` | La question et sa réponse sont affichées sur une même ligne. | Questions dont les réponses sont relativement courtes. |
| `long` | L'intitulé de la question est affiché sur la première ligne et la réponse sur la seconde. | Principalement adapté aux questions de type `select_one`. |
| `list` | L'intitulé de la question est affiché sur la première ligne, suivi de la liste des réponses sur les lignes suivantes. | Adapté aux questions de type `select_multiple`. |
| `image` | Permet de récupérer les fichiers joints (`attachments`) depuis KoboToolbox et d'afficher l'image correspondante dans le rapport de chaque enquête. | Questions permettant la collecte de photographies ou d'autres fichiers image. |

Pour les formats `court`, `long` et `list`, l'intitulé de la question est récupéré directement depuis le questionnaire XLSForm, tandis que les réponses proviennent de la base de données des soumissions KoboToolbox.

## 3. Utilisation

La génération des rapports nécessite deux éléments :

1. **Le fichier XLSForm** : ajouter une colonne `format` dans la feuille `survey` et renseigner, pour chaque question, le format de présentation souhaité (`none`, `court`, `long`, `list` ou `image`).
2. **Le script R** : exécuter le script du Data Reporting Tool afin de traiter les données collectées et de générer automatiquement les rapports PDF correspondants.

La configuration des formats directement dans le XLSForm permet de contrôler la présentation des rapports sans avoir à modifier le code source du script pour chaque nouvelle étude.
