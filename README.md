# Common Medical Procedures

An educational reference book covering common medical procedures, clinical interventions, and patient-facing procedure information.

The book is written in LaTeX. The repository contains the source files and assets; build the PDF locally using the instructions below.

The [source-verification matrix](SOURCE_MATRIX.md) records the expected source standard and the current citation-audit status for each active chapter.

## Contents

Each included chapter is designed to explain a procedure in clear clinical language, including relevant indications, preparation, performance, precautions, risks, recovery, results, and follow-up.

The active book focuses on diagnostic and therapeutic procedures. It excludes:

- Major operative surgeries
- Standalone laboratory-test chapters

Some excluded procedure source chapters remain in `chapters/` for archival and future editorial use. The compiled book also includes appendices with laboratory reference material; these are not standalone laboratory-test chapters.

## Repository layout

~~~text
.
├── med_procedures.tex      # Main LaTeX document
├── book_cover.png           # Cover image used by the document
├── chapters/                # Procedure chapters and appendices
├── images/chapters/         # Chapter overview illustrations
├── SOURCE_MATRIX.md         # Source and citation-audit tracking
└── README.md               # Project documentation
~~~

## Building the book

Install a LaTeX distribution such as TeX Live or MiKTeX with `latexmk`, then run from the repository root:

~~~bash
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build med_procedures.tex
~~~

`latexmk` runs LaTeX as many times as needed to update cross-references and the table of contents. The PDF and auxiliary files are written to `build/`. The PDF is a generated build artifact and is not currently tracked in the repository.

## Editorial scope

This is an educational medical reference project, not a clinical practice manual. Procedure selection, preparation, contraindications, medication management, and follow-up can vary according to the patient, clinical setting, local protocols, and current professional guidance.

High-risk clinical statements should be reviewed against current guidance before publication or clinical use. In particular, readers should not independently stop anticoagulants, antiplatelet medicines, or other prescribed treatments based solely on this book.

## Contributions

Contributions should:

1. Preserve the existing LaTeX structure and terminology.
2. Use current, authoritative medical references.
3. Clearly distinguish patient education from clinician-directed decisions.
4. Avoid universal instructions where management depends on patient-specific factors.
5. Keep the active inclusion list consistent with the project scope.

Please run a clean LaTeX build before submitting changes. For example, remove the local build output and rebuild with the command above.

## License

No open-source license has been assigned to this repository. All rights are reserved unless the repository owner specifies otherwise.
