# 🏦 BankManager

 📌 Description
BankManager est une application Java basée sur la Programmation Orientée Objet (POO) permettant de gérer différents types de comptes bancaires.

🎯 Objectifs
- Comprendre l’héritage en Java
- Manipuler des classes et objets
- Utiliser des constructeurs, getters et setters

 🏗️ Structure du projet

 🔹 Classe parent
- **BankAccount**
  - Attributs :
    - account (numéro du compte)
    - balance (solde)

 🔹 Classes enfants
- **CheckingAccount** (compte courant)
  - Attribut supplémentaire : limit

- **SavingsAccount** (compte épargne)
  - Attribut supplémentaire : interestRate

- **COD** (certificat de dépôt)
  - Attribut supplémentaire : duration

⚙️ Fonctionnement
Dans la classe `Main` :
- Création d’un objet pour chaque type de compte
- Accès aux attributs hérités (account, balance)
- Modification et affichage des valeurs

▶️ Exécution
1. Ouvrir le projet dans IntelliJ IDEA
2. Lancer la classe `Main`
3. Observer les résultats dans la console


 🧠 Concepts utilisés
- Héritage (`extends`)
- Encapsulation
- Constructeurs
- Getters / Setters

 👨‍💻 Auteur
Kouamenan Ilane
