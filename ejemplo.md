# Lector MD — documento de ejemplo

Este archivo es el manual y la demostración al mismo tiempo. En cada sección
aparece primero **cómo se escribe** algo, en un recuadro con el texto tal cual
va en el archivo, y después **cómo se ve** en el lector.

Si lo estás leyendo en GitHub, algunos resultados se van a ver distinto: esa es
justamente la gracia. Descargalo y abrilo en el lector.

![Un pendrive del que sale una hoja escrita, y al lado una nube tachada: los
archivos se leen desde donde estén, sin pasar por internet](ejemplo-portada.png)

[TOC]

## Qué es esto

Un lector de archivos Markdown que funciona **sin internet** y **sin subir nada
a ningún lado**. El archivo se lee en tu propia máquina y se muestra ahí mismo.

Es un solo `index.html`. No hay servidor que procese tus documentos, no hay
cuenta, no hay sincronización. Podés copiar ese único archivo a un pendrive y
leer tus `.md` en cualquier computadora con navegador.

Instalado como app tiene dos cosas más:

- En **Android** aparece en el menú *Compartir*: mandás un `.md` desde WhatsApp,
  el explorador, Drive u otra app y se abre acá.
- En **escritorio** aparece en *Abrir con*. Si el lector ya está abierto, el archivo se
  suma a esa misma ventana, con los que ya tenías, en vez de abrir otra.
  En Windows conviene instalarlo desde **Edge**: ahí los archivos `.md` muestran el ícono del lector.

## Todo lo que hace, de un vistazo

| | |
|---|---|
| **Abrir** | una carpeta entera con sus subcarpetas, archivos sueltos, o arrastrando y soltando |
| **Desde otras apps** | en Android por el menú *Compartir*; en escritorio, por *Abrir con* |
| **Markdown** | encabezados, listas anidadas, tablas, código, citas, énfasis, enlaces |
| **Fórmulas** | con KaTeX si hay conexión, en Unicode si no |
| **Diagramas** | con Mermaid, que se baja sólo si el archivo tiene alguno |
| **Código** | con colores para JavaScript, TypeScript, Python, HTML, CSS, Java, C y C# |
| **Gráficos** | de barras, de líneas, de área, de dispersión y de torta, a partir de una tabla de datos escrita en el archivo |
| **Navegar** | índice de secciones en el panel lateral, tabla de contenidos dentro del documento con `[TOC]`, y `Alt`+`J` / `Alt`+`K` entre archivos |
| **Buscar** | dentro del documento abierto, desde dos caracteres, con resaltado |
| **Escuchar** | el documento en voz alta, con la voz del propio dispositivo o con una voz mejorada que se descarga a pedido |
| **Imprimir** | o guardar en PDF, con estilos propios para papel |
| **Editar** | el texto del archivo con la vista previa al lado, y guardarlo en el archivo original |
| **Ver** | tema claro u oscuro, interlineado cómodo o compacto |
| **Idioma** | español o inglés, según el navegador, con un botón para cambiarlo |
| **Recordar** | qué archivos cargaste, cuál leías y en qué parte de cada uno |
| **Funcionar** | sin conexión, sin servidor, con un solo archivo que podés llevar a cualquier lado |
| **Actualizarse** | sola, sin perder lo que tenías abierto |

## Cómo abrir archivos

### Desde la app

Tenés tres caminos, todos equivalentes:

1. **Abrir carpeta** — elegís una carpeta entera y lista todos los `.md` que haya
   adentro, incluidos los de subcarpetas. Es la opción recomendada.
2. **Abrir archivos sueltos** — elegís uno o varios archivos puntuales.
3. **Arrastrar y soltar** — tirás los archivos sobre la zona de lectura.

Si en la carpeta aparecen archivos nuevos, tocá **↻ Actualizar carpeta**, debajo de
**Abrir carpeta**. En la computadora (Chrome o Edge) la relee sola: suma los
nuevos, actualiza los que cambiaron y saca los que borraste. En el celular vuelve
a abrir el selector: elegís la misma carpeta y confirmás.

Si tenés varias carpetas abiertas y querés actualizar una sola, pasá el mouse por
su nombre en la lista y tocá el **↻** que aparece al lado. La **×** de al lado la
saca de la lista, sin borrar nada del disco.

