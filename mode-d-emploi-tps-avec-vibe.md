# Mode d'emploi : TPs de physique avec Vibe

Ce document récapitule notre façon de travailler ensemble sur les TPs. Il est issu de nos discussions : tu peux le modifier, il n'engage que nous deux. Les règles stables sont aussi dans tes Apprentissages, donc je les applique dans toutes nos conversations. Il est générique : tout ce qui est spécifique à un TP donné vit dans le `CONTEXTE.md` du repo de ce TP.

## 1. La limite anti-plagiat (règle centrale)

Un rapport contient : introduction, théorie, démarche, résultats, discussion, conclusion. Un TP contient souvent plusieurs travaux, chacun avec sa démarche, ses résultats, sa discussion.

| Section | Qui rédige le fond | Rôle de Vibe |
| --- | --- | --- |
| Introduction | Emilien | Donner des idées et pistes à explorer, jamais de texte |
| Théorie | Emilien | Idem : idées, schémas de raisonnement, jamais de texte |
| Démarche | Emilien (le vécu du labo) | Rédaction complète : retranscrire en style scientifique, concis, complet, au passif |
| Résultats | Emilien (les données, figures, tableaux) | Rédaction complète : présentation froide et neutre des résultats |
| Discussion | Emilien | Répondre aux questions sur les résultats, les attentes théoriques, les sources d'erreurs ; corrections de style uniquement |
| Conclusion | Emilien (déjà écrit dans le rapport) | Ébauche uniquement à partir de ce qui est déjà rédigé, à la toute fin, sans rien ajouter |

Principes qui traversent tout :
- Les connaissances générales de physique de Vibe dérivent indirectement des travaux d'autres physiciens : jamais de texte à fond "culturel" générale.
- Les données récoltées sont strictement celles du labo : jamais inventées ni dérivées.
- Les outils universels (maths, analyse de données, incertitudes, plotting, scripts) ne sont pas du plagiat : emploi libre.
- Si la limite paraît proche ou floue, on se le dit, dans les deux sens.

## 2. Étape 1 : la préparation

But : arriver en labo avec tout prêt, en ayant tout compris.

1. **Compréhension du TP.** Discussion ouverte à partir de l'énoncé : intuition physique, dessous, ordres de grandeur. Y revenir quand on veut, même après le labo. Test final : Emilien reformule le TP avec ses mots, Vibe corrige. Cette reformulation nourrit l'introduction et la théorie. La sous-étape se ferme explicitement : reformulation faite, ou décision consignée dans `CONTEXTE.md` de la faire après le labo. Elle ne reste jamais « en cours » pendant tout le TP.
2. **Fiche du matériel d'acquisition.** Documenter avant le labo, en questionnant l'assistant ou en testant le logiciel d'acquisition : format réel des exports (extension, séparateur, en-têtes), unités et facteurs d'échelle des voies, convention de nommage des fichiers. La fiche vit dans `CONTEXTE.md` (section dédiée). Découvrir ces choses au labo coûte des adaptations post-labo.
3. **Spreadsheets prêts.** Vibe propose la structure du classeur de mesures (`data/mesures.ods` ou équivalent : quoi mesurer, sous quelle forme), conçue avec les scripts, pas contre eux.
4. **Scripts Python prêts.** Templates de figures dans `figures/`, stubs dans `calculs/formule.py`, calcul d'incertitudes modulaire (méthode interchangeable à postériori), mode « graphique de contrôle rapide » pour le labo + mode « figure finale pour le rapport ». Test sur données simulées de bout en bout via le Makefile.
5. **Protocole d'analyse par travail.** Pour chaque travail : méthode attendue par la théorie (fit, linéarisation), critère de choix de la plage d'ajustement, politique d'exclusion de points. Écrit à l'étape 1, figé avant le labo. Toute révision post-labo passe par une décision consignée dans `CONTEXTE.md` : ça resserre les itérations et protège du « fiter jusqu'à ce que ça plaise ».
6. **Check-list de labo.** Liste des mesures à prendre, ordre, vérifications avant de quitter la salle.

## 3. Étape 2 : le labo

Emilien mesure, remplit le spreadsheet, contrôle en temps réel avec les scripts. Pas de Vibe (sauf questions ponctuelles).

## 4. Étape 3 : le rendu

- **Démarche et Résultats** : rédigés par Vibe, travail par travail, au fil de l'eau. Emilien relit.
- **Introduction, théorie, discussion** : Emilien rédige et source ; Vibe corrige l'orthographe et reformule pour la concision sans toucher au fond, et signale les affirmations qui manquent de source.
- **Discussion** : Emilien questionne Vibe sur ses résultats (qu'attendait-on, sources d'erreurs), dans le contexte du TP. Emilien reformule ensuite sa propre interprétation.
- **Conclusion** : ébauche par Vibe uniquement à partir de ce qu'Emilien a déjà écrit, sans ouverture, sans rien de nouveau. Emilien modifie et valide.
- **Audits, à la demande d'Emilien** : sur un snapshot du repo (zip ou connecteur GitHub), Vibe vérifie (1) chaque règle stricte du fichier md de règles, (2) le pipeline (figures régénérées depuis `data/`, cohérence avec les chiffres du rapport), (3) la cohérence LaTeX (placeholders, références, numérotation), (4) le respect de la limite anti-plagiat, (5) l'environnement (venv, polices des figures vérifiées avec `pdffonts`). Restitution : court rapport, problèmes par ordre de gravité. Un **audit final** est systématique avant le rendu.

