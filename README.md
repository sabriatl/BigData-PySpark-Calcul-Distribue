# Traitement distribué d’images de fruits dans un environnement Big Data  

## Introduction  
Ce projet consiste à mettre en place une infrastructure Big Data scalable et un pipeline de traitement distribué pour gérer de grands volumes d’images.
L’approche repose sur l’utilisation de PySpark afin de paralléliser l’ensemble des étapes : lecture des données, prétraitement, extraction de caractéristiques et réduction dimensionnelle.

Les images de fruits sont traitées grâce à un modèle de deep learning pré-entraîné `MobileNetV2` permettant d’extraire des vecteurs de 1280 dimensions, ensuite réduits par PCA pour optimiser le stockage et accélérer les traitements ultérieurs.

L’objectif est de démontrer la mise en œuvre concrète d’un pipeline distribué d’analyse d’images capable de traiter efficacement un dataset massif dans un environnement Big Data, tout en garantissant la scalabilité, la réutilisabilité des résultats et le respect des contraintes liées à la gestion des données.


![Logo Fruits](images/fruits_logo.png)  

---

## Objectifs  
- Vérifier la qualité et la structure du jeu de données.  
- Mettre en place un **pipeline distribué** en PySpark (lecture, prétraitement, feature extraction).  
- Exploiter un modèle de **transfert learning** `MobileNetV2` pour extraire les caractéristiques des images.  
- Diffuser les **poids du modèle** sur les workers Spark (broadcast).  
- Réduire la dimension des vecteurs par **PCA** pour les rendre exploitables.  
- Sauvegarder les résultats dans un format optimisé (**Parquet sur S3**).  
- Garantir la **scalabilité** de l’architecture et le respect du **RGPD**.  

---

## Données  
- **Source** : *Fruits-360 Dataset* (Kaggle)  
- **Taille** : ~90 000 images 
- **Caractéristiques** :  
  - Images RGB (100×100 pixels, fond blanc).  
  - 131 classes (fruits, légumes, noix, graines).  
  - Plusieurs angles de vue pour chaque variété.  
- **Répartition** :  
  - *Training* : 67 692 images  
  - *Test* : 22 688 images  

![Dataset Fruits](images/fruits_examples.png)  

---

## Méthodologie  
1. **Exploration et chargement des données**  
   - Lecture des images depuis **Amazon S3**.  
   - Extraction automatique des labels à partir des dossiers parents.  

2. **Prétraitement et feature engineering**  
   - Redimensionnement des images (224×224).  
   - Normalisation et conversion en tenseurs.  
   - Diffusion des poids de **MobileNetV2** aux workers Spark.  

3. **Extraction des features**  
   - Utilisation de **MobileNetV2 pré-entraîné (ImageNet)**.  
   - Extraction d’un vecteur de **1280 dimensions** pour chaque image.  
   - Application distribuée via **Pandas UDF**.  

4. **Réduction de dimension**  
   - Standardisation des données (StandardScaler).  
   - Réduction de dimension avec **PCA (k=100)**.  
   - Conservation de plus de **80 % de la variance**.  

5. **Enregistrement et validation**  
   - Sauvegarde au format **Parquet** dans Amazon S3.  
   - Rechargement pour inspection et validation des résultats.  

6. **Monitoring et optimisation**  
   - Suivi en temps réel via **Spark UI** (jobs, exécuteurs, ressources).  
   - Ajustement du repartitionnement pour équilibrer les calculs.  


## Résultats clés  
- Traitement distribué de **22 688 images** dans un cluster EMR.  
- Extraction de vecteurs de **1280 dimensions** par image via MobileNetV2.  
- Réduction à **100 dimensions** par PCA tout en conservant >80 % de variance.  
- Sauvegarde optimisée des résultats au format **Parquet**.  
- Architecture scalable et conforme au **RGPD** (serveurs européens).  


## Technologies et outils  
- **Big Data** : PySpark, AWS EMR, Amazon S3  
- **Deep Learning** : TensorFlow, MobileNetV2  
- **Réduction dimensionnelle** : Spark ML PCA  
- **Monitoring** : Spark UI  
- **Stockage** : Parquet (S3)  
- **Notebooks** : Jupyter, Databricks  


## Aperçu visuel  

- **Architecture Big Data retenue**  
  L’architecture repose sur un cluster **AWS EMR** (Elastic MapReduce) exécutant **Spark** pour assurer un traitement distribué des images.  
  Les données sources (images et résultats) sont stockées de manière centralisée dans **Amazon S3**, ce qui garantit à la fois **scalabilité** et **résilience**.  
  Les workers Spark accèdent directement aux données sur S3 et appliquent les transformations de manière parallèle.  
  Ce schéma illustre la circulation des données entre le stockage, le cluster de calcul et les résultats.  

  ![Architecture](images/architecture.png)  

