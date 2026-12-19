# Installer CroissantTV sur une TV LG, avec un Mac

[← Retour à l'accueil](../README.md) · [Les autres façons d'installer sur LG](LG.md) · [Questions fréquentes](../FAQ.md)

**15 minutes, une seule fois.** Ensuite, tout se passe à la télécommande.

> [!NOTE]
> CroissantTV n'est pas encore dans le magasin d'applications de LG. En attendant, on l'installe avec le
> **réglage officiel de LG** prévu pour ça, depuis un Mac.

## Ce qu'il te faut

- **Une TV LG de 2020 ou plus récente**, connectée à Internet.
- **Un Mac**, branché sur la même box que la TV (même Wi-Fi), sans VPN.
- **Une adresse e-mail**, pour créer un compte LG gratuit.

Pas de Mac ? Il y a un guide [avec un ordinateur Windows](LG-ordinateur.md) et un guide [avec un smartphone Android](LG-smartphone.md).

---

## Étape 1 — Crée ton compte LG, gratuit

💻 **Sur le Mac**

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
3. Laisse cet écran affiché : tu vas le recopier à l'étape 6.

![Schéma de l'écran Developer Mode de LG](../images/lg-developer-mode.svg)

## Étape 4 — Installe webOS Dev Manager

💻 **Sur le Mac**

1. Télécharge ce logiciel libre et gratuit : c'est lui qui envoie CroissantTV sur la TV. Le même fichier sert
   à tous les Mac, à puce Apple comme Intel.
   **[Télécharger webOS Dev Manager pour Mac](https://github.com/webosbrew/dev-manager-desktop/releases/download/v1.99.21/webOS.Dev.Manager_1.99.21_universal.dmg)** (24 Mo)
2. Ouvre le fichier téléchargé : une fenêtre s'affiche. Glisse-y l'icône **webOS Dev Manager** sur le dossier **Applications**.

<details>
<summary>Le téléchargement ne démarre pas</summary>

Ouvre [la page de téléchargement de l'outil](https://github.com/webosbrew/dev-manager-desktop/releases/latest)
et prends le fichier dont le nom finit par **universal.dmg**.

</details>

## Étape 5 — Autorise le Mac à l'ouvrir

💻 **Sur le Mac**

1. Ouvre **webOS Dev Manager** depuis le dossier Applications. Le Mac refuse : c'est prévu. Ferme son message avec **Terminé** (ou **OK**), sans rien mettre à la corbeille.
2. Ouvre le menu Pomme, tout en haut à gauche de l'écran, puis **Réglages Système** et **Confidentialité et sécurité**.
3. Descends tout en bas de la page et clique sur **Ouvrir quand même**, une seconde fois si le Mac le redemande, puis tape le mot de passe du Mac.
4. webOS Dev Manager s'ouvre. Si le Mac demande l'accès aux appareils de ton réseau local, tout de suite ou un peu plus tard, clique sur **Autoriser** : sans cet accord, il ne trouve pas la TV.

![Schéma de Réglages Système : le bouton Ouvrir quand même](../images/mac-ouvrir-webos-dev-manager.svg)

<details>
<summary>Pourquoi le Mac refuse-t-il ce logiciel ?</summary>

Le Mac refuse d'office tout logiciel qui n'a pas payé la vérification d'Apple. webOS Dev Manager est un
logiciel libre et gratuit, dont le code est public : il ne l'a pas. L'accord ne se donne qu'une fois.

</details>

<details>
<summary>Je ne vois pas « Ouvrir quand même »</summary>

Le bouton n'apparaît qu'après un essai d'ouverture, et pendant une heure environ : rouvre webOS Dev Manager,
ferme le message, puis reviens dans les réglages.

Sur un Mac plus ancien (macOS 12 ou avant), il se trouve dans **Préférences Système › Sécurité et
confidentialité**, onglet **Général**.

</details>

<details>
<summary>webOS Dev Manager ne s'ouvre pas après l'accord</summary>

Rouvre-le depuis le dossier Applications : cette fois, le Mac propose **Ouvrir**.

</details>

## Étape 6 — Relie le Mac à la TV

💻 **Sur le Mac**

1. Choisis **Use Developer Mode**, puis **Next** deux fois : le deuxième écran rappelle ce que tu viens de faire sur la TV.
2. Dans **Address**, recopie l'**IP Address** affichée sur la TV.
3. Dans le champ **Dev Mode passphrase**, recopie la **Passphrase** de la TV, majuscules comprises.
4. Donne un nom à la TV dans **Device Name** (par exemple Salon), puis **Finish**.

Ne touche pas aux autres champs (**Username**, **9922**, **Authentication**) : ils sont déjà bons.

<details>
<summary>Ça ne se connecte pas</summary>

- **Key Server** est bien sur **ON** sur la TV : il se remet sur OFF à chaque redémarrage.
- L'adresse tapée est exactement celle de la TV, et la Passphrase respecte les majuscules.
- Le Mac et la TV sont sur la **même box** : pas de réseau « invité », pas de VPN.

</details>

<details>
<summary>« SSH Error: Failed to connect: No route to host »</summary>

Le Mac n'a pas donné à webOS Dev Manager l'accès au réseau local. Ouvre **Réglages Système › Confidentialité
et sécurité › Réseau local** et allume l'interrupteur de **webOS Dev Manager**, puis quitte webOS Dev Manager
et rouvre-le.

</details>

## Étape 7 — Envoie CroissantTV sur la TV

💻 **Sur le Mac**

1. Télécharge CroissantTV pour LG, sans l'ouvrir :
   **[CroissantTV-LG.ipk](https://github.com/thomasjanet60-spec/CroissantTV-beta/releases/latest/download/CroissantTV-LG.ipk)**
2. Dans webOS Dev Manager, clique sur **Apps**, puis sur le bouton **Install**, en haut à droite.
3. Choisis le fichier **CroissantTV-LG.ipk**, dans le dossier Téléchargements, et attends la fin de la barre de progression.

<details>
<summary>L'installation échoue</summary>

Redémarre la TV, rouvre **Developer Mode**, remets **Key Server** sur **ON**, puis recommence cette étape.

</details>

## Étape 8 — Ouvre CroissantTV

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
l'étape 7 avec le nouveau fichier (même lien). Tes sources, tes profils et tes réglages sont conservés.

Désinstaller, garder le mode développeur actif, autres soucis : voir **[la page LG](LG.md)**. Toujours
bloqué ? Écris-nous à **support@croissanttv.fr** en disant à quelle étape tu t'arrêtes ; une photo de l'écran
aide beaucoup.
