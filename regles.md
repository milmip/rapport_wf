# Règles de rédaction des rapports de TP

Checklist de correction et de rédaction. Toute case non cochée correspond à une erreur évitable qui peut coûter des points. Les règles s'appliquent aux rapports rédigés en français comme en anglais.

---

## Concision

Être concis et complet est non-trivial. Pour maximiser la justesse de la rédaction, voici quelques principes :

- **Se poser constamment la question : est-ce que ce que j'écris est utile ?**
  - Si ce qui est expliqué est déjà mentionné plus haut, pas besoin de le redire.
  - Le lecteur n'a pas besoin de tous les détails : il faut arbitrer de manière subjective. En cas de doute trop fort, **demander avant de rédiger**.
- Le but est de ne pas tomber dans la **verbosité des LLM**.
- **Principe clé** : faire une première rédaction, puis **relire** avec ces règles en tête.

---

## 1. Mise en page et longueur

- [ ] Le texte principal ne dépasse pas **6 pages** (hors annexes).
- [ ] Taille de police respectée : **pas moins de 12 pt**, pas d'espacement entre lignes réduit pour gagner de la place.
- [ ] Le **template Moodle** est respecté (marges, taille de police, mise en page).
- [ ] **Pas de table des matières** (inutile pour un rapport court).
- [ ] Pas de sous-sections trop profondes : la numérotation à **trois chiffres (type 2.2.3) est proscrite**.

## 2. Introduction

- [ ] La **motivation** du sujet est donnée (lien avec un projet ou une application).
- [ ] Le lien avec l'expérience / les mesures est clair.
- [ ] Les **buts précis** de l'expérience sont énoncés.
- [ ] Au moins **une référence externe** est citée (ni la notice, ni Wikipédia comme source scientifique).
- [ ] Si des sources ont été trouvées via une IA (ChatGPT ou équivalent), vérifier qu'elles **existent réellement** et sont pertinentes.

## 3. Théorie

- [ ] **Pas de copier-coller de la notice** : l'expérience est présentée pour quelqu'un qui voudrait la reproduire.
- [ ] Seules les équations **importantes et nécessaires** pour la suite du rapport figurent dans cette section.
- [ ] Toutes les équations utilisées pour l'analyse des données sont présentes.
- [ ] Les **sources sont citées** (notice si équations ou schémas repris de la notice).

## 4. Démarche expérimentale

- [ ] **Pas de liste du matériel.**
- [ ] La démarche expérimentale est une **partie séparée des résultats**.
- [ ] Les **conditions expérimentales** sont précisées : les **valeurs de réglage** qui paramètrent l'expérience (températures, tensions, distances, pressions…) sont quantifiées, car elles sont utilisées pour le calcul du résultat final.
- [ ] **Aucun résultat de mesure** ne figure dans la démarche : les valeurs numériques issues de l'expérience vont uniquement dans la section Résultats.
- [ ] Les grandeurs utilisées pour l'obtention des résultats sont introduites.
- [ ] Les schémas repris (de la notice ou de collègues) sont **crédités** à leur auteur.
- [ ] Le lecteur a **une idée de ce qui a été fait**, pas les moindres détails : pas de boutons pressés pas à pas.

## 5. Équations

- [ ] Chaque formule est **énoncée clairement** et **numérotée** (pour pouvoir y référer ensuite).
- [ ] **Tous les termes d'une équation sont introduits quelque part** dans le rapport : aucun symbole orphelin. La **signification de chaque symbole** est expliquée après l'équation (« où *I* est le courant et *R* la résistance électrique »), ou référencée si déjà défini plus haut ; les constantes et indices comptent aussi.
- [ ] Une équation n'est **pas citée par son numéro avant d'être présentée** (contrairement aux figures).
- [ ] Les **unités SI ne sont pas spécifiées** dans les équations (elles sont implicites). Seules les unités non SI (mbar, Torr…) peuvent éventuellement l'être.
- [ ] **Pas d'unités dans les équations sans valeurs numériques.**
- [ ] Les **grandeurs physiques sont en italique**, les unités en police droite.

## 6. Résultats

