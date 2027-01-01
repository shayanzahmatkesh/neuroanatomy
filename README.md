# Neuroanatomy

A bilingual (Persian/English) study portal for the nervous system from its development and histology through the spinal cord, brainstem, cerebellum, diencephalon, telencephalon, and brain commissures. It follows the lectures of **Dr. Behpour Yousefi**, Department of Anatomical Sciences, School of Medicine, Semnan University of Medical Sciences (SEMUMS).

**Live site:** https://shayanzahmatkesh.github.io/neuroanatomy/

**Offline copy:** download the repository as a ZIP from GitHub (Code → Download ZIP), unzip it, and open `index.html` — or serve the folder locally (below). Flashcards, games, and the PDFs work without a connection; YouTube videos need one.

## What's inside

1. Introduction and Development of the Nervous System
2. Neural Histology and the Synapse
3. The Spinal Cord and Its Tracts
4. Medulla Oblongata and Pons
5. The Cerebellum
6. The Midbrain
7. Diencephalon
8. Telencephalon and Cerebral Cortex
9. Brain Commissures

Across the 9 modules: **96 sections, 451 captioned figures, and 448 questions** with descriptive answer keys, an exam-eve summary at the end of every module, 20 curated YouTube videos, spaced-repetition flashcards (SM-2) built from every question and summary, a small games room, and an interactive mindmap.

## Print editions

In `exports/`:

- `neuroanatomy_complete_guide_fa.pdf` — the full Persian guide with questions and answer keys
- `neuroanatomy_handout_fa.pdf` — lessons and summaries only
- `neuroanatomy_questions_fa.pdf` — question bank with answer keys
- `neuroanatomy-ch01.pdf` … `neuroanatomy-ch09.pdf` — one PDF per module, with its questions

The PDFs are typeset with the SEMUMS design studio: A4, clickable table of contents and bookmarks, studio cover, session covers, header, and footer.

## Running it locally

```bash
git clone https://github.com/shayanzahmatkesh/neuroanatomy.git
cd neuroanatomy
python -m http.server 8000
```

Then open `http://localhost:8000`. It is plain HTML, CSS, and JavaScript — no build step.

## Credits

- **Instructor:** Dr. Behpour Yousefi
- **Authors:** Shayan Zahmatkesh, Amirali Arab Ahmadi, Avesta Namvar, AmirAbbas Soheili, Rasoul Hemayati, Mahsa Amini, and Zahra Kamizi
- **Course notes channel:** [@semums_med59jozve](https://t.me/semums_med59jozve)

For educational use. Please credit the authors and instructor if you reuse any part of it.
