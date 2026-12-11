---
title: Synthèse
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

### 1. Études préliminaires

>Le projet vise à faciliter les interactions des membres avec la Fédération des astronomes amateurs du Québec (FAAQ), notamment la gestion de leur profil et de leur compte, la recherche de clubs, les abonnements et l’accès aux événements. L’analyse des besoins n'a pas eu besoin de se faire. Les besoins avaient déja été établi par les étudiants d'avant et principalement moi et Michel on a continuer le peu d'interface que Yassine avait déja fait. Evidemment, les besoins deja défini ont fait comprendre l’importance d’une interface claire, ainsi que de règles comme l’admissibilité à certains abonnements et la gestion de co-membres.

>L’exploration du système existant a révélé une architecture composée de plusieurs services : Hauméa pour l’authentification et les comptes, Cérès pour les données des clubs et des abonnements, et Chiron pour les opérations bancaires. La difficulté à démarrer localement l’ensemble de ces services a toutefois orienté le travail vers une approche plus autonome : développer l’interface et utiliser un backend simulé pour pouvoir tester les principaux parcours sans dépendre de toute l’infrastructure.

>Les choix techniques se sont donc portés sur React et TypeScript pour l’interface, des clients générés à partir de contrats d’API pour l’intégration prévue avec les services, et un backend simulé pour les essais. L’utilisation de Geoapify a également été explorée pour faciliter la saisie des adresses.L'API test de Moneris a été utiliser pour simuler des paiements.

### 2. Réalisation

>Le projet a permis de développer une interface web comprenant des parcours pour les membres et les clubs. On y retrouve notamment la connexion et l’inscription, les tableaux de bord, la consultation et la modification du profil, la gestion des co-membres, la recherche de clubs, la sélection d’abonnements et le panier et paiement par Moneris.

>Des pages de gestion des clubs, des rôles et des événements ont aussi été développées. Des options de paiement, notamment par chèque, transfert interac et par carte dans un environnement de démonstration, ont été intégrées au parcours. L’autocomplétion d’adresse avec Geoapify a été ajoutée aux formulaires de création et de modification d’un club ainsi qu’au formulaire d’événement et aussi pour trouver l'adresse des membres des clubs.

>Pour le développement, un backend simulé fournit des données et reproduit certaines opérations nécessaires à l’interface. Cette approche a permis de faire avancer et de présenter les fonctionnalités même lorsque les services réels n’étaient pas tous disponibles localement. Le backend simulé ne remplace toutefois pas une validation complète avec les services de production(validé plus tard en plus).

### 3. Évaluation

> Les fonctionnalités ont été vérifiées à l’aide de compilations et de scénarios manuels dans l’application avec le backend simulé. Les vérifications effectuées dans le cadre du travail ont notamment confirmé qu’un visiteur non connecté est redirigé vers la page de connexion, a cause de l'authentification, qui elle on a mis en commentaires pour pouvoir travailler sur l'application et ont l'a réactivé pour simuler en vrai. Aussi, les champs d’adresse d’un club sont sauvegardés et relus par le backend simulé. La modification des informations personnelles fonctionnent. Le flow de recherche de club est fonctionnel aussi ainsi que le paiement par Moneris.

>La compilation du frontend a réussi après les changements récents. Il n'y a eu aucune erreur bloquante. Sauf quelques message d'avertissements.

>Ces vérifications ne démontrent pas que tous les parcours fonctionnent avec les services réels. Cependant, lors de notre réunion du 9 décembre Marc nous a signalé que il a merge nos branches et de son coté toute notre code fonctionnait ainsi que les paiement et API de recherche d'adresse.

### 4. Bilan

> Le projet a produit une interface web fonctionnelle pour illustrer plusieurs besoins importants de la FAAQ, ainsi qu’un environnement simulé permettant de développer et de tester certains parcours de façon indépendante. Une contribution importante a été de poursuivre le développement malgré les difficultés de configuration des microservices, en utilisant des données et des services simulés.

> Le 9 décembre durant notre réunion,Marc nous a dit qu'il a ajouter nos branches localement sur son ordinateur, l'ensemble du projet selon lui fonctionnait bel et bien. Il nous a confirmer que pour les paiements de carte de crédit(fake data) tout fonctionnait et que toutes les fonctionnalites étaient bel et bien fonctionnelles.

> En somme, maintenant la FAAQ a une interface utilisateur fonctionnelle avec les principales fonctionnalités pour que des membres et des clubs peuvent l'utiliser.