En pantallas chicas el panel lateral se esconde; el botón **☰** de la barra
superior lo abre.

### Archivos que te mandan por WhatsApp

Con el lector instalado, se abren directo desde el chat:

1. En el chat, mantené apretado el archivo.
2. Tocá el ícono de **compartir** de arriba y elegí **Lector MD** en la lista.

Si te mandan muchos, también podés abrir la carpeta donde WhatsApp guarda los
documentos y después sólo actualizarla:

1. En el chat, tocá cada archivo para descargarlo.
2. En el lector, tocá **Abrir carpeta** y entrá a **Almacenamiento interno** ›
   `Android/media/com.whatsapp/WhatsApp/Media/WhatsApp Documents`. Tocá
   **Usar esta carpeta** y confirmá.
3. Cuando te llegue otro, descargalo, tocá **↻ Actualizar carpeta** (en el panel
   **☰**, debajo de **Abrir carpeta**), elegí la misma carpeta y confirmá.

### Desde otra app, en el celular

En el explorador de archivos, Drive u otra app, tocá el ícono de **compartir**
del archivo y elegí **Lector MD** en la lista.

> Es **compartir**, no *abrir con*. En Android, Chrome no implementa la API que
> haría falta para aparecer en *abrir con*, así que el camino es el otro.

## Qué entiende del Markdown

Cada ejemplo tiene dos partes: el recuadro con el texto tal como se escribe en
el archivo y, debajo de **Se ve así**, el resultado.

### Texto

~~~markdown
Se puede poner *cursiva* con asteriscos o _con guiones bajos_, **negrita**,
***negrita y cursiva*** juntas, ~~texto tachado~~ y `código en línea`.
~~~

Se ve así:

Se puede poner *cursiva* con asteriscos o _con guiones bajos_, **negrita**,
***negrita y cursiva*** juntas, ~~texto tachado~~ y `código en línea`.

Los párrafos se separan con una línea en blanco. Un salto de línea suelto
**no** corta el párrafo: las líneas se unen, como en el Markdown clásico. Por
eso las dos líneas del ejemplo se ven como una sola.

### Citas

~~~markdown
> Una cita ocupa su propio bloque y puede tener **formato adentro**.
~~~

Se ve así:

> Una cita ocupa su propio bloque y puede tener **formato adentro**.

### Separadores

Tres guiones solos en una línea dibujan una raya horizontal:

~~~markdown
---
~~~

Se ve así:

---

### Encabezados

~~~markdown
# Título del documento
## Sección
### Subsección
~~~

Van de `#` a `######`: cuantos más numerales, más chico el título. No hay un
resultado aparte porque los títulos de este mismo documento están escritos
así; este, por ejemplo, lleva `###`.

Los de nivel 1 a 3 arman el índice **En este archivo** del panel lateral y la
tabla de contenidos que se explica a continuación.

### Tabla de contenidos

~~~markdown
[TOC]
~~~

Escribí `[TOC]` solo en una línea, donde quieras que aparezca. Ahí se arma la
lista de encabezados de nivel 1 a 3, con un enlace a cada sección. El resultado
es el **Contenido** que está al principio de este archivo.

Si el documento tiene un único `#`, se toma como el título y no se lista.
También sirve `[[_TOC_]]`, como en GitLab. A diferencia del índice del panel
lateral, la tabla de contenidos sale impresa.

### Listas

~~~markdown
- Un ítem
- Otro ítem
  - Anidado un nivel
  - Otro anidado
- Vuelta al primer nivel

1. Primer paso
2. Segundo paso
   1. Subpaso
   2. Otro subpaso
3. Tercer paso
~~~

Se ve así:

- Un ítem
- Otro ítem
  - Anidado un nivel
  - Otro anidado
- Vuelta al primer nivel

1. Primer paso
2. Segundo paso
   1. Subpaso
   2. Otro subpaso
3. Tercer paso

Las viñetas aceptan `-`, `*` o `+`, y las numeradas `1.` o `1)`.

### Tablas

~~~markdown
| Elemento | Sintaxis | Aparece en el índice |
|---|---|---|
| Encabezado | `#` a `######` | niveles 1 a 3 |
| Cita | signo mayor | no |
| Fórmula | `$$` o valla `math` | no |
~~~

