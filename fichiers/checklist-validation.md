# Checklist de validation — Bizerte Voyages

À dérouler **sur l'adresse publique** (GitHub Pages), pas sur Live Server, juste avant la livraison.
Cocher une case (`[x]`) seulement après avoir vérifié soi-même.

- **Dépôt GitHub :** `https://github.com/<compte>/bizerte-voyages`
- **Adresse publiée :** `https://<compte>.github.io/bizerte-voyages/`
- **Testé par / le :** ______________________

## A. Publication

- [ ] 1. Le dépôt `bizerte-voyages` est **public** et contient `index.html`, `style.css`, `images/` et `fichiers/`.
- [ ] 2. GitHub Pages est configuré sur la branche `main`, dossier racine ; le déploiement est terminé et vert dans l'onglet **Actions**.
- [ ] 3. L'adresse publique s'ouvre depuis un téléphone (sans Live Server, sans double-clic sur le fichier).

## B. Tests de l'étape 7

- [ ] 4. **Navigation** : les 4 liens du menu (Accueil, Nos circuits, Galerie, Demande de devis) mènent à la bonne section.
- [ ] 5. **Ancres** : les boutons « Demander un devis », « Voir nos circuits » et les 3 boutons « Réserver » mènent à la bonne section.
- [ ] 6. **Aucun 404** : onglet Network (F12) → rechargement → aucune ligne rouge (fichiers Bootstrap en statut 200).
- [ ] 7. **Images** : les 10 images s'affichent (hero, 3 circuits, 6 galerie).
- [ ] 8. **Poids** : onglet Network → total transféré de la page **inférieur à 2 Mo**. Relevé : ________ Mo.
- [ ] 9. **Responsive 375 px** : mode appareil, aucun défilement horizontal ; menu burger fonctionnel ; boutons du hero empilés en pleine largeur ; textes lisibles.
- [ ] 10. **Responsive 1440 px** : aucun défilement horizontal ; hero en 2 zones (texte / image) ; 3 circuits sur une ligne, cartes de même hauteur ; galerie sur 3 colonnes.
- [ ] 11. **Console** : onglet Console → **aucune erreur en rouge**.
- [ ] 12. **Formulaire** : libellés présents, liste de circuits, case à cocher ; l'alerte verte sous le formulaire se ferme avec la croix.

## C. Après correction éventuelle

- [ ] 13. Les anomalies relevées ont été corrigées, envoyées (`commit` + `push`) et **retestées** sur l'adresse publique.
- [ ] 14. La livraison contient le lien du dépôt GitHub et l'adresse publiée.

**Anomalies relevées :** ______________________________________________
