# FORM-IC-01 Shopify Inbox

Investigación individual de Aplicaciones Distribuidas sobre el flujo de señales de compra en Shopify Inbox. El informe analiza la captura de cambios con Debezium, el transporte mediante Apache Kafka y el procesamiento de eventos con Apache Beam.

- `informe.tex` contiene el análisis.
- `referencias.bib` reúne las fuentes para las citas IEEE.
- `capturas/shopify-prueba-ab.jpg` y `capturas/shopify-captura-de-cambios.jpg` contienen las capturas originales de los resultados A/B y del apartado sobre Debezium.
- `capturas/ieee-kafka-publicacion.png` y `capturas/vldb-orden-eventos.png` muestran los fragmentos subrayados de las fuentes académicas.
- `sga/entrega_sga.tex` genera la hoja de entrega para el SGA.

## Artículos académicos en PDF

- Raptis y Passarella, *IEEE Access*, p. 85336. [PDF](https://iris.cnr.it/retrieve/e2f4702a-f9a1-4673-b47a-02ff703a2059/prod_490723-doc_204476.pdf) y [DOI](https://doi.org/10.1109/ACCESS.2023.3303810).
- Fragkoulis et al., *The VLDB Journal*, p. 510. [PDF](https://pure.tudelft.nl/ws/portalfiles/portal/178267746/s00778-023-00819-8.pdf) y [DOI](https://doi.org/10.1007/s00778-023-00819-8).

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