Se ve así:

| Elemento | Sintaxis | Aparece en el índice |
|---|---|---|
| Encabezado | `#` a `######` | niveles 1 a 3 |
| Cita | signo mayor | no |
| Fórmula | `$$` o valla `math` | no |

La fila de guiones debajo del encabezado es obligatoria. Las tablas anchas
scrollean solas en horizontal.

### Código

Con vallas de tres acentos graves. Si le ponés el lenguaje al lado, se
resaltan las palabras clave, los textos, los números y los comentarios:

~~~markdown
```python
def promedio(valores):
    """Devuelve el promedio, o None si la lista está vacía."""
    if not valores:
        return None
    return sum(valores) / len(valores)
```
~~~

Se ve así:

```python
def promedio(valores):
    """Devuelve el promedio, o None si la lista está vacía."""
    if not valores:
        return None
    return sum(valores) / len(valores)
```

Estos son los lenguajes con colores y cómo se escribe cada uno:

| Lenguaje | Al lado de la valla |
|---|---|
| JavaScript | `js`, `javascript`, `json` |
| TypeScript | `ts`, `typescript` |
| Python | `py`, `python` |
| HTML y XML | `html`, `xml`, `svg` |
| CSS | `css` |
| Java | `java` |
| C | `c`, `h` |
| C# | `cs`, `csharp`, `c#` |
| SQL | `sql` |
| Power Query | `pq`, `powerquery` |

Los colores los pone **Prism**, que pesa unos 33 KB y se baja la primera vez
que abrís un archivo con código de alguno de estos lenguajes; después queda
guardado. Siguen el tema del lector y al imprimir salen con los del tema
claro. Sin conexión, o con cualquier otro lenguaje, el bloque se ve igual pero
en un solo color.

Arriba a la derecha de cada bloque hay un botón para **copiar todo el código**
al portapapeles. Aparece al pasar el mouse por encima, y en pantallas táctiles
queda siempre a la vista. Copia el texto tal cual está escrito en el archivo,
sin los colores. Al imprimir no sale.

También sirve un bloque indentado con cuatro espacios, que queda sin colores:

~~~markdown
    esto también es código
    por estar indentado
~~~

Se ve así:

    esto también es código
    por estar indentado

### Fórmulas

Las fórmulas **en línea** van entre signos pesos, dentro de una oración:

~~~markdown
La energía en reposo es $E = mc^2$.
~~~

Se ve así:

La energía en reposo es $E = mc^2$.

Las fórmulas **de bloque** van solas en su línea, entre doble signo pesos:

~~~markdown
$$\int_0^1 x^2\,dx = \frac{1}{3}$$
~~~

Se ve así:

$$\int_0^1 x^2\,dx = \frac{1}{3}$$

También funciona una valla con lenguaje `math`, `latex` o `tex`, al estilo de
GitHub:

~~~markdown
```math
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
```
~~~

Se ve así:

```math
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
```

Si hay conexión se dibujan con **KaTeX**: tipografía matemática de verdad. Si
no, caen a una aproximación en Unicode que se lee bien igual.

### Diagramas

Una valla con lenguaje `mermaid` se dibuja como diagrama:

~~~markdown
```mermaid
flowchart LR
  W[Explorador] -->|compartir| SW[Service worker]
  SW --> C[(Cache)]
  C --> APP[Lector MD]
  APP --> IDB[(IndexedDB)]
```
~~~

Se ve así:

```mermaid
flowchart LR
  W[Explorador] -->|compartir| SW[Service worker]
  SW --> C[(Cache)]
  C --> APP[Lector MD]
  APP --> IDB[(IndexedDB)]
```

Sirven los tipos de **Mermaid**: flujos, secuencias, clases, estados, Gantt.
Por ejemplo, uno de estados:

~~~markdown
```mermaid
stateDiagram-v2
  [*] --> Vacio
  Vacio --> Leyendo: abrir carpeta
  Leyendo --> Imprimiendo: boton PDF
  Imprimiendo --> Leyendo
```
~~~

Se ve así:

