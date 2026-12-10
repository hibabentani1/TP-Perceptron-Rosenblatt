# TP/TD 1 : Le Perceptron de Frank Rosenblatt (1958)

## Description du projet

Ce TP a pour objectif d'étudier et d'implémenter le **Perceptron de Frank Rosenblatt**, un modèle fondamental du Machine Learning utilisé pour la classification binaire.

L'implémentation est réalisée avec Python et NumPy. Le TP permet de comprendre le fonctionnement du perceptron, sa règle d'apprentissage, sa convergence ainsi que ses limites.

## Objectifs

- Comprendre le fonctionnement du modèle du Perceptron.
- Implémenter la fonction d'activation signe.
- Réaliser des prédictions avec une boucle et avec la vectorisation NumPy.
- Calculer le nombre d'erreurs et le taux d'exactitude (Accuracy).
- Implémenter l'algorithme d'apprentissage de Rosenblatt.
- Étudier l'influence du taux d'apprentissage (Learning Rate).
- Comprendre l'importance de la normalisation des données (Feature Scaling).
- Étudier les limites du perceptron avec le problème XOR.
- Découvrir les solutions possibles : Feature Engineering et réseau multicouche (MLP).

## Contenu du TP

Le travail est organisé en plusieurs exercices :

| Exercice | Contenu |
|---|---|
| Exercice 1 | Représentation et implémentation du Perceptron |
| Exercice 2 | Mesure de l'erreur et calcul de l'Accuracy |
| Exercice 3 | Algorithme d'apprentissage de Rosenblatt |
| Exercice 4 | Influence du taux d'apprentissage et de l'initialisation |
| Exercice 5 | Normalisation des caractéristiques (Feature Scaling) |
| Exercice 6 | Limites du perceptron : ET, OU, XOR, Feature Engineering et MLP |
| Exercice 7 | Utilisation de Scikit-learn (optionnel) |

## Technologies utilisées

- **Python** : langage de programmation.
- **NumPy** : calcul numérique et opérations matricielles.
- **Matplotlib** : visualisation graphique.
- **Scikit-learn** : comparaison avec une implémentation professionnelle du perceptron (exercice optionnel).
- **Jupyter Notebook** : environnement de développement.
- **LaTeX** : rédaction du compte rendu détaillé au format PDF.

## Installation

### 1. Installer les bibliothèques nécessaires

Ouvrir un terminal et exécuter :

```bash
pip install numpy matplotlib scikit-learn notebook
```

### 2. Télécharger le projet

Cloner le dépôt GitHub :

```bash
git clone [https://github.com/hiba157/TP-Perceptron-Rosenblatt.git](https://github.com/hiba157/TP-Perceptron-Rosenblatt.git)
```

Accéder au dossier du projet :

```bash
cd TP-Perceptron-Rosenblatt
```

### 3. Lancer le notebook

Exécuter la commande :

```bash
jupyter notebook
```

Ouvrir ensuite le fichier :

`code/TP_Perceptron_Rosenblatt.ipynb`

Exécuter les cellules dans l'ordre pour suivre les différentes étapes du TP.

## Résultats et observations

Ce TP permet notamment de constater que :

- Le perceptron peut apprendre à classifier correctement des données linéairement séparables.
- La règle d'apprentissage de Rosenblatt ajuste les poids lorsqu'une erreur de classification est détectée.
- Le taux d'apprentissage peut influencer le processus d'entraînement.
- La normalisation des caractéristiques peut améliorer la convergence.
- Le perceptron monocouche ne peut pas résoudre directement le problème XOR, car les données ne sont pas linéairement séparables.
- Le Feature Engineering et les réseaux multicouches permettent de dépasser cette limite.

## Structure du dépôt

```text
TP-Perceptron-Rosenblatt/
│
├── README.md
│
├── Notebook/
│   └── TP_Perceptron_Rosenblatt.ipynb

│
├── captures/
│   ├── ex1.png
│   ├── ex2_metriques_cout.png
│   ├── ex3_apprentissage_et_graphiques.png
│   ├── ex3_graphiques.png
│   ├── ex4_experience_a_et_b.png
│   ├── ex5_feature_scaling.png
│   └── ex6_xor_feature_engineering_mlp.png
│
└── rapports/
    └── rapport_perceptron_code_latex.zip
    └── rapport_perceptron.pdf

```

## Auteur

**Hiba Bentani**

Université Sultan Moulay Slimane — École Supérieure d'Éducation et de Formation (ESEF), Béni Mellal  
Travaux pratiques / Travaux dirigés : Machine Learning / Réseaux de Neurones  
Encadré par : **Mr. Lhoussaine Daoudi**  

**Sujet :** Le Perceptron de Frank Rosenblatt (1958).
