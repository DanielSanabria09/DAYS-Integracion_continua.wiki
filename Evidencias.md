# Evidencias

Aquí muestro cada ejecución del pipeline en el orden en que las fui provocando. El taller pide ver el pipeline en verde y en rojo, y cada paso tiene su evidencia.

## Vista general de las ejecuciones

Esta es la lista de las 7 ejecuciones del pipeline en la pestaña Actions. Muestra el recorrido completo del taller en orden cronológico (de abajo hacia arriba).

<img width="1397" height="892" alt="Lista" src="https://github.com/user-attachments/assets/597f0861-a5ae-4e87-9d46-781ad483142b" />


| Ejecución | Commit | Rama | Resultado | Qué demuestra |
|---|---|---|---|---|
| #1 | Primer pipeline | `main` | Verde | El pipeline funciona con el proyecto original (Paso 2). |
| #2 | Prueba NotaNecesariaTest (rojo) | `main` | Rojo por compilación | Fase Red de TDD: la prueba usa un método que aún no existe (Paso 3). |
| #3 | Implementa notaNecesariaTercerCorte (verde) | `main` | Verde | Fase Green de TDD: con la implementación pasan las 16 pruebas (Paso 3). |
| #4 | Agrega concepto sin pruebas (rojo por cobertura) | `main` | Rojo por cobertura | Las pruebas pasan, pero la cobertura cae a 0.73 y JaCoCo bloquea el build (Paso 4). |
| #5 | Agrega pruebas de concepto (verde por cobertura) | `main` | Verde | Con pruebas que verifican resultados, la cobertura vuelve a cumplir y pasan las 26 pruebas (Paso 4). |
| #6 | Prueba Proteger Main | `rompe-prueba` | Rojo | Push de la rama con una prueba rota a propósito (Paso 5). |
| #7 | Prueba Proteger Main | `rompe-prueba` | Rojo | Ejecución que dispara el Pull Request #1 hacia `main` (Paso 5). |

Se ve que las ejecuciones en rojo de `main` (#2 y #4) se corrigieron enseguida con un commit en verde (#3 y #5), y que `main` termina en verde. Las dos ejecuciones en rojo de la rama `rompe-prueba` (#6 y #7) nunca llegaron a `main`, porque la rama protegida bloqueó el Pull Request.

## Paso 2: primer pipeline en verde

Hice un primer commit (`integrantes.txt`) solo para disparar el pipeline. Quedó en verde: compiló, corrió las 11 pruebas que ya trae el proyecto sin ningún fallo y la verificación de cobertura pasó (`BUILD SUCCESS`). En la primera captura se ven todos los pasos del job con su check verde, y en la segunda el log del paso principal (`mvn -B verify`).

### Evidencia 1

<img width="2000" height="600" alt="Software1" src="https://github.com/user-attachments/assets/ec008b57-5d77-4965-b1a4-3e867913809d" />

### Evidencia 2

<img width="2000" height="600" alt="Software2" src="https://github.com/user-attachments/assets/ee53474b-4d89-4ef3-9796-0d756a195bfb" />


## Paso 3: TDD (rojo y verde)

### Fase Red: la prueba primero

Subí solo `NotaNecesariaTest`, que llama a un método (`notaNecesariaTercerCorte`) que todavía no existe en `CalculadoraNotas`. El pipeline quedó en rojo **por compilación**: Maven se detuvo al compilar las pruebas, antes de ejecutar ninguna. El log muestra dos errores `cannot find symbol` en las líneas 22 y 27 de `NotaNecesariaTest.java`, que son las dos veces que la prueba llama al método inexistente. Por eso el resumen de la ejecución dice que no se generó reporte de cobertura: las pruebas nunca llegaron a correr.

### Evidencia 3
<img width="2000" height="600" alt="Software4" src="https://github.com/user-attachments/assets/c30e8442-52ce-42cf-a9bc-8a0044c09cb6" />


### Evidencia 4
<img width="2000" height="600" alt="Software5" src="https://github.com/user-attachments/assets/ec6f89ba-1d8e-4519-a0af-cb701ff5dad7" />


### Fase Green: la implementación

Después implementé `notaNecesariaTercerCorte` en `CalculadoraNotas`. El pipeline volvió a verde con 16 pruebas (las 11 anteriores más las 5 nuevas) y 0 fallos.

### Evidencia 5

<img width="2000" height="600" alt="Software6" src="https://github.com/user-attachments/assets/a376de1a-6256-46a4-9f88-6ec35636022c" />

## Paso 4: rojo por cobertura

Agregué el método `concepto` a `CalculadoraNotas` **sin escribirle pruebas**. Las 16 pruebas existentes siguieron pasando (`Failures: 0`), pero JaCoCo bloqueó el build con este mensaje: `lines covered ratio is 0.73, but expected minimum is 0.80`. Es un tercer tipo de rojo: todo compila y todas las pruebas pasan, pero falla la regla de calidad porque quedó código sin ejecutar.

### Evidencia 6

<img width="2000" height="600" alt="Software7" src="https://github.com/user-attachments/assets/42662339-fb90-495d-98a0-708a23ba4a92" />

Para volver a verde escribí `ConceptoTest`, con casos para los cuatro conceptos (Excelente, Sobresaliente, Aprobado, Reprobado), los valores límite (4.5, 4.0 y 3.0) y dos casos de nota fuera de rango. Todas las pruebas verifican el resultado con `assertEquals` o `assertThrows`, no solo llaman al método. El pipeline quedó en verde con 26 pruebas y el mensaje `All coverage checks have been met`.

### Evidencia 7

<img width="2000" height="600" alt="Software8" src="https://github.com/user-attachments/assets/5eff3e5f-261d-4691-89f0-a0555d2fd991" />
