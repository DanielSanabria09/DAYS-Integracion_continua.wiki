# El pipeline

Todo el pipeline está en el archivo `.github/workflows/ci.yml`. Explico cada bloque.

## Cuándo se ejecuta

El bloque `on` define los eventos que lo disparan: `push` (cada vez que subo código a cualquier rama), `pull_request` hacia `main` (cada vez que abro un Pull Request) y `workflow_dispatch` (para lanzarlo a mano desde la pestaña Actions).

## Permisos

`permissions: contents: read` le da al pipeline solo permiso de leer el código. Es el principio de mínimo privilegio: si algo sale mal, el pipeline no puede modificar el repositorio.

## El job y dónde corre

El job se llama `Build, pruebas y cobertura` (ese nombre es el que luego uso como check obligatorio en la rama protegida). Con `runs-on: ubuntu-latest` corre en una máquina virtual nueva y limpia en cada ejecución, así que nada queda instalado de una corrida a otra.

## Los pasos

1. **Descargar el código** (`actions/checkout`): baja a la máquina el código del commit que disparó el pipeline. Sin esto la máquina estaría vacía.
2. **Instalar Java 17** (`actions/setup-java`): instala Java 17 (distribución Temurin) y, con `cache: maven`, guarda las dependencias de Maven entre ejecuciones para que el build sea más rápido.
3. **Compilar, probar y verificar cobertura** (`mvn -B verify`): es el paso principal. Compila, ejecuta las pruebas, genera el reporte de JaCoCo y verifica el umbral del 80%. Si algo falla, este paso falla y todo el pipeline queda en rojo. La opción `-B` hace que Maven trabaje en modo batch, con una salida más limpia para un servidor.
4. **Resumen de cobertura**: lee el archivo `jacoco.csv`, suma las líneas cubiertas y las no cubiertas, y escribe el porcentaje en el resumen de la ejecución. Si no existe el archivo (porque falló la compilación), escribe un aviso.
5. **Publicar reportes** (`actions/upload-artifact`): guarda como artefacto llamado `reportes` los resultados de las pruebas y el reporte HTML de cobertura.

## Por qué `if: always()`

Los pasos 4 y 5 llevan `if: always()`. Significa que se ejecutan aunque un paso anterior haya fallado. Lo necesito porque cuando el build falla es justo cuando más quiero ver el reporte y el resumen para encontrar la causa. Sin eso, un pipeline en rojo no dejaría ninguna pista.