# Installer CroissantTV sur une TV LG, avec un ordinateur Windows

[← Retour à l'accueil](../README.md) · [Les autres façons d'installer sur LG](LG.md) · [Questions fréquentes](../FAQ.md)

**15 minutes, une seule fois.** Ensuite, tout se passe à la télécommande.

> [!NOTE]
> CroissantTV n'est pas encore dans le magasin d'applications de LG. En attendant, on l'installe avec le
> **réglage officiel de LG** prévu pour ça, depuis un ordinateur.

## Ce qu'il te faut

- **Une TV LG de 2020 ou plus récente**, connectée à Internet.
- **Un ordinateur Windows 10 ou 11**, branché sur la même box que la TV (même Wi-Fi), sans VPN.
- **Une adresse e-mail**, pour créer un compte LG gratuit.

Pas d'ordinateur Windows ? Il y a un guide [avec un Mac](LG-Mac.md) et un guide [avec un smartphone Android](LG-smartphone.md).

---

## Étape 1 — Crée ton compte LG, gratuit

🖥️ **Sur l'ordinateur**

1. Ouvre **[webostv.developer.lge.com](https://webostv.developer.lge.com)** (le site est en anglais).
2. Clique sur **Sign In**, en haut à droite, puis sur **Create Account**.
3. Donne ton e-mail et un mot de passe, puis clique sur le lien que LG t'envoie par e-mail.

Ce compte ne sert qu'à débloquer l'installation sur ta TV. Tu as déjà un compte LG ? Essaie-le d'abord.

## Étape 2 — Installe l'application « Developer Mode »

📺 **Sur la TV**

1. Appuie sur la touche <kbd>Accueil</kbd> (la maison) de la télécommande.
2. Ouvre le magasin d'applications de LG et cherche **Developer Mode**.
3. Installe-la, ouvre-la, puis connecte-toi avec le compte de l'étape 1.

<details>
<summary>Je ne trouve pas Developer Mode dans le magasin</summary>

Vérifie que la TV est connectée à Internet et que les **contrats d'utilisation** de LG sont acceptés dans ses
paramètres : sans eux, le magasin n'affiche presque rien.

</details>

## Étape 3 — Allume les deux interrupteurs

📺 **Sur la TV**

1. Mets **Dev Mode Status** sur **ON**. La TV redémarre : laisse-la faire.
2. Rouvre **Developer Mode**, puis mets **Key Server** sur **ON**.
3. Laisse cet écran affiché : tu vas le recopier à l'étape 5.

![Schéma de l'écran Developer Mode de LG](../images/lg-developer-mode.svg)

## Étape 4 — Installe webOS Dev Manager

🖥️ **Sur l'ordinateur**

1. Télécharge ce logiciel libre et gratuit : c'est lui qui envoie CroissantTV sur la TV.
   **[Télécharger webOS Dev Manager pour Windows](https://github.com/webosbrew/dev-manager-desktop/releases/download/v1.99.21/webOS.Dev.Manager_1.99.21_x64_en-US.msi)** (14 Mo)
2. Double-clique sur le fichier téléchargé, puis **Next**, **Install** et **Finish**.
3. Ouvre **webOS Dev Manager** depuis le menu Démarrer.

<details>
<summary>Windows affiche « Windows a protégé votre ordinateur »</summary>

C'est l'avertissement habituel devant un logiciel peu répandu. Clique sur **Informations complémentaires**,
puis sur **Exécuter quand même**.

</details>

<details>
<summary>Le téléchargement ne démarre pas</summary>

Ouvre [la page de téléchargement de l'outil](https://github.com/webosbrew/dev-manager-desktop/releases/latest)
et prends le fichier dont le nom finit par **x64_en-US.msi**.

</details>

## Étape 5 — Relie l'ordinateur à la TV

🖥️ **Sur l'ordinateur**

1. Choisis **Use Developer Mode**, puis **Next** deux fois : le deuxième écran rappelle ce que tu viens de faire sur la TV.
2. Dans **Address**, recopie l'**IP Address** affichée sur la TV.
3. Dans le champ **Dev Mode passphrase**, recopie la **Passphrase** de la TV, majuscules comprises.
4. Donne un nom à la TV dans **Device Name** (par exemple Salon), puis **Finish**.

Ne touche pas aux autres champs (**Username**, **9922**, **Authentication**) : ils sont déjà bons.

<details>
<summary>Ça ne se connecte pas</summary>

- **Key Server** est bien sur **ON** sur la TV : il se remet sur OFF à chaque redémarrage.
- L'adresse tapée est exactement celle de la TV, et la Passphrase respecte les majuscules.
- L'ordinateur et la TV sont sur la **même box** : pas de réseau « invité », pas de VPN.

</details>

## Étape 6 — Envoie CroissantTV sur la TV

🖥️ **Sur l'ordinateur**

1. Télécharge CroissantTV pour LG, sans l'ouvrir :
   **[CroissantTV-LG.ipk](https://github.com/thomasjanet60-spec/CroissantTV-beta/releases/latest/download/CroissantTV-LG.ipk)**
2. Dans webOS Dev Manager, clique sur **Apps**, puis sur le bouton **Install**, en haut à droite.
3. Choisis le fichier **CroissantTV-LG.ipk**, dans le dossier Téléchargements, et attends la fin de la barre de progression.

<details>
<summary>L'installation échoue</summary>

Redémarre la TV, rouvre **Developer Mode**, remets **Key Server** sur **ON**, puis recommence cette étape.

</details>

## Étape 7 — Ouvre CroissantTV

📺 **Sur la TV**

1. Appuie sur <kbd>Accueil</kbd> : CroissantTV est dans la liste des applications, souvent tout au bout.

Pour la rapprocher : maintiens <kbd>OK</kbd> enfoncé sur sa tuile, puis déplace-la avec les flèches.
Au premier lancement, CroissantTV te guide : voir **[Premiers pas](Premiers-pas.md)**.

---

## Après l'installation

> [!IMPORTANT]
> **Une fois par mois : dix secondes sur la TV.** LG coupe son réglage au bout de **1 000 heures** (environ
> 40 jours) et retire alors CroissantTV. Pour repartir à zéro : ouvre **Developer Mode** sur la TV et appuie
> sur **EXTEND**. Le plus simple est de le faire **le 1<sup>er</sup> de chaque mois**. Si le délai est
> dépassé, rien de grave : refais ce guide à partir de l'étape 3.

**Les mises à jour :** quand une nouvelle version sort, remets **Key Server** sur **ON** sur la TV, puis refais
l'étape 6 avec le nouveau fichier (même lien). Tes sources, tes profils et tes réglages sont conservés.

Désinstaller, garder le mode développeur actif, autres soucis : voir **[la page LG](LG.md)**. Toujours
bloqué ? Écris-nous à **support@croissanttv.fr** en disant à quelle étape tu t'arrêtes ; une photo de l'écran
aide beaucoup.
