# Chasse aux deals : ta liste d'envies, au meilleur prix

But : pour chaque produit de la liste, trouver la meilleure offre réelle (prix total, vendeur fiable, vraie réduction), puis faire le total.

## Étapes

1. **Mets la liste au propre** : pour chaque ligne, la référence exacte. Si une envie est vague (« un casque à réduction de bruit »), pose une seule question (budget max, usage) ou propose 2 modèles maximum, et dis pourquoi.
2. **Fixe un budget** si la personne en a un. Le skill sert aussi à dire « ça dépasse ton budget, voilà ce que j'enlèverais ».
3. **Pour chaque produit**, cherche au moins 3 boutiques (comparateurs ledenicheur.fr, idealo.fr, puis les sites des enseignes). Pour chaque offre, note : boutique, vendu par, prix, livraison, prix total, délai, lien, date et heure.
4. **Passe la meilleure offre au détecteur Vrai prix** (`vrai-prix.md`) : si la réduction est gonflée, dis-le, même si c'est le moins cher.
5. **Passe toute boutique inconnue au détecteur Boutique fiable** (`boutique-fiable.md`). Une boutique à risque est écartée, même moins chère.
6. **Regroupe si ça vaut le coup** : acheter 2 produits au même endroit peut supprimer des frais de port.

## Ce que tu rends

Un tableau, puis le total :

```
| Produit | Meilleure offre | Vendu par | Prix total | Vraie réduction | Lien |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

Total liste : ... €
Économie réelle par rapport au plus bas des 30 jours : ... € (calculée sur les prix trouvés)
À ne pas acheter maintenant : ... (et pourquoi)
```

Les prix changent vite pendant le Black Friday : écris l'heure de ta recherche et conseille de vérifier le prix au moment de payer.
