# Nono Memo — application Android (APK)

Jeux de mémoire et de réflexion, prêts à être transformés en application Android
grâce à GitHub (aucun logiciel à installer sur votre ordinateur).

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `www/index.html` | L'application Nono Memo (le jeu lui-même) |
| `capacitor.config.json` | Nom et identifiant de l'application |
| `package.json` | Outils de fabrication (Capacitor) |
| `assets/` | Icône de l'application (lettre N sur fond dégradé) |
| `.github/workflows/build-apk.yml` | Recette automatique qui fabrique l'APK |

## Fabriquer l'APK (5 minutes)

1. Créez un compte sur <https://github.com> si besoin, puis **New repository**
   (par exemple `nono-memo`, en privé ou public).
2. Envoyez **tout le contenu de ce dossier** dans le dépôt
   (bouton **Add file → Upload files**, glissez les fichiers **et les dossiers**,
   y compris `.github`). Validez avec **Commit changes**.
   - Si le dossier `.github` n'apparaît pas après l'envoi, créez le fichier
     à la main : **Add file → Create new file**, nom
     `.github/workflows/build-apk.yml`, puis collez son contenu.
3. Ouvrez l'onglet **Actions** : la fabrication démarre toute seule
   (compter 4 à 8 minutes). Sinon : **Construire l'APK → Run workflow**.
4. Quand la pastille est verte, ouvrez l'exécution et téléchargez
   **Nono-Memo-apk** tout en bas (dans *Artifacts*). Décompressez le ZIP :
   vous obtenez **`Nono-Memo.apk`**.

### Option : lien de téléchargement direct

Pour avoir un lien simple à envoyer par message ou e-mail, créez une version :
**Releases → Create a new release**, tag `v1.0` (le `v` est important),
validez. L'APK sera joint automatiquement à la version quelques minutes plus tard.

## Installer sur la tablette ou le téléphone

1. Copiez `Nono-Memo.apk` sur l'appareil (e-mail, clé USB, Drive, lien GitHub…).
2. Ouvrez le fichier. Android demande d'**autoriser l'installation depuis cette
   source** (réglage à accepter une seule fois), puis touchez **Installer**.
3. L'icône **Nono Memo** apparaît avec les autres applications.

> Cet APK est de type « debug » : parfait pour installer chez soi et pour la
> famille. Pour le publier sur le Google Play Store, il faudra un APK/AAB signé
> (compte développeur Google Play à 25 $) ; dites-le et on prépare cette étape.

## Mettre à jour l'application

Remplacez `www/index.html` dans le dépôt par la nouvelle version, validez :
GitHub refabrique l'APK. Installez-le par-dessus l'ancien : la progression
(niveaux, étoiles) est conservée.

## Bon à savoir

- **Polices** : Nunito et Fredoka se téléchargent depuis Internet (Google Fonts).
  Sans connexion, l'application utilise la police du système : tout fonctionne,
  seule l'apparence change légèrement.
- **Bouton ⏻ Éteindre** : il affiche l'écran « éteint » dans l'application. Pour
  quitter vraiment, utilisez le geste ou le bouton Retour/Accueil d'Android.
- **Voix** : la lecture à voix haute dépend du moteur de synthèse vocale
  installé sur l'appareil (Google par défaut).
