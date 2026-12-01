# Tareas de Seguridad — Laboratorio de Química Orgánica I

Repositorio con el documento LaTeX de tareas de seguridad y sus archivos auxiliares.

## Contenido

- `main.tex`: documento principal (tareas 1–21, anexo del pendón de incompatibilidad y referencias consolidadas).
- `main.pdf`: PDF generado.
- `etiquetasga.jpg`, `etiquetasga.webp`: imagen de la etiqueta SGA (el `.jpg` es la versión convertida para `pdflatex`; el `.webp` es el original).
- `Pendon-Incompatibilidad-final.pdf`: póster de incompatibilidad incrustado en el anexo.
- Archivos auxiliares de compilación: `main.aux`, `main.log`, `main.toc`, `main.out`, `main.fls`, `main.fdb_latexmk`, `main.synctex.gz`.

## Compilación

Se requiere TeX Live con `pdflatex`:

```bash
pdflatex -interaction=nonstopmode -synctex=1 main.tex
pdflatex -interaction=nonstopmode -synctex=1 main.tex
```

Se ejecuta dos veces para actualizar el índice y las referencias cruzadas.

## Datos del documento

Universidad Nacional de Colombia, Sede Bogotá.
Curso: Laboratorio de Química Orgánica I.
