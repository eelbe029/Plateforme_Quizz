# Révision interactive — plusieurs cours

Ouvrir `index.html` dans un navigateur récent. Le site fonctionne localement, sans installation ni dépendance externe. L'accueil liste les cours; chaque cours a ses chapitres (ou quiz), ses réglages de séance et son historique.

## Cours

| Dossier | Cours | Contenu | Langues |
| --- | --- | --- | --- |
| `courses/csi4506/` | CSI 4506 — Introduction à l'intelligence artificielle | Huit chapitres reliés à `Slides_PDF/01.pdf` à `08.pdf`; 15 V/F et 10 QCM par banque. Questions d'entraînement générées à partir des supports, pas des questions officielles. | Français, anglais |
| `courses/ceg4799/` | CEG 4799 / CSI 4539 — Conception de systèmes informatiques sécuritaires | Quiz 1, 2, 3, 4, 6, 7 et 8 et partie I des deux examens de préparation (300 QCM), avec l'aide-mémoire de l'examen dans chaque quiz. | Français |

### CSI 4506

- Une séance standard tire 15 V/F et 10 QCM et dure au maximum 60 minutes, conformément aux indications du Quiz 1 dans `Slides_PDF/FAQ.pdf`.
- Les questions françaises vivent dans `courses/csi4506/question-bank.js`; leurs traductions anglaises sont alignées par identifiant dans `courses/csi4506/question-bank-en.js`.
- V/F : `[énoncé, réponseBooléenne, indice, explication, concept, difficulté, pagePDF]`.
- QCM : `[question, indexCorrect0à3, choixABCD, indice, explicationsParChoix, concept, difficulté, pagePDF]`.
- Conserve au moins 15 questions V/F et 10 QCM dans chaque banque pour remplir une session standard. Dès qu'une catégorie dépasse le quota, l'application tire aléatoirement les questions de cette catégorie.

### CEG 4799 / CSI 4539