- [ ] La section est **purement descriptive et objective** : pas d'interprétation (l'interprétation va en discussion). Décrire un comportement (« on voit une augmentation ») est accepté.
- [ ] **Chaque figure et chaque tableau est introduite par une phrase descriptive**, la figure/tableau placée plus bas que sa phrase d'introduction.
- [ ] Il n'y a **pas de figures ou tableaux sans texte** qui les présentent.
- [ ] Un **externe peut reproduire toutes les mesures** avec les conditions d'obtention données.

## 7. Valeurs et unités

- [ ] **Tout nombre accompagné d'une unité est écrit avec `\qty{valeur}{unité}`** (siunitx). C'est la seule façon de noter un nombre dans le rapport : jamais d'unité tapée en dur à côté d'un nombre.
- [ ] L'unité suit la valeur avec une **espace insécable**, en **police droite, sans crochets ni parenthèses** : `P = 101325 Pa` (et non `P = 101325 [Pa]`).
- [ ] Dans un tableau ou sur un axe, l'unité peut figurer après le symbole : `P [Pa]`, `P (Pa)` ou `P/Pa`.
- [ ] **Pas de crochets vides** pour les grandeurs sans unité (ex. indice de réfraction).
- [ ] **Espace insécable entre valeur et unité** : `950~Pa` ou `\qty{950}{\pascal}` ; jamais « 950 Pa » coupé sur deux lignes.

## 8. Notation scientifique

- [ ] La notation scientifique ou les **préfixes SI** (nano, micro, milli, kilo, mega…) sont utilisés pour les valeurs très grandes ou très petites : `0.0000123 m` = `1.23·10⁻⁵ m` = `12.3 μm`.
- [ ] La notation scientifique n'est **pas forcée quand elle n'allonge pas** : `62 ± 3` est plus clair que `(0.62 ± 0.03)·10²`.
- [ ] Pour comparer des valeurs, le **même exposant ou préfixe** est utilisé.
- [ ] **Séparateur décimal : virgule** dans le rapport LaTeX et dans les figures (siunitx `locale = FR`, ticks formatés en virgule). Le point `.` est réservé aux fichiers de données et au code Python. Ne jamais mélanger dans un même document.

## 9. Figures et tableaux

- [ ] Figures et tableaux sont **numérotés, chacun dans l'ordre d'apparition** dans le texte (Fig. 1, 2, 3… ; Tableau 1, 2, 3…).
- [ ] Pas de mention spatiale du type **« figure suivante », « figure ci-dessous/ci-dessus », « les résultats sont présentés ici »** : la mise en page peut changer à la publication. Référencer par numéro (« sur la figure 3, … »).
- [ ] Chaque axe porte **grandeurs et unités** (étiquettes).
- [ ] **Axe x : grandeur indépendante** ; **axe y : grandeur dépendante**.
- [ ] **Pas de cumul symbole + description** : choisir entre « température T » ou « température [K] », pas les deux.
- [ ] Les axes sont choisis pour **centrer les données** (pas de grande zone vide), pas pour caser une légende ou une équation. Un axe ne doit pas nécessairement commencer à une valeur arrondie.
- [ ] Taille de police des figures/tableaux : **minimum 9 pt à l'échelle imprimée**, idéalement identique pour tous les graphiques, pas de police gigantesque non plus.
- [ ] **Police Latin Modern obligatoire** pour les figures, identique à celle du document. Vérifier avec `pdffonts` qu'aucune police de substitution (DejaVu, etc.) ne s'est glissée.
- [ ] Les graphiques sont **lisibles et nets** à l'impression (pas flous). Figures **vectorielles** (PDF, TikZ/pgfplots), jamais de captures d'écran.
- [ ] Les **symboles sont distinguables en noir et blanc** (formes différentes par courbe, pas seulement des couleurs ; éviter vert clair et jaune).
- [ ] Plusieurs courbes sont **regroupées sur la même figure** (comparaison, économie de place) avec une légende dans la figure.
- [ ] **Pas de lignes entre les points** (ou pire, à la place des points) : les mesures sont discrètes. Une ligne n'est admise que comme ajustement (fit) ou guide pour l'œil ; dans ce cas, le préciser dans la légende.
- [ ] Les **incertitudes (barres d'erreur)** sont présentées quand c'est pertinent.
- [ ] Tout point **exclu de l'analyse** est justifié (on ne retire pas les résultats qui déplaisent) et signalé (ex. autre couleur).
- [ ] Largeurs **cohérentes** : figures de même importance à largeurs comparables (`width=\linewidth`).
- [ ] Style de tableaux **homogène** : traits horizontaux (package booktabs), pas de grille complète de traits verticaux.
- [ ] Position des légendes **cohérente** : au-dessus pour les tableaux, en dessous pour les figures.

## 10. Légendes sous les figures (captions)

- [ ] **Pas de titre de graphique** dans un rapport : l'information va dans la légende sous la figure.
- [ ] La légende est **courte, descriptive et assez autonome** : elle nomme les grandeurs physiques et, idéalement, les conditions de mesure.
- [ ] Pas de légende se limitant à « y en fonction de x » (c'est visible sur les axes).
- [ ] **Pas de répétition** : si deux figures ont presque le même texte, les regrouper en **figure a) et b)** avec une seule légende ; la description de a) et b) vient **après le numéro de figure** (« Figure 3 : a) température croissante, b) température décroissante »).
- [ ] Pas de discussion dans la légende (« selon la théorie on devrait avoir une droite » va en discussion, pas sous la figure).
- [ ] Pour les figures avec ajustement : préciser dans la légende que les lignes en tirets sont des fits, et donner la fonction et les paramètres (voir §11).

