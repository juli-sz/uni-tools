# Cambios incorporados desde el fork de Gez-Schegtel

Mejoras del fork [Gez-Schegtel/uni-tools](https://github.com/Gez-Schegtel/uni-tools) (rama `main`)
que se incorporaron a este repo. Se portaron al HTML de cada herramienta, sin cambiar la
arquitectura: cada herramienta sigue siendo un único archivo HTML autocontenido, sin build ni npm.

Las páginas quedaron idénticas a las que arma el fork (`node src/construir.js` en el fork), salvo por
el comentario "Archivo armado por src/construir.js" que se quitó, y `index.html` conserva el botón del
lugar de las raíces que este repo ya tenía.

## Las tres herramientas

- **Botón «Inicio»** en la barra: vuelve a la portada. Si hay algo dibujado, pregunta antes; el aviso
  dice si el diagrama queda guardado o si se pierde por no poder guardarlo en el navegador.
- **Autoguardado** en el navegador (localStorage): un rato después de cada cambio y al salir de la página.
  Al volver a abrir la herramienta se recupera, pasando por la misma validación que un archivo abierto.
  La portada marca con un aviso qué herramienta tiene un diagrama guardado.
- **Copiar y pegar** (Ctrl+C / Ctrl+V): copia la selección junto con las flechas, cables o ramas que la
  unen por dentro. Cada pegado se corre un poco y recibe ids nuevos. Duplicar (Ctrl+D) usa la misma ruta.
- **Cortar** (Ctrl+X): copia y borra. El primer Ctrl+V vuelve a dejarlo en el mismo lugar; al pegar se
  conservan los nombres si no chocan con otro elemento (copiar sí los renombra, como antes).
- **Ctrl + clic izquierdo** mueve la hoja, igual que la rueda, el botón del medio y la barra espaciadora.
- **Mover la hoja** ya no redibuja todo el diagrama: sólo mueve la vista. Con 200 bloques, cada
  movimiento pasaba de unos 170 ms a unos 0,2 ms.
- **Doble clic para editar** el contenido directamente sobre el diagrama. El evento nativo no se
  disparaba porque el diagrama se vuelve a dibujar al apretar; ahora se detecta a mano.
- **Ctrl+D** está en todos los diagramas y se quitó el menú «Acciones».
- **Atajos con una ventana abierta**: con la ayuda, la tabla de verdad, el análisis de Mason o la
  ventana de abrir visibles, sólo actúa Esc. Antes Supr, Ctrl+V, Ctrl+Z y las letras modificaban el
  diagrama de atrás, y Ctrl+C no copiaba el texto de la ventana.
- **Firefox**: el lienzo ya no se traba después de copiar, pegar y mover. Se desactiva la selección de
  texto sobre el lienzo y se cancelan los arrastres nativos que dejaban trabados los eventos del puntero.
- **Captura del puntero** protegida en las tres herramientas, sin romper los gestos táctiles.
- **Versión del documento**: el JSON y el SVG exportados llevan la versión del formato.
- **Marcadores de flecha** de colores viejos se limpian al final de cada dibujo y no se acumulan.
- **Avisos**: duran según la cantidad de texto que haya que leer y se cierran con una cruz.
- **Abrir archivos con seguridad**: colores (#rgb a #rrggbbaa), números y ids se validan al cargar. Un
  JSON o SVG armado a propósito ya no puede meter HTML o JavaScript en el panel ni en el SVG. Lo
  válido se conserva igual.
- **Archivo dañado no tumba la herramienta**: se descarta lo que no se puede dibujar o apunta a algo
  que no existe, y se completan los valores que faltan. Lo que ya es válido no se toca.

## Diagrama de bloques

- **Un bloque acepta una sola entrada.** Si se suelta una flecha sobre un bloque que ya tiene entrada,
  no se crea y aparece un aviso que explica que para juntar dos señales hace falta un sumador. Mientras
  se arrastra, la previa se muestra en color de aviso. Al abrir un archivo, las entradas repetidas se
  descartan y se avisa. Sumadores, bifurcaciones y entradas o salidas siguen recibiendo varias flechas.
- **Herramienta de recuadro** y comportamiento de los objetos: mejoras de uso (commits `4c1fa4a`,
  `8bbf653` y `bc89089` del fork).

## Diagrama de señales

- **Ctrl+D** duplica los nodos seleccionados, con las ramas que los unen, corridos dos pasos de grilla.
  Los nodos nuevos reciben nombre libre.
- **Menú contextual** con los atajos de teclado del modo.
- **Curvatura de las ramas con el mouse**: después de conectar, se ajusta la curva arrastrando.

## Simulador de circuitos lógicos

- **Tabla de verdad**: usa los nombres reales de las entradas y escapa las etiquetas. Se quitó un
  reemplazo de letras A, B, C que confundía entradas y salidas.
- **Expresión simplificada mínima**: Quine–McCluskey ahora busca la solución exacta con poda, con un tope
  de 150 ms por salida. Con 9 o 10 entradas, si se agota el tiempo, queda la mejor encontrada, que nunca
  es peor que antes.
- **Duplicar (Ctrl+D)** conserva la pata de salida de los cables duplicados (antes se perdía).

## Qué no se incorporó

Quedó afuera a propósito, porque choca con las reglas de este repo (`CLAUDE.md`):

- **`src/` y `construir.js`**: el fork separa cada herramienta en módulos y arma los HTML con un script.
  Este repo edita los HTML directamente, sin build. Si se quiere adoptar, hay que conversarlo primero.
- **`tests/`** (Playwright, `package.json`, `npm`) y los workflows de `.github/workflows`. Las pruebas
  de Playwright no se portaron; las de unidades (`node --test`) cargan los módulos de `src/`.
- **README, `.editorconfig`, `.gitattributes`** (`linguist-generated`) y **`.gitignore`**.
- **Licencia GPL-3.0-or-later** del fork: es una decisión del dueño del repo.
- **Skill `uni-tools`** y **`CLAUDE.md`** del fork: describen la arquitectura con `src/` y el flujo con
  la rama `features`, que no es la de este repo.

Además, el fork tiene otras ramas que no se revisaron ni se incorporaron:

- `features/análisis` y `claude/model-question-e7igzm`: trabajo posterior a `main` (SPEC-50 a SPEC-56),
  con modo oscuro, guardado del lugar de las raíces, mejoras de rendimiento y ruteo de flechas.
- `features/migracion`: migración a Svelte y Vite. Cambia la arquitectura completa.

`simulador-lgr.html` no se modificó.
