# C+MATH — Design Documentation

> **Documento de diseño y referencia de mantenimiento**  
> Versión: V2  
> Archivo principal: `C+MATH_V2.html`  
> Idioma de interfaz: Español  
> Tipo de proyecto: Plataforma educativa web de una sola página (HTML, CSS y JavaScript)

---

## 1. Propósito del producto

C+MATH es una plataforma educativa enfocada en introducir y reforzar conceptos de programación en C++ y matemáticas aplicadas mediante teoría, ejemplos, videos, ejercicios interactivos y proyectos relacionados con ingeniería.

La experiencia busca conectar los conceptos de programación con aplicaciones prácticas, entre ellas:

- Funciones matemáticas de la biblioteca `<cmath>`.
- Números pseudoaleatorios.
- Condicionales y estructuras `switch`.
- Ciclos `for`, `while` y `do-while`.
- Arreglos y ordenamiento burbuja.
- Ejercicios de lógica.
- Programación de un robot sumo.
- Simulación educativa de consumo eléctrico.
- Auditoría energética industrial.

La página está construida como un documento HTML autónomo: los estilos y la lógica de interacción están incluidos dentro del propio archivo.

## 2. Dirección visual

### Concepto

La identidad visual utiliza una estética inspirada en cómics y señalética tecnológica. Se caracteriza por:

- Fondo negro de alto contraste.
- Cian brillante como color de énfasis.
- Bordes gruesos y sombras duras.
- Encabezados expresivos con tipografía display.
- Paneles que recuerdan tarjetas o viñetas.
- Bloques oscuros para presentar código.

El objetivo es que la plataforma se sienta dinámica y juvenil, sin perder legibilidad en el contenido técnico.

### Paleta de colores

Los colores principales están definidos mediante variables CSS en `:root`.

| Token CSS | Valor | Uso |
|---|---|---|
| `--bg-color` | `#000000` | Fondo general |
| `--primary` | `#00D2FC` | Acentos, bordes, botones y títulos |
| `--text-white` | `#FFFFFF` | Texto principal |
| `--support-blue` | `#0A5885` | Sombras y contraste secundario |
| `--error-red` | `#FF3366` | Estado de error |
| `--success-green` | `#33FF66` | Estado de éxito |

**Criterio de uso:** mantener el negro como superficie dominante, reservar el cian para elementos interactivos o jerárquicos y usar blanco para texto y contornos. Rojo y verde deben comunicar estados, no funcionar como decoración constante.

### Tipografía

La hoja de estilos carga dos familias desde Google Fonts:

- **Lexend:** tipografía principal para párrafos, controles y contenido de lectura.
- **Bangers:** tipografía display para títulos, botones destacados y encabezados con carácter de cómic.
- **Monospace del sistema:** para fragmentos de código y editores de ejercicios.

Si las fuentes externas no están disponibles, el navegador utiliza las familias de respaldo declaradas en CSS.

### Tratamiento de componentes

Los componentes visuales comparten un lenguaje consistente:

- Bordes de entre 4 y 6 px.
- Sombras sólidas desplazadas, sin desenfoque, para reforzar el estilo gráfico.
- Espaciado amplio entre tarjetas y secciones.
- Fondos negros o gris muy oscuro para separar contenido.
- Cian para encabezados de tarjetas, enlaces destacados y controles.

## 3. Arquitectura de la página

La página está organizada como una experiencia de navegación por secciones dentro de un único documento.

| Sección | Contenido y propósito |
|---|---|
| Inicio / presentación | Identidad C+MATH y bienvenida |
| Acerca del proyecto | Contexto y propósito educativo |
| Temario principal | Vista general de los temas |
| Teoría completa | Explicaciones de C++ y matemáticas |
| Videos | Material audiovisual de apoyo |
| Prácticas | Ejercicios con respuestas y retroalimentación |
| Aplicaciones: Robot Sumo | Código y lógica de un caso de robótica |
| Proyecto final | Dos aplicaciones de programación e ingeniería |
| Ejemplo de prueba | Ejecución reproducible de uno de los proyectos |

El contenedor principal utiliza la clase `.content`. Las tarjetas de contenido reutilizan clases como `.sticker-card`, `.exercise-card`, `.code-box` y `.video-container`.

## 4. Sistema de navegación

### Menú lateral

El menú se presenta como un panel lateral fijo que se abre y cierra mediante un botón. Sus estilos principales se encuentran en:

- `.menu-button`
- `.menu`
- `.menu.open`
- `body.menu-open`
- `.buttons-container`