- Sources : corrigés `Quiz1-Sol.pdf` à `Quiz6-Sol.pdf`, `Quiz07_C07_Securite_Reseau_Solution.pdf` et `Quiz08_C08_Securite_Web_Solution.pdf`, énoncés de `Quiz4.pdf`, `Exam_Pratique.pdf` et `CEG4799_CSI4539-26F-ExamenPreparation.pdf` (avec son corrigé `-Solutions.pdf`).
- Une séance reprend toutes les questions du quiz choisi (60 minutes au maximum).
- Les questions, les choix et les explications reprennent le texte des sources. Les corrigés ne donnent ni indice ni niveau de difficulté; le concept correspond au sujet ou à la section du quiz et la source renvoie au quiz et à la diapositive ou au chapitre.
- Quiz 1 : l'explication combine la « solution détaillée » et le paragraphe sur les autres options. Quiz 6 : seule la bonne réponse a une justification.
- Quiz 4 : énoncés et choix tirés de `Quiz4.pdf`, explications par choix tirées du corrigé `Quiz4-Sol.pdf`. `TUT04-FR.pptx` contient les mêmes 30 questions; il n'est donc pas ajouté séparément.
- Quiz 5 (retour à la libc) : c'est un travail pratique dans la VM SEED (capture d'écran et courte réflexion à remettre), sans question fermée; il n'est pas repris.
- Quiz 7 : chaque choix porte son explication — la solution détaillée sous la bonne réponse, la ligne « Pourquoi pas les autres » sous les autres. La source renvoie à la diapositive du chapitre C07.
- Quiz 8 : seule la bonne réponse a une justification. Ses 25 figures s'affichent sous l'énoncé : 14 sont identiques, au pixel près, à celles de l'examen du 7 décembre et réutilisent les mêmes fichiers; les 11 autres sont `courses/ceg4799/figures/quiz8-qNN.png`.
- Examen de préparation : les 50 QCM de la partie I, avec le corrigé détaillé d'une ligne par question. Les questions de développement (partie II) ne sont pas reprises : l'application ne corrige que des QCM et des vrai/faux.
- Examen de préparation du 7 décembre (chapitre `examen2`) : les 60 QCM de la partie I. Les 12 figures (tableaux, diagrammes) sont dans `courses/ceg4799/figures/` et s'affichent sous l'énoncé. Le corrigé ne donne que la lettre de la bonne réponse : les explications d'une ligne ont été rédigées à partir de l'aide-mémoire et des notions du cours. La partie II n'est pas reprise.
- Aide-mémoire : l'aide-mémoire et l'annexe fournis avec l'examen du 7 décembre, tels quels et sans ajout, sont dans le `cheatSheet` du cours. Pendant une séance de n'importe quel quiz du cours, le bouton « Aide-mémoire » ouvre un panneau latéral sans quitter la question (Échap le ferme).
- Période : chaque quiz porte un badge. « Avant la mi-session » (quiz 1, 2, 3, 4, 6 et le premier examen de préparation) marque les quiz ajoutés le 20 octobre 2026. « Après la mi-session », en doré (quiz 7, 8 et l'examen du 7 décembre), marque ceux ajoutés le 13 décembre 2026. La légende au-dessus de la liste des quiz rappelle ces dates.
- Pas encore de traduction anglaise : en mode anglais, l'interface est traduite et les questions restent en français.

## Ajouter un cours

1. Créer `courses/<code>/question-bank.js` qui enregistre le cours dans `window.COURSES["<code>"]` :

   ```js
   window.COURSES = window.COURSES || {};
   window.COURSES.moncours = {
     code: "ABC 1234",
     title: {fr: "Titre du cours", en: "Course title"},   // en facultatif
     term: {fr: "Automne 2026"},
     unit: {fr: ["chapitre", "chapitres"], en: ["chapter", "chapters"]},
     intro: {fr: "Description affichée sur la page du cours."},
     timerNote: {fr: "Simulation chronométrée : 60 minutes."},
     session: {tf: 15, mc: 10, minutes: 60},              // null = toutes les questions de ce type
     chapters: {
       chapitre1: {title: "Titre", label: "Chapitre 1", questions: [
         {id: "abc_ch1_q01", question: "…", code: "extrait facultatif",
          options: [{text: "…", explanation: "facultatif"}, …], answer: 0,
          explanation: "…", concept: "…", source: "…"},
         {id: "abc_ch1_tf01", type: "true_false", question: "…", answer: true, explanation: "…", concept: "…", source: "…"}
       ]}
     }
   };
   ```

   `hint` et `difficulty` sont facultatifs; sans eux, le bouton d'indice et l'étiquette de niveau sont masqués.
   Une question peut aussi porter une figure : `figure: {src: "courses/<code>/figures/q01.png", alt: "description"}`.
   Un chapitre peut porter un aide-mémoire, accessible depuis chaque question : `cheatSheet: {title, note, sections: [{title, items: ["…"]}, {title, table: {headers: ["…"], rows: [["…", "…"]]}}]}`. Placé au niveau du cours (à côté de `chapters`), le même `cheatSheet` est offert dans chaque chapitre qui n'a pas le sien.
   Pour afficher un badge de période, déclarer au niveau du cours `periods: {cle: {label: {fr, en}, note: {fr, en}, highlight: true}}` (`note` et `highlight` facultatifs), puis donner `period: "cle"` aux chapitres concernés.
2. Ajouter la balise `<script defer src="courses/<code>/question-bank.js">` dans `index.html`, avant `app.js`.
3. Pour une traduction anglaise, définir `window.COURSES.<code>.translations` (indexé par identifiant de question) et `titleEn` sur chaque chapitre, comme dans `courses/csi4506/question-bank-en.js`.

L'interface est dans `app.js` et l'apparence dans `styles.css`.

## Données et export

Les tentatives terminées sont gardées dans le `localStorage` de ce navigateur, avec le cours concerné; l'historique enregistré avant l'ajout des cours est rattaché à CSI 4506. Les exports incluent les choix, la réponse, l'indice, la difficulté, le concept, le corrigé et la source; l'export des erreurs inclut aussi les questions passées. Aucune donnée n'est envoyée à un service externe.