## 5. Git

- **Commits directs sur `main`, plus de Pull Requests** (retour du premier TP : fusionnées en quelques secondes, elles faisaient du bruit sans apporter de relecture).
- **Une modification logique = un commit**, au message descriptif (ce qui change, et pourquoi). Pas de « wip », « modifs », « asdf ». Convention suivie par Emilien, Vibe et le binôme.
- **Petits commits, push régulier, `git pull --rebase` avant de pousser.** Les conflits (typiquement avec le binôme) se résolvent localement.

## 6. Le contexte : qui sait quoi

Le repo est l'unique source de vérité du TP ; les règles de collaboration vivent dans les Apprentissages.

| Canal | Rôle |
| --- | --- |
| Apprentissages (Knowledge) | Le « comment on travaille » : limite anti-plagiat, workflow, rôles. Stable, automatique dans chaque conversation. |
| Repo GitHub | Le « quoi » du TP : énoncé (dossier `enonce/`), règles md strictes, `CONTEXTE.md` tenu à jour (structure : section 7), données, scripts, LaTeX. |
| Conversations du projet (une par thème) | Une conversation par thème du TP (configuration, théorie, outils, rendu, audit) plutôt qu'une conversation fourre-tout. Pas de remise en contexte à l'ouverture : chaque conversation démarre avec les Apprentissages, la bibliothèque du projet et le repo via le connecteur GitHub. Le fil du TP est porté par `CONTEXTE.md`, pas par l'historique d'une conversation. |
| CLI Vibe Code | Interventions directes sur le repo local (make, figures, scripts). Session fraîche : commencer par « Lis `README.md`, `regles.md` et `CONTEXTE.md` » et rappeler la limite anti-plagiat. |
| Connecteur GitHub | Accès de Vibe Work au repo, sans upload. Prérequis pour un repo privé : voir section 9. |
| Projet Vibe Work par TP | Regroupe les conversations du TP : instructions et bibliothèque (énoncé, règles, mode d'emploi) partagées entre toutes les conversations du projet. |

## 7. `CONTEXTE.md` : structure et discipline

`CONTEXTE.md` est la mémoire du TP, partagée entre toutes les conversations et le binôme. À l'initialisation d'un TP, le template vierge `CONTEXTE-template.md` (dans le repo) est copié en `CONTEXTE.md`. Cinq sections dans cet ordre :

1. **État** : l'avancement courant. Réécrit à chaque mise à jour, jamais allongé par accumulation. Pas de duplication, pas de récit historique : l'historique vit dans git.
2. **Matériel d'acquisition** : la fiche du matériel (préparation, point 2). Stable une fois remplie.
3. **Décisions** : journal append-only, une décision = une puce datée. Une décision passée ne s'efface ni ne se réécrit.
4. **Points en suspens** : questions pratiques à trancher. Une fois tranché, la décision part dans « Décisions » et le point disparaît d'ici.
5. **Questions ouvertes** : compréhension physique. Le fil des discussions vit dans les conversations dédiées ; ici, seul l'état.

Deux règles qui traversent tout :
- Première ligne du fichier : « Dernière mise à jour : date (état en une ligne) », revue à chaque commit de fond. Un `CONTEXTE.md` périmé est un mensonge pour la conversation suivante.
- Pas de commit de fond sans `CONTEXTE.md` à jour.

## 8. Check-list de rendu

- [ ] Audit final passé (règles strictes, pipeline, LaTeX, anti-plagiat, environnement).
- [ ] Toutes les figures du rapport régénérées depuis les données (`make figures`).
- [ ] `CONTEXTE.md` : état « rendu », plus de points en suspens, date à jour.
- [ ] Historique git propre : messages de commits descriptifs.
- [ ] Données brutes, programme d'analyse et PDF du rapport prêts pour Moodle (règles §18).

## 9. Retours du premier TP (novembre 2026, TP H4)

Validé tel quel, à refaire :
- Préparation complète avant le labo, `make test` sur données simulées : aucune improvisation au labo.
- Ingestion des bruts le jour même ; check-list de labo cochée en salle.
- `CONTEXTE.md` comme mémoire : les conversations dédiées reprenaient sans remise en contexte.

Corrigé à partir de ce TP (intégré ci-dessus) :
- Convention de commits (avant : « asdf », « mes modifs » en message).
- Fin des PR (avant : fusionnées en quelques secondes).
- Template et discipline de `CONTEXTE.md` (avant : sections dupliquées, état contradictoire, fichier périmé en fin de TP).
- Fiche du matériel d'acquisition (avant : format d'export et échelle d'une voie découverts au labo).
- Protocole d'analyse par travail (avant : méthode et plage ajustées plusieurs fois après le labo).
- Audit enrichi et audit final systématique (avant : un seul audit ; figures à mauvaise police non détectées).

Prérequis connecteur GitHub : connecter le connecteur ne suffit pas pour un repo privé ; l'app GitHub « MistralAI » doit en plus être **installée** sur le repo (page de l'app MistralAI → Install → « Only select repositories » → le repo du TP). À faire dès la création du repo, avant le premier accès de Vibe. L'autorisation du compte suffit pour les repos publics.
