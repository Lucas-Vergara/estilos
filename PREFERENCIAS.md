# Preferencias

Lo que me gusta, lo que descarté y por qué. Claude lo lee antes de diseñar algo nuevo; lo actualizamos cada vez que decido algo.

## Me gusta — línea panel

- **Fondo gris neutro con tarjetas blancas** de borde fino (sin sombras marcadas): las tarjetas se separan solas.
- **Densidad compacta**: tablas y controles de 36 px, cuerpo de 14 px.
- **Inter** con números de ancho fijo (`tabular-nums`) en tablas, ejes e indicadores.
- **Un solo acento por proyecto**, que también tiñe levemente el texto (en el modo oscuro del verde, desde v0.25.0, las superficies van en gris neutro).
- **Texto casi negro con tinte**, no negro puro.
- **Modo claro por defecto**, el oscuro solo si lo elijo (no sigue al sistema).
- **Estados con ícono o texto**, nunca solo color (✓ Online, ✗ Sin stock, ▲/▼ en variaciones).
- **Esqueletos de carga** con la forma del contenido, para que la página no salte.
- **Gráficos sin caja propia** dentro de la tarjeta; líneas escalonadas para precios; eje Y con valores redondos.
- **Pestañas fijas** bajo la barra, con los filtros a la derecha.
- Escala tipográfica cerrada (7 tamaños) y espaciado en múltiplos de 4.
- **Página ancha en escritorio** (1440 px, desde v0.13.0) con la barra superior alineada al contenido: 1200 px dejaba demasiado margen a los lados en un panel con gráficos.
- **Opciones que rara vez se cambian, sin ruido (22-12-2026, `MenuOpciones`)**: en vez de un segmentado o un interruptor a la vista, un texto gris junto al título que dice lo elegido y abre un menú chico. Lo pedí para el mapa de calor del monitor Sodimac (comparar con el mes anterior o con el inicio del período): el estado queda a la vista sin competir con el gráfico.
- **Cifras y títulos con peso 650** e interletrado cerrado; chips de contorno para listas largas de nombres; en los gráficos de barras, solo el máximo en color pleno cuando ayuda a leer el hallazgo.
- **Menos ruido (v0.14.0)**: la nota bajo un título dice el hallazgo y la metodología va en (i); los indicadores en una sola tarjeta; los cambios como línea de tiempo con la fecha a la izquierda; la cifra de hoy al final de la línea; tablas agrupadas en vez de repetir la región; columnas que no discriminan, fuera.
- **Navegación lateral al estilo MUI (v0.15.0)** cuando hay varias áreas con secciones: expandible o compacta (solo íconos), con submenús plegados al inicio, y la misma pieza que la barra superior (mismo fondo y borde). Reemplazó las dos filas de pestañas (áreas y secciones), que se veían raras.
- **Las propuestas se muestran en modo día**: los clientes usan el claro; el oscuro se revisa después.
- **Modo oscuro en gris neutro y no tan hondo (12-11-2026, v0.25.0)**: el casi negro con tinte verde se veía intenso y raro. De tres grises (A, B, C) elegí el más oscuro de los nuevos (A, fondo `#1b1c1e`), sin tinte del acento en las superficies: el color queda solo en el acento.

## Me gusta — línea panel2 (desde v0.21.0)

Elegida el 07-11-2026 tras la exploración de look and feel de Datos Reciclaje (cinco direcciones: calma, instrumento,
sala de control, premium suave y material). Me quedé con **calma + detalles + colores de material**, como línea aparte
para no tocar el monitor Sodimac, que se ve bien en la línea panel.

- **La navegación retrocede y el contenido vive en una hoja blanca** (referencia: Linear). Barra y lateral del color del
  fondo, sin bordes.
- **Sin caja por bloque**: secciones separadas por aire y una línea tenue.
- **Detalles**: la unidad de una cifra en chico y gris, barras de proporción en tablas, período a la vista arriba a la
  derecha con la frescura del dato, estado vacío con la acción ahí mismo.
- **Colores de material en los gráficos de la planta** (cartón kraft, papel azul, plástico verde): quedan en el
  proyecto, no en la biblioteca, porque son del rubro. Validados con el validador de dataviz.
