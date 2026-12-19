# Installer CroissantTV sur une TV Samsung, avec un ordinateur Windows

[← Retour à l'accueil](../README.md) · [Les autres façons d'installer sur Samsung](Samsung.md) · [Questions fréquentes](../FAQ.md)

**15 minutes, une seule fois.** Ensuite, tout se passe à la télécommande.

> [!NOTE]
> CroissantTV n'est pas encore dans le magasin d'applications de Samsung. En attendant, on l'installe avec le
> **réglage officiel de Samsung** prévu pour ça, depuis un ordinateur.

## Ce qu'il te faut

- **Une TV Samsung de 2019 ou plus récente**, connectée à Internet.
- **Un ordinateur Windows** 10 ou 11, branché sur la même box que la TV (même Wi-Fi), sans VPN.
- **Un compte Samsung, gratuit.** Tu pourras le créer en chemin si tu n'en as pas.

Pas d'ordinateur Windows ? Il y a un guide [avec un Mac](Samsung-Mac.md) et un guide [avec un smartphone Android](Samsung-smartphone.md).

---

## Étape 1 — Installe Apps2Samsung

🖥️ **Sur l'ordinateur**

1. Télécharge ce logiciel libre et gratuit : c'est lui qui envoie CroissantTV sur la TV.
   **[Télécharger Apps2Samsung pour Windows](https://github.com/Apps2Samsung/Apps2Samsung/releases/download/v3.3.1/Apps2Samsung-v3.3.1-win-x64.msi)** (72 Mo)
2. Double-clique sur le fichier téléchargé et laisse l'installation se faire.
3. Ouvre **Apps2Samsung** depuis le menu Démarrer.

> [!NOTE]
> Apps2Samsung n'est traduit qu'en partie : un bouton peut être en français ou en anglais. Ce guide donne les deux.

<details>
<summary>Windows affiche « Windows a protégé votre ordinateur »</summary>

C'est l'avertissement habituel devant un logiciel peu répandu. Clique sur **Informations complémentaires**,
puis sur **Exécuter quand même**.

</details>

<details>
<summary>« Le contrôle intelligent des applications a bloqué une application »</summary>

Ce réglage de Windows 11 bloque sans exception les logiciels récents. Ne le coupe pas pour ça, il ne se
rallume pas toujours : prends plutôt le [guide avec un smartphone Android](Samsung-smartphone.md).

</details>

<details>
<summary>Le téléchargement ne démarre pas</summary>

Ouvre [la page de téléchargement de l'outil](https://github.com/Apps2Samsung/Apps2Samsung/releases/latest)
et prends le fichier dont le nom finit par **win-x64.msi**.

</details>

## Étape 2 — Relève l'adresse à donner à la TV

🖥️ **Sur l'ordinateur**

1. Apps2Samsung cherche ta TV tout seul. Sur la carte de la TV, clique sur **Fix Developer Mode**.
2. Le logiciel affiche une adresse, sous **Entrez cette adresse IP** (ou **Enter this IP address**) : quatre nombres séparés par des points, comme `192.168.1.25`.
3. Laisse cet écran ouvert : la TV va te demander cette adresse.

<details>
<summary>Je ne vois ni la TV ni l'adresse</summary>

Ouvre l'onglet **Settings**, puis **Advanced** : l'adresse de ton ordinateur est sur la ligne **Local IP**.
Note-la et continue.

</details>

## Étape 3 — Ouvre le réglage caché de la TV

📺 **Sur la TV**

1. Appuie sur la touche <kbd>Accueil</kbd> (la maison), puis ouvre **Applications**.
2. Sur cet écran, tape <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> <kbd>4</kbd> <kbd>5</kbd> à la télécommande, à la suite.

Pas de chiffres sur la télécommande ? Appuie sur la touche <kbd>123</kbd> : un pavé de chiffres s'affiche à l'écran.

<details>
<summary>Rien ne s'ouvre</summary>

Vérifie que tu es bien sur l'écran **Applications**, pas sur l'accueil, puis tape les cinq chiffres sans
t'arrêter.

Sur les TV les plus récentes (2025 et après), descends d'abord tout en bas de cet écran, jusqu'aux réglages
des applications (**App Settings**), et tape les chiffres là.

</details>

## Étape 4 — Active-le et tape l'adresse

📺 **Sur la TV**

1. Mets **Mode développeur** sur **Activé**.
2. Dans **Adresse IP du PC hôte**, tape l'adresse relevée à l'étape 2.
3. Valide avec **OK**.

![Schéma de la fenêtre Mode développeur de Samsung](../images/samsung-mode-developpeur.svg)

## Étape 5 — Redémarre la TV pour de bon

📺 **Sur la TV**

1. Maintiens la touche <kbd>Marche</kbd> de la télécommande enfoncée, jusqu'à voir le logo Samsung.

Éteindre et rallumer ne suffit pas : c'est une simple veille. Si rien ne se passe, débranche la TV
30 secondes, puis rebranche-la.

## Étape 6 — Vérifie que la TV est prête

🖥️ **Sur l'ordinateur**

1. Reviens dans Apps2Samsung et clique sur **I restarted it**.
2. La carte de la TV affiche **Prêt à installer.** (ou **Ready to install.**)

<details>
<summary>Ma TV n'apparaît pas</summary>

- La TV est allumée, sur la **même box** que ton ordinateur, et aucun VPN n'est allumé.
- Sinon, ouvre le menu **⋯**, choisis **Add TV by IP…** et tape l'adresse de la TV. Elle se lit sur la TV dans **Paramètres › Général › Réseau › État du réseau › Paramètres IP**.

</details>

<details>
<summary>La carte ne passe pas à « Prêt à installer »</summary>

Refais les étapes 3 à 5 : retape l'adresse dans la fenêtre **Mode développeur** de la TV, puis redémarre-la
complètement, en la débranchant une à deux minutes.

</details>

## Étape 7 — Envoie CroissantTV sur la TV

🖥️ **Sur l'ordinateur**

1. Télécharge CroissantTV pour Samsung, sans l'ouvrir :
   **[CroissantTV-Samsung.wgt](https://github.com/thomasjanet60-spec/CroissantTV-beta/releases/latest/download/CroissantTV-Samsung.wgt)**
2. Dans Apps2Samsung, clique sur **Installer un fichier…** (ou **Install a file…**), puis sur **Parcourir…** (ou **Browse…**) et choisis **CroissantTV-Samsung.wgt**, dans le dossier Téléchargements.
3. Clique sur **Installer sur…** (ou **Install on…**). La première fois, connecte-toi à ton compte Samsung (ou crée-le) quand on te le demande.
4. Attends le message de réussite (**Installation successful**).

<details>
<summary>Une erreur pendant la connexion au compte Samsung</summary>

Attends un quart d'heure et réessaie : les serveurs de Samsung limitent le nombre d'essais.

Si la page affiche « Access denied » (souvent avec Firefox) : dans Apps2Samsung, clique sur **Copier le lien
de connexion** et colle-le dans un autre navigateur.

</details>

<details>
<summary>L'installation s'interrompt ou parle de « certificate »</summary>

Vérifie que la TV est bien connectée à Internet et que sa date et son heure sont justes, puis relance. Si elle
s'interrompt encore, redémarre la TV et recommence cette étape.

</details>

<details>
<summary>« This app needs Tizen 5.0 or newer »</summary>

Ta TV date d'avant 2019 : CroissantTV ne peut pas y fonctionner.

</details>

## Étape 8 — Ouvre CroissantTV

📺 **Sur la TV**

1. Appuie sur <kbd>Accueil</kbd>, puis ouvre **Applications** : CroissantTV y est.

Pour l'avoir sous la main : appui long sur sa tuile, puis **Ajouter à l'accueil**.
Au premier lancement, CroissantTV te guide : voir **[Premiers pas](Premiers-pas.md)**.

---

## Après l'installation

**Les mises à jour :** quand une nouvelle version sort, refais l'étape 7 avec le nouveau fichier (même lien),
**depuis le même ordinateur** : Samsung n'accepte une mise à jour que si elle vient de l'appareil qui a fait
la première installation. Tes sources, tes profils et tes réglages sont conservés.

Désinstaller, changer d'ordinateur, autres soucis : voir **[la page Samsung](Samsung.md)**. Toujours bloqué ?
Écris-nous à **support@croissanttv.fr** avec le modèle de ta TV et l'étape où tu t'arrêtes ; une photo de
l'écran aide beaucoup.
