# Amélioration des performances du lancement au Basketball (SVM/Python)

Ce projet est une étude technique et expérimentale approfondie combinant la physique, l'électronique embarquée, et l'apprentissage automatique (Machine Learning) pour évaluer et optimiser la précision du tir au basketball. Il démontre l'application concrète des modèles de classification sur des données réelles de mouvement.

---

## Problématique

Comment les données cinématiques (accélération et rotation) collectées par un dispositif portable et la classification par la Machine à Vecteurs de Support (SVM) peuvent-elles être utilisées pour analyser et améliorer la précision des tirs à ce sport ?

---

## Approche Informatique et Modélisation (Python / SVM)

Le cœur du projet réside dans l'analyse informatique pour discriminer les tirs corrects des tirs incorrects.

### 1. Collecte et Préparation des Données

* **Acquisition :** Un dispositif portable exploitant un capteur MPU-6050 (GY-521) lié à une carte Arduino Uno enregistre les accélérations triaxiales ($A_x$, $A_y$, $A_z$) et les vitesses angulaires ($G_x$, $G_y$, $G_z$) de la main pendant les tirs.
* **Nettoyage et Feature Extraction :** Les données collectées sont nettoyées (suppression des valeurs manquantes), puis des caractéristiques statistiques (Max, Moyenne, **Variance**) sont calculées et extraites.
* **Mise à l'échelle (Normalization) :** Les caractéristiques sont normalisées (mise à l'échelle pour être dans une plage donnée, typiquement [0, 1]) pour garantir que les différentes unités ne biaisent pas le modèle.
* **Division :** Les données sont divisées en ensembles d'entraînement et de test à l'aide de `train_test_split` de `scikit-learn`.

### 2. Classification par SVM (Support Vector Machine)

* **Objectif :** La SVM est utilisée pour la classification des tirs, visant à trouver l'hyperplan qui maximise la marge de séparation entre les classes (Tirs Corrects vs. Incorrects).
* **Modélisation :** Les performances ont été comparées en utilisant le noyau Linéaire et le noyau Polynomial.

---

## Résultats Clés

L'analyse comparative a démontré une performance supérieure du noyau Linéaire pour ce problème de classification :

* **Précision (Linear Kernel) :** 85.76%
* **Précision (Polynomial Kernel) :** 77.15%
* **Meilleure classification des Tirs Corrects :** Le noyau linéaire a mieux classifié les tirs corrects (84% de précision).

---

## 🛠️ Installation et Lancement (Scripts d'Analyse)

Pour exécuter les scripts Python d'analyse et de modélisation :

```bash
# 1. Cloner le dépôt
git clone [https://github.com/anasshakki/Basketball-SVM.git](https://github.com/anasshakki/Basketball-SVM.git)
cd Basketball-SVM

# 2. Installer les dépendances (Python)
# Nécessite Scikit-learn, Pandas, Matplotlib, Seaborn
pip install -r requirements.txt

# 3. Exécuter le script d'analyse (nécessite les fichiers de données tirs1.txt et tirs2.txt)
python main_analysis.py
