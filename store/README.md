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

---

# Publier Ouest TV sur l'App Store (iPhone)

L'app est configurée **iPhone uniquement** (pas d'iPad : pas de captures iPad à fournir).
Identifiant (bundle ID) : **`com.acangroup.ouestTv`** — c'est l'app Ouest TV **déjà présente**
sur l'App Store (dernière version approuvée : 1.0.2). Cette app est donc une **mise à jour** :
pas besoin de créer une nouvelle app dans App Store Connect, utilisez la fiche existante, et la
version (`version:` dans `pubspec.yaml`, avant le `+`) doit toujours être supérieure à la
dernière publiée. iOS minimum : 15.0.

## 0. Prérequis
- Un **compte Apple Developer** (99 $/an). Pour aCAN Group, un compte **Organisation**
  (numéro D-U-N-S requis). Si aCAN en a déjà un (autres apps), utilisez-le.
- Un Mac avec **Xcode** à jour et le compte Apple ajouté dans Xcode
  (Xcode → Réglages → Comptes).

## 1. Identifiant de l'app (une fois)
developer.apple.com → Certificates, Identifiers & Profiles → **Identifiers → +** →
App IDs → App → Bundle ID « Explicit » : `com.acangroup.ouestTv`, description « Ouest TV ».
(Xcode peut aussi le créer automatiquement à l'étape 3.)

## 2. Créer l'app dans App Store Connect
appstoreconnect.apple.com → **Apps → + → Nouvelle app** :
plateforme iOS, nom « Ouest TV », langue principale Français, bundle ID
`com.acangroup.ouestTv`, SKU `ouest-tv`, accès complet.

👉 Notez l'**Apple ID** de l'app (Informations sur l'app → Apple ID, un nombre) : il sert au
lien de partage (`appStoreUrl` dans `lib/main.dart`).

## 3. Signature dans Xcode (une fois)

```bash
open ios/Runner.xcworkspace
```

Runner → onglet **Signing & Capabilities** → cocher **Automatically manage signing** →
**Team** : l'équipe aCAN Group.

## 4. Construire et envoyer

```bash
flutter build ipa --release
```

Puis envoyer `build/ios/ipa/*.ipa` avec l'app **Transporter** (Mac App Store), ou ouvrir
`build/ios/archive/Runner.xcarchive` dans Xcode → **Distribute App → App Store Connect**.
Le numéro de build vient de `version:` dans `pubspec.yaml` (le nombre après `+` doit augmenter).

## 5. Fiche App Store (App Store Connect → l'app → version 1.0)
- **Captures iPhone 6,9"** (1320×2868) : `store/screenshots_iphone/`
- **Texte promotionnel / Description** : textes Google Play ci-dessus
- **Mots-clés** : `actualités,Afrique,Sénégal,info,TV,direct,replay,journal,reportage`
- **URL d'assistance** et **URL des règles de confidentialité** : pages web publiques (ouest.tv)
- **Catégorie** : Actualités (secondaire : Divertissement)
- **Âge** : questionnaire, répondre « Aucun » partout → 4+ (ou 12+ selon le contenu)
- **Confidentialité de l'app** : « Données non collectées » par l'app (vérifier avec aCAN
  pour le lecteur YouTube intégré)
- **Build** : choisir le build envoyé à l'étape 4 (après son traitement, ~15–30 min)
- **Informations pour la vérification** : pas de compte de démo ; en note : « Application
  de la chaîne Ouest TV : direct (onglet Ouest TV en direct) et replays YouTube de la chaîne. »

Puis **Ajouter pour vérification → Soumettre**. Vérification Apple : en général 1 à 3 jours.

> ⚠️ Comme pour Google Play : tant que l'API ne renvoie pas les vidéos d'Ouest TV, Apple
> risque de refuser l'app (règle 4.2 « fonctionnalités minimales »).
