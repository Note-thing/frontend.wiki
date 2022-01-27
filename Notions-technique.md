# Context API / useReducer
Afin de partager des états entre des différents components nous avons opter pour une implémentation de Context API. Des états sont stockés et gérés en utilisant useReducer avec un réducteur. 

Dans notre approche, chaque contexte contient un seul état de type objet, avec plusieurs attributs de type objet, qui sont mis à jour par un seul réducteur. Dans l'ensemble, le nombre d'actions sur des états n'est pas exceptionnelles grand pour justifier l'utilisation de plusieurs différents réducteurs.  

# MainContext

Son utilité est de stocker et rendre disponible les états globaux dont nous en avons besoin dans l'intégralité de l'application. Il contient des reducers, spécifique aux actions sur les états de l'utilisateur, permettant de propager la mise à jour du state courant en fonction d'un type d'action. Son autre utilisation est l'affichage des dialogues, avec un attribut « dialog » de type objet qui fait afficher automatiquement le dialog correspondant quand cet état est mis à jour. 

Les états qui sont utilisées et mises à jour sont:

```
 - user     # Contient l'utilisateur actuellement connecté
 - dialog   # Contient un message à être affiché sur l'application pour l'utilisateur
```

Les actions et leur implication :

```
 - login    # Met à jour la variable `user`
 - logout   # Met à jour la variable `user`
 - dialog   # Met à jour la variable `dialog`
```
# NoteContext
Ce fichier contient des reducers, spécifique aux actions sur les notes, permettant de propager la mise à jour du state courant en fonction d'un type d'action. Le NoteContext fournis des états globaux aux components en relation avec les Notes. 
L’affichage d’une certaine note dans l’éditeurs, ou des paramètres d’un dossier, dépendent de l’url. Par exemple directory/1/note/3 : nous avons la note 2 qui est dans l’éditeur et le dossier 1 qui est ouvert dans le menu. 
NoteContext propose un réducteur permettant aux Components de dispatcher des actions pour changer des états nécessaires pour l’ensemble des fonctionnalités-.
Les variables qui sont utilisées et mises à jour sont:

```
 - directories   # Contient la structure de tous les dossiers et de toutes les notes de l'utilisateur connecté
 - directory     # Contient le dossier actuellement ouvert
 - note          # Contient la note actuellement ouverte
```

Les actions et leur implication :

```
 - reset              # Remets à zéro les variables `directory` et `note` et propage les modifications pour la variable `directories`
 - change_directory   # Met à jour la variable `directory`
 - change_note        # Met à jour la variable `note`
 - update_directory   # Met à jour la variable `directories`
 - delete_directory   # Met à jour la variable `directory` et `directories`
 - update_note        # Met à jour la variable `note` et `directories`
 - delete_note        # Met à jour la variable `note`, `directory` et `directories`
```

Lors de l’initialisation, une requête asynchrone va être effectuée de manière à récupérer les dossiers et les notes qui seront stockés dans la variable `directories`.
Le NoteContext est responsable de restaurer les états après un éventuel refresh de page : il va envoyer des requêtes vers l’API pour récupérer toutes les données nécessaires pour l’url courante. Pour donner suite à un changement de l’URL, le NoteContext va réagir et interroger l’API pour obtenir des données de cette autre note et mettre à jour son état. 
Ainsi toutes les requêtes GET, acquisitions des datas pour des components utilisant NoteContext, se fait depuis le NoteContext. 
Lors d'un changement de page, en fonction du nouvel emplacement, le dossier actuellement ouvert ainsi que la note actuellement ouverte seront mis à jour respectivement dans les variables `directory` et `note`.


# config/Config.js

Utilitaire permettant de setup comment les queries au backend vont être effectuées.

La variable `CONFIG` contient l'adresse et quelques endpoints utiles pour faire des query au backend.

4 méthodes sont mises à dispositions pour accéder au backend:

```
 - Get      # Effectue une requête GET sur l'endpoint voulu avec les données passé en paramètre
 - Post     # Effectue une requête POST sur l'endpoint voulu avec les données passé en paramètre
 - Patch    # Effectue une requête PATCH sur l'endpoint voulu avec les données passé en paramètre
 - Delete   # Effectue une requête DELETE sur l'endpoint voulu avec les données passé en paramètre
```

Chacune de ces méthodes vérifie au préalable si l'endpoint que l'on souhaite atteindre nécessite le token d'un utilisateur connecté ou non.

# Génération de PDF

Pour générer le PDF, nous utilisons la librairie `jspdf`. 

La génération du PDF ce fait en reprenant le rendus HTML généré par notre éditeur Markdown et le passe à jspdf qui, lui, fait le nécessaire pour transformer le HTML en PDF.

# Connexion de l'utilisateur
Pour la connexion d'un utilisateur, nous utilisons un JWT. Ce dernier est stocké dans le localStorage avec d'autre informations de l'utilisateur telque son prénom, nom.

Lors d'une requête authentifié, la fonction `requestWithBody` vérifie que le token est présent. Afin de ne pas envoyer une requête nécessitant le JWT alors qu'on sait que la requête va échouée. Sauf url spécial càd:
- `/signin`
- `/signup`
- `/password/forgot`
- `/password/reset`
- `/users/validate`
On est redirigé vers `/signin` en cas d'erreur 403

# Routage
Afin d'effectuer d'afficher les différentes "pages" de notre application, nous utilisation `react-router`. Le router fourni par ce dernier à 2 niveau. Le 1er est dans `/src/App.js`, on y trouve notamment les routes qui ne demande pas d'authentification càd: 
- `/signin`
- `/signup`
- `/lost_password`
- `/validate_account`
- `/change_password`
- `/tutorial`
 ainsi qu'une route "fallback" permettant de tester les routes protégées. Ces routes protégées nécessite d'être logguées. Ces routes sont disponibles dans `/src/layout/AppLayout.js`. 


# Messages
Un système de message a été mis en place dans `/src/layout/Dialog.js`, il peut être appelé en utilisateur le dispatcher de `MainContext` avec les lignes suivantes:

```js
dispatch({
    type: 'dialog',
    dialog: {
        id: '<id_msg>',
        severity: '<type_de_msg>',
        is_open: true,
        info: '<info_sup>'
    }
});
```
`id_msg` correspond à un message à ajouter directement dans `Dialog.js`. Le `type_de_msg` correspond à la variante d'[Alert de MUI](https://mui.com/components/alert/#main-content). `<info_sup>` permet d'afficher des information supplémentaire par exemple dans le cas de validation d'un formulaire le `id_msg` pourrait faire référence un message indiquant une erreur dans un formulaire (eg: invalid_form) et `<info_sup>` les erreurs précises du formulaire.


# Shared note
Le gros de la gestion des notes partagées se trouve dans le `/src/layout/editor/EditorHeader.js`. Elle consiste essentiellement à l'envoie régulier des requêtes (polling) de mise à jour de la note dans le cas des notes miroirs et en lecture seul. Ces requêtes se font à interval de 15 secondes. Dans le cas des notes mirroirs, le polling ce fait uniquement lorsque l'utilisateur n'a pas le verrou càd lorsque c'est un autre utilisateur qui peut éditer la note.


