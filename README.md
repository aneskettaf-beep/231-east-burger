# 231 East St. — maquette de commande en ligne

Maquette (démo) du site vitrine + commande en ligne du restaurant 231 East St., Annecy.
Un seul fichier `index.html`, sans backend : les commandes sont stockées dans le navigateur (localStorage).
Le paiement par carte est **simulé** (aucun paiement réel), en attendant l'intégration Stripe.

- Client : choisir des articles → panier → À emporter ou Livraison → paiement.
- Cuisine : lien « Espace équipe 🔒 » en bas de page → PIN 2310.
- Livreur : même lien → PIN 7231.

Les commandes ne sont visibles que dans le navigateur où elles ont été passées (démo sans serveur).
