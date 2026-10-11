# Reflexión final

## ¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura?

La diferencia está en **en qué momento se detiene el build** y en qué dice cada rojo sobre el código.

- **Por compilación:** el código no se puede ni construir. En mi Paso 3 la prueba llamaba a un método que no existía y Maven se detuvo con `cannot find symbol`, antes de correr ninguna prueba. Por eso ni siquiera se generó el reporte de cobertura. Dice que el código está mal escrito o incompleto.
- **Por pruebas fallidas:** el código compila y las pruebas corren, pero alguna da un resultado distinto al esperado. En mi Pull Request bloqueado cambié a propósito un resultado esperado y esa prueba falló. Dice que el comportamiento del código no es el que se espera.
- **Por cobertura:** todo compila y todas las pruebas pasan, pero falla la regla de calidad. En mi Paso 4, con `concepto` sin pruebas, salieron `Failures: 0` y aun así el build falló con 0.73 de cobertura contra un mínimo de 0.80. Dice que hay código que ninguna prueba está mirando.

## ¿Qué garantiza y qué no garantiza un 80% de cobertura?

**Garantiza** que al menos el 80% de las líneas se ejecutó mientras corrían las pruebas, y por eso obliga a que el código nuevo venga acompañado de pruebas. Es una forma automática de no dejar código sin revisar.

**No garantiza** que ese código esté bien. La cobertura mide qué código se **ejecutó**, no qué se **verificó**. Una prueba que llama a un método pero no tiene ningún `assert` también suma cobertura, aunque no compruebe nada. Por eso, al volver a verde en el Paso 4, escribí pruebas que sí verifican resultados y que además prueban los valores límite (4.5, 4.0 y 3.0). Si alguien cambiara un `>=` por un `>`, esas pruebas lo detectarían, mientras que una prueba sin `assert` no. Un 80% con pruebas débiles puede dar una falsa seguridad.

## ¿Por qué el umbral de cobertura se define en el `pom.xml` y no en el YAML?

Porque así la regla vive en el **build** y no en el servidor. El YAML solo le dice a GitHub Actions que ejecute `mvn -B verify`; el umbral (`jacoco.cobertura.minima` en `0.80`) se verifica dentro de Maven. La ventaja es que el resultado es el mismo en mi computador y en el pipeline: si `mvn verify` pasa localmente, pasa en CI, y si falla localmente, también falla. Además, si algún día se cambia de herramienta de CI (por ejemplo a GitLab CI), el umbral no hay que reescribirlo, porque sigue en el proyecto.

## ¿Qué habría que agregarle a este pipeline para cumplir la entrega 3 del proyecto?

Este pipeline es la base. Según el enunciado, habría que agregarle:

- **Construcción de la imagen Docker** de la aplicación, para empaquetarla de forma que corra igual en cualquier lado.
- **Escaneos de seguridad (DevSecOps):** revisar dependencias e imagen en busca de vulnerabilidades antes de desplegar.
- **Despliegue continuo (CD):** que cuando el pipeline pase en `main`, la aplicación se despliegue automáticamente.

Además, para el proyecto habría que ajustar cosas de lo que ya hay: correr también las pruebas de integración del Corte 2, usar un umbral de cobertura del dominio de al menos 70% (que haga fallar el build), mantener el caché de dependencias para que el pipeline tarde menos de 10 minutos, exigir que otro integrante apruebe cada Pull Request antes de mezclarlo y agregar el badge de estado del pipeline al README.

## Aprendizaje general

Lo que más me quedó claro es que un pipeline no sirve solo para "correr cosas": sirve para **detectar errores minutos después de introducirlos**. Ver los tres rojos distintos me ayudó a entender qué le está diciendo cada uno al equipo, y proteger `main` hace que ese aviso sea un bloqueo real y no una sugerencia.