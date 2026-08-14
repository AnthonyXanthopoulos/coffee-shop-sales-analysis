# Analyse des ventes — chaîne de coffee shops (Maven Roasters)

Analyse de 149 116 transactions sur 3 boutiques new-yorkaises (janvier-juin 2023), combinant méthodes d'analyse classiques et techniques propres au secteur de la restauration (ingénierie de menu, taux d'attachement, analyse de panier).

**Stack :** Python (Pandas, NumPy, Matplotlib) · Power BI

---

## Résultats principaux

**1. La croissance vient du volume, pas du panier moyen.** Le chiffre d'affaires double entre janvier et juin, mais le panier moyen reste stable à 6 dollars sur toute la période — la vente additionnelle reste un levier inexploité.

**2. Une boutique se distingue par son efficacité, pas par son volume.** Astoria ouvre 2 heures de moins par jour que les deux autres boutiques, pour un chiffre d'affaires quasi identique — 13 % de CA en plus par heure d'ouverture.

**3. Taux d'attachement pâtisserie/café : 18,2 %.** Calculé via un indice de panier reconstruit (le jeu de données n'indique pas nativement quels produits sont achetés ensemble — méthode détaillée dans le notebook, section 10).

**4. Aucune tarification psychologique en .99.** Ce menu utilise des incréments de 25 centimes (.00, .25, .50, .75), à l'inverse des pratiques standards de la distribution.

**5. Pas de vrai 80/20 sur le catalogue.** Il faut 54 % des produits pour générer 80 % du chiffre d'affaires — un menu équilibré, pas concentré sur quelques best-sellers.

---

## Méthode

**Partie 1 — Analyse descriptive.** Nettoyage, tendances, comparaison des boutiques, profils horaires.

**Partie 2 — Analyse experte**, avec des angles rarement traités sur ce jeu de données :
- Matrice d'ingénierie de menu (méthode Kasavana & Smith)
- Reconstruction d'un indice de panier (le jeu de données ne fournit pas nativement les paniers complets) et calcul d'un taux d'attachement
- Recherche d'un plafond de capacité aux heures de pointe (résultat négatif, documenté)
- Efficacité commerciale par heure d'ouverture
- Psychologie des prix, concentration du catalogue, mix horaire

## Note sur les données

Ce jeu de données est **simulé** (Maven Analytics, licence Public Domain, à but pédagogique) — pas une extraction de vraie caisse. Il ne contient ni valeur manquante ni doublon, signe caractéristique d'une donnée générée plutôt que collectée. Les analyses de ce projet démontrent une méthode transposable à de vraies données de vente, sans permettre de conclusion sur un commerce réel. Détail complet des limites en fin de notebook.

## Structure du dépôt

```
├── Coffee_Shop_Analyse.ipynb   # Notebook complet
├── charts/                      # 13 graphiques
├── coffee_shop_clean.csv        # Données enrichies (source du dashboard Power BI)
└── README.md
```

## Source

Maven Analytics — Coffee Shop Sales (data playground). Transactions simulées, Maven Roasters, 3 boutiques NYC, janvier-juin 2023.

---

*Anthony Xanthopoulos — [LinkedIn](https://www.linkedin.com/in/anthony-xanthopoulos/)*
