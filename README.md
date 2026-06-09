# SAME Tunisie — Site vitrine

Site web vitrine pour **SAME Tunisie**, professionnel du matériel hydraulique
pour le **bâtiment** et l'**agriculture** en Tunisie, au Maghreb et en Afrique.

Ce site est inspiré du site existant [www.same.com.tn](http://www.same.com.tn),
reconstruit en version **statique, moderne et responsive** (HTML / CSS / JavaScript),
sans dépendance ni étape de build.

## Pages

| Fichier | Page |
|---------|------|
| `index.html` | Accueil (hero, secteurs, catalogue, à propos) |
| `presentation.html` | Présentation / Qui sommes-nous |
| `batiment.html` | Secteur Bâtiment (plomberie, chauffage, pompes…) |
| `agricole.html` | Secteur Agricole (irrigation, arrosage) |
| `produits.html` | Catalogue produits par famille |
| `partenaires.html` | Partenaires & marques |
| `contact.html` | Coordonnées, formulaire et carte |

## Structure

```
.
├── index.html, presentation.html, batiment.html,
│   agricole.html, produits.html, partenaires.html, contact.html
├── css/style.css        # styles (palette, layout, responsive)
├── js/main.js           # menu mobile, animations, compteurs, formulaire
└── assets/              # logo.svg, favicon.svg
```

## Lancer le site en local

Aucune installation requise. Au choix :

```bash
# Ouvrir directement le fichier
xdg-open index.html        # Linux
open index.html            # macOS

# Ou via un petit serveur local
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Coordonnées (à vérifier / personnaliser)

- **Adresse** : 64 bis Rue Ibn Khaldoun, 1001 Tunis RP, Tunisie
- **Téléphone** : +216 71 330 095 / +216 71 330 164
- **Fax** : +216 71 347 764
- **Email** : info@same.com.tn

## À personnaliser

- **Logo** : remplacer `assets/logo.svg` par le logo officiel si disponible.
- **Photos produits** : ajouter des visuels réels dans `assets/` et les intégrer
  dans les cartes produits (actuellement illustrées par des icônes SVG).
- **Partenaires** : remplacer les noms de marques indicatifs dans
  `partenaires.html` par les partenaires réels.
- **Formulaire de contact** : le formulaire est une démo front-end. Pour recevoir
  les messages, le brancher sur un service (Formspree, backend PHP/mail, etc.).
- **Chiffres clés** : ajuster les statistiques dans `index.html` /
  `presentation.html` (`data-count`).

## Déploiement

Site 100 % statique : déployable tel quel sur GitHub Pages, Netlify, Vercel,
ou tout hébergement classique (FTP).
