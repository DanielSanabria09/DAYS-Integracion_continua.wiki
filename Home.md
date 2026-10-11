# Taller de Integración Continua con GitHub Actions

* **Curso:** Diseño y Arquitectura de Software, Universidad de La Sabana
* **Integrante:** Daniel Felipe Sanabria Solano
* **Correo:** danielsansol@unisabana.edu.co

## Propósito del taller

En este taller configuré un pipeline de Integración Continua sobre un proyecto Java con Maven. En cada commit el pipeline compila el código, corre las pruebas con JUnit y mide la cobertura con JaCoCo. Si una prueba falla o la cobertura baja del 80%, el pipeline queda en rojo. Además protegí la rama `main` para que no entre ningún cambio que rompa el build.

## Contenido

- [[El pipeline]]
- [[Evidencias]]
- [[Cobertura]]
- [[Rama protegida]]
- [[Reflexión final]]