## 11. Régressions / fits

- [ ] La fonction de fit utilisée est **celle prédite par la théorie** (linéaire, exponentielle, sinusoïdale…), même si une autre semble meilleure.
- [ ] **Tous les paramètres de la régression sont donnés** : pour une régression linéaire $y = p\,x + o$, on donne la pente $p$ **et** l'ordonnée à l'origine $o$, chacune avec son incertitude. Pas seulement la pente.
- [ ] La fonction et les paramètres obtenus figurent sur la figure ou dans la légende sous la figure.
- [ ] Si possible, **linéariser** et privilégier les régressions linéaires (qualité du fit plus facile à juger visuellement).
- [ ] **Pas d'axes compliqués** pour obtenir directement la valeur finale par un seul fit : présenter la grandeur variée sur un axe et le paramètre de pente calculé ensuite.

## 12. Incertitudes

- [ ] **Chaque résultat est donné avec son incertitude.**
- [ ] L'incertitude est arrondie à **un chiffre significatif** (deux si le premier chiffre significatif est un 1) : `0.4 ± 0.31` est faux, `0.4 ± 0.3` est juste.
- [ ] Le résultat est arrondi au **même nombre de décimales** que l'incertitude (la valeur est adaptée à l'erreur) : `P = (950 ± 120) Pa`, `T = (291.4 ± 0.6) °C` ; `0.42 ± 0.3` est faux, `0.4 ± 0.3` est juste.
- [ ] La **même puissance de 10** est gardée pour le résultat et l'incertitude : `V = (5.04 ± 0.08)·10⁻³ m³`.
- [ ] Le **calcul d'incertitude figure dans l'annexe** (exigence propre aux rapports de TP, pas aux articles).

## 13. Discussion / analyse

- [ ] La discussion **interprète les résultats** décrits : c'est là que l'analyse et le sens sont donnés.
- [ ] Les observations sont **confrontées aux prédictions théoriques** (citer les équations par numéro), avec jugement de la qualité des résultats.
- [ ] Comparaison avec les **valeurs de référence** de la littérature quand elles existent.
- [ ] Des **propositions d'amélioration** de l'expérience sont faites.
- [ ] Le ton reste **positif** : même des résultats peu convaincants montrent une tendance ou une proportionnalité intéressante, sans cacher les problèmes.
- [ ] Identification de la **source d'erreur la plus probable ou la plus influente** : pas une énumération de tous les problèmes potentiels.

## 14. Conclusion

