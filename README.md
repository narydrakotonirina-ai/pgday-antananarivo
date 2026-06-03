# PGDay Antananarivo 2026 — Site web officiel

Site web statique pour la première conférence PostgreSQL à Madagascar.

## 📅 Informations

- **Date** : 18 juillet 2026
- **Lieu** : INGENOSYA Local, 4ᵉ étage, Immeuble Record, Anosizato, Antananarivo 101
- **Contact** : postgreusermg@gmail.com
- **Groupe Facebook** : https://www.facebook.com/groups/mgpug

---

## 🚀 Déploiement sur GitHub Pages

### Étape 1 — Créer le repo

1. Aller sur https://github.com/new
2. Nom du repo : `pgday-antananarivo` (ou `pgday-antananarivo-2026`)
3. Visibilité : **Public**
4. Ne pas initialiser avec README (on pousse notre propre contenu)
5. Cliquer **Create repository**

### Étape 2 — Pousser les fichiers

```bash
git init
git add index.html README.md
git commit -m "PGDay Antananarivo 2026 - site initial"
git branch -M main
git remote add origin https://github.com/TON_USERNAME/pgday-antananarivo.git
git push -u origin main
```

### Étape 3 — Activer GitHub Pages

1. Aller dans **Settings** du repo
2. Section **Pages** (menu gauche)
3. Source : **Deploy from a branch**
4. Branch : `main` / `/ (root)`
5. Cliquer **Save**

→ Le site sera live sur : `https://TON_USERNAME.github.io/pgday-antananarivo/`

---

## 🎟️ Inscription / Ticketing gratuit

### Option recommandée : Luma (lu.ma)

1. Créer un compte sur https://lu.ma
2. Créer un nouvel événement
3. Date : 18 juillet 2026 / Lieu : INGENOSYA Local, Antananarivo
4. Activer RSVP gratuit
5. Copier l'URL de l'événement

**Remplacer dans index.html** :
```html
<!-- Ligne ~450 -->
<a href="https://lu.ma/" ...>
<!-- → remplacer par l'URL Luma de l'événement -->
<a href="https://lu.ma/pgday-antananarivo-2026" ...>
```

### Alternative : Google Forms

1. Créer un formulaire sur https://forms.google.com
2. Champs : Nom, Email, Organisation, Présence (confirmée)
3. Partager le lien et remplacer dans index.html

---

## 🛠 Personnaliser le site

Ouvrir `index.html` dans un éditeur texte et chercher ces sections :

| Section | Quoi modifier |
|---|---|
| `#programme` | Remplacer les `🎤 À confirmer` par les vrais speakers |
| `#inscription` | Remplacer l'URL du bouton par Luma/Google Forms |
| `meta og:image` | Ajouter une image de partage (bannière) |

---

## 📁 Structure

```
pgday-antananarivo/
├── index.html   ← Site complet (une seule page, autonome)
└── README.md    ← Ce fichier
```

Le logo PostgreSQL User Group Madagascar est intégré en base64 directement dans le HTML,
aucune dépendance externe (hors polices Google Fonts).

---

## 👥 Équipe organisatrice

| Nom | Secteur |
|---|---|
| Baovola | Public |
| Arivola | Public |
| Ravaka | Privé |
| Jerson | Public |
| Mexin | Public |
| Vahatra | Public |
| Toky | Public |
| Dominique | Privé |

---

## 📜 Licence

© 2026 PostgreSQL User Group Madagascar — CC BY 4.0
