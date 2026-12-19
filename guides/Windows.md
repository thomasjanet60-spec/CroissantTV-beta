# Installer CroissantTV sur un ordinateur Windows

[← Retour à l'accueil](../README.md) · [Questions fréquentes](../FAQ.md)

**3 minutes.** Un fichier à télécharger, deux clics. Il faut un ordinateur sous **Windows 10 ou Windows 11**.

Sur un Mac ? Suis le [guide Mac](Mac.md).

---

## Étape 1 — Télécharge CroissantTV

🖥️ **Sur l'ordinateur**

1. Clique sur ce lien : le fichier arrive dans le dossier Téléchargements.
   **[CroissantTV-Windows-Setup.exe](https://github.com/thomasjanet60-spec/CroissantTV-beta/releases/latest/download/CroissantTV-Windows-Setup.exe)** (environ 90 Mo)

<details>
<summary>Le navigateur dit que ce fichier « n'est pas fréquemment téléchargé »</summary>

- **Edge** : passe la souris sur le message, clique sur les trois points, puis **Conserver**, **Afficher plus** et **Conserver quand même**.
- **Chrome** : clique sur **Conserver**.

</details>

## Étape 2 — Lance l'installation

🖥️ **Sur l'ordinateur**

1. Double-clique sur **CroissantTV-Windows-Setup.exe**.
2. Windows affiche « Windows a protégé votre ordinateur » : clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Une fenêtre noire s'ouvre quelques secondes. Quand elle affiche « Terminé », appuie sur <kbd>Entrée</kbd>.

<details>
<summary>Pourquoi Windows affiche-t-il cet avertissement ?</summary>

Windows se méfie de tout logiciel récent tant que peu de gens l'ont installé. C'est sans risque si tu as
téléchargé CroissantTV depuis cette page, et nulle part ailleurs.

</details>

<details>
<summary>« Le contrôle intelligent des applications a bloqué une application »</summary>

Ce réglage de Windows 11 bloque sans exception les logiciels récents. Ne le désactive pas pour CroissantTV :
écris-nous à **support@croissanttv.fr**, nous te tiendrons au courant.

</details>

<details>
<summary>La fenêtre noire parle de « WebView2 introuvable »</summary>

CroissantTV a besoin de ce composant gratuit de Microsoft, déjà présent sur presque tous les ordinateurs. S'il
manque, installe-le depuis [la page officielle de Microsoft](https://go.microsoft.com/fwlink/p/?LinkId=2124703),
puis relance CroissantTV.

</details>

## Étape 3 — Ouvre CroissantTV

🖥️ **Sur l'ordinateur**

1. Un raccourci **CroissantTV** t'attend sur le bureau et dans le menu Démarrer : double-clique dessus.

Au premier lancement, CroissantTV te guide : voir **[Premiers pas](Premiers-pas.md)**.

---

## Utiliser CroissantTV au clavier et à la souris

CroissantTV a été pensé pour la télécommande ; sur ordinateur, le clavier la remplace :

| Télécommande | Clavier |
|---|---|
| Flèches | <kbd>←</kbd> <kbd>↑</kbd> <kbd>→</kbd> <kbd>↓</kbd> |
| OK | <kbd>Entrée</kbd> |
| Retour | <kbd>Échap</kbd> ou <kbd>Retour arrière</kbd> |
| Touche rouge (rechercher) | <kbd>F3</kbd> |
| Touche verte (ajouter à ta liste ou à tes favoris) | <kbd>F2</kbd> |
| Touche jaune (options de l'écran) | <kbd>F9</kbd> |
| Touche bleue (aide) | <kbd>F1</kbd> |
| Plein écran | <kbd>F11</kbd> |

La souris marche aussi : un clic pour choisir.

## Mettre à jour CroissantTV

Quand une nouvelle version sort, télécharge le nouvel installeur (même lien) et lance-le comme la première
fois : il remplace l'ancienne version. **Tes sources, profils et réglages sont conservés.**

## Désinstaller CroissantTV

**Paramètres › Applications › Applications installées** (Windows 10 : **Applications et fonctionnalités**),
cherche **CroissantTV**, puis **Désinstaller**. Une fenêtre bleue (PowerShell) fait le ménage.

> [!CAUTION]
> La désinstallation efface aussi tes **sources, profils et réglages** enregistrés sur cet ordinateur.

## En cas de souci

| Ce que tu vois | Ce qu'il faut faire |
|---|---|
| « Windows a protégé votre ordinateur » sans bouton **Exécuter quand même** | Clique d'abord sur **Informations complémentaires** : le bouton apparaît en dessous. |
| Ton antivirus met le fichier en quarantaine | Les programmes récents et non signés déclenchent parfois une fausse alerte. Écris-nous avec le nom de l'antivirus et le message exact. |
| La fenêtre noire se ferme sur « L'installation a échoué » | Note le message affiché, ferme CroissantTV s'il est ouvert, et relance l'installeur. Si ça recommence, écris-nous avec ce message. |
| CroissantTV s'ouvre sur une fenêtre vide | Installe WebView2 (réponse sous l'étape 2), puis relance CroissantTV. |

Toujours bloqué ? Écris-nous à **support@croissanttv.fr** en indiquant ta version de Windows et l'étape où tu
t'arrêtes ; une capture d'écran aide beaucoup. D'autres réponses dans les **[questions fréquentes](../FAQ.md)**.
