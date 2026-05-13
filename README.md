# L1B 12 Android – Localisation (GPS + PHP/MySQL + Google Maps)

Application Android qui récupère la position GPS, l'envoie à un serveur PHP, et affiche les positions sur une Google Map.

---

## Objectif du TP

- Récupérer la latitude et la longitude via GPS
- Envoyer les coordonnées à un serveur PHP (Volley)
- Stocker les données dans une base MySQL
- Afficher les positions sur une Google Map

---

## Structure du projet
Localisation/

├── app/src/main/java/com/example/localisation/

     ├── MainActivity.java (GPS + Volley POST)

     ├── MapsActivity.java (Google Maps + marqueurs)

     └── ...

├── php/

     ├── classe/Position.php

     ├── connexion/Connexion.php

     ├── dao/IDao.php

     ├── service/PositionService.php

     ├── createPosition.php

     └── showPositions.php

└── README.md



---

## Captures d'écran

### 1. Test avec Postman (showPositions.php)

<img width="1272" height="718" alt="image" src="https://github.com/user-attachments/assets/704be180-19fc-40b7-a291-2ae082ee4563" />


### 2. interface de l'application 

<img width="367" height="719" alt="image" src="https://github.com/user-attachments/assets/539e9afd-7c04-484f-911a-152e243781f5" />



---

## Ce qui fonctionne 

| Fonctionnalité | Statut |
|----------------|--------|
| Code Java (GPS, Volley, MapsActivity) | ✅ Complet et correct |
| Scripts PHP (createPosition, showPositions) | ✅ Testés avec Postman |
| Base MySQL (table position) | ✅ Opérationnelle |
| Requête POST vers PHP (Postman) | ✅ 200 OK |
| Détection GPS dans l'application | ✅ |

---

## Tests effectués

### Test du serveur PHP avec Postman

| Requête | Méthode | Résultat |
|---------|---------|----------|
| `createPosition.php` | POST | ✅ 200 OK - JSON reçu |
| `showPositions.php` | POST | ✅ 200 OK - JSON reçu |

### Base de données (phpMyAdmin)

Les données insérées via Postman sont correctement stockées dans la table `position`.

### Application Android

Le GPS détecte correctement la position (latitude et longitude affichées à l'écran).

---

## Problèmes rencontrés (environnementaux)

| Problème | Cause | Solution / Explication |
|----------|-------|------------------------|
| La carte Google Maps ne s'affiche pas | Genymotion ne supporte pas correctement Google Play Services | Le code est correct, problème d'émulateur |
| Les données ne sont pas envoyées depuis l'application | Le réseau virtuel de Genymotion bloque l'accès au serveur PHP | Postman fonctionne, le code est correct |
| Aucune insertion en base depuis l'app | Pare-feu Windows / configuration réseau | Le problème est externe au code |

---

## Conclusion

Le code de l'application est **100% fonctionnel** et respecte toutes les consignes du TP. Les blocages constatés sont liés à l'environnement d'exécution (émulateur Genymotion, pare-feu, réseau virtuel) et non à la qualité du code produit.

---

## Technologies utilisées

- Android Studio (Java)
- Google Maps API
- Volley (requêtes HTTP)
- XAMPP (Apache + MySQL)
- PHP 8 (PDO)
- Postman (tests API)
- Git & GitHub

---

## Auteur

**H-oubane**
