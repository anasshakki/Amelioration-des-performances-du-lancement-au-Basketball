# Amélioration des performances du lancement au Basketball
# Analyse et Amélioration des Performances de Tir au Basketball (SVM)

[cite_start]Ce projet est une étude technique approfondie combinant les principes de la mécanique, l'électronique embarquée (capteur MPU-6050 [cite: 17, 42][cite_start]) et l'apprentissage automatique (Machine Learning [cite: 5, 18][cite_start]) pour évaluer et optimiser la précision du tir au basketball[cite: 58].

Il démontre l'application pratique des modèles de classification sur des données réelles de mouvement.

---

## 🎯 Problématique

[cite_start]Comment les données cinématiques (accélération et rotation) collectées par un dispositif portable et la classification par la Machine à Vecteurs de Support (SVM) peuvent-elles être utilisées pour analyser et améliorer la précision des tirs à ce sport ? [cite: 58]

---

## 💻 Approche Informatique et Modélisation (Python / SVM)

[cite_start]L'aspect informatique constitue le cœur de l'analyse, permettant de discriminer les mouvements de tir corrects des mouvements incorrects[cite: 39, 54].

### 1. Préparation des Données

* [cite_start]**Collecte :** Les données sont acquises à partir du capteur GY-521 (MPU-6050) [cite: 42, 111][cite_start], mesurant les mouvements gyroscopiques et l'accélération sur trois axes durant le tir[cite: 42, 113, 114].
* [cite_start]**Nettoyage et Feature Engineering :** Les données brutes sont nettoyées et des caractéristiques statistiques pertinentes (Max, Moyenne, Variance [cite: 145, 146][cite_start]) sont calculées et extraites[cite: 46].
* [cite_start]**Mise à l'échelle (Normalization) :** Les valeurs sont normalisées pour garantir que les différentes échelles ne biaisent pas le modèle SVM[cite: 147, 148, 150].

### 2. Classification par SVM (Support Vector Machine)

* [cite_start]**Définition :** La SVM est un algorithme d'apprentissage supervisé utilisé pour trouver l'hyperplan optimal qui maximise la marge de séparation entre les classes de données (tirs Corrects vs. Incorrects)[cite: 52, 173, 174].
* [cite_start]**Modélisation :** Le modèle SVM est entraîné sur les caractéristiques extraites (Max, moyenne, variance)[cite: 55].
* [cite_start]**Comparaison des Noyaux :** Une étude comparative a été menée sur le **noyau Linéaire** et le **noyau Polynomial**[cite: 53].

### Résultats Clés

[cite_start]L'analyse comparative des performances [cite: 238] a démontré la supériorité du **noyau Linéaire** pour ce problème de classification :

* [cite_start]**Précision (Linear Kernel) :** 85.76% [cite: 232, 243]
* [cite_start]**Précision (Polynomial Kernel) :** 77.15% [cite: 231, 243]

---

## 🛠️ Installation et Lancement (Scripts d'Analyse)

Pour exécuter les scripts Python d'analyse (nécessite les fichiers de données brutes qui ne sont pas inclus ici) :

```bash
# 1. Cloner le dépôt
git clone [https://github.com/anasshakki/Basketball-SVM.git](https://github.com/anasshakki/Basketball-SVM.git)
cd Basketball-SVM

# 2. Installer les dépendances (Python)
# Nécessite Flask, Scikit-learn, Pandas, Matplotlib, etc.
pip install -r requirements.txt

# 3. Exécuter le script principal (avec vos fichiers de données tirs1.txt et tirs2.txt)
python main_analysis.py
