# galerie.atbvisual.com : mettre en ligne (une seule fois, environ 10 minutes)

Ce mini-site ne contient aucune photo. Il sert juste de porte d'entrée :
galerie.atbvisual.com/<code-du-couple> ouvre directement la galerie du couple.

## 1. Mettre le dossier sur Vercel
1. Va sur vercel.com, connecte-toi avec le compte de ton catalogue.
2. « Add New… » → « Project », puis glisse ce dossier (ou importe-le depuis GitHub).
3. Ne change aucun réglage, clique sur « Deploy ».

## 2. Brancher ton sous-domaine
1. Dans le projet Vercel : Settings → Domains → ajoute `galerie.atbvisual.com`.
2. Vercel t'affiche un enregistrement à créer, en général :
   Type `CNAME`, Nom `galerie`, Valeur `cname.vercel-dns.com`
3. Crée-le chez l'hébergeur de ton nom de domaine atbvisual.com (zone DNS).
4. Attends quelques minutes : Vercel passe au vert et le HTTPS s'active tout seul.

## 3. Utilisation au quotidien
Rien à refaire. Dans l'éditeur de la galerie, le lien « atbvisual » de chaque couple
est déjà prêt : clique sur « Copier le lien atbvisual » et envoie-le.

Facultatif : pour un lien avec les prénoms (galerie.atbvisual.com/mariama-nasser),
ajoute une ligne dans `NOMS` en haut de index.html, puis redéploie.
