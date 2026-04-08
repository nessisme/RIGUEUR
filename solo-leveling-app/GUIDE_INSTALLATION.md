# Solo Leveling Fitness — Guide d'installation

## Ce que tu vas créer
Un site web accessible depuis n'importe où, avec login, profils et classement entre amis.

---

## ÉTAPE 1 — Créer la base de données (Supabase)

1. Va sur **https://supabase.com** → clique "Start your project" → crée un compte (gratuit)
2. Clique **"New project"** → donne un nom (ex: solo-leveling) → choisis un mot de passe → crée
3. Attends ~2 minutes que le projet se lance
4. Va dans **"SQL Editor"** (menu gauche) → clique **"New query"**
5. Copie-colle ce code SQL et clique **"Run"** :

```sql
create table profiles (
  id uuid references auth.users on delete cascade primary key,
  username text,
  xp integer default 0,
  rank_index integer default 0,
  str integer default 10,
  agi integer default 10,
  end integer default 10,
  total_completed integer default 0,
  boss_defeated integer default 0,
  bonus_completed integer default 0,
  boss_index integer default 0,
  boss_hp integer default 100,
  quests_state text default '[]',
  bonus_quests text default '[]',
  achievements text default '[]',
  created_at timestamptz default now()
);

alter table profiles enable row level security;

create policy "Users can view all profiles" on profiles for select using (true);
create policy "Users can update own profile" on profiles for update using (auth.uid() = id);
create policy "Users can insert own profile" on profiles for insert with check (auth.uid() = id);
```

6. Va dans **"Project Settings"** → **"API"**
7. Note ces deux valeurs (tu en auras besoin juste après) :
   - **Project URL** → ressemble à `https://abcdefgh.supabase.co`
   - **anon public** key → longue chaîne de caractères

---

## ÉTAPE 2 — Configurer le code

1. Dans le dossier du projet, trouve le fichier `.env.example`
2. Duplique-le et renomme la copie en `.env`
3. Ouvre `.env` et remplace :
   - `https://TON_PROJET.supabase.co` → ta Project URL
   - `ta_cle_anon_ici` → ta clé anon public

---

## ÉTAPE 3 — Mettre en ligne sur Vercel (gratuit)

### Option A — La plus simple (recommandée) : GitHub + Vercel

1. Crée un compte sur **https://github.com** (gratuit)
2. Crée un nouveau repository (bouton "+" → "New repository") → nomme-le `solo-leveling`
3. Upload tous les fichiers du projet dans ce repository
4. Va sur **https://vercel.com** → "Sign up" avec ton compte GitHub
5. Clique **"New Project"** → sélectionne ton repository `solo-leveling`
6. Dans la section **"Environment Variables"**, ajoute :
   - `VITE_SUPABASE_URL` = ta Project URL Supabase
   - `VITE_SUPABASE_ANON_KEY` = ta clé anon public
7. Clique **"Deploy"** → attends ~1 minute
8. Vercel te donne une URL du type `solo-leveling.vercel.app` → c'est ton site !

---

## Partager avec tes amis

Envoie simplement l'URL à tes potes. Ils créent leur compte depuis l'app et apparaissent automatiquement dans le classement.

---

## Résultat final

- Site accessible 24h/24 depuis n'importe où
- Login / création de compte
- Progression sauvegardée en temps réel
- Classement des chasseurs avec rang et boss vaincus
- Quêtes du jour + quêtes bonus aléatoires
- Titres et achievements

---

## Si tu bloques quelque part

Reviens sur Claude et décris exactement où tu es bloqué — je t'aide pas à pas !
