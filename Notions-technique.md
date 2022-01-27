# NoteContext

Ce fichier contient des reducers, spécifique aux actions sur les notes, permettant de propager la mise à jour du state courant en fonction d'un type d'action.

Les variables qui sont utilisées et mises à jour sont:

```
 - directories   # Contient tous les dossiers et notes de l'utilisateur connecté
 - directory     # Contient le dossier actuellement ouvert
 - note          # Contient la note actuellement ouverte
```

Les actions et leur implication:

```
 - reset              # Remets à zéro les variables `directory` et `note` et propage les modifications pour la variable `directories`
 - change_directory   # Mets à jour la variable `directory`
 - change_note        # Mets à jour la variable `note`
 - update_directory   # Mets à jour la variable `directories`
 - delete_directory   # Mets à jour la variable `directory` et `directories`
 - update_note        # Mets à jour la variable `note` et `directories`
 - delete_note        # Mets à jour la variable `note`, `directory` et `directories`
```

Lors de l’initialisation, une requête asynchrone vas être effectuée de manière à récupérer les dossiers et les notes qui seront stocké dans la variable `directories`.

Lors d'un changement de page, en fonction du nouvel emplacement, le dossier actuellement ouvert ainsi que la note actuellement ouverte seront mis à jour respectivement dans les variables `directory` et `note`.

# MainContext

Ce fichier contient des reducers, spécifique aux actions utilisateurs, permettant de propager la mise à jour du state courant en fonction d'un type d'action.

Les variables qui sont utilisées et mises à jour sont:

```
 - user     # Contient l'utilisateur actuellement connecté
 - dialog   # Contient un message à être affiché sur l'application pour l'utilisateur
```

Les actions et leur implication:

```
 - login    # Mets à jour la variable `user`
 - logout   # Mets à jour la variable `user`
 - dialog   # Mets à jour la variable `dialog`
```

# config/Config.js

Utilitaire permettant de setup comment les query au backend vont être effectuées.

La variable `CONFIG` contient l'adresse et quelques endpoints utiles pour faire des query au backend.

4 méthodes sont mises à dispositions pour accéder au backend:

```
 - Get      # Effectue une requête GET sur l'endpoint voulus avec les données passé en paramètre
 - Post     # Effectue une requête POST sur l'endpoint voulus avec les données passé en paramètre
 - Patch    # Effectue une requête PATCH sur l'endpoint voulus avec les données passé en paramètre
 - Delete   # Effectue une requête DELETE sur l'endpoint voulus avec les données passé en paramètre
```

Chacune de ces méthodes vérifie au préalable si l'endpoint que l'on souhaite atteindre nécessite le token d'un utilisateur connecté ou non.

# Shared note
ASDASFDSAF

# Génération de PDF

Pour générer le PDF, nous utilisons la librairie `jspdf`. 

La génération du PDF ce fait en reprenant le rendus HTML généré par notre éditeur Markdown et le passe à jspdf qui, lui, fait le nécessaire pour pour transformer le HTML en PDF.

