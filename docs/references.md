---
title: Travail réalisé
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

## Références utilisées

### Bibliothèques PDF

**Hopding.** *pdf-lib — Documentation officielle*.  
https://pdf-lib.js.org/

Cette bibliothèque a été utilisée pour charger le modèle PDF de relevé et y inscrire les renseignements du membre et du paiement.

**Mozilla.** *PDF.js — Documentation et démonstration*.  
https://mozilla.github.io/pdf.js/

PDF.js a servi à afficher le relevé PDF généré dans l’interface afin que le membre puisse en vérifier le contenu.

### Outils et technologies

**Git.** *Documentation de référence officielle*.  
https://git-scm.com/docs

Cette documentation a servi de référence pour les commandes Git utilisées afin de suivre les modifications du projet et de les partager avec l’équipe.

**Meta Open Source.** *React — Apprendre React*.  
https://react.dev/learn

La documentation React a soutenu le développement de l’interface, notamment la création de composants et la gestion de l’état et des interactions utilisateur.

### API et services externes

**Geoapify.** *Address Autocomplete API — Documentation officielle*.  
https://apidocs.geoapify.com/docs/geocoding/address-autocomplete/

Cette documentation a servi à intégrer la recherche de suggestions d’adresses et à remplir les champs correspondants dans les formulaires.

**Moneris.** *Moneris Developer Portal — Documentation développeur*.  
https://developer.moneris.com/

Le portail développeur a été consulté pour intégrer le flux Moneris Checkout en environnement de test. Le paiement présenté dans le projet est une démonstration sandbox et ne correspond pas à un paiement réel.

## Utilisation de l'intelligence artificielle

**GitHub Copilot.**

GitHub Copilot a été utilisé comme assistant pour explorer des pistes d’implémentation, modifier du code et investiguer des problèmes dont notamment les nombreux bugs de micro services. Les changements proposés ont été relus et vérifiés à l’aide de compilations, de vérifications ciblées et de scénarios manuels avant d’être conservés. Il a servi d’outil d’assistance et non de remplacement à la validation du code par l’équipe. Copilot m'a été notamment important lors du test avec Moneris. Il m'a guidé pas a pas comment arriver a utiliser l'API et a réussi a deboguer un bug avec les tests.