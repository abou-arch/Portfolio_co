# Guide pour l'IA qui maintient ce site

Portfolio bilingue (EN/FR) d'Abou Camara, consultant et développeur à Fès.
Site statique : HTML, CSS, JS, sans dépendance. Servi par Cloudflare Workers (`wrangler.jsonc`).

## Où se fait chaque changement
- **Contenu d'une page** : `src/pages/<page>.html` (anglais) et `src/pages/fr/<page>.html` (français).
  Jamais dans les `.html` de la racine : ils sont générés.
- **En-tête, menu, pied de page, `<head>`, polices préchargées** : `tools/build.py`.
- **Styles** : `style.css` (jetons dans `:root`). **Interactions** : `motion.js`.
- **Sécurité (CSP, en-têtes)** : `_headers`. **Fichiers non servis** : `.assetsignore`.
- **Polices** : `fonts/` (auto-hébergées, ne pas remettre Google Fonts : la CSP ne l'autorise plus).

## Commandes
```bash
python3 tools/build.py            # régénère toutes les pages
python3 tools/build.py --strict   # échoue si des informations de lancement manquent encore
```
Commiter les `.html` générés avec leurs sources.

## Règles de design (voir DESIGN.md)
- Accueil = « registre des matières » : fond ivoire, encre, laiton seulement sur les petites
  étiquettes, titres en EB Garamond 400 (jamais en gras), étiquettes numérotées en petites
  capitales, filets fins, angles droits, aucune carte ni ombre.
- Le nom défile derrière la nature morte ; il doit rester en pause possible et immobile en
  mouvement réduit ou sans JS.
- Animations : transform et opacity seulement, 400 à 700 ms, `--ease-out`. Rien de nouveau sans
  sa version `prefers-reduced-motion`.
- Les pages EN et FR ont la même structure et les mêmes classes.

## Règles d'écriture
- Rien d'inventé : pas de client, chiffre, témoignage ou résultat qui n'a pas eu lieu. Les
  prototypes et projets non lancés sont étiquetés comme tels (YEM'S : lancement à venir).
- Une seule formule pour l'action principale : « Tell me about your project » /
  « Parlez-moi de votre projet ».
- Français : vouvoiement, espace insécable avant : ; ? ! et dans « », « N° 01 », apostrophe ’.
- Pas de tiret cadratin (U+2014) dans les textes.

## Protégé (ne pas changer sans accord)
Noms des jetons de couleur, logo, URL, libellés du menu, noms et ids des champs du formulaire,
l'URL du webhook Make, mentions légales, métadonnées, hreflang, JSON-LD.

## Avant de pousser
1. `python3 tools/build.py` sans erreur, et `git diff` sur les `.html` générés cohérent.
2. Accueil EN et FR à 390 px et 1440 px : pas de défilement horizontal, le bouton principal
   visible au premier écran.
3. Clavier : chaque élément a un anneau de focus ; le menu mobile garde le focus.
4. Formulaire : il envoie toujours `name, email, subject, budget, message` (+ `k, t, lang, page`).
5. Mouvement réduit et sans JS : tout le contenu visible, rien ne bouge.
