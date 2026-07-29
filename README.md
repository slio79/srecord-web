# srecord-web

Éditeur de fichiers Motorola S-record qui s'exécute entièrement dans le navigateur.

**▶ [Ouvrir l'éditeur](https://slio79.github.io/srecord-web/)**

Aucune installation, aucun compte, aucun serveur : le fichier est lu par le navigateur et n'est
jamais téléversé. Enregistrer déclenche un simple téléchargement du fichier modifié.

## Fonctionnalités

- Analyse des enregistrements S0 à S9, adresses 16 / 24 / 32 bits, vérification des sommes de
  contrôle et détection des discontinuités d'adresse.
- Vue hexadécimale avec adresse, octets et **colonne ASCII à droite**, en regard des lignes
  S-record brutes colorées champ par champ. Le curseur est unique et partagé : cliquer d'un côté
  déplace l'autre.
- **Inspecteur de données** : binaire, entiers 8 / 16 / 24 / 32 / 64 bits signés et non signés,
  flottants 32 et 64 bits, caractère, chaînes UTF-8 et UTF-16, en **petit-boutiste et
  gros-boutiste affichés simultanément**. Chaque case est éditable.
- **Édition avec recalcul automatique de la somme de contrôle** de la ligne S-record concernée.
  Les octets modifiés apparaissent en rouge. Annulation et rétablissement illimités.
- Sélection normale ou rectangulaire (mode colonne), recherche, saut à une adresse.

## Raccourcis

| Raccourci | Action |
| --- | --- |
| <kbd>Tab</kbd> | Basculer colonne hexadécimale / ASCII |
| <kbd>Alt</kbd>+<kbd>C</kbd> | Sélection rectangulaire (mode colonne) |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> | Tout sélectionner |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>Maj</kbd>+<kbd>C</kbd> | Copier en hexadécimal / en ASCII |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Annuler / rétablir |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> / <kbd>F3</kbd> | Rechercher / occurrence suivante |
| <kbd>Ctrl</kbd>+<kbd>G</kbd> | Aller à une adresse |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | Enregistrer le fichier modifié |
| <kbd>Ctrl</kbd>+<kbd>L</kbd> / <kbd>Ctrl</kbd>+<kbd>I</kbd> | Afficher les lignes S-record / l'inspecteur |
| <kbd>F1</kbd> | Aide |

## Hors ligne

`index.html` est autonome : aucune dépendance, aucun réseau. Téléchargez le fichier et ouvrez-le
directement, il fonctionne à l'identique.

## Application Windows

Une version de bureau en C# / WinForms existe également, avec en plus le mode Latin-1 et l'export
d'un dump hexadécimal en texte.
