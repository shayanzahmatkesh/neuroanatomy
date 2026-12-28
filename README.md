# Neuroanatomy

A bilingual (Persian/English) study portal for neuroanatomy — anatomy, histology, and embryology of the nervous system — based on the lectures of **Dr. Behpour Yousefi**, Department of Anatomical Sciences, School of Medicine, Semnan University of Medical Sciences (SEMUMS).

**Live site:** https://shayanzahmatkesh.github.io/neuroanatomy/

## Contents

Nine modules, from development to the cerebral commissures:

1. Introduction and development of the nervous system
2. Histology and the synapse
3. Spinal cord and its tracts
4. Medulla and pons
5. Cerebellum
6. Midbrain
7. Diencephalon
8. Telencephalon
9. Cerebral commissures — corpus callosum, anterior and posterior commissures, fornix

| | |
| --- | --- |
| Sections | 96 |
| Figures | 451 unique, cleaned-up diagrams with bilingual titles and captions |
| Questions | 448 with descriptive answer keys (273 basic-science, 175 authored) |
| Flashcards | 495 cards (questions + exam-eve summaries) with SM-2 scheduling |
| Extras | Interactive mindmap (crisp vector-style zoom), lecture videos, quick-review tables for cranial nerves and vascular syndromes, adjustable font size, per-module/section printing |

Flashcard progress is stored in your browser, and the keyboard does most of the work: `Space` flips a card, `1–4` grades it, arrow keys move between cards, `S` bookmarks, `Esc` closes.

## Print editions

In `exports/`:

- `neuroanatomy_complete_guide_fa.pdf` — complete guide with question bank (185 pp.)
- `neuroanatomy_handout_fa.pdf` — lessons only (149 pp.)
- `neuroanatomy_questions_fa.pdf` — questions and answer keys (42 pp.)

Figure references in the PDFs are clickable, so `(Figure …)` takes you straight to the diagram. On the website, every figure is referenced from the lesson text as `(شکل N)` / `(Figure N)`, and each module, section, summary, and question set can be printed separately from its print button.

## Running it locally

```bash
git clone https://github.com/shayanzahmatkesh/neuroanatomy.git
cd neuroanatomy
python -m http.server 8000
```

Open `http://localhost:8000`. No build step, no backend.

## Credits

- **Instructor:** Dr. Behpour Yousefi
- **Authors:** Shayan Zahmatkesh, Amirali Arab Ahmadi, Avesta Namvar, AmirAbbas Soheili, Rasoul Hemayati, Mahsa Amini, Zahra Kamizi
- **Course notes channel:** [@semums_med59jozve](https://t.me/semums_med59jozve)

For educational use. Please credit the authors and instructor if you reuse any part of it.
