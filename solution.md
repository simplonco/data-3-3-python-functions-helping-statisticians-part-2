---
title: "3.3 Python - Functions - Helping Statisticians - Part 2 - Solution"
description: "Mets en pratique les fonctions Python en aidant tes collègues statisticiens : listes, chaînes de caractères, dates et saisies utilisateur."
show_toc: true
parent: "3.3 Python - Functions - Helping Statisticians - Part 2"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-3-3-python-functions-helping-statisticians-part-2/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## Mission 9

> Crée une fonction qui prend un jour en paramètre et retourne le jour suivant (par exemple, pour dimanche, elle retourne lundi).  
> Tu peux utiliser des listes ou des dictionnaires pour résoudre cet exercice.

```python
def next_day(day):
    week = ["lundi", "mardi", "mercredi", "jeudi", "vendredi", "samedi", "dimanche"]
    position = week.index(day)
    if position == 6:   # dimanche : on revient au début de la semaine
        return week[0]
    return week[position + 1]

print(next_day("dimanche"))   # lundi
print(next_day("vendredi"))   # samedi
```

`week.index(day)` donne la position du jour dans la liste. Le seul cas particulier est dimanche, le dernier élément : son lendemain est le premier élément de la liste.

**Remarque :** on peut se passer du `if` avec le reste de la division entière : `week[(position + 1) % 7]`.

## Mission 10

> Crée une fonction qui remplit une liste vide avec les mots de la chaîne de caractères suivante (les mots sont séparés par des espaces) :
>
> `"After twelve soft showers are the arch-duchess' socks dry, arch-dry?"`

```python
def fill_with_words(sentence):
    words = []
    for word in sentence.split(" "):
        words.append(word)
    return words

print(fill_with_words("After twelve soft showers are the arch-duchess' socks dry, arch-dry?"))
# ['After', 'twelve', 'soft', 'showers', 'are', 'the', "arch-duchess'", 'socks', 'dry,', 'arch-dry?']
print(fill_with_words("Hello Python"))   # ['Hello', 'Python']
```

`split(" ")` découpe la chaîne à chaque espace. La ponctuation reste donc collée aux mots (`'dry,'`, `'arch-dry?'`).

## Mission 11

> Crée une fonction qui prend une chaîne de caractères en entrée, convertit tous ses caractères en minuscules, et retourne une nouvelle chaîne dans laquelle chaque voyelle située à un indice pair est mise en majuscule, tous les autres caractères restant inchangés. On considère ici que `y` est une voyelle.
>
> Par exemple :
> - `"antithetical"` → `"AntithEtIcAl"`
> - `"marvelously"` → `"marvElOuslY"`

```python
def capitalize_even_vowels(text):
    text = text.lower()
    result = ""
    for index in range(len(text)):
        letter = text[index]
        if index % 2 == 0 and letter in "aeiouy":
            result += letter.upper()
        else:
            result += letter
    return result

print(capitalize_even_vowels("antithetical"))   # AntithEtIcAl
print(capitalize_even_vowels("marvelously"))    # marvElOuslY
```

Les indices commencent à 0 : dans `"antithetical"`, le `a` (indice 0), le `e` (indice 6), le `i` (indice 8) et le dernier `a` (indice 10) sont à des indices pairs. Le premier `i` est à l'indice 3 : il reste en minuscule.

## Mission 12

> Crée une fonction qui prend un nombre `n` en paramètre et retourne une liste contenant `n` listes, chacune contenant `n` listes vides.
>
> Par exemple, pour `n = 3` : `[[[], [], []], [[], [], []], [[], [], []]]`

```python
def create_lists(n):
    final_list = []
    for i in range(n):
        inner_list = []
        for j in range(n):
            inner_list.append([])
        final_list.append(inner_list)
    return final_list

print(create_lists(2))   # [[[], []], [[], []]]
print(create_lists(3))   # [[[], [], []], [[], [], []], [[], [], []]]
```

**Attention au piège :** il faut créer une nouvelle `inner_list` à chaque tour de la boucle extérieure. Si on ajoutait `n` fois la même liste à `final_list`, toutes les « cases » seraient en réalité la même liste : modifier l'une modifierait toutes les autres.

## Mission 13

> Crée une fonction qui prend deux paramètres : une année de naissance et un prénom.  
> Convertis l'année de naissance en `int` et soustrais-la à l'année en cours (tu peux l'obtenir grâce à un certain module 😛).  
> Affiche ensuite le message : `Hello [prénom], today you are (or you will be this year) [âge] years old.`  
> Pour tester la fonction, demande les paramètres à l'utilisateur avec `input()` !

```python
from datetime import date

def greet(year_of_birth, first_name):
    age = date.today().year - int(year_of_birth)
    print("Hello " + first_name + ", today you are (or you will be this year) " + str(age) + " years old.")

year = input("Year of birth: ")
name = input("First name: ")
greet(year, name)
```

Le module `datetime` fournit la date du jour : `date.today().year` donne l'année en cours. `input()` retourne toujours une chaîne de caractères, d'où la conversion avec `int()` dans la fonction.

Les saisies sont faites **en dehors** de la fonction, puis passées en arguments : la fonction reste ainsi utilisable avec n'importe quelles valeurs, saisies ou non.
