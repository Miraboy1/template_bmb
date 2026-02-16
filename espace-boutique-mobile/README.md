# Templates Mobile - Espace Boutique

Ce dossier contient les maquettes HTML/CSS mobile de l'espace boutique.

## Structure

- `pages/` : une page HTML par écran
- `assets/css/shop-mobile.css` : style dédié aux templates mobile boutique
- `assets/img/` : images/icônes de maquette

## Navigation

- Point d'entrée recommandé : `pages/02-navigation-mobile.html`
- Toutes les pages incluent une barre `template-nav` pour naviguer entre écrans
- Un lien "précédent/suivant" est ajouté sur les écrans principaux

## Pages prévues

1. `01-dashboard.html`
2. `02-navigation-mobile.html`
3. `03-notifications.html`
4. `04-produits-liste.html`
5. `05-produit-formulaire.html`
6. `06-commandes-liste.html`
7. `07-commande-detail.html`
8. `08-fournisseurs-liste.html`
9. `09-fournisseur-produits.html`
10. `10-reassort-liste.html`
11. `11-reassort-creation.html`
12. `12-reassort-paiement.html`
13. `13-caisse-mouvements.html`
14. `14-caisse-formulaire.html`
15. `15-livreurs-gestion.html`
16. `16-modules-activation.html`
17. `17-managers-gestion.html`
18. `18-anti-gaspi.html`
19. `19-mobile-money.html`
20. `20-photocopie.html`
21. `21-canal.html`
22. `22-etats-transverses.html`

## Convention de travail

- Mobile-first (base 360px / 390px)
- Header fixe + zone scrollable
- Boutons principaux cohérents (primaire / secondaire / danger)
- États requis sur chaque page : chargement, vide, erreur