- **Paleta petróleo (08-11-2026, v0.23.0)**: el marco gris con 5 % de verde se veía sucio al lado de la hoja blanca. De
  siete paletas (actual, piedra, zinc, marco bosque, todo blanco, petróleo y kraft) elegí **petróleo**: acento azul
  verdoso y marco gris frío azulado, más cerca del blanco. El logo de Datos Reciclaje se queda en un verde jade
  (`#16775c`) que calza con el petróleo.
- **Descartadas por ahora**: instrumento (Geist + mono) y premium suave (sombras marcadas) chocaban con Inter y "sin
  sombras"; sala de control, quizá como vista "operación" para la planta.

## Me gusta — línea consola (desde v0.28.0)

Pedida el 22-11-2026 al rediseñar el panel de proyectos: quería que se pareciera a la app de un harness de agentes
(la de DeepSeek), imitándola lo más posible, y que el panel se ordenara como ella (sesiones y espacios de trabajo a la
izquierda, la conversación al centro).

- **Oscuro por defecto, con el claro opcional** (excepción consciente a «modo claro por defecto»): el oscuro de esa app,
  con la **barra lateral en un gris pizarra más claro** que el fondo y los **detalles del chat y los botones un poco más
  claros**, con letras claras.
- **DM Sans** en vez de Inter, para explorarla y ver si gusta (excepción a «Inter», en prueba).
- Casi sin bordes: una línea interior de media opacidad; esquinas generosas; botón de enviar redondo y azul.
- Me gustó mucho como quedó en el panel (22-11-2026): pasó a la biblioteca tal cual.
- **El cuadro para escribir crece hacia abajo con el texto** (pedido el 27-11-2026, v0.35.0), hasta cerca de media
  ventana; después se desplaza por dentro.
- **Los selects se escriben para filtrar** (pedido el 27-11-2026, v0.36.0), como en otras apps: al abrirlo, el texto
  pasa a ser un campo y la lista se acota con lo escrito, sin importar tildes ni mayúsculas.

## Me gusta — línea sitio diseñadora

