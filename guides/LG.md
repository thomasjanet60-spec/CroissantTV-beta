# Installer CroissantTV sur une TV LG

[← Retour à l'accueil](../README.md) · [Questions fréquentes](../FAQ.md)

**15 minutes, une seule fois.** Ensuite, tout se passe à la télécommande.

> [!NOTE]
> CroissantTV n'est pas encore dans le magasin d'applications de LG. En attendant, on l'installe avec le
> **réglage officiel de LG** prévu pour ça, le mode développeur, depuis un autre appareil : un ordinateur,
> un Mac ou un smartphone.

## Choisis l'appareil que tu as sous la main

| Tu as… | Ton guide |
|---|---|
| un **ordinateur Windows** 10 ou 11 | **[Avec un ordinateur Windows](LG-ordinateur.md)** |
| un **Mac** | **[Avec un Mac](LG-Mac.md)** |
| un **smartphone Android** | **[Avec un smartphone Android](LG-smartphone.md)** |

Chaque guide ne parle que de son appareil : suis-en un seul, du début à la fin.
Il te faut aussi une **TV LG de 2020 ou plus récente**, connectée à Internet, et une **adresse e-mail**.

---

## Important : garder le mode développeur actif

Le mode développeur de LG dure **1 000 heures (environ 40 jours)**, puis il faut le prolonger.
S'il expire, **la TV retire CroissantTV au redémarrage suivant** (tes réglages sont alors perdus sur cette TV).

- **Pour le prolonger :** ouvre l'application **Developer Mode** sur la TV et appuie sur **EXTEND**. Le compteur *Remain Session* repart pour 1 000 heures. Le plus simple : le faire **le 1<sup>er</sup> de chaque mois**.
- **Depuis webOS Dev Manager :** icône **Info**, bouton **Renew session**. Le compteur affiché sur la TV ne se met à jour qu'au redémarrage suivant de la TV.
- Le mode développeur se coupe aussi si la TV redémarre **dix fois sans être connectée à Internet**.
- Une **mise à jour du système de la TV** peut le couper. Si CroissantTV a disparu, refais ton guide à partir de l'étape 3.

## Mettre à jour CroissantTV

Quand une nouvelle version sort : sur la TV, ouvre **Developer Mode** et remets **Key Server** sur **ON**,
puis refais l'étape « Envoie CroissantTV sur la TV » de ton guide avec le nouveau fichier (même lien :
**[CroissantTV-LG.ipk](https://github.com/thomasjanet60-spec/CroissantTV-beta/releases/latest/download/CroissantTV-LG.ipk)**).
Pas besoin de désinstaller l'ancienne version : **tes sources, profils et réglages sont conservés.**

## Désinstaller CroissantTV

Sur la TV, comme n'importe quelle application : touche <kbd>Accueil</kbd>, sélectionne la tuile CroissantTV,
maintiens <kbd>OK</kbd> enfoncé puis choisis la corbeille (ou **Supprimer**).

Si tu ne comptes plus installer d'application, tu peux ensuite couper le mode développeur dans l'application
Developer Mode (**Dev Mode Status** sur **OFF**).

## En cas de souci

Chaque étape de ton guide a ses réponses, dans les lignes qui se déplient sous elle. Et aussi :

| Ce que tu vois | Ce qu'il faut faire |
|---|---|
| La connexion dans Developer Mode échoue | Retape l'e-mail et le mot de passe du compte LG. Vérifie que tu as bien ouvert le lien de confirmation reçu par e-mail. |
| « Wrong passphrase » | La Passphrase a peut-être changé : relis-la sur la TV et retape-la (majuscules comprises). |
| CroissantTV a disparu de la TV | Le mode développeur a expiré ou a été coupé par une mise à jour : voir « Garder le mode développeur actif », plus haut. |

Toujours bloqué ? Écris-nous à **support@croissanttv.fr** en décrivant l'étape où tu t'arrêtes ; une photo de
l'écran aide beaucoup. D'autres réponses dans les **[questions fréquentes](../FAQ.md)**.
