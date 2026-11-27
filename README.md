# Rapport de TP : Analyse  en Python

## 1. Objectif du programme

L'objectif de ce programme est de réaliser un analyseur lexical (*Lexer*) en langage Python.

L'analyse lexicale est la première étape du processus de compilation. Elle consiste à lire un code source caractère par caractère afin de le décomposer en unités lexicales appelées **tokens**.

Le programme permet de :
- Identifier les mots-clés du langage (`if`, `else`, `while`, `int`, `float`).
- Reconnaître les identificateurs (noms des variables).
- Détecter les nombres entiers et réels.
- Identifier les opérateurs arithmétiques et relationnels.
- Reconnaître les opérateurs d'affectation et les séparateurs.
- Ignorer les espaces blancs et les commentaires.
- Détecter les caractères invalides et signaler les erreurs lexicales.
- Calculer les statistiques des différents types de tokens.

## 2. Résumé et fonctionnement du code

Le programme utilise deux bibliothèques Python principales :

- **re (Regular Expressions)** : permet de reconnaître les différents types de tokens à l'aide des expressions régulières.
- **Counter (collections)** : permet de compter le nombre d'occurrences de chaque type de token.

### A. Définition des mots-clés

```python
KEYWORDS = {"if", "else", "while", "int", "float"}
```

Cette variable contient les mots réservés du langage. Ces mots sont reconnus comme des `KEYWORD` et non comme des identificateurs.

### B. Définition des expressions régulières

La variable `TOKEN_SPECIFICATION` contient les règles permettant d'identifier les unités lexicales :

- `COMMENT` : reconnaît les commentaires commençant par `//`.
- `NUMBER` : reconnaît les nombres entiers et décimaux.
- `IDENTIFIER` : reconnaît les noms des variables.
- `OPERATOR` : reconnaît les opérateurs arithmétiques et relationnels.
- `ASSIGNMENT` : reconnaît l'opérateur d'affectation `=`.
- `SEPARATOR` : reconnaît les séparateurs comme `;`, `,`, `(`, `)` et les accolades.
- `WHITESPACE` : reconnaît les espaces et les retours à la ligne.
- `INVALID` : détecte les caractères non reconnus.

### C. Fonction lexical_analysis()

Cette fonction constitue le cœur du programme.

Elle reçoit un code source en entrée et effectue les opérations suivantes :

1. Initialise deux listes : `tokens` pour stocker les unités lexicales et `errors` pour enregistrer les erreurs.
2. Construit une expression régulière globale à partir des règles définies dans `TOKEN_SPECIFICATION`.
3. Parcourt le code source avec `re.finditer()`.
4. Identifie chaque lexème et son type.
5. Transforme les identificateurs correspondant aux mots réservés en `KEYWORD`.
6. Distingue les nombres entiers (`INTEGER`) des nombres réels (`REAL`).
7. Ignore les commentaires et les espaces blancs.
8. Enregistre les erreurs lexicales avec leur position dans le code.
9. Met à jour les numéros de ligne et de colonne.
10. Calcule les statistiques des tokens avec `Counter`.

La fonction retourne trois résultats :

- `tokens` : la liste des unités lexicales reconnues.
- `errors` : la liste des erreurs lexicales détectées.
- `statistics` : le nombre de tokens pour chaque catégorie.

## 3. Code source testé

Le programme utilise l'exemple suivant :

```python
source = """int x = 10; // initialize x
float y = 2.5;
int it = hghghg"""
```

Cet exemple contient :
- Deux déclarations de variables de type `int`.
- Une déclaration de variable de type `float`.
- Un nombre entier : `10`.
- Un nombre réel : `2.5`.
- Un commentaire qui doit être ignoré.
- Des identificateurs : `x`, `y` et `it`.

## 4. Résultat d'exécution (Output)

### A. Liste des tokens

```text
TOKENS:
('KEYWORD', 'int', 1)
('IDENTIFIER', 'x', 1)
('ASSIGNMENT', '=', 1)
('INTEGER', '10', 1)
('SEPARATOR', ';', 1)
('KEYWORD', 'float', 2)
('IDENTIFIER', 'y', 2)
('ASSIGNMENT', '=', 2)
('REAL', '2.5', 2)
('SEPARATOR', ';', 2)
('KEYWORD', 'int', 3)
('IDENTIFIER', 'it', 3)
('ASSIGNMENT', '=', 3)
('IDENTIFIER', 'hghghg', 3)
```

### B. Erreurs lexicales

```text
LEXICAL ERRORS:
No lexical errors.
```

Aucune erreur lexicale n'est détectée, car tous les caractères utilisés appartiennent aux catégories reconnues par l'analyseur.

### C. Statistiques des tokens

```text
TOKEN STATISTICS:
Total tokens: 14
ASSIGNMENT: 3
IDENTIFIER: 4
INTEGER: 1
KEYWORD: 3
REAL: 1
SEPARATOR: 2
```

## 5. Interprétation des résultats

Après l'exécution, le programme a reconnu correctement les 14 tokens présents dans le code source.

Les résultats montrent que :
- Les trois mots-clés `int`, `float` et `int` sont correctement identifiés.
- Les identificateurs `x`, `y`, `it` et `hghghg` sont reconnus.
- Le nombre `10` est identifié comme un entier.
- Le nombre `2.5` est identifié comme un réel.
- Les trois opérateurs d'affectation sont reconnus.
- Les deux points-virgules sont reconnus comme séparateurs.
- Le commentaire est ignoré.
- Aucune erreur lexicale n'est détectée.

Il est important de noter que `hghghg` est accepté comme identificateur, car l'analyseur lexical vérifie uniquement sa forme lexicale et non sa déclaration ou son utilisation dans le programme.

## 6. Conclusion

Ce TP nous a permis de comprendre et de mettre en pratique le principe de l'analyse lexicale dans le processus de compilation.

Grâce aux expressions régulières en Python, nous avons développé un analyseur capable de décomposer un programme source en tokens, de reconnaître différentes catégories lexicales, de détecter les caractères invalides et de générer des statistiques.

Ce programme constitue une première étape dans la réalisation d'un compilateur. Les étapes suivantes pourraient être l'analyse syntaxique (*Parsing*) et l'analyse sémantique (*Semantic Analysis*).
