# Blog projet IHM

Blog du groupe (Fatoumata Diallo, Diyana Saandi, Gaelle Mardikian, Marita El Hajj), publié avec GitHub Pages.
Tout se fait depuis le site github.com, sans rien installer.

## 1. Mettre le site en ligne (une seule personne, une seule fois)

1. Créez un compte sur github.com si besoin.
2. Cliquez sur **New repository**. Nom : `blog-ihm` (par exemple). Cochez **Public**. Cliquez sur **Create repository**.
3. Sur la page du dépôt, cliquez sur **uploading an existing file**, glissez **tout le contenu** du dossier décompressé (les fichiers ET les dossiers `_layouts`, `_interviews`, etc.), puis **Commit changes**.
4. Allez dans **Settings → Pages**. Dans *Branch*, choisissez `main` et `/ (root)`, puis **Save**.
5. Après 1 à 2 minutes, le site est en ligne à l'adresse :
   `https://VOTRE-NOM-GITHUB.github.io/blog-ihm/`

## 2. Donner l'accès aux autres membres

**Settings → Collaborators → Add people**, puis entrez le nom GitHub ou le mail de chacune.
Elles pourront alors modifier le site. Le prof, lui, n'a besoin de rien : le site est public.

## 3. Ajouter une interview

1. Si vous avez un PDF : ouvrez le dossier `pdf`, **Add file → Upload files**, déposez `interview-1.pdf`.
2. Ouvrez le dossier `_interviews`, ouvrez `modele.md`, copiez tout son contenu.
3. Revenez dans `_interviews`, **Add file → Create new file**, nommez-le `interview-1.md`, collez, remplissez.
4. Remplacez `published: false` par `published: true`, et mettez le bon nom de PDF (ou `pdf: ""`).
5. **Commit changes**. L'interview apparaît sur le site 1 à 2 minutes plus tard.

## 4. Compléter les étapes de la démarche

Chaque étape (introspection, observations, personas, brainstorming…) est un fichier dans `_etapes`.
Ouvrez le fichier, cliquez sur le crayon ✏️, remplacez « À compléter », puis **Commit changes**.

- Texte en gras : `**texte**` — liste : une ligne qui commence par `- `
- Image : déposez-la dans `images/`, puis écrivez `![description](../images/nom.jpg)`
- Vidéo YouTube : voir l'exemple dans `_etapes/videos.md`

## 5. Changer les noms, rôles, mails ou le titre

- Membres et présentation du groupe : `_data/groupe.yml`
- Titre et sous-titre du blog : `_config.yml`
