# Installer CroissantTV sur une TV Samsung

[← Retour à l'accueil](../README.md) · [Questions fréquentes](../FAQ.md)

**15 minutes, une seule fois.** Ensuite, tout se passe à la télécommande.

> [!IMPORTANT]
> **La version Samsung est la plus récente de la bêta, et la moins testée.** Tes retours sont particulièrement
> précieux : dis-nous ce qui marche et ce qui ne marche pas, en précisant le modèle de ta TV.

> [!NOTE]
> CroissantTV n'est pas encore dans le magasin d'applications de Samsung. En attendant, on l'installe avec le
> **réglage officiel de Samsung** prévu pour ça, le mode développeur, depuis un autre appareil : un
> ordinateur, un Mac ou un smartphone. Un logiciel gratuit, **Apps2Samsung**, s'occupe du côté technique.

## Choisis l'appareil que tu as sous la main

| Tu as… | Ton guide |
|---|---|
| un **ordinateur Windows** 10 ou 11 | **[Avec un ordinateur Windows](Samsung-ordinateur.md)** |
| un **Mac** | **[Avec un Mac](Samsung-Mac.md)** |
| un **smartphone Android** | **[Avec un smartphone Android](Samsung-smartphone.md)** |

Chaque guide ne parle que de son appareil : suis-en un seul, du début à la fin.
Il te faut aussi une **TV Samsung de 2019 ou plus récente**, connectée à Internet, et un **compte Samsung**
gratuit (tu peux le créer en chemin).

---

## Mettre à jour CroissantTV

Quand une nouvelle version sort, refais l'étape « Envoie CroissantTV sur la TV » de ton guide avec le nouveau
fichier (même lien : **[CroissantTV-Samsung.wgt](https://github.com/thomasjanet60-spec/CroissantTV-beta/releases/latest/download/CroissantTV-Samsung.wgt)**),
**depuis le même appareil que la première fois**. Tes sources, profils et réglages sont conservés.

> [!CAUTION]
> Samsung n'accepte une mise à jour que si elle est signée avec **la même autorisation** que la première
> installation, et Apps2Samsung garde cette autorisation sur l'appareil qui a servi. Si tu changes d'appareil,
> sauvegarde d'abord les réglages et certificats d'Apps2Samsung (dans ses paramètres, sauvegarde *Backup*)
> pour les restaurer sur le nouveau. Sinon, Samsung refusera la mise à jour et il faudra désinstaller
> CroissantTV avant de le réinstaller (tes réglages seraient alors perdus).

## Désinstaller CroissantTV

Sur la TV : touche <kbd>Accueil</kbd>, **Applications**, sélectionne CroissantTV, ouvre ses options
(appui long sur la touche centrale, ou l'icône des réglages des applications) puis **Supprimer**.

Si tu n'installes plus rien, tu peux couper le mode développeur : sur l'écran des applications, tape de
nouveau **1 2 3 4 5** et mets-le sur **Désactivé**.

## En cas de souci

Chaque étape de ton guide a ses réponses, dans les lignes qui se déplient sous elle. Et aussi :

| Ce que tu vois | Ce qu'il faut faire |
|---|---|
| La fenêtre Mode développeur a enregistré l'adresse à l'envers (par exemple `25.1.168.192`) | C'est un défaut connu de certaines TV : Apps2Samsung te le signale. Retape l'adresse **à l'envers** dans la TV pour qu'elle s'affiche dans le bon ordre. |
| « Author certificate mismatch » ou « signed with a different certificate » | Une version de CroissantTV signée autrement est déjà sur la TV : supprime-la sur la TV, puis refais l'étape d'envoi. |
| L'installation s'interrompt (« connection reset ») | Relance simplement l'installation ; si ça recommence, redémarre la TV. |

Toujours bloqué ? Écris-nous à **support@croissanttv.fr** en indiquant le modèle de ta TV (étiquette au dos,
ou **Paramètres › Assistance › À propos de ce téléviseur**) et l'étape où tu t'arrêtes ; une photo de l'écran
aide beaucoup. D'autres réponses dans les **[questions fréquentes](../FAQ.md)**.