- [ ] La conclusion est **scientifique** (pas « j'ai beaucoup appris, ça m'a plu »).
- [ ] Les résultats sont **remis dans le contexte de l'introduction** : sont-ils exploitables ?
- [ ] Les **valeurs numériques des résultats principaux** sont rappelées.
- [ ] Une **réponse claire** est donnée sur l'atteinte des objectifs.
- [ ] **Pas de formule « En conclusion, … »** : le titre de section suffit, commencer directement par une phrase de contenu.
- [ ] La conclusion est une **paraphrase de ce qui a déjà été dit** : pas d'ouverture, rien de nouveau.

## 15. Langue

- [ ] Rapport rédigé en **français ou en anglais** (pas de perte de points pour la grammaire), mais **orthographe vérifiée (spell check)** dans les deux cas.
- [ ] **Voix passive** privilégiée (« il a été mesuré », « il a été démontré ») : pas de « nous », « notre (échantillon) », « nos (mesures) », ni « on ».
- [ ] Pas d'expressions vagues « environ », « à peu près », « très petit/grand » : **quantifier** (« à 10 % près »).
- [ ] **Pas de « valeur théorique »** pour les valeurs de référence : dire « valeur de référence », « valeur de la littérature », « valeur tabulée » ou « valeur acceptée ».
- [ ] **Pas de parenthèses superflues** dans la rédaction — elles alourdissent le texte.
- [ ] **Pas de tiret cadrat in « — »** (tiret long, `---` en LaTeX) comme séparateur conceptuel dans la phrase. Ce caractère n'existe pas sur les claviers ; utiliser une virgule, une parenthèse ou deux points à la place.
- [ ] Si le rapport est en anglais, attention aux **faux amis** : « expérience » = *experiment* ; « mesure » = *measurement*.

## 16. Références

- [ ] La liste des références figure **à la fin, après le texte et avant l'annexe**.
- [ ] Les références sont **numérotées dans l'ordre d'apparition** dans le texte (la première citée est [1], pas [5]).
- [ ] Chaque référence est **citée dans le texte** par son numéro [x].
- [ ] Toutes les sources utilisées sont listées : sources externes (introduction), notice (équations, schémas), travaux de collègues (schémas repris).

## 17. Annexes

