# PHYS 340 / ENGR 210 — Spring 2027 lecture notes

New shared lecture notes for the 14-week cross-listed course. The existing PHYS 340 materials outside this directory are retained unchanged.

## Unit 1 — Mathematical and computational foundations

1. From a physical question to a mathematical model
2. Functions, angles, and rates of change
3. Using Python to explore a mathematical model — [Jupyter notebook companion](../../JupyterNotebooks/Unit01_Foundations/Lecture03_Python_Mathematical_Models.ipynb)

Each lecture uses the shared `preamble.tex`. The `_body.tex` files are the source of the lesson content. The individual wrappers compile from `Unit01_Foundations/` (for example, `latexmk -pdf lecture01.tex`). From this directory, `latexmk -pdf course_notes.tex` builds the combined notes. The master currently contains Unit 1 only; additional units can be appended as they are developed.

Lecture notes are intended for 50-minute meetings, with formative practice and Python examples. Use a Jupyter environment with NumPy and Matplotlib for the computational exercises. Students should read, calculate, run, and interpret rather than simply copy the outputs.
