# Installer CroissantTV sur Android TV, Google TV ou Fire TV

[← Retour à l'accueil](../README.md) · [Questions fréquentes](../FAQ.md)

**5 minutes.** Tout se fait sur la TV, à la télécommande : ni ordinateur ni téléphone.

> [!NOTE]
> CroissantTV n'est pas encore dans le Play Store ni dans l'Appstore d'Amazon. En attendant, on l'installe
> avec **Downloader**, une application gratuite et très connue qui télécharge CroissantTV et le fait installer
> par la TV.

## Ce qu'il te faut

- **Une TV ou un boîtier Android TV, Google TV ou Fire TV** : Sony, Philips, TCL, Hisense, Xiaomi, Nvidia Shield, Chromecast avec Google TV, Fire TV Stick…
- **Sa télécommande.**

---

## Étape 1 — Installe l'application Downloader

📺 **Sur la TV**

1. Ouvre le magasin d'applications de la TV : le **Play Store**, ou la loupe sur Fire TV.
2. Cherche **Downloader** : icône orange, éditeur AFTVnews.
3. Installe-la, puis ouvre-la. Si elle demande l'accès à tes fichiers, réponds **Autoriser**.

<details>
<summary>Sur Fire TV, Downloader est introuvable</summary>

Les Fire TV les plus récents (Fire TV Stick 4K Select, derniers Fire TV Stick HD) tournent sous **Vega OS**,
qui n'accepte que les applications du magasin d'Amazon : CroissantTV ne peut pas s'y installer. Pour le
savoir : **Paramètres › Ma Fire TV › À propos**. Si tu lis **Fire OS**, c'est bon.

</details>

## Étape 2 — Tape le code de CroissantTV

📺 **Sur la TV**

1. Dans le champ en haut de Downloader, tape ce code :

   ```
   7153068
   ```

2. Valide avec **Go** : le téléchargement démarre.

![Schéma de l'écran d'accueil de Downloader](../images/downloader.svg)

<details>
<summary>Une page d'erreur s'affiche, ou rien ne se télécharge</summary>

C'est presque toujours une faute de frappe : retape le code en vérifiant chaque chiffre.

S'il ne marche toujours pas, tape à la place l'adresse complète, tout attaché, sans espace (les majuscules et
les tirets comptent) :

```
github.com/thomasjanet60-spec/CroissantTV-beta/releases/latest/download/CroissantTV.apk
```

Ton téléphone peut servir de clavier : l'application **Google TV** (Android TV et Google TV) ou l'application
**Amazon Fire TV** (Fire TV) offrent une télécommande avec un vrai clavier.

</details>

## Étape 3 — Autorise l'installation

📺 **Sur la TV**

1. La TV prévient qu'elle n'installe pas d'application inconnue. C'est normal : CroissantTV n'est pas encore dans son magasin.
2. Choisis **Paramètres**, active **Downloader**, puis reviens en arrière.
3. Choisis **Installer**.

<details>
<summary>Je n'ai pas le bouton Paramètres</summary>

Donne l'autorisation à la main, puis refais l'étape 2 :

- **Google TV** : Paramètres › Système › À propos, 7 appuis sur **Build du système d'exploitation Android TV**. Puis Paramètres › Applications › Sécurité et restrictions › Sources inconnues : active Downloader.
- **Android TV** : Paramètres › Préférences de l'appareil › Sécurité et restrictions › Sources inconnues : active Downloader.
- **Fire TV** : Paramètres › Ma Fire TV › À propos, 7 appuis sur le nom de l'appareil. Puis Ma Fire TV › Options pour les développeurs › Installer des applis inconnues : active Downloader.

</details>

<details>
<summary>« Google Play Protect » dit que l'application est inconnue</summary>

C'est normal pour une application qui n'est pas encore dans le Play Store : **Plus de détails**, puis
**Installer quand même**.

</details>

<details>
<summary>« Application non installée »</summary>

Une version de CroissantTV venue d'ailleurs est peut-être déjà là : désinstalle-la, puis recommence. Si ça
persiste, ton appareil est peut-être trop ancien (voir les [questions fréquentes](../FAQ.md)).

</details>

## Étape 4 — Ouvre CroissantTV

📺 **Sur la TV**

1. Choisis **Ouvrir**. CroissantTV est aussi dans la liste de tes applications.

Downloader propose ensuite de supprimer le fichier téléchargé : accepte (**Delete**), il ne sert plus.
Au premier lancement, CroissantTV te guide : voir **[Premiers pas](Premiers-pas.md)**.

---

## Après l'installation

**Les mises à jour :** rien à refaire. CroissantTV annonce lui-même chaque nouvelle version (une bulle, ou
**Paramètres › Application › Rechercher une mise à jour**) et l'installe quand tu l'acceptes. Tes sources, tes
profils et tes réglages sont conservés. Le code **7153068** donne aussi toujours la dernière version.

<details>
<summary>Autre méthode : avec une clé USB</summary>

Pour les TV et boîtiers qui ont un port USB (pas les clés Fire TV). Pratique si Downloader pose problème.

1. Sur un ordinateur, télécharge **[CroissantTV.apk](https://github.com/thomasjanet60-spec/CroissantTV-beta/releases/latest/download/CroissantTV.apk)** et copie-le sur une clé USB.
2. Branche la clé sur la TV ou le boîtier.
3. Ouvre un **gestionnaire de fichiers** sur la TV (« Fichiers », « Gestionnaire de fichiers » ; sinon, installe-en un depuis le Play Store, par exemple **File Commander** ou **X-plore**).
4. Ouvre la clé USB et sélectionne **CroissantTV.apk** : la TV demande d'autoriser ce gestionnaire de fichiers (bouton **Paramètres**, **Autoriser**, puis retour), puis propose **Installer**.

</details>

## Désinstaller CroissantTV

**Paramètres › Applications › CroissantTV › Désinstaller** (sur Fire TV : **Paramètres › Applications ›
Gérer les applications installées › CroissantTV › Désinstaller**).

## En cas de souci

Chaque étape a ses réponses, dans les lignes qui se déplient sous elle. Toujours bloqué ? Écris-nous à
**support@croissanttv.fr** en indiquant la marque et le modèle de ta TV ou de ton boîtier, et l'étape où tu
t'arrêtes ; une photo de l'écran aide beaucoup. D'autres réponses dans les **[questions fréquentes](../FAQ.md)**.