- [ ] L'annexe ne contient que du **matériel supplémentaire** : figures répétitives, grands tableaux de paramètres, calculs d'incertitude, formules d'analyse de données utilisées.
- [ ] **Toutes les figures d'intérêt figurent dans le corps du rapport**.
- [ ] **Chaque élément d'annexe est mentionné** au bon endroit dans le texte principal (référence explicite à l'annexe).
- [ ] Chaque fois que la question « comment ont-ils obtenu cette valeur ? » se pose, la réponse doit exister en annexe (méthode, formule, calcul d'incertitude) et être référencée à l'endroit où la valeur apparaît.

## 18. Données brutes et programme d'analyse

- [ ] Les **données brutes sont téléchargées sur Moodle**.
- [ ] Le **programme d'analyse** est enregistré et soumis sur Moodle (ou envoyé en PDF au correcteur). Aucun logiciel imposé : Excel, MATLAB, Python, R, Gnuplot, KaleidaGraph, Origin, Igor, SigmaPlot… tous admis.
- [ ] Les figures du rapport sont **reconstruites à partir des données brutes** (pas de capture des images du plotteur/logiciel, généralement inutilisables).
- [ ] Les données exportées via PlotteurXY (« Save Data ») ont bien été récupérées (clé USB conseillée pendant la séance).

## 19. LaTeX : cohérence et compilation

**Principe directeur** : dans un document LaTeX, la cohérence ne vient pas d'ajustements manuels mais d'une source unique de vérité. Tout ce qui est numéroté, référencé ou mis en forme doit être **généré par LaTeX, jamais tapé à la main**. Un rapport LaTeX incohérent se reconnaît à ses « ?? », ses numéros faux, ses doubles espaces et ses grands blancs.

### Références croisées

- [ ] **Aucun numéro tapé à la main** : figures, tableaux, équations et sections sont référencés via `\ref`, `\eqref` ou `\cref` (« sur la figure~\ref{fig:montage} »). Un numéro en dur casse le document dès qu'on insère ou déplace un élément.
- [ ] **Aucun « ?? » ni « [?] » dans le PDF final** : toutes les références et citations sont résolues (compiler deux fois, ou utiliser `latexmk`).
- [ ] Labels **uniques** (pas de « multiply defined labels ») et nommés selon une **convention homogène** : `fig:`, `tab:`, `eq:`, `sec:` + nom explicite (`fig:pression-temps`, pas `fig2b`).
- [ ] Appellations **cohérentes partout** : toujours « figure » ou toujours « Fig. », jamais les deux mélangés dans le rapport.
- [ ] Équations citées avec `\eqref{...}` (parenthèses automatiques), jamais « l'équation (12) » écrit en dur.
- [ ] Citations bibliographiques **uniquement via `\cite{...}`** : pas d'URL brute ni de « [1] » écrit à la main dans le texte (cohérent avec §16).
- [ ] **Espace insécable (`~`) avant chaque référence** : « la figure~3 », « l'équation~5 » ; jamais de renvoi coupé en fin de ligne.

### Espaces et mise en page

- [ ] **Pas de grand blanc dans le document** : si une figure « fuit » loin de son texte, réduire le float ou utiliser `[htbp]` et `\FloatBarrier`, pas `\newpage` pour masquer le problème.
- [ ] **Aucun `\vspace`, `\hspace`, `\\`, `\newline`, `\clearpage` ou `\enlargethispage` pour « réparer » la mise en page** : le layout suit le contenu, jamais l'inverse.
- [ ] Pas de `\\` en fin de paragraphe : le saut de paragraphe est une **ligne vide**.
- [ ] Pas de `[H]` (package float) systématique : figer tous les floats à la main casse la fluidité du texte et crée des blancs ; laisser LaTeX placer.
- [ ] Chaque float apparaît **après sa première mention** dans le texte, et pas après la section où il est discuté.
- [ ] Pas de **ligne veuve ou orpheline** (une ligne de paragraphe seule en haut ou en bas de page) ; reformuler plutôt que tricher avec les pénalités.

### Mathématiques

- [ ] Tout symbole, exposant et nombre mathématique est **en mode math** : jamais « x » ni « 10^-2 » tapés en texte.
- [ ] `\cdot` pour la multiplication, `\pm` pour ±, `\times` pour la notation scientifique ; jamais « x », « * » ni « +/- ».
- [ ] **Vrai signe moins** (`$-1$` en mode math) et non le tiret simple `-` du clavier ; intervalles avec l'en-dash (`5--10` V, pas `5-10`).
- [ ] Fonctions standard **droites** : `\sin`, `\ln`, `\exp`… jamais `sin(x)` en italique math.
- [ ] Mots dans les équations en `\text{...}` ; indices descriptifs droits : `T_{\text{max}}`, pas `T_{max}`.
- [ ] Séparateur décimal **cohérent partout** : virgule, déclarée via siunitx `locale = FR` pour que les unités et tableaux suivent (cohérent avec §8).

### Typographie

- [ ] **Police Latin Modern** pour tout le document (`\usepackage{lmodern}` + `fonts-lmodern` installées).
- [ ] Guillemets français « … » via babel ou `\enquote{}`, pas de `"..."` droits ; apostrophe typographique (').
- [ ] L'espace fine avant « : ; ! ? » est **gérée automatiquement par babel-french** : ne pas la taper à la main (sinon double espace).
- [ ] Un seul jeu de graisses/italiques pour l'emphase ; pas de gras « décoratif » dispersé dans le texte.
- [ ] Encodage et césures corrects : `\usepackage[utf8]{inputenc}`, `\usepackage[T1]{fontenc}`, langue babel **conforme à la langue choisie** pour le rapport.
- [ ] Pas de double espace, pas d'alinéa tapé à la main.

### Compilation finale

- [ ] Le PDF final compile **sans erreur et sans warning significatif** : « undefined references », « multiply defined labels », « overfull/underfull hbox » corrigés, pas ignorés.
- [ ] **Source propre** : pas de packages inutilisés, pas de gros blocs commentés laissés dans la version soumise.
- [ ] Une seule série de compilation (`latexmk` ou 2-3 passes) reproduit le PDF final : rien ne dépend d'un état obscur de la session précédente.
