# Fiches de synthèse : mise en ligne

Fichiers : `index.html` (l'application), `config.js` (vos clés Supabase), `supabase.sql` (la base de données).

## 1. Supabase
1. Sur supabase.com, créez un compte puis un projet (« New project »). Notez le mot de passe de la base.
2. Menu **SQL Editor** > New query : collez tout le contenu de `supabase.sql`, puis **Run**.
3. Menu **Authentication** > **Sign In / Providers** > Email : désactivez **Allow new users to sign up** (sinon n'importe qui pourrait créer un compte).
4. Menu **Authentication** > **Users** > **Add user** > **Create new user** : une adresse et un mot de passe par formateur, avec **Auto Confirm User** coché. Les noms Olivier et Guillaume se choisissent ensuite dans l'application.
5. **Project Settings** > **API Keys** : copiez l'adresse du projet (Project URL) et la clé publique (**publishable**, ou **anon** sur les anciens projets).
6. Ouvrez `config.js` et remplacez `https://VOTRE-PROJET.supabase.co` et `VOTRE-CLE-PUBLIQUE`.
   Ne mettez jamais la clé « secret » ou « service_role ».

## 2. GitHub
1. Sur github.com, créez un dépôt **public** (« New repository »), par exemple `fiches`.
2. **Add file** > **Upload files** : déposez `index.html` et `config.js`, puis **Commit changes**.
   Inutile de déposer `supabase.sql` ni ce guide.

## 3. GitHub Pages
1. Dans le dépôt : **Settings** > **Pages**.
2. **Source** : Deploy from a branch. **Branch** : `main`, dossier `/ (root)`, puis **Save**.
3. Après une à deux minutes, l'adresse apparaît en haut de la page : `https://VOTRE-NOM.github.io/fiches/`.

## 4. Premier essai
1. Ouvrez l'adresse et connectez-vous avec un compte créé à l'étape 1.
2. Choisissez le formateur, créez une fiche, puis rechargez la page : elle doit réapparaître.
3. Connectez-vous avec un second compte : il ne doit voir aucune fiche du premier.

## À savoir
- Chaque formateur ne voit que ses fiches (règles « RLS » de `supabase.sql`).
- Vous, propriétaire du projet Supabase, voyez toutes les données dans le tableau de bord.
- La clé publique dans `config.js` peut être visible de tous : c'est prévu. Ce sont les règles de la base qui protègent les fiches.
- Offre gratuite Supabase : un projet peu utilisé pendant une semaine est mis en pause. Relancez-le depuis le tableau de bord.
- Mot de passe oublié : Authentication > Users > le compte > Send password recovery, ou recréez-le.
- La synthèse automatique d'un cours importé n'est pas active. Le PDF et les archives se téléchargent normalement.
- Pour modifier un fichier : sur GitHub, ouvrez-le, crayon « Edit », puis Commit. La page se met à jour seule.
