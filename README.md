# Rapport d'analyse — Effondrement des bâtiments n° 42 et n° 44 (12-nov-2022)

**v5** — prompt 1 version corrigée définitive (« du filet », camion masquant les n° 38 & 40 à 9h10:42) ; **v4** — rapport corrigé selon les annotations de l'utilisateur : prompt 1 restauré et ré-encadré (version corrigée : filet vert étages/RDC, caméra DAB EXT 12/11/2022), terminologie « filet » appliquée partout, dates cohérentes (photos Street View = **2021**, filigrane mai 2021) ; vérification croisée ajoutée (0 pixel vert au RDC)
(ajout : filet de protection vert présent uniquement sur les étages et non au RDC ; source des vues = caméra **DAB EXT** du 12/11/2022, 09:03:44 et 09:10:42, dont une annotée).

## Contenu
- `rapport_eboulement_42_44.docx` — rapport Word complet (v3) : les **4 prompts encadrés** (bordure rouge, dont le prompt 1 dans sa version corrigée), **14 photos embarquées** (3 vues judas + 2 Street View + 9 pages du PDF du 01.12.26), historique complet des analyses (méthodologie, mesures quantitatives, tableau comparatif 42 vs 44), conclusion et limites.
- `photos/` — toutes les photos en pleine résolution :
  - `avant_eboulement_0903.jpg`, `apres_eboulement_0910.jpg`, `precision_trait_rouge_0903.jpg` (caméra DAB EXT, 12-nov-22 09:03:44 / 09:10:42)
  - `facade_complete_42_streetview.jpg`, `degats_des_eaux_42_streetview.jpg` (Street View annotées, filigrane mai 2021)
  - `pdf_01.12.26_page01..09.jpg` — les 9 pages du PDF « 01.12.26 photographies 44.42 » (site en ruine, marques manuscrites 42/44, phase de déblai)

## Conclusion
Le **bâtiment n° 42 (gauche du trait rouge) est l'initiateur** de l'effondrement et le **n° 44 a été entraîné** :
- caméra DAB EXT : 87 % du panache de poussière côté 42 (09:10:42 vs 09:03:44), origine x ≈ 44–57 %, changement structurel max à x ≈ 49–64 % (gauche du trait rouge à x ≈ 66–67 %) ; filet vert uniquement aux étages (0 px vert au RDC sur les 3 vues) ;
- photos antérieures : fissure ouverte en tête de mur mitoyen + dégâts des eaux chroniques (2e étage) côté 42 ; porte « couloir Bat 44 » au RDC du 42 = couplage mécanique ;
- PDF du 01.12.26 (déblai) : vide central entre mitoyens 42/44, mur côté **42** le plus rasé, gravats plus denses côté 42 (pages 8/9).

## Synthèse à part (multi-IA)
- `synthese_multi_IA_eboulement_42_44.docx` — **document autonome** : synthèse comparative des conclusions des 3 IA (Byr, Kimi, Mistral) à partir des 3 rapports fournis, avec tableau comparatif, points de convergence, résolution de la divergence d'orientation, conclusion synthétique défendable (« le 42 a initié au droit du mur mitoyen du RDC, le 44 a été entraîné ») et pistes de consolidation.
- `sources/` — les 3 PDF de conclusions d'IA analysées (Byr 13 p., Kimi 10 p., Mistral 17 p.).

## Avis + synthèse globale (documents Gemini & rapport Besson–Fourgnaud)
- `avis_synthese_globale_IA_42_44.docx` — avis critique sur les 4 synthèses fournies (analyse Gemini, synthèses 3 et 4 IA, audit Besson–Fourgnaud), leurs faiblesses (2 clichés fixes dont 1 composite, recalage 65–68 % vs 75,5 %, photos annotées de seconde main, aucune modélisation structurelle), et la **synthèse globale** : 4/4 IA convergent → n° 42 initiateur le plus probable au droit du mur mitoyen du RDC, n° 44 entraîné ; thèse « cause exclusive au 44 » (Pièce 36) rejetée.
- `sources/` contient aussi les 4 DOCX fournis (Gemini + synthèses + audit B&F).

## Analyse comparative par tableaux d'arguments + scores globaux
- `tableaux_arguments_42_44_completes.xlsx` — **Tableau A** (23 arguments pour le n° 42) et **Tableau B** (15 arguments pour le n° 44), colonnes : ordre d'importance (100 = max), argument, probabilité %, observations (source/justification/réserves), triés par ordre décroissant + feuille « Comparaison ».
- **Formule du score global** : Score = Σ(ordre_i × proba_i) / Σ(ordre_i) — moyenne des probabilités pondérée par l'ordre (poids = ordre/100).
- **Résultats : n° 42 = 45,9 % vs n° 44 = 43,0 %** (robuste sans l'argument de tête : 46,0 % vs 42,6 %). Scores proches de 50 % car beaucoup d'arguments sont neutres (communs) ; la supériorité du 42 tient à ses arguments propres (devanture commerciale/trumeau, bois dégradés côté 42, mode de ruine, contradictions du scénario 44, pathologies hydriques mai 2021).
- `sources/G5rNusYr-tableaux_arguments_42_44.xlsx` — inventaire d'arguments fourni (brouillon de départ).

## Argumentaire + calculs + courbes + conclusions (docx)
- `argumentaire_calculs_conclusions_42_44.docx` — argumentaire 42 vs 44, **méthodologie expliquée** (score = Σ(ordre×proba)/Σ(ordre), poids = ordre/100 ; robustesse sans l'argument de tête ; sensibilité), **5 courbes** (probas par argument, nuage ordre×proba, Pareto des contributions, scores globaux, sensibilité), et **conclusions sur la valeur des arguments** (A2/A4/A5/A7 discriminants pour le 42 ; A1/B1, A8/B4, A11/B5 neutres ; A19/A20/B6/B9/B12 faibles ou réfutés). Résultat : **42 = 45,9 % vs 44 = 43,0 %**, robuste (46,0 vs 42,6 sans le top-1), mais conditionné à A2+A4+A5+A7 (sans eux : 42,5 % < 43,0 %).
- `charts/` — les 5 courbes en PNG.
