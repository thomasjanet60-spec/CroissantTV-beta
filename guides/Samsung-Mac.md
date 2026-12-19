# Installer CroissantTV sur une TV Samsung, avec un Mac

[← Retour à l'accueil](../README.md) · [Les autres façons d'installer sur Samsung](Samsung.md) · [Questions fréquentes](../FAQ.md)

**15 minutes, une seule fois.** Ensuite, tout se passe à la télécommande.

> [!NOTE]
> CroissantTV n'est pas encore dans le magasin d'applications de Samsung. En attendant, on l'installe avec le
> **réglage officiel de Samsung** prévu pour ça, depuis un Mac.

## Ce qu'il te faut

- **Une TV Samsung de 2019 ou plus récente**, connectée à Internet.
- **Un Mac**, branché sur la même box que la TV (même Wi-Fi), sans VPN.
- **Un compte Samsung, gratuit.** Tu pourras le créer en chemin si tu n'en as pas.

Pas de Mac ? Il y a un guide [avec un ordinateur Windows](Samsung-ordinateur.md) et un guide [avec un smartphone Android](Samsung-smartphone.md).

---

## Étape 1 — Installe Apps2Samsung

💻 **Sur le Mac**

1. Télécharge ce logiciel libre et gratuit : c'est lui qui envoie CroissantTV sur la TV.
2. Prends le fichier de ton Mac, **puce Apple** (M1, M2, M3, M4…) ou **Mac Intel** :
   - **[Apps2Samsung pour Mac à puce Apple](https://github.com/Apps2Samsung/Apps2Samsung/releases/download/v3.3.1/Apps2Samsung-v3.3.1-macos-arm64.dmg)** (94 Mo)
   - **[Apps2Samsung pour Mac Intel](https://github.com/Apps2Samsung/Apps2Samsung/releases/download/v3.3.1/Apps2Samsung-v3.3.1-macos-x64.dmg)** (96 Mo)
3. Ouvre le fichier téléchargé : une fenêtre s'affiche. Glisse-y l'icône **Apps2Samsung** sur le dossier **Applications**.

<details>
<summary>Comment savoir quel Mac j'ai ?</summary>

Ouvre le menu Pomme, tout en haut à gauche de l'écran, puis **À propos de ce Mac**. Tu y lis « Apple M1 »,
« M2 »… : c'est une puce Apple. Tu y lis « Intel » : c'est un Mac Intel.

</details>

<details>
<summary>Le téléchargement ne démarre pas</summary>

Ouvre [la page de téléchargement de l'outil](https://github.com/Apps2Samsung/Apps2Samsung/releases/latest)
et prends le fichier dont le nom finit par **macos-arm64.dmg** (puce Apple) ou **macos-x64.dmg** (Intel).

</details>

## Étape 2 — Autorise le Mac à l'ouvrir

💻 **Sur le Mac**

1. Ouvre **Apps2Samsung** depuis le dossier Applications. Le Mac refuse : c'est prévu. Ferme son message avec **Terminé** (ou **OK**), sans rien mettre à la corbeille.
2. Ouvre le menu Pomme, tout en haut à gauche de l'écran, puis **Réglages Système** et **Confidentialité et sécurité**.
3. Descends tout en bas de la page et clique sur **Ouvrir quand même**, une seconde fois si le Mac le redemande, puis tape le mot de passe du Mac.
4. Apps2Samsung s'ouvre. Si le Mac demande l'accès aux appareils de ton réseau local, tout de suite ou un peu plus tard, clique sur **Autoriser** : sans cet accord, il ne trouve pas la TV.

![Schéma de Réglages Système : le bouton Ouvrir quand même](../images/mac-ouvrir-apps2samsung.svg)

<details>
<summary>Pourquoi le Mac refuse-t-il ce logiciel ?</summary>

Le Mac refuse d'office tout logiciel qui n'a pas payé la vérification d'Apple. Apps2Samsung est un logiciel
libre et gratuit, dont le code est public : il ne l'a pas. L'accord ne se donne qu'une fois.

</details>

<details>
<summary>Je ne vois pas « Ouvrir quand même »</summary>

Le bouton n'apparaît qu'après un essai d'ouverture, et pendant une heure environ : rouvre Apps2Samsung, ferme
le message, puis reviens dans les réglages.

Sur un Mac plus ancien (macOS 12 ou avant), il se trouve dans **Préférences Système › Sécurité et
confidentialité**, onglet **Général**.

</details>

<details>
<summary>Apps2Samsung ne s'ouvre pas après l'accord</summary>

Rouvre-le depuis le dossier Applications : cette fois, le Mac propose **Ouvrir**.

</details>

## Étape 3 — Relève l'adresse à donner à la TV

💻 **Sur le Mac**

1. Apps2Samsung cherche ta TV tout seul. Sur la carte de la TV, clique sur **Fix Developer Mode**.
2. Le logiciel affiche une adresse, sous **Entrez cette adresse IP** (ou **Enter this IP address**) : quatre nombres séparés par des points, comme `192.168.1.25`.
3. Laisse cet écran ouvert : la TV va te demander cette adresse.

> [!NOTE]
> Apps2Samsung n'est traduit qu'en partie : un bouton peut être en français ou en anglais. Ce guide donne les deux.

<details>
<summary>Je ne vois ni la TV ni l'adresse</summary>

Ouvre l'onglet **Settings**, puis **Advanced** : l'adresse de ton Mac est sur la ligne **Local IP**. Note-la
et continue.

</details>

## Étape 4 — Ouvre le réglage caché de la TV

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

## Étape 5 — Active-le et tape l'adresse

📺 **Sur la TV**

1. Mets **Mode développeur** sur **Activé**.
2. Dans **Adresse IP du PC hôte**, tape l'adresse relevée à l'étape 3 (la TV dit « PC », même pour un Mac).
3. Valide avec **OK**.

![Schéma de la fenêtre Mode développeur de Samsung](../images/samsung-mode-developpeur.svg)

## Étape 6 — Redémarre la TV pour de bon

📺 **Sur la TV**

1. Maintiens la touche <kbd>Marche</kbd> de la télécommande enfoncée, jusqu'à voir le logo Samsung.

Éteindre et rallumer ne suffit pas : c'est une simple veille. Si rien ne se passe, débranche la TV
30 secondes, puis rebranche-la.

## Étape 7 — Vérifie que la TV est prête

💻 **Sur le Mac**

1. Reviens dans Apps2Samsung et clique sur **I restarted it**.
2. La carte de la TV affiche **Prêt à installer.** (ou **Ready to install.**)

<details>
<summary>Ma TV n'apparaît pas</summary>

- La TV est allumée, sur la **même box** que ton Mac, et aucun VPN n'est allumé.
- Le Mac laisse Apps2Samsung chercher la TV : ouvre **Réglages Système › Confidentialité et sécurité › Réseau local** et allume l'interrupteur d'**Apps2Samsung**, puis quitte Apps2Samsung et rouvre-le.
- Sinon, ouvre le menu **⋯**, choisis **Add TV by IP…** et tape l'adresse de la TV. Elle se lit sur la TV dans **Paramètres › Général › Réseau › État du réseau › Paramètres IP**.

</details>

<details>
<summary>La carte ne passe pas à « Prêt à installer »</summary>

Refais les étapes 4 à 6 : retape l'adresse dans la fenêtre **Mode développeur** de la TV, puis redémarre-la
complètement, en la débranchant une à deux minutes.

</details>

## Étape 8 — Envoie CroissantTV sur la TV

💻 **Sur le Mac**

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

## Étape 9 — Ouvre CroissantTV

📺 **Sur la TV**

1. Appuie sur <kbd>Accueil</kbd>, puis ouvre **Applications** : CroissantTV y est.

Pour l'avoir sous la main : appui long sur sa tuile, puis **Ajouter à l'accueil**.
Au premier lancement, CroissantTV te guide : voir **[Premiers pas](Premiers-pas.md)**.

---

## Après l'installation

**Les mises à jour :** quand une nouvelle version sort, refais l'étape 8 avec le nouveau fichier (même lien),
**depuis le même Mac** : Samsung n'accepte une mise à jour que si elle vient de l'appareil qui a fait la
première installation. Tes sources, tes profils et tes réglages sont conservés.

Désinstaller, changer de Mac, autres soucis : voir **[la page Samsung](Samsung.md)**. Toujours bloqué ?
Écris-nous à **support@croissanttv.fr** avec le modèle de ta TV et l'étape où tu t'arrêtes ; une photo de
l'écran aide beaucoup.