```mermaid
stateDiagram-v2
  [*] --> Vacio
  Vacio --> Leyendo: abrir carpeta
  Leyendo --> Imprimiendo: boton PDF
  Imprimiendo --> Leyendo
```

Los diagramas siguen el tema del lector, y al imprimir se redibujan en claro
para que salgan legibles en papel.

Si la ventana da, el dibujo se estira más allá de la columna de texto. Y
cuando aun así queda chico -un Gantt largo, un gráfico con muchas barras- el
botón **⤢** de la esquina, o un clic en el diagrama, lo abren a pantalla
completa: rueda o pellizco para acercar, arrastre para mover, `Esc` para
volver.

La librería de diagramas pesa unos 3 MB, así que **se baja recién cuando abrís
un archivo que tiene alguno**. Después queda guardada y funciona sin conexión.
Si no se puede bajar, el bloque se queda mostrando el código del diagrama, que
se lee igual.

### Gráficos

Una valla con lenguaje `grafico` (o `chart`) dibuja un gráfico de barras, de
líneas, de área, de dispersión o de torta. Arriba van las opciones, una por
línea; después, los datos. La primera fila de datos es el encabezado: la
primera columna tiene las categorías y cada una de las siguientes es una serie.

~~~markdown
```grafico
tipo: barras
titulo: Horas de estudio por semana
unidad: h

Semana, Análisis, Programación
1, 6, 4
2, 5, 7
3, 8, 6
4, 7, 9
```
~~~

Se ve así:

```grafico
tipo: barras
titulo: Horas de estudio por semana
unidad: h

Semana, Análisis, Programación
1, 6, 4
2, 5, 7
3, 8, 6
4, 7, 9
```

Las columnas se separan con comas. Si los números llevan **coma decimal**,
separá las columnas con punto y coma:

~~~markdown
```grafico
tipo: lineas
titulo: Tiempo de respuesta según la carga
unidad: ms

Usuarios; Con caché; Sin caché
10; 12; 35
50; 14; 80
100; 15,5; 160
200; 18; 340
400; 25; 700
```
~~~

Se ve así:

```grafico
tipo: lineas
titulo: Tiempo de respuesta según la carga
unidad: ms

Usuarios; Con caché; Sin caché
10; 12; 35
50; 14; 80
100; 15,5; 160
200; 18; 340
400; 25; 700
```

El **área** es una línea con la superficie pintada hasta el cero. Va bien para
un acumulado, donde lo que se mira es cuánto se juntó:

~~~markdown
```grafico
tipo: area
titulo: Páginas leídas en el mes
unidad: pág.

Semana, Leídas
1, 40
2, 95
3, 130
4, 210
```
~~~

Se ve así:

```grafico
tipo: area
titulo: Páginas leídas en el mes
unidad: pág.

Semana, Leídas
1, 40
2, 95
3, 130
4, 210
```

La **dispersión** no une los puntos. Si las categorías son números, el eje
horizontal también lo es y cada punto cae en su lugar, así que un salto en los
datos se ve como un hueco y no repartido parejo:

~~~markdown
```grafico
tipo: dispersion
titulo: Nota según las horas de estudio

Horas, Nota
2, 4
3, 5
5, 7
6, 6
9, 9
12, 10
```
~~~

Se ve así:

```grafico
tipo: dispersion
titulo: Nota según las horas de estudio

Horas, Nota
2, 4
3, 5
5, 7
6, 6
9, 9
12, 10
```

La **torta** reparte un total entre sus categorías, con el porcentaje de cada
porción al costado. Lleva una sola columna de valores, sin negativos, y hasta
ocho porciones:

~~~markdown
```grafico
tipo: torta
titulo: De dónde salen las visitas

Origen, Visitas
Buscadores, 540
Directo, 260
Redes, 150
Enlaces, 50
```
~~~

Se ve así:

```grafico
tipo: torta
titulo: De dónde salen las visitas

Origen, Visitas
Buscadores, 540
Directo, 260
Redes, 150
Enlaces, 50
```

| Opción | Qué hace | Si no la ponés |
|---|---|---|
| `tipo` | `barras`, `lineas`, `area`, `dispersion` o `torta` | barras |
| `titulo` | texto arriba del gráfico | sin título |
| `unidad` | texto sobre el eje vertical y al lado de cada valor | nada |
| `min`, `max` | un valor que el eje tiene que incluir, como `min: 0` | se calcula solo |

