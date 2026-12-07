<img src="uni-tools-logo.png" alt="uni-tools — Simulación y creación de diagramas lógicos, de bloques y de señales" width="480">

# uni-tools
Herramientas para la cursada en la facu: plantear circuitos y diagramas de control, simularlos y exportarlos.

Cada herramienta es un único archivo HTML. No hace falta instalar nada ni tener internet: se abre con doble clic en el navegador.

## Herramientas
| Página | Para qué sirve |
|---|---|
| `index.html` | Portada con los accesos a las demás |
| `diagrama-bloque.html` | Diagramas de bloques: bloques con ecuaciones, sumadores y bifurcaciones |
| `simulador-logico.html` | Circuitos lógicos: compuertas, biestables, sumadores, simulación en vivo y tabla de verdad |
| `diagrama-señales.html` | Diagramas de flujo de señales: nodos, transmitancias y análisis por la regla de Mason |
| `simulador-lgr.html` | Lugar geométrico de las raíces: desde la ecuación o desde ceros y polos, con gráfico y cálculos paso a paso |
| `respuesta-frecuencia.html` | Respuesta en frecuencia: Bode, polar, márgenes, estabilidad y cálculo de K, con teoría y ejercicios de la guía 4 |

## Qué incluye
### Diagrama de bloques
- Bloques con ecuaciones, sumadores y bifurcaciones
- Las flechas se rutean solas y se pueden correr a mano, bifurcar, cambiar de trazo y de grosor
- Un bloque acepta una sola entrada: para juntar dos señales hace falta un sumador

### Circuitos lógicos
- Compuertas, biestables (incluido uno custom), semisumador y sumador completo
- Simulación en vivo y tabla de verdad con la expresión simplificada
- Clock con 3 modos de funcionamiento
- Cables con ruteo automático, ruta alternativa, trazo, grosor y ruta a mano

### Diagrama de flujo de señales
- Nodos y ramas con transmitancias
- Análisis por la regla de Mason

### Lugar geométrico de las raíces
- Cálculo desde la ecuación o desde ceros y polos
- Gráfico y cálculos paso a paso

### Respuesta en frecuencia
- Diagramas de Bode y polar
- Márgenes de ganancia y de fase, y análisis de estabilidad
- Cálculo de K para un margen dado
- Teoría y ejercicios de la guía 4, con verificación de las respuestas

### En todas
- Exportación en JSON, SVG y PNG; importación desde JSON
- Autoguardado en el navegador: el diagrama se recupera al volver a abrir la herramienta
- Botón «Inicio» para volver a la portada
- Copiar, pegar, cortar, duplicar, deshacer y rehacer
- Ajuste a la grilla (se puede desactivar)
- Ejemplos de uso

## Versión publicada
https://juli-sz.github.io/uni-tools/

## Para el desarrollo
El código y las reglas de trabajo están en [CLAUDE.md](CLAUDE.md). Los cambios incorporados desde el fork de Gez-Schegtel están en [CAMBIOS.md](CAMBIOS.md).
