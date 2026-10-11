# Rama protegida

## Por qué proteger `main`

Hasta este punto, cualquiera con acceso al repositorio podía subir código directo a `main`, aunque rompiera el build. El pipeline avisaba, pero tarde: el código malo ya estaba integrado. Con una regla de protección, `main` solo acepta cambios que lleguen por Pull Request y con el pipeline en verde. El pipeline deja de ser informativo y pasa a ser un bloqueo real.

## Configuración del ruleset

Creé el ruleset en **Settings → Rules → Rulesets → New branch ruleset** con esta configuración:

- **Nombre:** `proteger-main`
- **Enforcement status:** Active (la regla se aplica de verdad)
- **Target branches:** Include default branch (es decir, `main`)
- **Require a pull request before merging:** activado, así que ya no se puede hacer commit directo a `main`
- **Require status checks to pass:** activado, con el check `Build, pruebas y cobertura`

Ese nombre es el del job definido en el `ci.yml`. Por eso el check solo aparece en la lista de GitHub después de que el pipeline corrió al menos una vez.

<img width="1850" height="967" alt="Ruleset" src="https://github.com/user-attachments/assets/4e5d0f5f-4146-4211-8f4f-524dd4f9229a" />


## Prueba de que bloquea

Para comprobarlo, creé una rama llamada `rompe-prueba` y en `ConceptoTest` cambié a propósito el resultado esperado de `"5.0, Excelente"` por `"5.0, Reprobado"`, de modo que una prueba fallara. Abrí un Pull Request hacia `main` (el #1).

El pipeline corrió y quedó en rojo. Aparecen dos checks con el mismo nombre, `(pull_request)` y `(push)`, porque el workflow se dispara tanto al subir la rama como al abrir el Pull Request. Ambos están marcados como **Required** y ambos fallaron. Como resultado, el botón **Merge pull request** quedó deshabilitado y no se puede integrar el cambio a `main`.

<img width="802" height="560" alt="Software9" src="https://github.com/user-attachments/assets/f5606341-65ba-40e6-b746-4dbc2ff18400" />


Dejé el Pull Request sin mezclar, como evidencia. Así `main` conserva solo el código que pasó el pipeline.