Algunos detalles:

- Las opciones también se entienden en inglés: `type`, `title` y `unit`, con
  `bar`, `line`, `area`, `scatter` o `pie`.
- También sirven tabulaciones, que es lo que queda al copiar celdas de una
  planilla, y barras verticales: una tabla Markdown pegada adentro de la valla
  funciona tal cual.
- Una celda vacía deja un hueco: la barra no aparece y la línea se corta.
- Entran hasta 8 series, una por color. Con más, conviene partir el gráfico.
  En la torta el límite son 8 porciones, por el mismo motivo.
- Las barras y el área arrancan siempre del cero, porque lo que se lee es el
  tamaño; las líneas y los puntos, sólo si los datos quedan cerca.
- Los números van sin separador de miles: `1234`, no `1.234`.

Al pasar el mouse, o al tocar con el dedo, se ven los valores de esa
categoría, y en la torta también el porcentaje. Abajo, **Ver datos** muestra la
misma información como tabla. Si los datos tienen un error, el bloque se queda
mostrando el texto de la valla, con un aviso de qué falló.

A diferencia de los diagramas, los gráficos los dibuja el propio lector, sin
bajar nada: funcionan sin conexión desde el primer momento.

### Enlaces e imágenes

~~~markdown
Un [enlace común](https://mdreader.jhproyectos.com.ar), y una dirección suelta
que se convierte sola: https://github.com/JHProyectos/mdreader-pwa
~~~

Se ve así:

Un [enlace común](https://mdreader.jhproyectos.com.ar), y una dirección suelta
que se convierte sola: https://github.com/JHProyectos/mdreader-pwa

Las imágenes llevan un signo de admiración adelante, y lo que va entre
corchetes es el texto alternativo. La ilustración del principio está escrita
así:

~~~markdown
![Un pendrive del que sale una hoja escrita](ejemplo-portada.png)
~~~

Se achican para entrar en la columna. Si la imagen va sola en su párrafo, se
centra y no pasa del 70 % del alto de la ventana, ni de 9 cm al imprimir: así
una foto vertical no ocupa la hoja entera. El botón **⤢** de la esquina, o un
clic en la imagen, la abren a pantalla completa, igual que un diagrama.

Ojo: una imagen con ruta relativa sólo se ve si esa ruta existe donde estás
abriendo el archivo. El lector recibe el texto del `.md`, no la carpeta.

Los wiki-links se muestran como código, no como enlace, porque el lector no
tiene forma de saber a qué archivo apuntan:

~~~markdown
Ver también [[otra nota]].
~~~

Se ve así:

Ver también [[otra nota]].

## Codificación de los archivos

Esta es la parte que más problemas suele dar, así que conviene ser preciso.

### Texto de los archivos

Los archivos se leen **siempre como UTF-8**. No hay detección automática de
codificación ni forma de elegir otra.

En la práctica no vas a notarlo, porque UTF-8 es lo que usan hoy todos los
editores. Pero si un archivo viejo fue guardado en *Latin-1* o
*Windows-1252*, los acentos y las eñes van a aparecer rotos.

La solución es del lado del archivo, no del lector: abrilo en cualquier editor
y guardalo de nuevo como UTF-8.

### Finales de línea

Da igual cómo estén guardados. El lector normaliza los tres estilos:

| Estilo | De dónde viene |
|---|---|
| `LF` | Linux, macOS |
| `CRLF` | Windows |
| `CR` | Mac clásico |

### Extensiones

Se aceptan `.md`, `.markdown` y `.txt`, más archivos de código (activá **Abrir también archivos de código** en el panel Abrir archivos): `.js`, `.mjs`,
`.cjs`, `.json`, `.ts`, `.py`, `.html`, `.htm`, `.xml`, `.css`, `.java`, `.c`,
`.h`, `.cs`, `.sql` y `.pq` (Power Query). Cuando abrís una carpeta, el lector
filtra por esas extensiones e ignora todo lo demás.

Un archivo de código no se procesa como Markdown: se muestra completo como un
solo bloque, con colores y botón de copiar. Se abren desde la
computadora; en el celular no aparecen en el menú Compartir.

Un `.txt` se procesa como Markdown igual que los otros. Si adentro no tiene
sintaxis de Markdown, simplemente se ve como texto.

## Leer, navegar, buscar e imprimir

### Navegar

Para moverte dentro de un documento largo hay dos índices:

- **En este archivo**, en el panel lateral, lista los encabezados de nivel 1
  a 3. Tocás uno y el documento salta a esa sección. Aparece cuando hay más de
  dos encabezados; en el celular está adentro del panel que abre **☰**.
- **La tabla de contenidos** va dentro del propio documento, donde se escriba
  `[TOC]`. Es el **Contenido** del principio de este archivo, y sus enlaces
  también llevan a cada sección. A diferencia del panel, sale impresa. Cómo se
  escribe está en *Tabla de contenidos*, más arriba.

Para pasar de un archivo a otro, tocás su nombre en la lista o usás `Alt` + `J`
para el siguiente y `Alt` + `K` para el anterior. Cada archivo recuerda hasta
dónde leíste, así que al volver seguís en el mismo lugar.

### Buscar

El campo de arriba busca en el documento abierto y resalta las coincidencias,
desde dos caracteres en adelante. No busca en los otros archivos de la lista,
sólo en el que estás leyendo.

El texto de los diagramas queda afuera de la búsqueda: un diagrama dibujado es
una imagen vectorial, y resaltar ahí adentro haría desaparecer el texto. Por lo
mismo, en los gráficos se buscan el título, la leyenda y la tabla de **Ver
datos** cuando está abierta, pero no los números de los ejes.

### Escuchar

El botón con el parlante, arriba a la derecha, lee el documento en voz alta.
Arranca desde el texto que tengas seleccionado o, si no hay selección, desde lo
primero que se ve en pantalla, y va resaltando el bloque que está diciendo.
Abajo aparece una barra con pausa, párrafo anterior y siguiente, velocidad y
voz. La velocidad y la voz que elijas quedan guardadas.

De entrada la voz es la del propio dispositivo: no se descarga nada y, si el
sistema trae voces instaladas, funciona sin conexión (también hay una voz
mejorada, más abajo). Qué dice de cada cosa:

| Bloque | Qué dice |
|---|---|
| Texto, listas y citas | el texto tal cual; las listas numeradas, con su número |
| Tablas | cada fila, con el nombre de su columna (si el encabezado termina en «…», como «Si te dan…», la fila se lee como una frase); si pasa de 15 filas, sólo avisa cuántas son |
| Fórmulas | con su lectura matemática: «x es igual a», «x cuadrado», «a sobre b», «la raíz de», «integral desde 0 hasta 1 de»; si una no logra entenderla, dice sólo «fórmula» |
| Código y diagramas | sólo avisa que hay un bloque de código o un diagrama |
| Gráficos | el tipo y el título y, de cada serie, sus valores si son pocos o, si son muchos, dónde empieza, dónde termina, el máximo, el mínimo y la tendencia; en una torta, el porcentaje de cada porción |
| Imágenes | su texto descriptivo |

Si una fórmula se dice mal, escribí cómo se pronuncia y el lector lee eso en
vez de armarla solo. La descripción no se ve en pantalla. En un bloque va en una
línea que empieza con `%voz:`; en una fórmula en línea, entre llaves y pegada
detrás (`$x^2$ {voz: x cuadrado}`); y en un `$$...$$` de una sola línea, también
detrás, con las llaves. Las fórmulas sin descripción se leen como siempre.

```text
$$
%voz: ene menos dos por ene menos uno es igual a uno
(n-2)(n-1) = 1
$$
```
Para que algo se diga junto, o para marcar dónde la voz tiene que respirar,
encerralo entre «comillas angulares» (`« »`): el lector no corta una frase larga
adentro de ellas. Por ejemplo: `hasta ene mayúscula de «a sub eme por i griega de
ene más eme», igual a`.
El idioma de la voz sale del documento, no de la interfaz: un archivo en inglés
se lee con una voz en inglés aunque el lector esté en español.

Las voces marcadas *(en línea)* mandan el texto a un servidor para convertirlo
en audio. Como nada de lo que abrís debería salir de tu máquina, se prefieren
siempre las voces locales y, si sólo hay en línea, antes de usarla te pide que
lo confirmes.

Mientras lee, la pantalla se mantiene encendida en los navegadores que lo
permiten, porque en el celular apagarla corta la voz. Si igual se corta, al
volver a la app queda en pausa y seguís desde la misma oración.

### Voz mejorada

Al final de la lista de voces está la **voz mejorada**: diez voces (cinco de
mujer y cinco de hombre) que hablan español e inglés y suenan más naturales que
la mayoría de las voces del sistema. No viene instalada: la primera vez que
tocás reproducir con una de ellas se descargan unos 100 MB, una sola vez, y
después funciona sin conexión. Conviene hacerlo con wifi.

El audio se genera en tu propio dispositivo, así que el texto tampoco sale de
tu máquina. En equipos lentos puede tardar un momento en arrancar; si no da
abasto, el lector baja la calidad un poco para que no haya cortes. Con esta voz
la pausa retoma en la misma palabra, la velocidad cambia sin cortar la frase y
los controles aparecen en la pantalla bloqueada del celular.

Para liberar el espacio, elegí *Quitar la voz mejorada* en la misma lista.

La voz mejorada es [Supertonic 2](https://huggingface.co/Supertone/supertonic-2),
de Supertone, en la versión liviana preparada por
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx). Se usa bajo la
[licencia OpenRAIL-M](https://huggingface.co/Supertone/supertonic-2/blob/main/LICENSE),
que prohíbe usarla para hacerse pasar por otra persona, engañar o desinformar.

### Cómodo o compacto

El botón **⇕** del panel alterna entre dos densidades de lectura. No cambia el
tamaño de la letra: cambia el aire, o sea el interlineado y la separación entre
párrafos, títulos y bloques.

| | Cómodo | Compacto |
|---|---|---|
| Interlineado | 1.6 | 1.38 |
| Entre párrafos | amplio | mínimo |
| Margen de la hoja | generoso | ajustado |

**Cómodo** viene puesto de fábrica y es para leer en pantalla sin cansarte.
**Compacto** aprieta todo para que entre más contenido de una: sirve para
revisar un documento largo de un vistazo. La elección queda guardada, así que
la próxima vez abrís como lo dejaste.

Al **imprimir siempre sale compacto**, estés como estés en pantalla. Es a
propósito: en papel el aire de más se traduce en hojas de más.

El botón **◐** de al lado hace lo mismo con el tema, entre claro y oscuro, y
también se acuerda de tu elección.

### Idioma

La interfaz y esta ayuda están en español y en inglés. De entrada se usa el
idioma del navegador; el botón **EN** del panel pasa a inglés y, una vez ahí,
**ES** vuelve a español. La elección queda guardada.

El idioma no toca tus archivos: cada documento se muestra tal como está
escrito.

### Imprimir o guardar en PDF

El botón **⎙ PDF** abre el diálogo de impresión del navegador, que también
sirve para guardar en PDF. Hay una hoja de estilos aparte para impresión, así
que en papel no salen ni el panel lateral ni la barra superior.

Para que numere las hojas, en el diálogo abrí *Más opciones* y activá
*Encabezados y pies de página*. Eso lo hace el navegador; no se puede pedir
desde el documento. Por la misma razón, la tabla de contenidos sale impresa
pero sin números de página.

### Atajos

| Atajo | Qué hace |
|---|---|
| `Ctrl` + `F` | ir al campo de búsqueda |
| `Ctrl` + `S` | guardar, en modo edición |
| `Esc` | limpiar la búsqueda |
| `Alt` + `J` | archivo siguiente |
| `Alt` + `K` | archivo anterior |

### Editar un documento

El botón del lápiz, arriba a la derecha, pasa al modo edición: el texto del
archivo a la izquierda y cómo se ve a la derecha, que se actualiza mientras
escribís. En el celular se ve uno a la vez, y el botón *Vista* / *Texto*
alterna entre los dos.

**Guardar** escribe en el archivo original cuando el navegador lo permite, que
hoy es Chrome o Edge de escritorio:

- Si el archivo es de una carpeta abierta con **Abrir carpeta**, se guarda ahí
  mismo. La primera vez el navegador pide permiso para modificar la carpeta.
- Si lo abriste con *Abrir con* desde el sistema, se guarda en ese archivo.
- Si es un archivo suelto o viene de GitHub, la primera vez pregunta dónde
  guardarlo, y después guarda siempre en ese archivo.

En los demás navegadores, y en Android y iOS, los cambios quedan guardados en
el lector y se descarga una copia del archivo. Si salís del modo edición con
cambios sin guardar, el lector pregunta antes de descartarlos.

Las casillas de las listas de tareas se pueden tildar sin entrar al modo
edición. Al tildar aparece **Guardar**, que escribe el cambio en el archivo
igual que el editor. Si cambiás de documento o cerrás la pestaña sin guardar,
el lector pregunta antes de descartar los tildes.

### Lo que queda guardado

Los archivos que cargaste, cuál estabas leyendo y en qué parte de cada uno
ibas: todo eso se guarda en tu navegador y vuelve tal cual la próxima vez,
incluso después de una actualización de la app.

Se guarda en tu máquina, no en un servidor. **Limpiar todo** vacía la lista
del lector, y nunca borra archivos de tu disco.

## Pedirle a una IA un archivo que use todo

Si querés probar el lector con algo tuyo, la forma más rápida es pedirle a
ChatGPT, Claude o el que uses que te genere un `.md` que ejercite todas las
funciones. El problema de pedirlo suelto es que los modelos escriben Markdown
"de GitHub", con cosas que este lector no interpreta, y el resultado se ve a
medias.

Copiá este pedido, cambiá el tema por el que quieras y pegalo tal cual:

```
Necesito un archivo Markdown de prueba, en español, sobre CAMBIÁ ESTO POR TU TEMA.

Tiene que usar todo lo siguiente, porque lo voy a abrir en un lector que soporta
exactamente esta sintaxis:

- Encabezados de nivel 1 a 3, al menos cinco en total, para que se arme un índice
- La línea [TOC] sola, justo después del título, para la tabla de contenidos
- Párrafos normales, con negrita, cursiva, tachado y código en línea
- Una lista con viñetas que tenga un nivel de anidado, y una lista numerada
- Una cita, con algo en negrita adentro
- Una tabla de tres columnas con encabezado
- Un bloque de código con el lenguaje declarado, en uno de estos: js, ts, python, html, css, java, c, csharp, sql o pq
- Una fórmula matemática en línea y otra de bloque, en LaTeX
- Un diagrama Mermaid de flujo y otro de secuencia
- Un gráfico de cada tipo, cada uno en una valla con lenguaje grafico: primero las líneas "tipo: ..." (barras, lineas, area, dispersion o torta) y "titulo: ...", después una línea vacía y los datos separados por comas, con la primera fila como encabezado y la primera columna como categorías. En el de torta, una sola columna de valores, todos positivos, y hasta ocho filas; en el de dispersión conviene que las categorías sean números
- Una lista de tareas con casillas, algunas tildadas con "- [x]" y otras sin tildar con "- [ ]"
- Una regla horizontal

No uses nada de esto, porque el lector no lo interpreta y queda a la vista como
texto crudo: notas al pie, etiquetas HTML sueltas, enlaces por referencia con la definición al final, ni encabezados
subrayados en vez de encabezados con numeral.

Devolvémelo como un único bloque de Markdown crudo, listo para guardar como
archivo .md en UTF-8.
```

Guardá la respuesta como `prueba.md` y abrila con **Abrir archivos sueltos**. Si
algo se ve como texto crudo en vez de renderizado, es casi seguro que el modelo
metió alguna de las cosas de la lista de abajo.

## Lo que no hace

Es un lector deliberadamente chico, con un parser propio. Estas cosas de
Markdown no están:

- **Notas al pie.** Quedan como están escritas.
- **HTML adentro del Markdown.** Se muestra como texto, no se interpreta. Es a
  propósito: los archivos llegan de afuera y no se ejecuta nada de lo que traen.
- **Enlaces por referencia**, con la definición aparte al final.
- **Encabezados subrayados**, los que se marcan con guiones o iguales debajo
  del texto. Usá `#`.

---

Si algo de acá no se ve como esperabas, el lugar para contarlo es
https://github.com/JHProyectos/mdreader-pwa
