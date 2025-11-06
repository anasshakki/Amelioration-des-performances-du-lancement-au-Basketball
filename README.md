# Amélioration des performances du lancement au Basketball (SVM/Python)

Ce projet est une étude technique et expérimentale approfondie combinant la physique, l'électronique embarquée, et l'apprentissage automatique (Machine Learning) pour évaluer et optimiser la précision du tir au basketball. Il démontre l'application concrète des modèles de classification sur des données réelles de mouvement.

---

## Problématique

[cite_start]Comment les données cinématiques (accélération et rotation) collectées par un dispositif portable et la classification par la Machine à Vecteurs de Support (SVM) peuvent-elles être utilisées pour analyser et améliorer la précision des tirs à ce sport ? [cite: 241]

---

## Approche Informatique et Modélisation (Python / SVM)

[cite_start]Le cœur du projet réside dans l'analyse informatique pour discriminer les tirs corrects des tirs incorrects[cite: 222].

### 1. Collecte et Préparation des Données

* [cite_start]**Acquisition :** Un dispositif portable exploitant un capteur **MPU-6050** (GY-521) [cite: 33, 34, 225] [cite_start]lié à une carte **Arduino Uno** [cite: 192, 199, 225] [cite_start]enregistre les accélérations triaxiales ($A_x$, $A_y$, $A_z$) et les vitesses angulaires ($G_x$, $G_y$, $G_z$) [cite: 36, 37, 39, 40, 243] [cite_start]de la main pendant les tirs[cite: 225].
* [cite_start]**Nettoyage et Feature Extraction :** Les données collectées sont nettoyées (suppression des valeurs manquantes) [cite: 63, 64][cite_start], puis des caractéristiques statistiques (Max, Moyenne, **Variance**) [cite: 65, 67, 68] sont calculées et extraites.
* [cite_start]**Mise à l'échelle (Normalization) :** Les caractéristiques sont normalisées (mise à l'échelle pour être dans une plage donnée, typiquement [0, 1]) pour garantir que les différentes unités ne biaisent pas le modèle[cite: 70, 71, 73].
* [cite_start]**Division :** Les données sont divisées en ensembles d'entraînement et de test à l'aide de `train_test_split` de `scikit-learn`[cite: 74, 75, 77, 79].

### 2. Classification par SVM (Support Vector Machine)

* [cite_start]**Objectif :** La SVM est utilisée pour la classification des tirs [cite: 95, 234][cite_start], visant à trouver l'hyperplan qui maximise la marge de séparation entre les classes (Tirs Corrects vs. Incorrects)[cite: 96, 107].
* [cite_start]**Modélisation :** Les performances ont été comparées en utilisant le **noyau Linéaire** et le **noyau Polynomial**[cite: 91, 92, 152, 153, 154].

### Résultats Clés

L'analyse comparative a démontré une performance supérieure du **noyau Linéaire** pour ce problème de classification :

* [cite_start]**Précision (Linear Kernel) :** 85.76% [cite: 154, 165]
* [cite_start]**Précision (Polynomial Kernel) :** 77.15% [cite: 153, 165]
* [cite_start]**Meilleure classification des Tirs Corrects :** Le noyau linéaire a mieux classifié les tirs corrects (84% de précision)[cite: 167].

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
