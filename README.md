# FORM-IC-01 · Shopify Inbox

Investigación individual de Aplicaciones Distribuidas sobre la arquitectura orientada a eventos de Shopify Inbox.

- `informe.tex` contiene el análisis.
- `referencias.bib` reúne las fuentes para las citas IEEE.
- `capturas/` contiene la evidencia anotada de la fuente principal.
- `sga/entrega_sga.tex` genera la hoja de entrega para el SGA.

## Compilar el informe

Ejecuta desde la raíz del proyecto.

~~~powershell
pdflatex informe.tex
biber informe
pdflatex informe.tex
pdflatex informe.tex
~~~

El archivo `informe.pdf` se genera en la raíz.

## Compilar la hoja de entrega

~~~powershell
pdflatex -output-directory=sga sga/entrega_sga.tex
~~~

La hoja se genera en `sga/entrega_sga.pdf`.
