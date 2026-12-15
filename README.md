# Dakar Découverte

Interface statique de « Dakar Découverte », une application Web qui aide les habitants et les visiteurs à trouver des lieux à découvrir dans la région de Dakar. Réalisée avec Tailwind CSS.

## Lancer l'application

**Prérequis :** Node.js (npm inclus) et Git.

1. Cloner le dépôt et entrer dans le dossier :
```
git clone https://github.com/Massambaetudevapp/dakar_decouverte.git
cd dakar_decouverte
```

2. Installer Tailwind :
```
npm install
```

3. Générer le fichier CSS (laisser cette commande active pendant le développement) :
```
npx tailwindcss -i input.css -o output.css --watch
```

4. Ouvrir `index.html` dans un navigateur.

Le fichier `output.css` est déjà fourni dans le dépôt : sans modifier le code, l'étape 4 suffit pour voir l'application.

## Page d'accueil

Présentation de l'application, boutons vers la liste et le formulaire, et trois lieux mis en avant.

![Page d'accueil](captures/accueil.png)

## Liste des lieux

Les six lieux sous forme de cartes (image, catégorie, nom, zone, description et lien vers la fiche).

![Liste des lieux](captures/liste.png)

## Fiche : Musée des Civilisations noires

![Fiche du Musée des Civilisations noires](captures/fiche-musee.png)

## Fiche : Monument de la Renaissance africaine

![Fiche du Monument de la Renaissance africaine](captures/fiche-monument.png)

## Fiche : Parc forestier et zoologique de Hann

![Fiche du Parc de Hann](captures/fiche-hann.png)

## Fiche : Marché Kermel

![Fiche du Marché Kermel](captures/fiche-kermel.png)

## Fiche : Village artisanal de Soumbédioune

![Fiche du Village artisanal de Soumbédioune](captures/fiche-soumbedioune.png)

## Fiche : Plage de Yoff

![Fiche de la Plage de Yoff](captures/fiche-yoff.png)

## Proposition d'un lieu

Formulaire pour proposer un nouveau lieu (nom, catégorie, adresse, description, horaires et image facultative).

![Formulaire de proposition d'un lieu](captures/formulaire.png)