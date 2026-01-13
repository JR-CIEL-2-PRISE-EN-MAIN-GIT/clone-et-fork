# Réponses au TP Clone vs Fork

**Nom :** 
**Prénom :**
**Date :**

---

## Partie 1 : Le CLONE

### Question 1.1
Que voyez-vous quand vous exécutez `git remote -v` ?

**Votre réponse :**
origin  https://github.com/Jenna-Bettahar/clone-et-fork.git (fetch)
origin  https://github.com/Jenna-Bettahar/clone-et-fork.git (push) 

### Question 1.2
Que se passe-t-il quand vous essayez de pousser ? Pourquoi ?

**Votre réponse :**
Le git push n'a pas fonctionné car j'ai cloné un repos qui ne m'appartient pas (j'ai pas les droits), donc je ne peux pas modifier l'origine du repos distant.

---

## Partie 2 : Le FORK

### Question 2.1
Quelle différence voyez-vous dans les remotes par rapport à l'exercice 1 ?

**Votre réponse :**
Maintenant je vois mon nom d'utilisateur dans l'url.

### Question 2.2
Que se passe-t-il quand vous poussez cette fois ? Pourquoi ?

**Votre réponse :**
Le push fonctionne car il envoie vers mon fork.

---

## Partie 3 : Pull Request

### Question 3.1
Quelle est l'utilité d'une Pull Request ?

**Votre réponse :**
Elle permet de proposer des améliorations et de contribuer au repos du propriètaire

---

## Partie 4 : Synchronisation

### Notes sur la synchronisation
Qu'avez-vous observé lors de la synchronisation de votre fork ?

**Votre réponse :**


---

## Tableau récapitulatif

| Critère | Clone | Fork |
|---------|-------|------|
| Crée une copie sur GitHub ? | Non | Oui |
| Crée une copie locale ? | Oui | Oui (si c'est notre fork) |
| Permet de pousser des modifications ? | Non | Oui |
| Visible sur votre profil GitHub ? | Non  | Oui |
| Utilisé pour contribuer à l'open source ? | Non | Oui |
| Garde un lien avec le repo original ? | Oui  | Oui |

---

## Questions de réflexion

### 1. Dans quel cas utiliseriez-vous un simple clone ?

**Votre réponse :**
J'utilise un clone si je veux travailler solo, et ne pas partager mon travaille.

### 2. Dans quel cas est-il nécessaire de faire un fork ?

**Votre réponse :**
Il est nécessaire de faire un fork si je veux contribuer à un projet qui ne m'appartient pas.

### 3. Peut-on avoir plusieurs remotes sur un repository local ? À quoi cela sert-il ?

**Votre réponse :**
Oui, on peut en avoir plusieurscar ca nous sert à gérer le flux de travail d'un fork.

### 4. Que se passe-t-il si le repository original supprime votre Pull Request ?

**Votre réponse :**
Ca veut dire  que le propriétaire du projet original a refusé d'intégrer mes changements dans sa version officielle (mes modifications seront toujours dans mon fork).

---

## Commentaires / Difficultés rencontrées

*Vous pouvez ajouter ici vos remarques, questions ou difficultés rencontrées durant le TP*


