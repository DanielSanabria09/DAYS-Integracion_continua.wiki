# Cobertura

## Cómo funciona JaCoCo en este proyecto

JaCoCo mide qué porcentaje del código se ejecutó mientras corrían las pruebas. En el `pom.xml` actúa en tres momentos, que se ven en el log de Maven:

- `prepare-agent`: antes de las pruebas, se engancha a Java para registrar qué líneas se ejecutan.
- `report`: después de las pruebas, genera el reporte HTML.
- `check`: verifica que la cobertura de líneas sea al menos la mínima. Si no lo es, hace fallar el build.

El umbral es una propiedad del `pom.xml` (`jacoco.cobertura.minima`, con valor `0.80`). Está en el build y no en el YAML del pipeline, así que el resultado es el mismo en mi máquina y en el servidor.

## El reporte

Descargué el artefacto `reportes` de la ejecución y abrí `index.html` de la carpeta de JaCoCo. En la primera ejecución en verde la cobertura fue del 100%: 0 de 92 instrucciones sin cubrir, 0 de 6 ramas (las decisiones `if`) sin cubrir y 16 líneas, todas cubiertas.

<img width="1341" height="270" alt="Software3" src="https://github.com/user-attachments/assets/4a8e551f-4efd-4cd2-a19d-a0b274986319" />


Cómo leer las columnas: `Missed` es lo que las pruebas no ejecutaron y `Cov.` es el porcentaje cubierto. Las instrucciones son las operaciones internas de Java, las ramas son los caminos de cada `if` y las líneas son las del código fuente.

## Cuando la cobertura bajó del umbral

Al agregar `concepto` sin pruebas, la cobertura de líneas cayó a 0.73, por debajo de 0.80, y el build falló aunque todas las pruebas pasaban. Eso es lo que hace útil el umbral: impide que código nuevo entre sin pruebas.