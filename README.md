# Renovartisan

Landing page promotionnelle mono-fichier pour une plateforme de mise en relation entre particuliers et artisans qualifies RGE en France.

## Apercu

Le projet repose sur un unique fichier HTML : `renovartisan.html`. Il contient la structure de la page, les styles CSS, les animations, les contenus marketing, le moteur de traduction et les interactions JavaScript.

La langue par defaut de la page est le francais. Un commutateur permet de basculer l'interface en anglais a tout moment.

## Objectif de la page

La page a pour but de convertir des visiteurs en prospects en leur proposant de demander jusqu'a 3 devis gratuits pour des travaux de renovation. Elle met en avant :

- des artisans certifies RGE
- une reponse garantie sous 24h
- plusieurs corps de metier du batiment
- des signaux de confiance, avis clients et certifications

## Structure de la page

### 1. Navigation fixe

La barre de navigation reste visible en haut de l'ecran et comprend :

- le logo Renovartisan
- des ancres vers les sections principales
- un bouton d'appel a l'action vers le formulaire de devis
- un selecteur de langue FR / EN
- un menu hamburger sur mobile

Fonctionnalites associees :

- effet visuel au scroll
- lien actif mis en evidence selon la section visible
- tiroir mobile ouvrable / refermable

### 2. Hero section

Le hero presente la promesse principale de la plateforme avec :

- un message marketing fort
- un sous-titre orienté conversion
- un mini formulaire de recherche rapide
- des badges de confiance
- une carte visuelle expliquant le parcours en 3 etapes

Fonctionnalites associees :

- formulaire rapide qui redirige l'utilisateur vers le formulaire principal
- textes traduits dynamiquement selon la langue selectionnee

### 3. Statistiques

Section de chiffres cles pour renforcer la credibilite :

- nombre d'artisans
- nombre de projets realises
- note moyenne
- delai de reponse

### 4. Certifications et partenaires

Mise en avant des labels et aides lies a la renovation :

- RGE
- Qualibat
- Qualifelec
- MaPrimeRenov'
- CEE
- Eco-PTZ

### 5. Services proposes

La page presente plusieurs categories de travaux :

- plomberie et chauffage
- electricite
- isolation thermique
- menuiserie et fenetres
- peinture et revetements
- maconnerie et toiture

Chaque carte de service contient :

- un pictogramme
- un titre
- une description
- un bouton qui fait defiler jusqu'au formulaire principal

### 6. Comment ca marche

Section pedagogique en 4 etapes :

1. description du projet
2. selection des artisans
3. reception des devis
4. choix du professionnel

Cette section aide a clarifier le tunnel de conversion.

### 7. Avis clients

Temoignages clients affiches sous forme de cartes avec :

- note 5 etoiles
- avis textuel
- auteur
- contexte du projet

### 8. Formulaire principal de devis

Le formulaire principal collecte les informations du prospect :

- prenom
- nom
- email
- telephone
- code postal
- type de travaux
- description libre du projet

Fonctionnalites associees :

- validation front-end des champs requis
- mise en evidence visuelle des champs invalides
- reinitialisation du formulaire apres soumission valide
- ouverture d'une modale de confirmation

Important :

Le formulaire ne fait actuellement aucun envoi serveur. La soumission est simulee cote client uniquement.

### 9. FAQ

Bloc accordéon contenant les questions frequentes sur :

- la gratuite du service
- la verification des artisans
- les delais de reponse
- les aides de l'Etat
- l'absence d'engagement

Fonctionnalites associees :

- ouverture d'un seul item a la fois

### 10. Footer

Le pied de page contient :

- resume de la marque
- liens vers les services
- liens d'information
- contact
- liens legaux

Certaines actions affichent des modales d'information plutot que de charger une page separee.

## Fonctionnalites interactives

### Langues

- langue par defaut : francais
- bascule possible en anglais via les boutons FR / EN
- mise a jour dynamique des textes, placeholders et certains contenus HTML
- mise a jour de `lang` sur la balise HTML
- mise a jour dynamique du titre et de la meta description pour le SEO selon la langue active

### Navigation et scroll

- scroll fluide vers les sections
- bouton retour en haut
- barre sticky en bas de page apres un certain scroll
- mise en surbrillance du lien de navigation correspondant a la section visible

### Mobile

- drawer mobile pour la navigation
- fermeture du menu en cliquant hors du drawer
- verrouillage du scroll arriere-plan quand le drawer est ouvert

### Modales

- modale de succes apres soumission valide du formulaire
- modale d'information pour les liens A propos / Partenaire / Blog
- modale legale pour mentions legales, confidentialite et CGU
- fermeture via clic exterieur ou touche Echap

### Animations

- animations d'apparition au chargement
- reveal au scroll via `IntersectionObserver`
- micro-effets sur cartes, boutons et elements flottants

## SEO et contenus marketing

La page integre des optimisations SEO directement dans le HTML :

- balises meta titre, description, keywords, canonical
- Open Graph
- Twitter Card
- balisage JSON-LD de type `LocalBusiness`
- contenu oriente conversion et signaux de confiance

Note importante :

Les metadonnees SEO initiales sont redigees en francais. Le script adapte uniquement le titre et la meta description au changement de langue. Les autres balises sociales restent configurees en francais.

## Accessibilite

La page inclut plusieurs bonnes pratiques :

- attributs `aria-label`
- roles de navigation et de dialogue
- etats `aria-pressed` pour le selecteur de langue desktop
- fermeture clavier via `Escape`

Points a ameliorer si le projet evolue :

- gestion du focus dans les modales
- synchronisation de tous les attributs ARIA entre langues
- validation de formulaire plus complete avec messages explicites

## Technologies

- HTML5
- CSS3 integre dans la page
- JavaScript vanilla integre dans la page
- Google Fonts : DM Serif Display et DM Sans

## Arborescence actuelle

```text
.
|-- README.md
|-- Readme.txt
`-- renovartisan.html
```

## Utilisation locale

1. Ouvrir `renovartisan.html` dans un navigateur.
2. Naviguer entre les sections avec le menu.
3. Laisser la langue par defaut en francais ou basculer en anglais.
4. Utiliser le formulaire rapide ou le formulaire principal.

## Limites actuelles

- aucune connexion a une API ou a un backend
- aucune persistance des donnees
- aucune soumission reelle du formulaire
- toutes les donnees de contact, avis et informations legales sont statiques
- traduction geree en local dans un objet JavaScript unique

## Pistes d'amelioration

- connecter le formulaire a un service d'envoi ou CRM
- decouper HTML, CSS et JavaScript en fichiers separes
- ajouter une vraie page de mentions legales et de confidentialite
- sauvegarder la langue choisie dans `localStorage`
- internationaliser aussi les balises Open Graph et le JSON-LD
- ajouter des tests front-end et une validation plus robuste

## English Summary

Renovartisan is a single-file promotional landing page for a French home renovation lead-generation service. The page defaults to French and can be switched to English with a built-in language toggle. It includes a sticky navigation bar, hero section, quick quote form, services grid, process explanation, testimonials, FAQ, lead form, footer, responsive mobile drawer, success and information modals, reveal-on-scroll animations, and SEO metadata.

The project is fully static for now: no backend, no real form submission, and no data persistence. All translations and behaviors are handled directly inside `renovartisan.html` with vanilla JavaScript.