El menú utiliza una transición horizontal para entrar y salir de la pantalla. En estado abierto, el contenido principal se desplaza en escritorio para dejar espacio al panel.

### Comportamiento esperado

- El botón debe alternar la apertura y el cierre.
- Los enlaces del menú deben llevar a la sección correspondiente.
- Al seleccionar una sección, el menú debe cerrarse.
- La navegación debe poder utilizarse con teclado.
- La tecla Escape debe cerrar el menú cuando esté abierto.
- El estado activo debe distinguir visualmente la sección seleccionada.

### Mantenimiento

Al añadir una sección nueva, actualizar tanto el contenido como el enlace correspondiente del menú. Mantener identificadores únicos y descriptivos para evitar conflictos entre anclas.

## 5. Diseño adaptable (responsive)

La hoja de estilos incluye puntos de adaptación en:

- `max-width: 1024px`
- `max-width: 640px`

La cuadrícula `.bento-grid` utiliza `auto-fit` y `minmax()` para adaptar la cantidad de columnas al espacio disponible.

### Recomendaciones de validación visual

Probar manualmente al menos estos anchos:

| Dispositivo de referencia | Ancho aproximado |
|---|---:|
| Escritorio | 1440 px |
| Laptop | 1280 px |
| Tablet horizontal | 1024 px |
| Tablet vertical | 768 px |
| Móvil | 390 px |
| Móvil compacto | 320 px |

Revisar especialmente:

- Que el menú no cubra permanentemente el contenido.
- Que el botón de menú no quede fuera de pantalla.
- Que las tarjetas se apilen sin desbordamiento horizontal.
- Que los bloques de código puedan desplazarse horizontalmente si es necesario.
- Que los controles y campos sigan siendo utilizables con pantalla táctil.
- Que los títulos largos no se corten ni provoquen scroll horizontal.

## 6. Componentes reutilizables

| Clase | Función |
|---|---|
| `.content` | Contenedor principal |
| `.hero-section` | Presentación principal |
| `.hero-title` | Título destacado |
| `.welcome-message` | Mensaje de bienvenida |
| `.bento-grid` | Cuadrícula adaptable de tarjetas |
| `.sticker-card` | Tarjeta de contenido |
| `.code-box` | Bloque de código de lectura |
| `.videos-section` | Contenedor de videos |
| `.video-container` | Tarjeta individual de video |
| `.video-wrapper` | Marco responsivo de video |
| `.exercise-card` | Tarjeta de ejercicio |
| `.instruction` | Texto de instrucciones |
| `.code-editor` | Área visual de código para ejercicios |
| `.code-input` | Campo de respuesta dentro de un ejercicio |
| `.check-btn` | Botón para comprobar respuestas |
| `.comic-btn` | Botón destacado de navegación o acción |

Al extender el sitio, reutilizar estas clases cuando el componente tenga el mismo propósito visual. Crear una clase nueva solo cuando exista una diferencia funcional o de presentación clara.

## 7. Interacciones y lógica de cliente

La lógica JavaScript está integrada en el documento. Las funciones principales identificadas en la versión V2 son:

| Función | Responsabilidad general |
|---|---|
| `showFeedback` | Mostrar retroalimentación al usuario |
| `checkExercise1` | Comprobar el ejercicio 1 |
| `checkTest1` | Comprobar la pregunta de teoría 1 |
| `checkExercise2` | Comprobar el ejercicio 2 |
| `checkTest2` | Comprobar la pregunta de teoría 2 |
| `copyCodeBlock` | Copiar un bloque de código |
| `toggleMenu` | Alternar el menú lateral |
| `cambiarContenido` | Cambiar la sección o contenido mostrado |

Los ejercicios interactivos comprueban respuestas definidas por el propio sitio. No deben describirse como un compilador de C++ ni como ejecución real del código escrito por el estudiante.

### Portapapeles

La acción de copiar código depende de las capacidades y permisos del navegador. La interfaz debe contemplar tanto el resultado exitoso como el caso en que el navegador deniegue el acceso al portapapeles.

### Videos

Los videos se integran mediante `iframe` dentro de un contenedor con relación de aspecto 16:9. La disponibilidad del contenido externo depende de la plataforma de video y de la conexión del usuario.

## 8. Lineamientos de contenido educativo

### Precisión técnica

