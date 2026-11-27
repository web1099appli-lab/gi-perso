# GI-Perso

**Le gestionnaire personnel de comptes internet, mail, hébergements et contacts, gratuit.** Application Windows 10 / 11.

GI-Perso range au même endroit vos identifiants de sites, les réglages de vos boîtes mail, les accès
à vos hébergements web et votre carnet d'adresses. Les données sont chiffrées sur votre ordinateur,
et l'application ne se connecte jamais à internet.

## Télécharger

👉 **[Dernière version](https://github.com/web1099appli-lab/gi-perso/releases/latest)** :
`GI-Perso-Setup-x.y.z.exe` (installeur, sans droits administrateur) ou `GI-Perso-Portable-x.y.z.exe`
(sans installation : les données sont rangées dans le dossier `GI-Perso-Donnees` à côté du programme,
par exemple sur une clé USB ; elles s'ouvrent sur le PC et le compte Windows qui les ont créées).

Le logiciel n'est pas signé par un certificat payant : si Windows affiche « Windows a protégé votre
ordinateur », cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.

Premier lancement : utilisateur `admin`, mot de passe `admin`, à changer aussitôt.

## Fonctions

- Trois types de fiches : **comptes internet**, **comptes mail** (serveurs POP, SMTP, IMAP et ports),
  **hébergements** (fournisseur, FTP, MySQL)
- **Contacts** : nom, prénom, photo, téléphone, mobile, e-mail, date d'anniversaire (avec rappel),
  site internet, adresse, réseaux sociaux (Facebook, Instagram, LinkedIn, X, TikTok, YouTube) et notes
- **Catégories** personnalisables, filtre, regroupement, tri et recherche instantanée
- **Accès protégé** par utilisateur et mot de passe, plusieurs utilisateurs possibles
- **Données chiffrées**, mots de passe masqués, presse-papiers vidé 30 secondes après une copie
- **Sauvegarde chiffrée** (AES-256, protégée par mot de passe) pour retrouver ses données sur un autre PC
- **Impression** d'une fiche ou d'une liste, avec aperçu
- **Mode clair, mode sombre** ou selon Windows
- Mise à jour sans perte de données, désinstallation propre

## Utiliser GI-Perso sur plusieurs ordinateurs

1. Sur le premier PC : **Paramètres > Exporter une sauvegarde** (fichier `.gipb` protégé par mot de passe).
2. Copiez ce fichier sur l'autre PC (clé USB, cloud…).
3. Sur l'autre PC : **Paramètres > Importer une sauvegarde**. L'import remplace les données de ce PC.

## Raccourcis clavier

| Touches | Action |
|---|---|
| Ctrl+N | Nouvelle fiche |
| F2 | Modifier |
| Ctrl+S | Enregistrer |
| Échap | Annuler |
| Ctrl+F | Rechercher |

## Licence

Logiciel gratuit, fourni « en l'état » : voir [LICENCE.txt](LICENCE.txt).
Aucun composant tiers : C# / .NET Framework 4.8 (inclus dans Windows) ; installeur Inno Setup.

*Conçu et développé avec Claude Code.*