Creada junto con Franservice (https://franservice.cl), a partir del rediseño hecho con su diseñadora, octubre 2026:

- **Oscuro casi negro con tinte verde** (`#0b0c0b`) y **un solo acento menta** (`#9df7c0`); nada más de color.
- **Títulos enormes y apretados** (interletrado muy negativo, interlineado < 1), con **una palabra en itálica liviana** en el acento ("imagen con *carácter*").
- **Mono en mayúscula** para todo lo secundario: navegación, etiquetas "(01) Trabajos", categorías, botones, pie.
- **Botones píldora** de borde fino que se llenan con el acento al pasar el cursor.
- **Manifiesto que se enciende palabra por palabra** con el scroll; títulos que entran escalonados.
- **Galería editorial**: grilla de 12 columnas con anchos y desfases distintos; zoom lento al pasar el cursor.
- **Marquesina** de una línea gigante que avanza con el scroll, con palabras en contorno.
- **Hero a pantalla completa** con segmentos de progreso y un "REC ●" que late.
- Detalles: cursor-punto que se agranda con "Ver", botón flotante que se abre con su etiqueta, wordmark gigante en el pie, transiciones de página suaves.
- Todo el movimiento respeta "reducir movimiento".
- **Grillas para armar secciones** (módulo grilla, v0.27.0, diseñado en Figma el 19-11-2026): A · editorial (separación fija, aire con columnas vacías) o B · celdas (líneas finas, relleno y cabecera mono, como ficha técnica). Fran elige una por grilla en el editor.

## Me gusta — línea sitio (oficial, desde v0.4.0)

Síntesis de la revisión de 20 portafolios (15-10-2026).
**Me gusta:** Dennis Snellenberg, Rauno, Josh Comeau, Robb Owen, Bruno Simon, Henry Heffernan.
**Tal vez:** Maxime Heckel, Rafa, Matt Farley, Adham Dannaway, Cassie, Keita Yamada.
**No:** Emil Kowalski, Paco, Linus Rogge, Brian Lovin, Brittany Chiang, Lee Robinson, Anthony Fu, Jhey.

1. **Claridad, limpieza y tonos de día.** Aparece en casi todos los "me gusta". Descartados los oscuros y densos y lo "cargado" (incluida la fuente de Josh).
2. **Movimiento con intención.** Entrada al sitio y transiciones entre páginas (Dennis), movimiento con el scroll (Rauno), interacciones de la barra de navegación (Josh), efectos y transiciones (Robb).
3. **No al minimalismo de solo texto.** Los cuatro del grupo descartados: hace falta algo de personalidad (avatar, animación, fondo vivo).
4. **Efectos sí, complejidad no.** Animaciones 3D, audios y fondos generativos como recursos (Bruno, Henry, Cassie, Keita); no un sitio-juego ni la metáfora del computador 3D.

Ideas pedidas para la biblioteca:
- Sección de **3D y animación** (Bruno, Henry), con sonidos de interfaz.
- **Fondos animados** (Cassie, Keita).
- **Vitrina de proyectos** con capturas o videos hacia abajo (Maxime), también para trabajos de clientes (ozmo: el contrato lo permite; capturas de los sitios de demo, pendientes).
- **Opción de estilo simple** (Rafa).
- **Avatar** como toque personal (Josh, Robb, Matt).
- Rendimiento: que cargue rápido (Adham tarda demasiado).

## Paletas de la línea sitio (para probar)

Desde v0.6.0 hay siete, todas claras y limpias, con selector en la vitrina: índigo (por defecto), grafito (blanco y negro con lima, en la línea de Rauno), ciruela (violeta con rosado, en la línea de Josh Comeau), coral (cálida, en la línea de Robb Owen), bosque, océano y arena (papel cálido, editorial). Le gustan todas: se mantienen como opciones. La vitrina parte en grafito.

## Línea 3d (desde v0.7.0)

Lucas quiere los objetos 3D en su propia línea, no en el hero de sitio. Referencias revisadas: galerías de sitios con Three.js (Awwwards, mesh3d), Bruno Simon y Henry Heffernan (de su revisión), y técnicas comunes en sitios premiados: morphing de partículas sincronizado con scroll, vidrio con transmisión y refracción sobre texto, orbes con shader de ruido, paisajes de puntos, túneles por scroll y carruseles cilíndricos. Todo sin modelos externos, con los colores de la paleta.

Le gustan todas las escenas de la línea 3d: se mantienen para ir probando.

## Línea luz (desde v0.12.0)

Creada para la app de hábitos (24-10-2026), con la **sensación** del Every Day Calendar de Simone Giertz (no su look): tocar algo cumplido y que se prenda una luz, como un premio chico y físico.

- **Claro de día, oscuro solo en reposo.** Respeta que prefiero tonos claros: el negro aparece cuando la pantalla está "dormida" y no se lee, solo se mira de pasada.
- **Luces de colores vivos con halo** y un ✓ (el estado no queda solo en el color); lo pendiente es un hueco hundido en el papel.
- **Un solo momento de movimiento**: el destello al encender.
- **Sin ✓ y encendido lento (29-10-2026, en habitos; en la biblioteca desde v0.16.0):** encendida basta para decir "cumplido", así que el ✓ sobra (el estado sigue en `aria-pressed` para lectores de pantalla). El color entra despacio (~1,4 s) y el halo después (~2,2 s), para un efecto más zen; apagar sigue siendo rápido. La vista principal no muestra fecha, cuenta ni navegación: se cambia de vista deslizando el dedo.
- **Fondos zen (02-11-2026, v0.16.0):** de 15 propuestos me quedé con 13 más el papel liso: el agua de piscina con la luz que se mueve muy despacio, gradientes suaves (amanecer, niebla, aurora, respiración, hora del día) y materia sobria (madera clara, arena rastrillada, washi). **Descartados:** la sombra de hojas que se mece, sola y sobre madera.
- **Órdenes con forma (02-11-2026, v0.16.0):** me gustaron las cinco (equilibrio, figuras, círculo, piedras, sendero) y quedan todas como opción, junto con las filas de siempre. El usuario elige; las luces se acomodan solas según cuántas haya.
- **24 colores (04-11-2026, v0.19.0):** pedí el triple de tonos. A cada uno de los ocho vivos se le sumó un tono claro y uno hondo, todos con saturación para seguir siendo luces (nada de pasteles grises ni oscuros apagados). En el selector de habitos van en tres filas: claros, vivos y hondos, cada columna un mismo color.
- **Cuatro encendidos (18-11-2026, v0.26.0):** me gusta la pantalla de carga de mi Xiaomi (pulsaciones e iluminaciones suaves). De ahí salieron pulsos, carga (un arco que da la vuelta) y carga completa; quedan las cuatro, junto con el destello de siempre, para elegir en los ajustes de habitos. Sigue siendo un solo momento de movimiento: solo al encender.
- Pensada para pantallas táctiles vistas de lejos (pantalla en la sala, celular): blancos grandes, poco texto.

## Me gusta — línea remanso (desde v0.33.0)

Pedida el 24-11-2026 para el rediseño 2.0 de Bitácora: la app pasa a tener al paciente al centro y a la terapeuta en
segundo plano, con un estilo nuevo «moderno y cool, manteniendo lo zen», a partir de cómo se ven las webs de terapia
(BetterHelp y parecidas). Primero el teléfono, pero que también se vea bien en el computador.

- **Lo que se tomó de las webs de terapia:** papel crema en vez de blanco, un verde hondo que da confianza, títulos con
  serifa suave (Fraunces, con su eje SOFT) y mucho aire. De las apps (Headspace, Calm, How We Feel): una tesela de color
  pastel por práctica con su ícono en un círculo, una tarjeta destacada para lo más importante de la semana y atajos
  «para este momento».
- **Lo moderno:** pestañas flotantes de vidrio abajo en el teléfono (barra lateral desde 960 px), esquinas generosas
  (24 px), sombras largas y muy suaves, una palabra en itálica en el acento en cada título (como en la línea
  diseñadora), botones píldora.
- **Lo zen:** un solo movimiento, el aura que deriva despacio detrás del saludo; nada salta ni rebota.
- **Excepciones conscientes:** Figtree en vez de Inter (más amable para un público no técnico) y un saludo como título
  en la pantalla principal («Buenas tardes, ¿cómo llegas hoy?»): la regla del h1 sustantivo es de la línea panel.
- **Pendiente:** modo oscuro (por ahora solo claro); subir a la biblioteca la tabla de íconos si otro proyecto usa la
  línea.

## Me gusta — línea mascota (desde v0.34.0)

Pedida el 25-11-2026 para el rediseño de Placa: «más moderna y cool, manteniendo la funcionalidad y la facilidad de
uso». De las referencias propuestas (Uber, Airbnb, Rover/Wag, Apple Salud, Flighty, Apple Wallet, Things) armé tres
combinaciones y elegí la **A · Uber + Apple Salud** (con los estados de Flighty) para la app. Las otras dos quedan en la
línea como direcciones para probar, con las mismas piezas.

- **Lo que se tomó de Uber:** los servicios como teselas grises con una ilustración con volumen; una sola acción
  principal, en negro; el servicio en curso en una tarjeta oscura con punto en vivo y barra de avance (como el viaje);
  pestañas abajo en el teléfono (Inicio · Servicios · Actividad · Cuenta) que pasan a la barra en el computador; la
  cuenta como página propia.
- **De Apple Salud:** el resumen de la mascota fijado en teselas (lo próximo, peso con tendencia, vacunas, remedio o
  veterinario) y un color y un ícono por categoría de registro.
- **De Flighty:** la cuenta regresiva grande y el estado en una píldora con su ícono y texto.
- **Se mantiene de Paseo 1.0:** el color propio de cada mascota y las fotos en squircle. Sin infantilismo: nada de
  huellitas por todas partes (la huella va solo en el logo).
- **Descartado del Inicio:** el carrusel 3D de mascotas (v0.18.0), reemplazado por una fila que se desliza: más clara y
  a un toque. `Carrusel3D` sigue en la biblioteca.
- **Álbum** (Airbnb + Wallet) y **Agenda** (Flighty + Things) quedan como direcciones `m-direccion-album` y
  `m-direccion-agenda`, para empezar otro proyecto con ellas o cambiar Placa si algún día gusta más otra.
- Las direcciones anteriores de Placa (Placa y Carnet, v1) no pasaron a la biblioteca: quedan en el historial del repo.

## Línea club (desde v0.20.0)

Pedida el 05-11-2026 a partir de [stridechile.cl](https://www.stridechile.cl/), un run club de Concepción con planes mensuales, tienda y app de miembros (Next.js en Vercel, hecho a medida). Me gustó su diseño; la quise como línea para **servicios con suscripción**.

- **Lo que se tomó:** papel cálido (`#efeeea`) con módulos casi negros de esquinas grandes que casi tocan los bordes; titulares redondos (Outfit 800) apretados con una frase en degradé; cifras condensadas (Instrument Sans al 75 % de ancho) para precios, pasos y descuentos; botones píldora con la flecha en un círculo; planes con lo incluido en negrita y un "+" en el acento; el teléfono con la app de miembros que cambia de pantalla con el scroll.
- **Lo que se ajustó:** el degradé sobre el papel usa tonos hondos (el cian de Stride sobre su papel da 1,5:1); un solo momento de movimiento (palabras desenfocadas), no también carruseles 3D y galerías.
- **Lo que no se tomó:** su marca, fotos y textos. La vitrina usa un club inventado (Roca, escalada) para mostrar que sirve más allá del running.

## Reglas adoptadas de Impeccable y Taste (23-10-2026)

Revisé dos skills de diseño populares, [Impeccable](https://github.com/pbakaus/impeccable) y [Taste](https://github.com/Leonxlnx/taste-skill), contra estas preferencias. No las instalamos: traen su propia dirección estética y pelearían con la biblioteca. Me quedé con estas reglas, que se suman a lo que ya tenía:

**Todas las líneas**
- **Lo que dibuja el navegador también lleva la paleta**: selección de texto, cursor de texto, barras de desplazamiento, foco (desde v0.11.0 en panel; sitio y diseñadora ya lo hacían).
- **Títulos con `text-wrap: balance`, párrafos con `pretty`.**
- **Movimiento de interfaz con los tokens** `--dur-rapida`, `--dur`, `--dur-lenta` y `--curva`: la salida, más rápida que la entrada; nunca rebote. Los momentos con autoría de cada línea (entrada, telón, manifiesto) conservan sus propios tiempos.
- **Un momento de movimiento por página**, no el mismo fade-up en cada sección. Las vitrinas muestran todas las variantes a propósito; en un proyecto real se elige una.
- **Botones que nombran su acción** ("Descargar CSV", no "Aceptar"); **errores que dicen qué pasó y cómo salir**. Nada de "Comenzar", "Saber más", "potencia", "sin fricción", "todo en uno" ni "no es solo X, es Y".
- **Contraste verificado, no a ojo**: `npm run contraste` (texto 4,5:1; foco y controles 3:1; ambos temas).
- **Interletrado de títulos hasta −0,04em.** Excepciones: los wordmarks gigantes y la línea diseñadora (interletrado muy negativo, elegido con la diseñadora).

**Línea panel**
- **Un dato repetido es una sola variable**; los totales se suman con los valores redondeados que se muestran, para que la pantalla cuadre a mano.
- **Un h1 sustantivo** ("Precios", el nombre del objeto), no un saludo, y debajo **una línea con el hallazgo** ("12 productos bajaron esta semana"), no una descripción de la pantalla.
- **Lo que más se hace, a un clic**, y la evidencia al lado de la respuesta (la cifra con su tendencia).

**Línea sitio (y sitios de clientes)**
- **Inventario del cliente antes de diseñar**: 8 a 12 cosas que son solo suyas (nombre y lo que significa, lugar, números, materiales, rituales). **Prueba del competidor**: si la idea sirve igual para el de al lado, es de la categoría, no del cliente.
- **Una cosa que el visitante pueda hacer**, hecha con el contenido del cliente: funciona con el pulgar, tiene alternativa sin script y es una sola.

**Al revisar**
- **Mirar a tres anchos de una vez** (390, 768, 1440 px), corregir todo y recién ahí volver a mirar.
- **Casos extremos** (lista en el README): nombres larguísimos, sin red, mil filas, doble envío, todo vacío.

**Revisado y se mantiene lo mío** (las skills lo marcan, pero es una decisión): mono en mayúscula, "(01) Trabajos" y bordes finos en la línea diseñadora; la palabra en itálica del título; fondo gris con un acento en el panel; Inter; cuerpo de 14 px en el panel; radio de 12 px.

## Descartado

- **Objeto 3D en el hero de la línea sitio**: se movió a la línea 3d.
- **Punto que sigue al cursor en toda la página** (línea sitio): no me gusta. Sí me gustan los efectos de cursor dentro de una sección (p. ej. la grilla 3D con la bola que sigue al puntero).
- **MUI**: trae su propio look y pelea con el mío (solo se usó en etexScrapF, antiguo).

## Pendiente de decidir

- Fondo animado de la Store de Franservice (glitter/glitch en canvas): es código de la diseñadora (`design_handoff_store_fx/bg-fx.js`); no se copió a esta biblioteca pública. Si ella está de acuerdo, se puede sumar como efecto de la línea sitio.
- Acento de la línea sitio oficial: hoy índigo (#3d5afe) con amarillo de destello (#ffd84d), elegido a partir de las referencias (Rauno, Robb, Josh). Confirmar o cambiar al revisar la vitrina.

- Paletas de gráficos del acento azul: no están validadas con el validador de dataviz.
- Servir Inter desde la app (`@fontsource-variable/inter`) en vez de Google Fonts.
- Radix UI o Base UI para diálogos, menús y tooltips, cuando un proyecto los necesite.
- Si los acentos deberían teñir también `--plano` y los bordes en modo claro.
- **Toda cifra relativa dice contra qué** ("+12 % vs. la semana pasada"): hacer obligatoria la referencia de `Variacion`, o dejarlo como regla.
- **Borde de los campos**: `--borde-campo` sobre blanco da 1,4:1 y la norma pide 3:1 para identificar un control. Subirlo oscurece todos los bordes de campos; decidir si se cambia o si basta con el fondo y la etiqueta.

## Ideas por venir

- **Línea para leer** (documentación, artículos, CV): la que falta junto a panel (operar), sitio (persuadir) y 3d/diseñadora (experiencia). Medida de 65ch, interlineado según el ancho, impresión. Puede ser la línea "documento" del CV.
- **Portafolio propio**: hecho el 07-12-2026 (repo `portafolio`, línea sitio + 3d; ver la tabla de abajo). Avatar con mi foto de perfil (la de LinkedIn, recortada a la cara). Pendiente: capturas internas de los sitios de demo de ozmo (con credenciales de admin) en vez de la página pública de Global Campus.

## Proyectos y su versión

| Proyecto | Acento | Versión | Notas |
|---|---|---|---|
| monitor Sodimac (etex/monitor-materiales/web) | verde | v0.37.0 | origen de la biblioteca; de aquí salieron el arreglo de leyendas (v0.12.1), el pulido de escritorio (v0.13.0), el de menos ruido (v0.14.0), la escala fija de `GraficoLinea` y `MenuOpciones` (v0.37.0) |
| datos-reciclaje (antes radar de reciclaje) | petróleo, línea panel2 | v0.23.0 | de aquí salieron la navegación lateral (v0.15.0), la línea panel2 (v0.21.0), `ElegirArchivo` (v0.22.0) y el acento petróleo (v0.23.0); componentes propios de una generación anterior (Tarjeta, Segmentado, Frescura) |
| panel de proyectos (antes monitor de proyectos) | azul, línea consola | v0.36.0 | de aquí salió la línea consola (v0.28.0), sus piezas de sesión (v0.29.0), de revisión (v0.30.0), de permisos y programadas (v0.31.0), el Selector (v0.32.0), el cuadro que crece (v0.35.0) y el Selector que filtra (v0.36.0); la barra lateral (`Lateral.tsx`) y las páginas son del proyecto; componentes propios de una generación anterior (Tarjeta, Segmentado, Frescura) |
| oportunidades | azul | v0.15.0 | componentes propios de una generación anterior (Tarjeta, Segmentado, Frescura) |
| finanzas | verde | v0.15.0 | app de finanzas personales (Firebase); estilos propios mínimos en `src/estilos.css` |
| habitos (web) | — (línea luz) | v0.26.0 | app de hábitos; de aquí salieron los fondos y órdenes de la línea luz (v0.16.0, hasta 10 luces en v0.17.0), los 24 colores (v0.19.0) y los cuatro encendidos (v0.26.0); la pantalla ESP32 replica la línea en su firmware |
| pausa | — (línea luz) | v0.23.0 | prototipo (09-11-2026) para momentos bajos: luz grande de inicio, elegir con luces, respiración y reloj con anillo propios del proyecto |
| mesa | — (línea luz sobre base.css verde, como pausa) | v0.34.0 | comidas del día como luces y picoteo emocional sin culpa (27-11-2026); barras de patrones, opciones elegibles y tarjeta de fruta propias en `src/estilos.css` (prefijo `mb-` en las barras: `.barra-pista` choca con base.css) |
| placa (app de mascotas) | — (línea mascota, dirección Paseo 2.0) | v0.34.0 | de aquí salieron la línea mascota y sus tres direcciones (v0.34.0, rediseño 25-11-2026) y el deslizamiento de a una tarjeta de `Carrusel3D` (v0.18.0); íconos e ilustraciones propios en `src/componentes/iconos.tsx` |
| cv (PDF del currículum) | azul | v0.15.0 | solo tokens, copiados en `cv/estilos/`; hoja de impresión propia (`cv.css`) mientras se decide si va una línea "documento" |
| presupuestos | petróleo, línea panel2 | v0.23.0 | herramienta local (10-11-2026); el PDF del cliente tiene su hoja de impresión propia (`src/documento.css`) con cinco diseños a elegir (10-11-2026: clásico, portada en bloque, grilla suiza, resumen primero y ficha técnica; descartados editorial con serif y columna lateral): junto con cv, candidata a una línea "documento" |
| cartelera-conce | petróleo, línea panel2 | v0.25.0 | cartelera pública de cine del Gran Concepción (13-11-2026); horarios como píldoras que enlazan a la compra o al post, estilos propios en `src/estilos.css` |
| bitacora | — (línea remanso, paleta bosque; luz para las luces de hábitos y pausa) | v0.33.0 | ejercicios entre sesiones de terapia (16-11-2026), pacientes y psicóloga guía. La 1.0 (línea luz) quedó en la rama `v1.0`; el rediseño 2.0 (24-11-2026, paciente al centro) dio origen a la línea remanso. |
| afinador | — (línea luz sobre base.css verde, como pausa) | v0.25.0 | afinador de guitarra (17-11-2026): las seis cuerdas como luces menta que se encienden al quedar afinadas; medidor de cents y hoja de afinaciones propios en `src/estilos.css` |
| proyecto-politico (web) | petróleo, línea panel2 | v0.27.0 | datos públicos de política en Chile (20-11-2026), pública; sección Gastos con tarjetas tocables que bajan un nivel (`.nodos`/`.nodo`) y barra apilada (`.apilada`) en `src/estilos.css`: candidatas a subir a panel2 |
| club-natacion | línea club (paleta marea) para alumnos; petróleo, línea panel2 para la administración | v0.36.0 | demo para un club de natación (30-11-2026), dos páginas: `index.html` (club) y `admin.html` (panel2). La app de miembros de la línea club es una maqueta en un teléfono: la app real (pestañas abajo, tarjeta de clase con «Voy / No voy», chips de estado) es propia del proyecto (`src/alumno/estilos.css`, prefijo `a-`), candidata a subir a la línea club |
| portafolio | — (línea sitio, paleta grafito; línea 3d en el hero) | v0.36.0 | mi portafolio (07-12-2026), https://lucas-vergara.github.io/portafolio/: experiencia, clientes y herramientas con `Proyecto` en marco de navegador; `Particulas3D` en el hero, cargada aparte; maquetas de los paneles privados de clientes con datos inventados en `src/maquetas.tsx` (estilos propios, prefijo `mq-`) |

### Fuera de la biblioteca (por decidir)

| Proyecto | Por qué no se migró |
|---|---|
| trote-app | Diseño propio (violeta, CSS modules) de una app de entrenamiento: adoptar la biblioteca sería un rediseño. |
| franservice (web) | Sitio de un cliente: es la fuente de la línea sitio, pero se deja tal cual. Solo carga el **módulo grilla** (desde v0.27.0, 19-11-2026), con sus colores y letras fijados a los de la marca. |
| meyer/calculadora-termica | Calculadora con la marca Gyplac (cliente), en Tailwind; además tiene cambios sin commitear. |
| Liss/axis, Liss/axis-2, fases | Tailwind con estilos propios; se podrían migrar con `tailwind.css` si se quiere la misma línea. |
| etexScrapF | Antiguo, en MUI. |
| ozmo | De trabajo: excluido. |

## Pendiente: unificar componentes

Radar, panel de proyectos y oportunidades aún tienen su propio `Segmentado` (prop `onCambio`, opciones con `etiqueta`) y su propia `Frescura` (prop `iso`), con otra API que la de la biblioteca. Cuando se toquen, conviene migrarlos a los componentes de la biblioteca.
