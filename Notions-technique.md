# NoteContext

Ce fichier contient des reducers permettant de propager la mise à jour du state courant en fonction d'un type d'action.

Les variables qui sont utilisées et mises à jour sont:

```
 - directories   # contient tous les dossiers et notes de l'utilisateur connecté
 - directory     # contient le dossier actuellement ouvert
 - note          # contient la note actuellement ouverte
```

Lors de l’initialisation, une requête asynchrone vas être effectuée de manière à récupérer les dossiers et les notes qui seront stocké dans la variable `directories`.

Lors d'un changement de page, en fonction du nouvel emplacement, le dossier actuellement ouvert ainsi que la note actuellement ouverte seront mis à jour respectivement dans les variables `directory` et `note`.

# MainContext


# config/Config.js


# Shared note