- **Exemple d’images du dataset Fruits-360**  
  Le dataset utilisé est le **Fruits-360** (Kaggle), composé de dizaines de milliers d’images de fruits et légumes prises sous différents angles.  
  Chaque image est homogène (fond blanc, taille 100×100 pixels), ce qui facilite l’extraction automatique de caractéristiques.  
  L’exemple ci-dessous illustre la diversité des classes présentes (pomme, banane, cerise, noix, etc.), qui constitue un bon terrain d’expérimentation pour le traitement Big Data.  

  ![Fruits Dataset](images/fruits_examples.png)  

- **Architecture du modèle MobileNetV2**  
  Le modèle **MobileNetV2 pré-entraîné sur ImageNet** est utilisé pour extraire les caractéristiques des images.  
  Les images sont redimensionnées à **224×224×3** pour correspondre à l’entrée du réseau.  
  Le modèle est dérivé de façon à récupérer la sortie de l’**avant-dernière couche**, produisant un vecteur de **1280 dimensions** par image.  

  ![MobileNetV2 Layers](images/mobilenetv2_layers.png)  
  *Tableau illustrant les principales couches de MobileNetV2 et la couche utilisée pour l’extraction des features.*


- **Réduction de dimension avec PCA**  
  Après extraction des vecteurs de caractéristiques par **MobileNetV2** (1280 dimensions), une étape de **PCA (Analyse en Composantes Principales)** a été réalisée.  
  L’objectif est de réduire la dimension tout en **conservant la majorité de l’information**.  
  Le graphique ci-dessous montre la **variance cumulée** expliquée par les composantes principales : on constate qu’avec environ **100 dimensions**, on conserve plus de **80 % de la variance**, ce qui permet d’alléger considérablement les calculs futurs.  

  ![PCA](images/pca_variance.png)  

- **Suivi des jobs dans Spark UI**  
  L’exécution des traitements a été suivie en temps réel via l’interface **Spark UI**.  
  Cet outil permet de visualiser les **stages et jobs Spark**, la répartition des tâches entre les workers et l’utilisation des ressources (CPU, mémoire).  
  La capture ci-dessous illustre l’exécution parallèle et distribuée du pipeline, démontrant la bonne répartition de la charge de travail sur l’ensemble du cluster.  

  ![Spark UI](images/spark_ui.png)  




## Conclusion  

### Résultats globaux  
- Pipeline distribué opérationnel et scalable.  
- Extraction de features d’images avec **MobileNetV2**.  
- Réduction dimensionnelle efficace avec **PCA**.  
- Résultats enregistrés dans un format réutilisable (Parquet).  
- Infrastructure conforme aux contraintes **Big Data** et **RGPD**.  

### Recommandations et perspectives  
- Étendre le pipeline à la **classification supervisée** des fruits.  
- Optimiser les hyperparamètres de PCA et des futurs modèles.  
- Automatiser la chaîne avec des outils de **MLOps** (MLflow, Airflow).  
- Réduire les coûts AWS en limitant l’utilisation d’EMR aux seules phases de test et démo.  

## Contenu du repository  

Ce repository contient l’ensemble des éléments produits dans le cadre du projet de traitement distribué d’images :  

- **`notebook_calcul_distribué.ipynb`** : notebook Jupyter hébergé sur le cloud, contenant les scripts PySpark exécutables pour le **prétraitement des images** et la **réduction de dimension (PCA)**.  
- **`images_extraction.parquet`** : résultat de l’extraction des features et de la réduction de dimension, stocké au format **Parquet** pour une utilisation et une réutilisation optimales.  
- **`presentation.pdf`** : support de présentation synthétisant :  
  - les différentes briques de l’architecture Big Data choisies sur le cloud,  
  - leur rôle au sein du pipeline,  
  - la mise en œuvre de l’environnement Big Data (EMR ou Databricks),  
  - les étapes détaillées de la chaîne de traitement PySpark.  
- **`images/`** : dossier contenant :  
  - des graphiques utilisés dans le README (architecture, PCA, Spark UI),  
  - des exemples d’images du dataset **Fruits-360**,  
  - le tableau illustrant les couches de MobileNetV2 pour l’extraction des features.  
- **`README.md`** : ce fichier, présentant le projet et ses résultats.  


## Livrables  
- **Notebook Jupyter / PySpark** : pipeline complet.  
- **Script PySpark** : exécution automatisée du pipeline.  
- **Présentation PPT/PDF** : synthèse des résultats et architecture.  
