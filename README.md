# Guide d'utilisation — `coursrsd.sty` (Thème shadcn/ui)

---

## Table des matières

1. [Installation et démarrage](#1-installation-et-démarrage)
2. [Structure du document](#2-structure-du-document)
3. [Cartes et encadrés](#3-cartes-et-encadrés)
4. [Blocs de code](#4-blocs-de-code)
5. [Tableaux et algorithmes](#5-tableaux-et-algorithmes)
6. [Diagrammes TikZ](#6-diagrammes-tikz)
7. [Commandes inline](#7-commandes-inline)
8. [Personnalisation avancée](#8-personnalisation-avancée)
9. [Référence rapide](#9-référence-rapide)
10. [Dépannage](#10-dépannage)

---

## 1. Installation et démarrage

### 1.1 Prérequis

Le template requiert **XeLaTeX** ou **LuaLaTeX**. Il **ne fonctionne pas** avec `pdflatex` à cause de `fontspec`.

| Composant | Rôle |
| :--- | :--- |
| TeX Live 2023+ | Distribution LaTeX |
| XeLaTeX | Moteur de compilation |
| JetBrains Mono | Police principale + monospace |
| `tcolorbox` | Boîtes colorées (inclus dans TeX Live) |
| TikZ | Diagrammes (inclus dans TeX Live) |

### 1.2 Installation de TeX Live

```bash
# Linux (Debian / Ubuntu)
sudo apt install texlive-xetex texlive-latex-extra texlive-fonts-extra

# macOS
brew install --cask mactex

# Vérification
which xelatex
```

> **Astuce** — Sur Windows, installez **MiKTeX** et activez « Install missing packages on-the-fly ». Vous n'aurez plus à chercher les packages manuellement.

### 1.3 Structure de projet

```
mon-cours/
├── coursrsd.sty              ← fichier de style
├── main.tex                  ← votre document
├── fonts/
│   ├── JetBrainsMono-Regular.ttf
│   ├── JetBrainsMono-Bold.ttf
│   ├── JetBrainsMono-Italic.ttf
│   └── JetBrainsMono-BoldItalic.ttf
└── build/                    ← fichiers auxiliaires (générés)
```

> ⚠️ **Attention** — Le `Path=fonts/` dans `coursrsd.sty` est *relatif au dossier du document compilé*. Si vous déplacez le `.tex`, déplacez aussi `fonts/`.

### 1.4 Squelette minimal

```latex
\documentclass[10pt]{article}
\usepackage{coursrsd}

\begin{document}
\chapitre{Mon premier chapitre}

\partie{Introduction}

\section{Une section}

Bonjour, ceci est mon premier document.

\end{document}
```

### 1.5 Compilation

```bash
$ xelatex main.tex
$ xelatex main.tex   # deuxième passe pour les références
```

> **Note** — Deux passes sont nécessaires si vous utilisez des références (`\ref`, `\cite`, table des matières). Pour un document sans références, une seule passe suffit.

### 1.6 Raccourcis utiles

```bash
# Boucle automatique (recompile à chaque sauvegarde)
latexmk -xelatex -pvc main.tex

# Nettoyage des auxiliaires
latexmk -c
```

---

## 2. Structure du document

### 2.1 Page de couverture

Trois commandes de métadonnées + `\pagecouverture` :

```latex
\coursauteur{Votre nom}
\coursversion{1.0}
\coursmatiere{Informatique}

\pagecouverture
    {Titre principal}
    {Sous-titre}
```

Les métadonnées se placent **avant** `\pagecouverture` dans le préambule (avant `\begin{document}`).

### 2.2 Chapitres

`\chapitre{Titre}` force un saut de page, ajoute le titre à la table des matières, met à jour l'en-tête courant, et trace un filet horizontal sous le titre.

```latex
\chapitre{Introduction à la programmation}
```

### 2.3 Parties

`\partie{...}` insère un bandeau sombre (couleur `primary` shadcn, texte blanc). Utile pour marquer une section majeure du cours.

```latex
\partie{Module 1 — Fondamentaux}
```

### 2.4 Sections standards

Les niveaux `\section`, `\subsection` et `\subsubsection` sont redéfinis :

| Commande | Rendu |
| :--- | :--- |
| `\section` | Titre LARGE, gras, noir |
| `\subsection` | Titre large, gras, noir |
| `\subsubsection` | Titre normal, gris (`muted-foreground`) |

---

## 3. Cartes et encadrés

### 3.1 Vue d'ensemble

Le template fournit **onze** types de cartes. Toutes partagent le style `carte` :

- fond blanc (`card`)
- bordure `0.75pt` (`border`)
- coins arrondis `rounded-xl` (`arc=10.5pt`)
- ombre subtile (`shadow={0pt}{-1pt}{2pt}{black!10}`)
- padding `10pt` (horizontal) / `8pt` (vertical)

| Environnement | Préfixe affiché | Style |
| :--- | :--- | :--- |
| `objectifs` | Objectifs | Blanc |
| `essentiels` | Points essentiels | Blanc |
| `note` | Note | Gris clair (`muted`) |
| `definition` | Définition | Blanc, bordure foncée |
| `important` | Important | Ambre pâle |
| `attention` | Attention | Rouge pâle |
| `success` | À retenir | Vert pâle |
| `astuce` | Astuce | Gris clair |
| `exemple` | Exemple | Blanc |
| `solution` | Solution | Vert pâle |
| `exercice` (commande) | Exercice | Blanc, avec Q/R |

### 3.2 Cartes pédagogiques

```latex
\begin{objectifs}
À l'issue de ce chapitre, vous saurez :
\begin{itemize}
    \item définir un programme ;
    \item choisir un langage adapté.
\end{itemize}
\end{objectifs}

\begin{essentiels}
Les points incontournables, à connaître par cœur.
\end{essentiels}

\begin{note}
Information complémentaire, sans urgence.
\end{note}

\begin{definition}
Une définition formelle, encadrée d'une bordure foncée.
\end{definition}
```

### 3.3 Cartes d'avertissement

```latex
\begin{important}
Point critique, mais pas dangereux.
\end{important}

\begin{attention}
Erreur fréquente ou danger.
\end{attention}

\begin{success}
Bonne pratique à retenir.
\end{success}

\begin{astuce}
Conseil pratique, discret.
\end{astuce}
```

### 3.4 Cartes d'illustration

```latex
\begin{exemple}
Un exemple concret.
\end{exemple}

\begin{solution}
La correction d'un exercice.
\end{solution}
```

### 3.5 La commande `\exercice`

`\exercice{question}{réponse}` crée une carte avec question et réponse :

```latex
\exercice
    {Que fait \inlinecode{len([])} en Python ?}
    {Elle retourne \inlinecode{0}.}
```

### 3.6 Créer sa propre carte

Copiez un bloc existant et modifiez-le :

```latex
\newtcolorbox{maCarte}{
    carte,
    colback=muted,
    colframe=border,
    before upper={\textbf{\color{foreground}Mon titre}\par\smallskip}
}
```

Le mot-clé `carte` est un **style partagé** défini via `\tcbset`. Toute carte qui l'inclut hérite automatiquement du fond, de la bordure, des coins arrondis et de l'ombre shadcn.

---

## 4. Blocs de code

### 4.1 Langages supportés

| Environnement | Langage |
| :--- | :--- |
| `code` | Générique (sans coloration) |
| `pythoncode` | Python |
| `javascriptcode` | JavaScript |
| `typescriptcode` | TypeScript |
| `rustcode` | Rust |
| `ccode` | C |
| `cppcode` | C++ |
| `sqlcode` | SQL |

### 4.2 Utilisation

```latex
\begin{pythoncode}
def fib(n: int) -> list[int]:
    if n <= 0:
        return []
    seq = [0, 1]
    while len(seq) < n:
        seq.append(seq[-1] + seq[-2])
    return seq
\end{pythoncode}

\begin{rustcode}
fn fib(n: usize) -> Vec<u64> {
    let mut seq = vec![0, 1];
    while seq.len() < n {
        let next = seq[seq.len() - 1] + seq[seq.len() - 2];
        seq.push(next);
    }
    seq.truncate(n);
    seq
}
\end{rustcode}

\begin{sqlcode}
SELECT u.id, u.email, COUNT(p.id) AS nb_posts
FROM users u
LEFT JOIN posts p ON p.user_id = u.id
WHERE u.created_at > '2026-01-01'
GROUP BY u.id, u.email
ORDER BY nb_posts DESC
LIMIT 10;
\end{sqlcode}
```

### 4.3 Options de listings

Chaque environnement accepte des options entre crochets :

```latex
\begin{pythoncode}[numbers=none]
# Code sans numéros de ligne
\end{pythoncode}

\begin{pythoncode}[firstnumber=100]
# Numérotation qui démarre à 100
\end{pythoncode}

\begin{pythoncode}[caption=Exemple de fonction]
# Avec légende
\end{pythoncode}
```

Options utiles : `numbers=none`, `firstnumber=N`, `caption=...`, `language=...`, `title=...`.

### 4.4 Blocs de terminal

#### `terminal` — fond noir (zinc-950), texte blanc

```latex
\begin{terminal}
$ python3 script.py
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
$ echo "Terminé"
Terminé
\end{terminal}
```

#### `commandes` — similaire, padding plus serré

```latex
\begin{commandes}
git init
git add .
git commit -m "Initial commit"
git push origin main
\end{commandes}
```

#### `resultat` — fond gris clair, texte foncé

```latex
\begin{resultat}
Utilisateur créé avec succès.
ID      : 42
Email   : alice@example.com
Rôle    : admin
\end{resultat}
```

### 4.5 Arbre de fichiers

`filetree` utilise les caractères Unicode de dessin de boîte (├──, └──, │) :

```latex
\begin{filetree}
projet/
├── src/
│   ├── main.py
│   ├── models/
│   │   ├── user.py
│   │   └── post.py
│   └── utils/
│       └── helpers.py
├── tests/
│   └── test_main.py
├── requirements.txt
└── README.md
\end{filetree}
```

> **Astuce** — Sur VSCode, l'extension *File Tree Generator* génère l'arborescence au format Unicode. En ligne de commande : `tree -I node_modules`.

---

## 5. Tableaux et algorithmes

### 5.1 Tableaux

L'environnement `tableau{Titre}{Spécificateur}` crée un tableau avec en-tête gris et lignes fines :

```latex
\begin{tableau}{Complexité algorithmique}{lcc}
\textbf{Algorithme} & \textbf{Temps} & \textbf{Espace} \\ \hline
Tri par insertion   & $O(n^2)$       & $O(1)$ \\
Tri fusion          & $O(n \log n)$  & $O(n)$ \\
Tri rapide          & $O(n \log n)$  & $O(\log n)$ \\
\end{tableau}
```

**Spécificateur de colonnes** :

- `l` — aligné à gauche
- `c` — centré
- `r` — aligné à droite
- `X` — colonne élastique (répartit l'espace restant)

> **Note** — Le template utilise `tabularx`, donc au moins une colonne `X` est souvent souhaitable pour éviter les débordements.

### 5.2 Algorithmes

`algorithme{Titre}` crée une boîte numérotée en monospace :

```latex
\begin{algorithme}{Recherche binaire}
\entree \texttt{array} (trié), \texttt{cible}
\sortie index ou $-1$

\debut
\quad $g \leftarrow 0$
\quad $d \leftarrow \text{longueur} - 1$
\quad \textbf{tant que} $g \leq d$ \textbf{faire}
\quad\quad $m \leftarrow \lfloor (g + d)/2 \rfloor$
\quad\quad \textbf{si} $\text{array}[m] = \text{cible}$ \textbf{alors}
\quad\quad\quad \textbf{retourner} $m$
\quad\quad \textbf{sinon si} $\text{array}[m] < \text{cible}$ \textbf{alors}
\quad\quad\quad $g \leftarrow m + 1$
\quad\quad \textbf{sinon}
\quad\quad\quad $d \leftarrow m - 1$
\quad\quad \textbf{fin si}
\quad \textbf{fin tant que}
\quad \textbf{retourner} $-1$
\fin
\end{algorithme}
```

Commandes fournies :

- `\entree` — préfixe « Entrée : »
- `\sortie` — préfixe « Sortie : »
- `\debut` — préfixe « Début »
- `\fin` — préfixe « Fin »

L'indentation se fait avec `\quad` répété.

### 5.3 Documentation d'API

`api{Titre}` crée une carte avec titre coloré, idéale pour documenter fonctions ou endpoints :

```latex
\begin{api}{Utilisateur}
\fonction{create\_user}{POST /api/users}

\begin{tabularx}{\linewidth}{lll}
\textbf{Paramètre} & \textbf{Type} & \textbf{Description} \\ \hline
\parametre{email}{string}{Adresse email unique}
\parametre{name}{string}{Nom complet}
\parametre{age}{int}{Âge en années}
\end{tabularx}

\vspace{4pt}
\textbf{Retour :} \inlinecode{User} (objet JSON) \\
\textbf{Erreurs :} 400 (validation), 409 (email déjà utilisé)
\end{api}
```

- `\fonction{signature}{description}` — ligne de titre en gras + description à droite
- `\parametre{nom}{type}{description}` — ligne de tableau

---

## 6. Diagrammes TikZ

### 6.1 Schémas réseau

`schema` fournit quatre icônes préconstruites : `pc`, `routeur`, `commutateur`, `nuage`.

```latex
\begin{schema}
\appareil{pc1}{pc}{Client}
\appareil[right=of pc1]{r1}{routeur}{Routeur}
\appareil[right=of r1]{sw1}{commutateur}{Switch}
\appareil[below=of sw1]{n1}{nuage}{Internet}

\draw[fleche] (pc1) -- (r1);
\draw[fleche] (r1)  -- (sw1);
\draw[fleche] (sw1) -- (n1);
\end{schema}
```

`\appareil[options]{id}{icône}{label}` accepte toute option TikZ standard : `right=of ...`, `below=2cm of ...`, `above left=of ...`, etc.

Styles de liens disponibles :

- `fleche` — flèche bleue (vers `primary`)
- `lien` — trait gris sans flèche

### 6.2 Architecture logicielle

`architecture` fournit trois styles de nœuds :

- `module` — rectangle gris (`muted`), bordure `border`
- `database` — cylindre (`secondary`)
- `service` — rectangle noir (`primary`), texte blanc

```latex
\begin{architecture}
\node[module]                (front) {Frontend React};
\node[module, right=of front](api)   {API REST};
\node[database, right=of api](db)    {PostgreSQL};
\node[service, below=of api] (auth)  {Service Auth};

\draw[fleche] (front) -- (api);
\draw[fleche] (api)   -- (db);
\draw[fleche] (api)   -- (auth);
\end{architecture}
```

### 6.3 Styles TikZ personnalisés

Créez vos propres styles en utilisant les couleurs shadcn :

```latex
\tikzset{
    microservice/.style={
        draw=primary,
        fill=primary,
        text=primaryforeground,
        rounded corners=6pt,
        minimum width=30mm,
        minimum height=12mm,
        align=center
    }
}
```

Les noms de couleurs (`primary`, `muted`, `destructive`, `border`, etc.) sont disponibles partout dans TikZ.

---

## 7. Commandes inline

### 7.1 Les six commandes

| Commande | Rendu | Usage |
| :--- | :--- | :--- |
| `\inlinecode{x}` | `x` (pastille grise arrondie) | identifiants, code court |
| `\filename{x}` | `x` (monospace) | noms de fichiers |
| `\keyword{x}` | **x** (gras bleu) | mots-clés de langage |
| `\type{x}` | `x` (monospace) | types, signatures |
| `\command{x}` | `x` (monospace vert) | commandes shell |
| `\chemin{x}` | `x` (monospace ambre) | chemins de fichiers |

### 7.2 Exemples d'usage

```latex
Utilisez \inlinecode{print()} pour afficher dans la console.

Ouvrez \filename{main.tex} et modifiez la ligne 42.

En Python, \keyword{def} introduit une fonction.

La fonction retourne un \type{int} ou un \type{list[str]}.

Exécutez \command{pip install numpy} pour installer.

Le binaire se trouve dans \chemin{/usr/local/bin/python3}.
```

> **Astuce** — Utilisez ces commandes *avec parcimonie*. Trop d'éléments colorés dans un paragraphe rend la lecture difficile. Réservez `\inlinecode` au vrai code, et laissez le texte normal pour le reste.

---

## 8. Personnalisation avancée

### 8.1 Changer la palette (thème sombre)

Toutes les couleurs sont des **tokens** shadcn. Pour passer en thème **dark**, remplacez la section 4 de `coursrsd.sty` par les valeurs shadcn dark :

```latex
\definecolor{background}{HTML}{09090B}
\definecolor{foreground}{HTML}{FAFAFA}
\definecolor{card}{HTML}{09090B}
\definecolor{cardforeground}{HTML}{FAFAFA}
\definecolor{primary}{HTML}{FAFAFA}
\definecolor{primaryforeground}{HTML}{18181B}
\definecolor{muted}{HTML}{27272A}
\definecolor{mutedforeground}{HTML}{A1A1AA}
\definecolor{border}{HTML}{27272A}
```

> ⚠️ **Attention** — Le mode sombre n'est pas fourni « clé en main » dans le template. Vous devez remplacer les valeurs manuellement, puis recompiler. Certains blocs (terminal) resteront sombres sur sombre — vérifiez visuellement et ajustez.

### 8.2 Changer les arrondis

Tous les rayons sont centralisés dans les sections 8, 9, 11 et 12. Pour un thème « plat » sans arrondis :

```latex
% Dans \tcbset{carte/.style={...}}, remplacer :
arc=10.5pt
% par :
arc=0pt
```

### 8.3 Supprimer les ombres

Pour un rendu imprimable, retirez l'ombre des cartes :

```latex
% Dans \tcbset{carte/.style={...}}, supprimer la ligne :
shadow={0pt}{-1pt}{2pt}{black!10}
```

### 8.4 Changer le titre de l'en-tête

L'en-tête de droite affiche « Programming / RSD ». Pour le changer, modifiez la section 7 de `coursrsd.sty` :

```latex
\fancyhead[R]{\footnotesize\color{foreground}\textsc{Votre titre}}
```

### 8.5 Changer les polices

Les quatre fichiers `.ttf` dans `fonts/` définissent la police par défaut. Pour changer de police, modifiez la section 3 :

```latex
\setmainfont{NouvellePolice}[
    Path=fonts/,
    Extension=.ttf,
    UprightFont=*-Regular,
    BoldFont=*-Bold,
    ItalicFont=*-Italic,
    BoldItalicFont=*-BoldItalic,
    Scale=0.90
]
```

---

## 9. Référence rapide

### 9.1 Commandes

| Commande | Rôle |
| :--- | :--- |
| `\chapitre{x}` | Nouveau chapitre |
| `\partie{x}` | Bandeau de partie |
| `\section{x}` | Section |
| `\subsection{x}` | Sous-section |
| `\subsubsection{x}` | Sous-sous-section |
| `\exercice{q}{a}` | Carte exercice |
| `\pagecouverture{t}{s}` | Page de garde |
| `\coursauteur{x}` | Auteur (couverture) |
| `\coursversion{x}` | Version (couverture) |
| `\coursmatiere{x}` | Matière (couverture) |
| `\entree` / `\sortie` | Dans `algorithme` |
| `\debut` / `\fin` | Dans `algorithme` |
| `\appareil[opts]{id}{ico}{lbl}` | Nœud réseau |
| `\fonction{sig}{desc}` | Entrée API |
| `\parametre{n}{t}{d}` | Ligne de paramètre API |

### 9.2 Environnements

| Environnement | Rôle |
| :--- | :--- |
| `objectifs` | Objectifs pédagogiques |
| `essentiels` | Points essentiels |
| `note` | Note complémentaire |
| `definition` | Définition formelle |
| `important` | Point important |
| `attention` | Avertissement |
| `success` | Bonne pratique |
| `astuce` | Conseil |
| `exemple` | Exemple |
| `solution` | Correction d'exercice |
| `code` | Code générique |
| `pythoncode` | Code Python |
| `javascriptcode` | Code JavaScript |
| `typescriptcode` | Code TypeScript |
| `rustcode` | Code Rust |
| `ccode` | Code C |
| `cppcode` | Code C++ |
| `sqlcode` | Code SQL |
| `terminal` | Terminal (fond noir) |
| `commandes` | Commandes shell (fond noir) |
| `resultat` | Sortie de programme (fond gris) |
| `filetree` | Arbre de fichiers |
| `tableau{t}{c}` | Tableau à en-tête |
| `algorithme{t}` | Algorithme numéroté |
| `api{t}` | Documentation API |
| `schema` | Diagramme réseau |
| `architecture` | Diagramme d'architecture |

### 9.3 Bonnes pratiques

**À faire** :

- Compiler deux fois après chaque modification de structure
- Garder `fonts/` à côté du `.tex`
- Utiliser `\chapitre` une fois par thème majeur
- Colorer le code avec l'environnement dédié (pas `\texttt`)
- Limiter les couleurs dans un même paragraphe

**À éviter** :

- Compiler avec `pdflatex`
- Utiliser des caractères Unicode rares (hors `filetree` et français)
- Mettre des cartes très longues sans vérifier le rendu
- Mélanger `\chapitre` et `\section` dans le même flux

---

## 10. Dépannage

### 10.1 Erreur « Font ... cannot be found »

Vérifiez que les quatre fichiers `.ttf` sont dans `fonts/` avec la casse exacte :

```
$ ls fonts/
JetBrainsMono-Bold.ttf
JetBrainsMono-BoldItalic.ttf
JetBrainsMono-Italic.ttf
JetBrainsMono-Regular.ttf
```

### 10.2 Erreur « File ended while scanning »

Vous avez oublié de fermer un environnement (`\end{...}`). Vérifiez la correspondance des `begin` / `end`.

### 10.3 Le PDF est vide

Vous avez oublié `\begin{document}` ou `\end{document}`. Vérifiez le squelette.

### 10.4 Les caractères Unicode ne s'affichent pas

Le moteur doit être XeLaTeX ou LuaLaTeX. Vérifiez :

```
$ head -1 main.log
This is XeTeX, Version ...
```

Si vous voyez `pdfTeX`, changez votre commande en `xelatex main.tex`.

### 10.5 Les cartes débordent en fin de page

`tcolorbox` gère mal les sauts de page par défaut. Le template active `breakable` dans le style `carte`. Si une carte ne se coupe pas correctement, ajoutez `breakable=true` dans ses options.

### 10.6 Warning « Hyper reference undefined »

Normal à la première passe. Recompilez une seconde fois.

### 10.7 Overfull `\hbox` dans `algorithme`

Non bloquant. L'indentation avec `\quad` est large à dessein pour rester lisible. Si vous voulez supprimer l'avertissement, réduisez le nombre de `\quad`.

---

## Récapitulatif

Le template `coursrsd.sty` fournit :

- ✅ un thème **shadcn/ui** cohérent (neutre + accents sémantiques)
- ✅ **11 cartes** pédagogiques prêtes à l'emploi
- ✅ **8 langages** de code colorés
- ✅ **4 blocs de sortie** (`terminal`, `commandes`, `resultat`, `filetree`)
- ✅ **2 systèmes de diagrammes TikZ** (réseau + architecture)
- ✅ **6 commandes inline** pour le texte technique
- ✅ **3 niveaux de titres** redéfinis
- ✅ un **en-tête / pied de page** professionnel
- ✅ une **page de couverture** avec métadonnées

Tous les noms de couleurs sont **sémantiques** : changer la palette shadcn dans la section 4 de `coursrsd.sty` suffit à re-thémer le document entier.

---
