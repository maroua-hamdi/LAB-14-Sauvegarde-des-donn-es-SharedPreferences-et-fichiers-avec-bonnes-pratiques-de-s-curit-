# LAB 14 : Sauvegarde des données – SharedPreferences et fichiers

## Cours
Programmation Mobile : Android avec Java

## Thème du lab
Sauvegarde locale des données avec SharedPreferences, EncryptedSharedPreferences et fichiers internes JSON.

---

## 1. Aperçu

Ce lab a pour objectif de mettre en place une persistance locale complète dans une application Android développée en Java.

L’application permet de sauvegarder des informations utilisateur comme le nom, la langue, le thème sombre et un token.  
Le token est une donnée sensible, donc il est stocké de manière sécurisée avec EncryptedSharedPreferences.

Les données sont sauvegardées localement, ce qui permet à l’application de les retrouver même après fermeture ou relancement.

---

## 2. Objectifs d’apprentissage

À la fin de ce lab, on doit être capable de :

- Sauvegarder des préférences simples avec SharedPreferences.
- Lire des données déjà enregistrées.
- Utiliser EncryptedSharedPreferences pour protéger un token.
- Comprendre la différence entre une donnée normale et une donnée sensible.
- Sauvegarder des données dans un fichier JSON interne.
- Charger un fichier JSON depuis le stockage interne.
- Effacer les données sauvegardées.
- Appliquer des bonnes pratiques de sécurité dans une application Android.

---

## 3. Fonctionnalités de l’application

L’application réalisée contient les fonctionnalités suivantes :

- Saisie du nom utilisateur.
- Choix de la langue.
- Activation ou désactivation du thème sombre.
- Saisie d’un token.
- Sauvegarde des préférences utilisateur.
- Chargement des préférences sauvegardées.
- Sauvegarde des données dans un fichier JSON.
- Chargement des données depuis un fichier JSON.
- Suppression des données enregistrées.
- Affichage d’un message de résultat après chaque action.

---

## 4. Technologies utilisées

- Android Studio
- Java
- Android SDK
- SharedPreferences
- EncryptedSharedPreferences
- MasterKey
- JSON
- Émulateur Android

---

## 5. Architecture du projet

Le projet est organisé autour d’une activité principale.

- app
  - src
    - main
      - java
        - MainActivity.java
      - res
        - layout
          - activity_main.xml
      - AndroidManifest.xml

Le fichier MainActivity.java contient la logique de sauvegarde, de chargement et d’effacement des données.

Le fichier activity_main.xml contient l’interface graphique de l’application.

---

## 6. Description de l’interface

L’interface contient les éléments suivants :

- Un champ pour saisir le nom utilisateur.
- Une liste déroulante pour choisir la langue.
- Un bouton switch pour activer ou désactiver le thème sombre.
- Un champ pour saisir le token.
- Un bouton Sauvegarder prefs.
- Un bouton Charger prefs.
- Un bouton Sauvegarder fichier JSON.
- Un bouton Charger fichier JSON.
- Un bouton Effacer.
- Une zone d’affichage du résultat.

---

## 7. Étapes de réalisation

### Étape 1 : Création du projet

Un nouveau projet Android a été créé avec Android Studio en utilisant le langage Java.

Le projet contient une activité principale qui permet d’afficher l’interface et de gérer les actions de l’utilisateur.

---

### Étape 2 : Création de l’interface

L’interface a été créée dans le fichier activity_main.xml.

Elle contient les champs de saisie, la liste de choix de langue, le switch du thème sombre et les boutons d’action.

---

### Étape 3 : Sauvegarde avec SharedPreferences

Les préférences simples sont sauvegardées avec SharedPreferences.

Les informations concernées sont :

- Le nom utilisateur.
- La langue choisie.
- L’état du thème sombre.

SharedPreferences est adapté pour enregistrer des petites données de configuration.

---

### Étape 4 : Chargement des préférences