- Distinguir entre energía y potencia: kW mide potencia; kWh mide energía.
- Presentar las tarifas del simulador CFE como valores educativos de ejemplo, salvo que se incorporen tarifas oficiales verificadas y vigentes.
- No afirmar que un equipo es más eficiente únicamente porque tiene menor potencia nominal.
- Aclarar que `rand()` genera números pseudoaleatorios.
- Explicar que `sqrt()` devuelve un resultado numérico de punto flotante, sujeto a precisión computacional.
- Indicar que las funciones trigonométricas de `<cmath>` reciben ángulos en radianes.
- Diferenciar los usos habituales de `for`, `while` y `do-while` sin afirmar que el lenguaje impone esas reglas de uso.

### Simulador educativo de consumo eléctrico

El primer proyecto final sirve para practicar entradas, cálculos, condicionales, ciclos, arreglos y funciones a partir de consumos mensuales. Su presentación debe mantener claro que es una simulación académica y no una herramienta oficial para determinar el importe de un recibo real.

### Auditoría energética industrial

El segundo proyecto estima energía consumida mediante la relación:

`energía (kWh) = potencia (kW) × horas de uso (h)`

Para periodos de varios días, se multiplica además por los días de operación. La estimación depende de que la potencia utilizada represente razonablemente el consumo efectivo del equipo y de que las horas de uso sean correctas.

### Robot Sumo

La explicación debe separar la lógica general de combate de los detalles específicos de hardware. Pines, sensores, bibliotecas y funciones PWM dependen de la placa y del entorno de desarrollo seleccionados.

## 9. Accesibilidad y usabilidad

Mantener estas prácticas al modificar la página:

- Usar elementos semánticos (`header`, `nav`, `main`, `section`, `footer`) cuando corresponda.
- Asociar etiquetas visibles a campos de entrada.
- Asegurar que los botones tengan nombres accesibles y describan su acción.
- Mantener un indicador de foco visible para navegación con teclado.
- No comunicar aciertos y errores únicamente mediante color.
- Comprobar contraste de texto, especialmente en tamaños pequeños.
- Evitar que el orden visual contradiga el orden de lectura del documento.
- Proporcionar títulos descriptivos a los `iframe`.
- Respetar las preferencias de movimiento reducido cuando se añadan animaciones.

## 10. Guía de mantenimiento y evolución

### Añadir un tema teórico

1. Incorporar una sección con un identificador único.
2. Mantener la jerarquía de encabezados.
3. Incluir explicación, ejemplo y aplicación.
4. Añadir navegación desde el menú.
5. Revisar la presentación en escritorio y móvil.

### Añadir un ejercicio

1. Crear una tarjeta con instrucciones claras.
2. Utilizar campos etiquetados.
3. Validar entradas vacías y formatos inesperados.
4. Mostrar retroalimentación comprensible.
5. Incluir casos de prueba para respuestas correctas e incorrectas.
6. No presentar una comparación de texto predefinida como ejecución de C++.

### Añadir un proyecto de programación

Documentar como mínimo:

- Problema que resuelve.
- Objetivo.
- Entradas.
- Procesos y fórmulas.
- Salidas.
- Estructuras de control utilizadas.
- Funciones y estructuras de datos.
- Casos de prueba y resultados esperados.
- Limitaciones y supuestos.
- Hardware y dependencias, cuando aplique.

### Control de calidad antes de publicar

- Abrir el HTML directamente en Chrome y Firefox.
- Revisar la consola del navegador.
- Comprobar todos los enlaces del menú.
- Probar cada ejercicio con respuestas válidas e inválidas.
- Verificar que copiar código funcione y que exista retroalimentación si falla.
- Probar los videos y sus títulos.
- Revisar el diseño en móvil y escritorio.
- Compilar los ejemplos C++ con el estándar y las bibliotecas indicadas.
- Confirmar que las fórmulas, unidades y afirmaciones técnicas sean correctas.

## 11. Dependencias y límites conocidos

- **Google Fonts:** Lexend y Bangers se cargan desde Google Fonts; requieren conexión para descargarse si no están en caché.
- **Videos externos:** los `iframe` dependen de la disponibilidad del proveedor.
- **Navegador:** el comportamiento del portapapeles depende del soporte y permisos del navegador.
- **Ejercicios:** la comprobación integrada es lógica del lado del cliente; no sustituye un compilador o entorno de ejecución seguro.
- **C++:** el código de ejemplo debe compilarse en un compilador compatible con las bibliotecas y el estándar indicados.
- **Tarifas eléctricas:** los valores ilustrativos no deben confundirse con tarifas oficiales de CFE.

## 12. Principio rector

C+MATH debe mantener el equilibrio entre una identidad visual reconocible y la precisión académica. Cada mejora visual debe facilitar la lectura o la interacción; cada mejora educativa debe ayudar al estudiante a comprender, probar y aplicar los conceptos, no solo memorizar respuestas.
