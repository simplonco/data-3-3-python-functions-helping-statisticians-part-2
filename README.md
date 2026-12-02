---
title: "3.3 Python - Functions - Helping Statisticians - Part 2"
description: "Mets en pratique les fonctions Python en aidant tes collègues statisticiens : listes, chaînes de caractères, dates et saisies utilisateur."
show_toc: true
---

Merci de terminer la ressource précédente en premier !
{:.alert-warning}

[3.2 Python - Functions - Helping Statisticians - Part 1](https://simplonco.github.io/data-3-2-python-functions-helping-statisticians-part-1/)

Tes collègues sont impressionnés ! Tu as gagné leur confiance. Du coup ils te donnent encore plus de travail. Les choses sérieuses commencent 🤓

## Challenge

Dans cette ressource, nous te demandons généralement de *retourner* des résultats. Tu dois donc utiliser `return` et non `print`. À moins, bien sûr, que la fonction doive *afficher* des choses... N'hésite pas à revenir à l'explication dans la ressource précédente si besoin.
{:.alert-warning}

Dans ce challenge tu vas devoir réaliser toutes les missions contenues dans le notebook suivant : [Notebook Au secours des statisticiens - Partie 2](https://colab.research.google.com/github/simplonco/data-3-3-python-functions-helping-statisticians-part-2/blob/main/challenge.ipynb)

Comme d'habitude, crée une copie du notebook et réalise les missions indiquées.

![](images/barres-erreur-cant-trust-you.png)

Tu trouveras aussi tous les exercices du notebook ci-dessous.

Pour chaque fonction, ajoute une cellule dans laquelle tu appelles la fonction avec au moins deux entrées différentes et affiches la valeur retournée (si la fonction n'affiche pas déjà quelque chose).

### Mission 9

Crée une fonction qui prend un jour en paramètre et retourne le jour suivant (par exemple, pour dimanche, elle retourne lundi).  
Tu peux utiliser des listes ou des dictionnaires pour résoudre cet exercice.

### Mission 10

Crée une fonction qui remplit une liste vide avec les mots de la chaîne de caractères suivante (les mots sont séparés par des espaces) :

```python
"After twelve soft showers are the arch-duchess' socks dry, arch-dry?"
```

### Mission 11

Crée une fonction qui prend une chaîne de caractères en entrée, convertit tous ses caractères en minuscules, et retourne une nouvelle chaîne dans laquelle chaque voyelle située à un indice pair est mise en majuscule, tous les autres caractères restant inchangés. On considère ici que `y` est une voyelle.

Par exemple :
- `"antithetical"` → `"AntithEtIcAl"`
- `"marvelously"` → `"marvElOuslY"`

### Mission 12

Crée une fonction qui prend un nombre `n` en paramètre et retourne une liste contenant `n` listes, chacune contenant `n` listes vides.

Par exemple, pour `n = 3` : `[[[], [], []], [[], [], []], [[], [], []]]`

### Mission 13

Crée une fonction qui prend deux paramètres : une année de naissance et un prénom.  
Convertis l'année de naissance en `int` et soustrais-la à l'année en cours (tu peux l'obtenir grâce à un certain module 😛).  
Affiche ensuite le message : `Hello [prénom], today you are (or you will be this year) [âge] years old.`  
Pour tester la fonction, demande les paramètres à l'utilisateur avec `input()` !

### Critères de réussite

- Toutes les missions sont codées correctement et testées avec au moins deux entrées

---

[Voir la solution](solution){:.alert-info}
