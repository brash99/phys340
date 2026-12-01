# PHYS 340 / ENGR 210 — Spring 2027 lecture notes

New shared lecture notes for the 14-week cross-listed course. The previous PHYS 340 materials are preserved under `Archive/`.

## Unit 1 — Mathematical and computational foundations

1. From a physical question to a mathematical model
2. Functions, angles, and rates of change
3. Using Python to explore a mathematical model — [Jupyter notebook companion](../../JupyterNotebooks/Unit01_Foundations/Lecture03_Python_Mathematical_Models.ipynb)

## Unit 2 — Vector algebra

4. Vectors, components, and addition — [Jupyter notebook companion](../../JupyterNotebooks/Unit02_Vectors/Lecture04_Vectors_Components_Addition.ipynb)
5. The dot product, projections, and work — [Jupyter notebook companion](../../JupyterNotebooks/Unit02_Vectors/Lecture05_Dot_Product_Projection_Work.ipynb)
6. Vectors in three dimensions and equilibrium — [Jupyter notebook companion](../../JupyterNotebooks/Unit02_Vectors/Lecture06_Vectors_3D_Equilibrium.ipynb)

Each lecture uses the shared `preamble.tex`. The `_body.tex` files are the source of the lesson content. The individual wrappers compile from their unit directory (for example, `latexmk -pdf lecture01.tex` from `Unit01_Foundations/`). From this directory, `latexmk -pdf course_notes.tex` builds the combined notes. The master currently contains Units 1 and 2; additional units can be appended as they are developed.

Lecture notes are intended for 50-minute meetings, with formative practice and Python examples. Use a Jupyter environment with NumPy and Matplotlib for the computational exercises. Students should read, calculate, run, and interpret rather than simply copy the outputs.
