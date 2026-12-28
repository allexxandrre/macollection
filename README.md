[readme_github_macollection.md](https://github.com/user-attachments/files/36938493/readme_github_macollection.md)
# 📚 MaCollection

Application web progressive (**PWA**) permettant de gérer, organiser et suivre facilement sa collection personnelle depuis son téléphone ou son ordinateur.

🔗 **Accéder à l'application :** [https://allexxandrre.github.io/macollection/](https://allexxandrre.github.io/macollection/)

---

## ✨ Fonctionnalités principales

* **Multi-catégories** : Livres, Jeux vidéo, CD, Vinyles, DVD, LEGO et Objets de collection.
* **3 modes d'affichage** :
  * **Grille** (cartes au format portrait 2:3 avec zoom au survol)
  * **Liste** (tableau détaillé)
  * **Bibliothèque** (présentation sur étagères avec étiquette d'emplacement)
* **Scanner de code-barres / ISBN** :
  * Scan rapide depuis la fiche d'un article.
  * **Ajout multiple** avec scan à la volée pour enchaîner plusieurs livres.
* **Récupération automatique des infos & jaquettes** :
  * **Livres** : Open Library & Google Books (avec prix public si disponible).
  * **CD / Vinyles** : MusicBrainz & Cover Art Archive.
  * **Jeux vidéo** : RAWG / PocketBase.
  * **Autres codes-barres (EAN/UPC)** : UPCitemdb.
* **Suivi de valeur & plus-value** : Prix d'achat vs valeur estimée, plus liens directs vers *eBay (ventes réussies)*, *PriceCharting* et *Leboncoin*.
* **Prêts & Séries** : Suivi des objets prêtés (avec alerte après 30 jours), gestion des séries/tomes et filtre **Doublons**.
* **Tableau de bord & Statistiques** : Graphiques interactifs (Chart.js), **Tirage au sort** (quoi lire/jouer ?), rappel de sauvegarde.
* **Personnalisation** : Mode clair / sombre, 4 palettes de couleurs (*Indigo, Émeraude, Ambre, Rose*), activation/désactivation des micro-animations.
* **Sauvegarde & Mode hors ligne** : Export/Import **JSON**, Export **CSV**, cache local et Service Worker PWA.

---

## 📲 Installation sur téléphone (PWA)

1. Ouvrez [l'application](https://allexxandrre.github.io/macollection/) dans **Chrome** (Android) ou **Safari** (iOS).
2. Ouvrez le menu du navigateur et sélectionnez **« Installer l'application »** ou **« Sur l'écran d'accueil »**.
3. L'application s'ouvre désormais comme une app native avec son icône dédiée.

---

## 🛠️ Technologies utilisées

* **HTML5 / CSS3** & **Tailwind CSS**
* **JavaScript** (Vanilla JS)
* **Lucide Icons** & **Chart.js**
* **PWA** (`manifest.webmanifest` + `sw.js` en stratégie *Network First*)

---

## ⚙️ Paramètres optionnels

Depuis l'onglet **Paramètres & Thèmes**, vous pouvez configurer :
* Votre **palette de couleurs** et le **mode sombre**.
* Une **clé API RAWG** (gratuite) pour la recherche avancée de jaquettes de jeux vidéo.
* Une URL **PocketBase** pour la synchronisation temps réel.
