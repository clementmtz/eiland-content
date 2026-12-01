# Eiland, contenu

Le contenu public de l'app Eiland : des « îlots de langage » (des phrases regroupées par thème) et leurs audios.

Les audios sont générés automatiquement par une GitHub Action avec Azure Speech. L'app télécharge le `manifest.json` de sa langue, puis les mp3, et garde tout en cache pour fonctionner hors ligne.

## Structure

```
languages/
  index.json                   ← généré : la liste des langues disponibles
  nl-BE/
    language.json              ← réglages de la langue et de la voix
    islands/<id>.json          ← un fichier par îlot (c'est ce que tu modifies)
    lexicon.json               ← le lexique : un article par lemme utilisé
    audio/<phraseId>-<hash>.mp3 ← généré, ne pas modifier à la main
    manifest.json              ← généré, ne pas modifier à la main
scripts/build.mjs              ← validation, génération audio, manifest
.github/workflows/build-audio.yml
```

## Ajouter ou modifier un îlot

1. Crée `languages/nl-BE/islands/<id>.json`. Le nom du fichier doit être égal à l'`id`.

   ```json
   {
     "id": "a0-dag", "emoji": "👋", "title_fr": "Dire bonjour", "level": "A0", "order": 10,
     "goal_fr": "Saluer, remercier et dire au revoir.",
     "sentences": [
       {
         "id": "dag-003", "nl": "Hoe gaat het?", "fr": "Comment ça va ?",
         "note": "Facultative, une phrase courte.",
         "words": [
           { "w": "Hoe", "l": "hoe", "fr": "comment" },
           { "w": "gaat", "l": "gaan", "fr": "va" },
           { "w": "het", "l": "het", "fr": "ça" }
         ],
         "chunks": [{ "from": 0, "to": 3, "fr": "comment ça va ?" }]
       }
     ]
   }
   ```

   - `id` : minuscules, chiffres et tirets. Les ids de phrase sont uniques dans la langue.
   - `level` : `A0`, `A1`, `A2` ou `B1`. `goal_fr` : ce que l'apprenant saura faire, en une phrase.
   - `order` : la position sur l'archipel (de 10 en 10, pour pouvoir en intercaler).
   - Phrases : `id`, `nl`, `fr` et `words` sont obligatoires, `note` et `chunks` facultatifs. Il en faut au moins 2.
   - `words` : un élément par mot de `nl` (découpé sur les espaces), dans l'ordre. `w` = le mot sans la ponctuation autour (l'apostrophe reste : `’t`, `collega's`), `l` = le lemme en minuscules (infinitif, singulier ; `’t` → `het`), qui doit exister dans le lexique, `fr` = le sens dans cette phrase.
   - `chunks` : expressions figées d'au moins 2 mots, indices de mots `from` inclus, `to` exclu.

   Le lexique `languages/nl-BE/lexicon.json` contient un article par lemme :

   ```json
   { "gaan": { "fr": "aller", "pos": "verbe", "cefr": "A1", "freq": 1 },
     "afspraak": { "fr": "rendez-vous", "pos": "nom", "cefr": "A1", "freq": 2, "g": "de" } }
   ```

   `pos` : nom, verbe, adj, adv, pron, prép, conj, art, num, interj ou expr. `cefr` : A1 à B2. `freq` : fréquence à l'oral estimée, de 1 (250 mots les plus fréquents) à 5 (au-delà de 10 000). `g` (de/het) seulement pour les noms communs. Un lemme inutilisé donne un avertissement.
2. Pousse sur `main`. L'Action valide les îlots et le lexique, génère seulement les audios nouveaux ou modifiés, met à jour le manifest et commite le résultat.
3. L'app voit le changement au prochain lancement.

**Ne change jamais l'`id` d'une phrase existante.** L'app range la progression (scores du rappel actif) par id. Pour corriger le texte d'une phrase, garde son id : l'audio est régénéré, et l'app remet le score de cette phrase à zéro. Pour ajouter une phrase au milieu d'un îlot, donne-lui un nouvel id (par exemple `cafe-021`) : c'est sa place dans la liste qui compte, pas son numéro.

## Vérifier en local

```sh
node scripts/build.mjs --validate-only   # valide, sans réseau
node scripts/build.mjs --dry-run         # liste les audios à générer ou supprimer
```

Pour générer en local, définis `AZURE_SPEECH_KEY` et `AZURE_SPEECH_REGION` dans ton terminal (jamais dans un fichier du dépôt), puis lance `node scripts/build.mjs`.

## Ajouter une langue

1. Crée `languages/<code>/language.json`, par exemple pour l'allemand :

   ```json
   { "code": "de-DE", "name": "Deutsch", "name_fr": "Allemand", "ui_lang": "fr", "voice": "de-DE-KatjaNeural", "rate": "0%" }
   ```

   La liste des voix : [Azure Speech, voix neuronales](https://learn.microsoft.com/azure/ai-services/speech-service/language-support?tabs=tts).
2. Ajoute ses îlots dans `languages/<code>/islands/`. Les ids de phrase doivent être uniques dans la langue. Le champ `nl` contient la phrase dans la langue apprise, quelle qu'elle soit.
3. Pousse : l'Action génère l'audio, `languages/<code>/manifest.json` et met à jour `languages/index.json`.

`voice_fr` (facultatif) fait aussi enregistrer la traduction française de chaque phrase (fichiers `<id>-fr-<hash>.mp3`). Sans ce champ, l'app lit la traduction avec la voix du téléphone.

Changer `voice`, `voice_fr` ou `rate` dans `language.json` régénère les audios concernés.

## Réglages GitHub (une seule fois)

- **Settings → Secrets and variables → Actions** : ajoute `AZURE_SPEECH_KEY` et `AZURE_SPEECH_REGION` (par exemple `westeurope`).
- **Settings → Actions → General → Workflow permissions** : « Read and write permissions ».

Facultatif : la variable `AZURE_TTS_RPM` (onglet Variables) règle le débit. Par défaut 18 synthèses par minute, pour rester sous la limite du palier gratuit F0. En palier payant S0, tu peux mettre 300.

La clé reste dans les secrets GitHub. Elle n'est jamais dans le dépôt ni dans l'app.

## Adresses utilisées par l'app

- Manifest : `https://raw.githubusercontent.com/clementmtz/eiland-content/main/languages/nl-BE/manifest.json`
- Audio : `https://cdn.jsdelivr.net/gh/clementmtz/eiland-content@main/languages/nl-BE/<audio>`

Le hash dans le nom des mp3 garantit qu'un fichier ne change jamais : le cache de jsDelivr ne peut pas servir un audio périmé.

## Manifest (schema 2)

Clés racine : `schema`, `version`, `language`, `lexicon` (le lexique complet), `islands`. Chaque îlot : `id`, `emoji`, `title_fr`, `level`, `goal_fr`, `order`, `sentences`. Chaque phrase : `id`, `nl`, `fr`, `note` (si présente), `words`, `chunks` (si présents), puis `audio`, `hash`, `bytes`, `durationMs` (et les mêmes suffixées `_fr`). Le nom des audios ne dépend que du texte et de la voix.

## Format audio

MP3 24 kHz mono 48 kbit/s. La vitesse est réglée dans l'app (lecture accélérée ou ralentie sans changer la hauteur de la voix), donc une seule version par phrase.