Lorsque l’utilisateur clique sur Charger prefs, l’application récupère les informations déjà sauvegardées.

Les données sont ensuite affichées automatiquement dans l’interface.

---

### Étape 5 : Stockage sécurisé du token

Le token est une donnée sensible.

Pour éviter de le stocker en clair, l’application utilise EncryptedSharedPreferences.

Cette méthode permet de chiffrer les données avant leur sauvegarde locale.

Le token est donc protégé dans le stockage interne de l’application.

---

### Étape 6 : Sauvegarde dans un fichier JSON

L’application permet aussi d’enregistrer certaines données dans un fichier JSON.

Ce fichier est sauvegardé dans le stockage interne de l’application.

Le stockage interne est privé, donc les autres applications ne peuvent pas accéder directement à ce fichier.

---

### Étape 7 : Chargement du fichier JSON

Le bouton Charger fichier JSON permet de lire le contenu du fichier JSON sauvegardé.

Cela permet de vérifier que les données ont bien été enregistrées dans le fichier.

---

### Étape 8 : Effacement des données

Le bouton Effacer permet de supprimer les préférences sauvegardées.

Cette fonctionnalité permet de remettre l’application à zéro et de nettoyer les données enregistrées.

---

## 8. Bonnes pratiques de sécurité appliquées

Dans ce lab, plusieurs bonnes pratiques de sécurité ont été appliquées :

- Le token n’est pas sauvegardé en clair.
- Les données sensibles sont protégées avec EncryptedSharedPreferences.
- Le stockage interne est utilisé pour limiter l’accès aux fichiers.
- Les informations sensibles ne doivent pas être affichées dans les logs.
- Les données peuvent être supprimées avec le bouton Effacer.
- L’application évite de stocker inutilement des secrets visibles.

---

## 9. Résultats obtenus

L’application fonctionne correctement.

Les tests réalisés montrent que :

- Le nom utilisateur est sauvegardé.
- La langue sélectionnée est sauvegardée.
- Le thème sombre est sauvegardé.
- Le token est stocké de manière sécurisée.
- Les préférences peuvent être chargées.
- Le fichier JSON peut être sauvegardé.
- Le fichier JSON peut être chargé.
- Les données peuvent être effacées.

---

## 10. Captures d’écran de réalisation

Avant d’ajouter les captures dans GitHub, créer un dossier nommé images dans le projet.

Ensuite, placer les 3 captures dans ce dossier avec les noms suivants :

- screen_01_chargement_1943.png
- screen_02_sauvegarde_1950.png
- screen_03_chargement_1955.png

---



Cette capture montre l’application après le chargement initial.

Le champ du nom utilisateur est vide, la langue sélectionnée est fr et aucun token n’est présent.


<img width="338" height="713" alt="image" src="https://github.com/user-attachments/assets/012f290c-6232-44d3-bb12-d8409364d0fc" />


---



Cette capture montre la sauvegarde avec le nom Maroua, la langue ar et un token saisi.

Le message affiché confirme que la sauvegarde est terminée et que le token est stocké de manière sécurisée.

<img width="365" height="720" alt="image" src="https://github.com/user-attachments/assets/f613a9da-d151-456f-b973-1539b3afcf0c" />


---


Cette capture montre le chargement des préférences sauvegardées.

L’application affiche que le token est présent avec une longueur de 6 caractères.

<img width="337" height="734" alt="image" src="https://github.com/user-attachments/assets/d086cae9-9d2e-4209-a064-e397af38d597" />

---


---

## 12. Conclusion

Ce lab a permis de comprendre comment sauvegarder des données localement dans une application Android.

SharedPreferences a été utilisé pour les préférences simples, tandis que EncryptedSharedPreferences a été utilisé pour protéger les données sensibles comme le token.

L’utilisation d’un fichier JSON interne permet aussi de sauvegarder des données sous une forme structurée.

Ce travail montre l’importance de la sécurité dans le stockage local, surtout lorsqu’une application manipule des informations sensibles.
