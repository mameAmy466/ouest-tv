# Publier Ouest TV sur Google Play

## 1. Clé de signature (une seule fois — à conserver précieusement)

```bash
keytool -genkey -v -keystore ~/ouest-tv-upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

Puis copier `android/key.properties.example` en `android/key.properties` et le remplir
(mots de passe + chemin du `.jks`). Ces deux fichiers ne sont **jamais** commités.
Sauvegardez le `.jks` et les mots de passe : sans eux, impossible de publier une mise à jour
(sauf réinitialisation de la clé via le support Google, avec la signature d'app Play activée).

## 2. Construire le fichier pour Google Play

Augmenter `version:` dans `pubspec.yaml` à chaque envoi (`1.0.0+1` → `1.0.1+2` : le nombre
après `+` doit toujours augmenter), puis :

```bash
flutter build appbundle --release
```

Fichier à envoyer : `build/app/outputs/bundle/release/app-release.aab`

## 3. Play Console

1. **Créer l'application** : nom « Ouest TV », langue Français, Application, Gratuite.
2. **Tests → Tests internes → Créer une version** : envoyer le `.aab` (accepter la
   « signature d'application par Google Play »), ajouter les testeurs (adresses Gmail),
   publier ; les testeurs installent via le lien d'invitation, depuis le Play Store.
3. **Fiche du Play Store** (textes ci-dessous) :
   - Icône : `store/play_icon_512.png` (512×512)
   - Image de présentation : `store/play_feature_1024x500.png` (1024×500)
   - Captures d'écran téléphone (1080×1920) : `store/screenshots/` (démarrage, accueil, menu,
     direct, replay). Faites avec les vraies vidéos d'Ouest TV renvoyées par l'API le 25/11 ; à
     refaire sur le téléphone si l'interface change.
4. **Contenu de l'application** : URL des règles de confidentialité (obligatoire, page web
   publique), sécurité des données, classification du contenu, public cible, annonces (non).
5. Quand tout est vert : **Production → Créer une version** avec le même `.aab`.

## Textes de la fiche

**Description courte (80 caractères max)**

> Ouest TV en direct et en replay : l'info de l'Afrique de l'Ouest.

**Description complète**

> Ouest TV, la chaîne régionale ouest-africaine d'information en continu, dans votre poche.
>
> • Le direct d'Ouest TV, en un geste
> • Les replays : reportages, débats, magazines et documentaires
> • Les émissions Actualité africaine, Questions à, Wari…
> • Lecture en plein écran, partage des vidéos avec vos proches
>
> Toutes les thématiques sont prises en compte, pour réduire le déficit de diffusion de la
> construction de l'Afrique. Des reportages et des dossiers sur les chantiers du continent vous
> font vivre au rythme d'une autre Afrique.
>
> Sur Ouest TV, c'est le temps du développement.

**Catégorie** : Actualités et magazines
