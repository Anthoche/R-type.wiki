# Étude de sécurité des technologies benchmarkées

Cette page complète la **Comparative Study** en présentant une étude récente des failles de sécurité et des risques associés aux technologies que nous avons benchmarkées, ainsi que les mesures mises en place dans notre R-Type.

## 1. Objectif et périmètre

- Périmètre : bibliothèques graphiques, bibliothèques réseau, gestionnaires de paquets C++, et stack finale retenue.
- Objectif : identifier des vulnérabilités connues récentes, estimer leur impact dans notre contexte (serveur de jeu + clients) et documenter nos contre-mesures.

---

## 2. Bibliothèques graphiques

### 2.1 Raylib

- Raylib est activement maintenue et utilisée pour le rendu 2D/3D et la gestion des entrées.
- Des CVE récents ciblent la gestion des polices (buffer overflows dans le chargement de fonts), permettant une corruption mémoire via des fichiers de police spécialement forgés.
- Ces vulnérabilités impactent surtout les applications qui chargent des polices non fiables fournies par l'utilisateur.

**Mesures dans notre projet**

- Nous ne chargeons que des polices embarquées et de confiance (aucun upload de fonts par les joueurs).
- Nous utilisons une version récente de Raylib et suivons les GitHub Security Advisories / CVE concernant la librairie.
- Pas de chargement dynamique de ressources graphiques issues du réseau ou de chemins contrôlés par les joueurs.

### 2.2 Autres options graphiques (SFML, SDL, GLFW, Allegro)

- SFML, SDL2/SDL3, GLFW et Allegro5 ont eu ponctuellement des failles liées au parsing d'images/sons (out-of-bounds, lectures invalides).
- Le risque reste du même ordre : il devient critique surtout si l'application ouvre des fichiers média non fiables.

**Positionnement**

- Notre posture serait similaire avec ces alternatives : limiter aux assets de confiance, maintenir les libs à jour, éviter les formats d'entrée non nécessaires.

---

## 3. Bibliothèques réseau

### 3.1 Asio (standalone, utilisée dans le projet)

- Asio est une bibliothèque C++ bas niveau pour TCP/UDP, utilisée dans notre stack.
- Un CVE connu (CVE-2019-25219, référencé dans des bases mises à jour en 2024) décrit un problème de gestion d'erreur SSL pouvant impacter la robustesse du reporting d'erreurs TLS.
- Cette faille n'est pas un RCE direct, mais affecte la gestion d'erreurs dans certains scénarios SSL.

**Mesures dans notre projet**

- Utilisation d'une version moderne d'Asio (>= 1.13.0) ou maintenue via notre gestionnaire de paquets.
- Validation stricte des données réseau au niveau protocolaire (tailles, types, bornes).
- Actuellement, nous n'exposons pas directement TLS côté joueur via Asio ; si nous l'ajoutons, nous appliquerons les bonnes pratiques de validation des certificats et d'erreurs.

### 3.2 Autres libs réseau (Boost.Asio, ENet, RakNet, WebSocket++)

- Boost.Asio réutilise la même base qu'Asio standalone et partage donc les mêmes considérations de sécurité.
- ENet, RakNet et WebSocket++ ajoutent des couches protocolaires (fiabilité UDP, WebSocket, etc.) et donc une surface d'attaque plus large, même si peu de CVE publics existent à ce jour.
- Les risques principaux restent les erreurs de logique de protocole et le manque de validation d'entrée.

**Positionnement**

- Nous privilégions Asio pour garder une pile réseau simple, maîtrisée, et auditable côté code applicatif.

---

## 4. Gestionnaires de paquets C++

### 4.1 vcpkg (utilisé dans le projet)

- vcpkg gère nos dépendances C++ et s'intègre à CMake/VS.
- L'outil collecte par défaut une télémétrie anonyme (commandes, durées, identifiants anonymisés), ce qui représente un point d'attention en termes de vie privée.
- vcpkg ne fournit pas une vision unifiée de toutes les CVE des ports : il reste nécessaire de suivre les avis de sécurité upstream.

**Mesures dans notre projet**

- Télémétrie désactivable via variables d'environnement/flags selon l'environnement cible.
- Versionnage/pin des dépendances et mises à jour régulières en suivant les changelogs et avis de sécurité.
- Dépendances limitées au strict nécessaire pour réduire la surface d'attaque.

### 4.2 Autres outils (Conan, CPM.cmake)

- Conan propose plus de fonctionnalités (lockfiles, profils, registres privés) pouvant améliorer la gestion sécurité/supply-chain, au prix d'une complexité accrue.
- CPM.cmake est très léger, mais déporte la confiance sur les dépôts Git distants utilisés pour récupérer les dépendances.

---

## 5. Sécurité de la stack finale R-Type

Stack retenue : **Raylib + GLFW**, **Asio**, **nlohmann-json**, **GoogleTest**, **vcpkg**.

### 5.1 Modèle de menace

- Adversaire : joueurs distants capables d'envoyer des paquets arbitraires au serveur, et éventuellement de manipuler des fichiers locaux côté client.
- Actifs : intégrité/stabilité du serveur, stabilité des clients, éventuelles données joueurs.

### 5.2 Mesures transverses

**Réseau**
- Encadrement strict des messages (longueur, type, borne) et parsing défensif.
- Séparation forte entre couche réseau et logique de jeu.
- Suivi des CVE Asio/Boost.Asio et mise à jour des versions.

**Graphique / assets**
- Uniquement des assets internes et fiables (textures, fonts, sons) pour éviter l'exploitation des CVE Raylib liées aux polices.
- Aucun chargement de ressources issues du réseau en runtime.

**Dépendances / supply-chain**
- Centralisation via vcpkg, mise à jour régulière, suivi des avis de sécurité.
- Limitation du nombre de bibliothèques tierces.

---

## 6. Conclusion

Les technologies benchmarkées ne présentent pas de blocage majeur en termes de sécurité pour notre cas d'usage, à condition de :

- Garder les bibliothèques à jour et suivre les CVE récentes (Raylib font handling, Asio SSL error handling, etc.).
- Restreindre les entrées aux assets de confiance et valider systématiquement le trafic réseau.
- Intégrer la gestion des dépendances (vcpkg) dans notre démarche de sécurité supply-chain.

Cette page répond au critère **C7 : étude récente des failles de sécurité des technologies benchmarkées** et est référencée dans la soutenance.