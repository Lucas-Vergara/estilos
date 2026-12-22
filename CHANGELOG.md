# Cambios

## v0.37.0 — 2026-12-22

- **`GraficoLinea` con `escala` y `escalaFija`** (de v0.25.1): varios gráficos con la misma amplitud en el eje Y.
- **`MenuOpciones`** (línea panel): una opción de un gráfico o tabla que rara vez se cambia (p. ej. contra qué se compara) en un botón de texto gris junto al título que dice lo elegido («Comparar con: mes anterior ▾»), con un menú chico de opciones con ✓ y una nota por opción. Teclado: flecha abajo abre, flechas recorren, Escape cierra y devuelve el foco; un clic fuera cierra. Clases `.menu-opciones`, `-boton`, `-etiqueta`, `-lista` (`.derecha`/`.izquierda`), `-marca`. Nació en el mapa de calor del monitor Sodimac, cuando el cliente pidió colorear contra el mes anterior sin perder la comparación con el inicio del período.
- **Vitrina**: mapa de calor con su menú de opciones (sección «Mapa de calor»).

## v0.36.0 — 2026-11-27

- **`Selector` (línea consola) para escribir y filtrar.** Al abrirlo, el texto del botón pasa a ser un campo (`role="combobox"`) con lo elegido como placeholder; lo escrito filtra la lista sin distinguir mayúsculas ni tildes, palabra por palabra («pa pro» calza con panel-proyectos), y resalta en el acento la parte que calza. Flechas y Enter eligen, Escape cierra y devuelve el foco; escribir con el botón enfocado lo abre ya filtrando. Si nada calza, `.co-menu-vacio` lo dice. Clases nuevas: `.co-selector-buscando`, `.co-selector-entrada`, `.co-menu-vacio` y `mark` dentro de `.co-menu-texto`. `buscar={false}` vuelve a la lista sin campo (saltar por letra). Pedido para que los selects funcionen como los de otras apps.
- **Vitrina**: selector «Espacio de trabajo» con doce carpetas en el cuadro para escribir, para probar el filtro.

## v0.35.0 — 2026-11-27

- **Línea consola: el cuadro para escribir crece con el texto.** El `textarea` de `.co-compositor` se alarga hacia abajo a medida que se escribe (`field-sizing: content`), desde los 48 px de antes hasta el 45 % de la ventana, y desde ahí se desplaza por dentro. Sin JavaScript. Nació en el chat rápido del panel de proyectos.

## v0.34.0 — 2026-11-25

- **Línea mascota** (`lineas/mascota.css`, `<body class="mascota m-direccion-…">`, clases `m-`): apps para cuidar a alguien que no habla y pedirle servicios, primero el teléfono. Nació en Placa (la app de mascotas) en su rediseño 2.0, que buscó un aire más moderno sin perder la facilidad de uso. Se mezcla con `base.css`: dentro de `.mascota`, `.tarjeta`, `.boton`, `.campo`, `.segmentado`, `.aviso`, los esqueletos y `GraficoLinea` toman los colores y la forma de la dirección.
  - **Paseo 2.0** (por defecto): la claridad de Uber (servicios como teselas grises con ilustraciones, la acción principal en negro, el servicio en curso en una tarjeta oscura que se actualiza sola), el resumen de Apple Salud (teselas con un color y un ícono por categoría, la tendencia en una frase) y los estados de Flighty (cuenta regresiva grande, el estado en una píldora con texto). Inter + Geist. Conserva de Paseo 1.0 el color propio de cada mascota y las fotos en squircle.
  - **Álbum** (`m-direccion-album`): Airbnb + Apple Wallet. Cálida y fotográfica: blanco con sombras suaves, rosa como acción principal, Figtree, teselas blancas que flotan, botones con borde y cada mascota como un pase de su color.
  - **Agenda** (`m-direccion-agenda`): Flighty + Things. Sobria y exacta: hojas con borde fino y sin sombra, azul como acción principal, esquinas medianas, cuentas regresivas y fechas en Geist Mono, etiquetas de estado rectas.
  - Piezas: `m-pestanas` + `m-pestana` (`m-solo-telefono`), `m-ahora` (`-etiqueta`, `-punto`, `-titulo`, `-detalle`, `-progreso`, `-pie`, `-quien`, `-siguientes`), `m-servicios` + `m-servicio` (`m-servicios-grande`), `m-mascotas-fila` + `m-mini`, `m-resumen` + `m-dato`, `m-cat` + `m-cat-<tipo>` + `m-cat-texto`, `m-vencimientos`, `m-estado` (píldora), `m-filas` + `m-fila`, `m-seccion-cabeza` + `m-ver-todo`, `m-tarjeta-mascota`, `m-foto`, `m-chips`, `m-registro`, `m-boton-suave`, `m-boton-peligro`, `m-etiqueta`, `m-color-1…4`.
  - Las direcciones son variables (no selectores) salvo el pase de Álbum, así que se pueden poner lado a lado en una misma página.
  - `npm run contraste` revisa también la línea mascota: sus tokens en las tres direcciones y los dos temas, las seis categorías y el texto blanco de los pases.
- **Vitrina**: `mascota.html`, con una app de mascotas inventada («Collar») y el selector de dirección y de tema.

## v0.33.0 — 2026-11-24

- **Línea remanso** (`lineas/remanso.css`, `<body class="remanso">`, clases `r-`): apps de bienestar y acompañamiento, primero el teléfono. Nació del rediseño 2.0 de Bitácora (centrado en el paciente), con la referencia de las webs de terapia (BetterHelp, Headspace, Calm, Rula). Papel crema, verde bosque, Fraunces para títulos (con una palabra en itálica en el acento) y Figtree para el texto.
  - Estructura: `r-app` con `r-lateral` (barra lateral desde 960 px) y `r-tabs` (pestañas flotantes de vidrio en el teléfono, con `r-insignia`), `r-contenido`, `r-pagina` (`r-pagina-ancha`), `r-cabeza-movil`, `r-marca`.
  - Piezas: `r-cabecera` + `r-volver`, `r-titulo`, `r-h2`, `r-antetitulo`, `r-bajada`, `r-nota`; `r-tarjeta`, `r-tarjeta-plana`, `r-destacada` (el verde hondo con anillos), `r-teselas` + `r-tesela` + `r-icono-circulo`, `r-acciones` + `r-accion` (fila que se desliza en el teléfono), `r-lista` + `r-fila` + `r-chevron`, `r-seccion` + `r-seccion-cabeza`, `r-boton` (`-primario`, `-suave`, `-claro`, `-chico`, `-icono`), `r-entrada`, `r-chip`, `r-insignia`, `r-etiqueta`, `r-privado`, `r-vacio`.
  - Un solo movimiento: `r-aura`, tres manchas que derivan detrás del encabezado (quieta con «reducir movimiento»).
  - Paletas `r-paleta-marea` y `r-paleta-arcilla` (bosque por defecto) y ocho tonos `r-tono-…` para las teselas.
  - `npm run contraste` revisa también la línea remanso: sus tokens en las tres paletas y la tinta de cada tono.
- **Vitrina**: `remanso.html`, con una app de autocuidado inventada («Orilla») y el selector de paleta.

## v0.32.0 — 2026-11-22

- **`Selector`** (`@lucas-vergara/estilos/consola`, el primer componente de la línea consola): reemplaza al `<select>` nativo, cuya lista abierta dibuja el sistema y se veía como HTML sin estilo en el cuadro para escribir. Botón con ícono, texto y flecha; menú `.co-menu-opciones` con la opción elegida marcada (✓), una nota opcional por opción y la activa resaltada; se abre hacia arriba si abajo no cabe. Teclado: flechas, Inicio/Fin, Enter o espacio, Escape y saltar por letra. Prop `campo` para la forma de campo de formulario (`.co-selector-campo`, ancho completo y 36 px).
- **Interruptor** `.co-interruptor` (`role="switch"`, `aria-checked`), con `.co-interruptor-confirmar` para confirmar en el mismo lugar; skills desactivadas (`.co-skill.desactivada`, `.co-skill-interruptor`), `.co-plugin`.
- **Diff**: `.co-cambio-nota` (p. ej. «Archivo binario»).
- La tarjeta de permiso ya no depende de una clase de proyecto para su subtítulo.
- **Vitrina**: los selectores del cuadro para escribir usan `Selector`.

## v0.31.0 — 2026-11-22

Línea consola, fase 4 del panel de proyectos. Solo clases nuevas:

- **Permiso mientras trabaja un agente**: `section.co-permiso` (borde ámbar, `header` con el título y el detalle; la vista en `.co-permiso-vista`, `.co-permiso-plan` o un `.co-diff`; `.co-permiso-motivo` para decir por qué se niega; `.co-permiso-acciones`). En el hilo, la decisión queda como `.co-permiso-paso` (`.negado`).
- **Marca en la lateral**: `.co-marca-sesion` (punto que late: respondiendo) y `.co-marca-sesion.espera` (ámbar: espera tu permiso).
- **Tareas programadas**: `.co-reloj` (aviso con acción), el formulario `.co-programar` (`.co-programar-ancho`, `.co-programar-fila`, `.co-programar-acciones`, `.co-dias`, `.co-en-linea`) y la lista `.co-programadas` > `.co-programada` (`.pausada`, `.co-programada-titulo`, `-texto`, `-resumen`, `-acciones`, `.co-historial`).
- **Vitrina**: pregunta de permiso y marca de espera en la sesión de ejemplo.

## v0.30.0 — 2026-11-22

Línea consola, para revisar lo que hizo un agente (fase 3 del panel de proyectos). Solo clases nuevas:

- **Cambios por pedido**: `details.co-diff.co-cambios` (cabecera con `.co-cambios-cuenta` y el total +/−) con un `details.co-cambio` por archivo (`.co-cambio-fila` con `.co-diff-archivo`, chip «nuevo» y `.co-cambio-cuentas`), trozos con `.co-trozo-separador` («⋯ línea 12»).
- **Traza**: `.co-traza` (tabla de pedidos con `.co-traza-pedido`, `.co-traza-error`, fila `.co-traza-detalle`) y `.co-traza-linea`, las herramientas en una línea de tiempo (`.co-traza-nombre`, `.co-traza-pista` > `i` con `left`/`width` en %, `.co-traza-ms`, `li.con-error`).
- **Vista de una sesión**: `.co-sesion-vistas` (el segmentado Conversación / Traza a la derecha de la cabecera) y `.co-sesion-ancha`.
- **Lista de skills**: `.co-skills` > `.co-skill` (`.co-skill-fila` con `.co-skill-nombre`, chip y `.co-skill-descripcion` en dos líneas; `.co-skill-detalle` y `.co-skill-cuerpo` para el SKILL.md), `.co-buscar` y `.co-conectores`.
- **Vitrina**: cambios por pedido en la sesión de ejemplo.

## v0.29.0 — 2026-11-22

Piezas de la línea consola para conversar con Claude desde el panel de proyectos (fase 2):

- **Lateral con capa interior** (`.co-lateral` > `.co-lateral-interior`): el contenido se desliza dentro de una capa 24 px más ancha y la barra de desplazamiento queda fuera de la vista en cualquier navegador. Algunos Chrome ignoran `scrollbar-width` y `::-webkit-scrollbar`, y la franja de la barra se veía sobre la lateral. **Cambio de estructura**: el contenido de la lateral va ahora dentro de `.co-lateral-interior`.
- **Espacios con sus sesiones**: `.co-espacio` > `.co-espacio-fila` (la carpeta, que se pliega, y un `+` que aparece al pasar el cursor, `.co-espacio-nueva`) y `.co-sesion-item`; `.co-boton-item` para ítems que son botones; `.co-vacio-sub`.
- **Respuesta en bloques**: los pasos sin texto (pensar y usar herramientas) van en un `details.co-pensamiento` con `.co-resumen-trabajo` («Pensó y usó 12 herramientas») y `.co-pasos` (`.co-paso-pensamiento`, `.co-herramienta`). Mientras responde, `.co-latido` y `.co-esperando`.
- **Markdown de las respuestas**: `.co-md` (párrafos, listas, títulos, citas), `.co-codigo` y `.co-tabla`.
- **Cuadro para escribir**: `.co-selector-fijo` (el espacio de una sesión que ya existe), `.co-detener` (el botón de enviar pasa a detener).
- **Sesión**: `.co-sesion-cabecera`, y `.co-bienvenida` con `.co-sesion-nueva` para una sesión nueva (saludo y cuadro para escribir al centro).
- Las listas de la lateral no se ensanchan con un título largo (`grid-template-columns: minmax(0, 1fr)`) y el contenido de `.co-principal` se alinea arriba.

## v0.28.0 — 2026-11-22

- **Línea consola** (`lineas/consola.css`, bajo `<body class="consola">`), para herramientas en las que se trabaja con agentes (sesiones, conversación, automatización) y además se muestran datos. Nació al rediseñar el panel de proyectos imitando la app de escritorio de un harness de agentes:
  - **Oscura por defecto, clara opcional**: fondo `#151517`, barra lateral gris pizarra `#343a43` con un velo azul y violeta, controles y cuadro para escribir un poco más claros (`--control`, `--compositor`), letras claras. El claro usa la misma estructura sobre blanco.
  - **Casi sin bordes**: una línea interior de media opacidad (`--control-linea`) en tarjetas, botones, campos y chips; esquinas de 16 px en tarjetas y 20 px en el cuadro para escribir.
  - **DM Sans** (y DM Mono para código y herramientas), en prueba para ver si gusta.
  - **Estructura** `co-app`: `co-lateral` (marca con sello, «Nueva sesión», ítems, grupos plegables, pie con la cuenta y el tema; panel sobre el contenido bajo 900 px), `co-principal` y `co-barra` con la ruta.
  - **Sesión con un agente**: burbuja del usuario, «Pensó 14 s» plegable, herramientas usadas, diff por turno y el cuadro para escribir con selectores de espacio, permisos, modelo y esfuerzo, y el botón de enviar redondo.
  - Viste las clases de la línea panel (tarjetas, botones, campos, segmentado, chips, tablas, avisos) solo bajo `.consola`: los demás proyectos no cambian.
- **`BotonTema`** recibe `predeterminado` (`"light"` por defecto, `"dark"` en consola), `clave`, `className` y `tamano`. Sin props, igual que antes.
- **`npm run contraste`** revisa también los tokens de la línea consola en ambos temas.
- **Vitrina**: página `consola.html`.

## v0.27.0 — 2026-11-19

- **Módulo grilla** (`grilla.css` y `@lucas-vergara/estilos/grilla`), el primer módulo que no es una línea: sirve dentro de cualquiera. Sale del archivo de Figma «franservice · Sistema de grillas y secciones», donde Claude propuso dos estilos de grilla para el editor de franservice:
  - **A · editorial** (`variante="editorial"`): 12 columnas con separación fija de 24 px (14 px en celular). El aire se arma dejando columnas vacías, no cambiando la separación, así todo queda alineado a las mismas columnas.
  - **B · celdas** (`variante="celdas"`): las mismas 12 columnas sin separación; cada columna es una celda con línea fina y 24 px de relleno (14 en celular), y la grilla lleva una cabecera mono opcional (número y tipo). `relleno={false}` deja que una foto o un video llene su celda.
  - En celular (≤ 900 px), A cae a 4 columnas y B a 2: `Celda` redondea `anchoCelular` a cuartos o mitades de las 12 columnas (`anchoCelularGrilla`).
  - Colores y letras con respaldo en los tokens (`--borde`, `--tinta-3`) y en la línea sitio diseñadora (`--sd-linea`, `--sd-mono`, `--sd-tenue`); un proyecto con estilos propios los fija con `--grilla-linea`, `--grilla-mono` y `--grilla-tenue`.
- **Vitrina**: sección «Grillas» con selector A / B en la página de la línea sitio diseñadora.

## v0.26.0 — 2026-11-18

- **Cuatro maneras de encender una luz** (línea luz), pedidas para la app de hábitos e inspiradas en la pantalla de carga de los Xiaomi: `destello` (la de siempre, por defecto), `pulsos` (tres ondas suaves que se alejan y el color que entra a latidos), `carga` (un arco brillante con una punta de luz da la vuelta mientras el color sube desde abajo) y `completa` (la carga y, al cerrar el círculo, dos pulsos). `Luz` recibe `encendido`; para muestras sin `Luz`, `claseLuz` y `CapasEncendido`. Listas y textos en `ENCENDIDOS_LUZ`, `NOMBRES_ENCENDIDO_LUZ`, `NOTAS_ENCENDIDO_LUZ` y `DURACION_ENCENDIDO_LUZ`. Clases `.l-encendido-<forma>` y capas `.l-efecto` (`.l-onda`, `.l-arco`, `.l-punta`). Sin `encendido`, todo se ve igual que antes. Con «reducir movimiento», la luz se prende sin animación.
- `Luz` ya no limpia `.l-destellando` con `onAnimationEnd`, sino con un reloj según la duración de cada encendido; apagar corta la animación.
- **Vitrina**: selector «Encendido» en «Fondo y orden» de la página de la línea luz.

## v0.25.1 — 2026-12-03

Parche sobre v0.25.0 (rama `v0.25.x`), para el monitor de precios sin traer las versiones siguientes.

- **`GraficoLinea` con `escala`** (`{ paso, tramos }`) y la función **`escalaFija`**: varios gráficos con la misma amplitud en el eje Y, cada uno desde donde le toca (p. ej. 4 tramos de $1.000). Si la variación no cabe, el paso crece y `ampliada` lo dice, para avisarlo. Sin `escala`, todo sigue igual. Pedido de Etex: $5 de diferencia se veían tan grandes como $2.000.

## v0.25.0 — 2026-11-12

- **Modo oscuro del acento verde, más claro y en gris neutro.** El anterior (`#0f1210` de fondo, casi negro con tinte verde) se veía demasiado intenso y el tinte verde de los grises, extraño. Ahora fondo `#1b1c1e`, tarjetas `#232427`, campos `#2c2d30`, con texto, bordes, grilla y ejes en grises sin tinte. El verde del acento baja un poco su brillo (`#5fd885` → `#66d48c`) y «bueno» lo sigue. Contraste verificado: el texto más tenue da 5,1:1 sobre los campos. Elegido entre tres variantes (A, B, C de más oscura a más clara) probando en el monitor de precios.

## v0.24.0 — 2026-11-12

- **`AvisoRebote`**: un aviso que rebota por la pantalla como el logo del DVD y cambia de color en cada choque, sin bloquear clics. Se quita pasando al tema oscuro y volviendo al claro (queda guardado en el navegador con `clave`), o `quitarCon="nunca"`. Con «reducir movimiento» queda quieto. Trae sus estilos en línea, así que sirve en cualquier línea. Nació como «Contacta a Lucas» en el monitor de precios.
- **Vitrina**: sección «Aviso que rebota» en la página de la línea panel.

## v0.23.0 — 2026-11-08

- **Acento petróleo** (`acentos/petroleo.css`): azul verdoso hondo (`#0f6e7a`, 5,9:1 sobre blanco) con tinta y superficies oscuras teñidas de petróleo. Deja el verde para «bueno» y para los colores de material. Nació en Datos Reciclaje, al revisar paletas para panel2. Paletas de gráficos pendientes del validador de dataviz.
- **panel2**: un acento puede fijar el marco con `--plano-panel2` (petróleo usa un gris frío azulado, `#eef2f3`). Sin esa variable, todo sigue igual que en v0.21.0.

## v0.22.0 — 2026-11-07

- **`ElegirArchivo`** (y `aceptaArchivo`): para subir un archivo, en reemplazo del input nativo. Zona donde arrastrarlo, con un botón que abre el selector del sistema (el input queda oculto pero se enfoca con el teclado y lo leen los lectores de pantalla). Estados: arrastrando, ocupado («Leyendo…»), con el archivo elegido y con error. Los archivos que no calzan con `accept` van a `onRechazados`. Clases `.elegir-archivo…` en `base.css` (solo clases nuevas: nada existente cambia). Nació con la carga del archivo de la romana en Datos Reciclaje.
- **Vitrina**: sección «Elegir archivo» en la página de la línea panel.

## v0.21.0 — 2026-11-07

- **Línea panel2** (`lineas/panel2.css`, bajo `<body class="panel2">`), a partir de la exploración de look and feel de Datos Reciclaje (referencias: el refresco «calmer interface» de Linear, Attio). Usa las clases de `base.css` y cambia solo lo que está bajo `.panel2`: los proyectos en la línea panel se ven igual.
  - **La hoja**: barra y lateral se funden con el fondo (gris con un 5 % del acento, sin bordes) y el contenido vive en una hoja blanca con esquinas de 14 px y sombra mínima (`.con-lateral-principal`, o `.contenido` si no hay lateral).
  - **Bloques sin caja**: `.tarjeta` pasa a sección separada por aire y una línea tenue; `.tarjeta-caja` vuelve a la caja. Los indicadores unidos quedan como una fila sin marco.
  - **La página actual** en la lateral, como píldora blanca con sombra mínima; segmentado elegido en tinta, no en acento.
  - **Piezas nuevas**: `.unidad` (la unidad de una cifra, chica y gris), `.proporcion` (barra junto a un número de tabla), `.encabezado` (título y hallazgo a la izquierda, filtros a la derecha) y `.zona-carga` (estado vacío con la acción ahí mismo).
- **Vitrina**: selector Panel / Panel 2 en la página de la línea panel.

## v0.20.0 — 2026-11-05

- **Línea club** (`lineas/club.css`, clases `c-` bajo `.club`), para webs de servicios con membresía o suscripción. Nace de la revisión de [stridechile.cl](https://www.stridechile.cl/) (un run club de Concepción): se tomó el lenguaje, no la marca. Papel cálido con módulos casi negros de esquinas grandes, titulares en Outfit apretados con una frase en degradé, cifras condensadas en Instrument Sans (precios, pasos, descuentos), botones píldora con flecha en círculo. Piezas: cabecera, hero con nombre gigante detrás de la foto, datos y pasos numerados, pestañas grandes, evento con inscripción por pasos, persona destacada, reseñas, planes (destacado, lo incluido con "+", lo que falta con raya, selector de periodo), agenda del mes, convenios, tienda con libros, banda de enlace, app de miembros en un teléfono (calendario, tarjetas, barras, muro, chat), preguntas, cierre con foto fundida, pie, botón flotante y diálogo.
- **Cuatro paletas** de degradé: neón (por defecto), brasa, lima y marea. Cada una con un degradé vivo para el asfalto y uno hondo para el papel; los hondos tienen 3,9:1 o más sobre el papel (en Stride, el cian sobre el papel queda en 1,5:1).
- **`@lucas-vergara/estilos/club`**: `iniciarClub` (el único momento de movimiento: palabras que entran desenfocadas, `data-c-palabras` y `data-c-revelar`; sin script todo se ve y respeta "reducir movimiento"), `IndicadorPasos`, `Telefono` y `useProgresoFijo`.
- **Vitrina** `club.html` con un club de ejemplo inventado (Roca, escalada en Valdivia) y selector de paleta; enlazada desde las demás páginas.

## v0.19.0 — 2026-11-04

- **Tres veces más colores para las luces** (de 8 a 24), pedidos para la app de hábitos: cada color vivo suma un tono claro (maíz, durazno, chicle, lavanda, cielo, agua, aguamarina, pistacho) y uno hondo (ocre, tomate, frambuesa, uva, añil, petróleo, esmeralda, oliva). Siguen siendo luces: claros y hondos tienen saturación suficiente para el halo sobre el papel y sobre el negro del reposo. Tokens `--l-<nombre>` y clases `.l-color-<nombre>`.
- **`COLORES_LUZ`** (`@lucas-vergara/estilos/luz`), con `COLORES_VIVOS_LUZ`, `COLORES_CLAROS_LUZ`, `COLORES_HONDOS_LUZ`, el tipo `ColorLuz` y `NOMBRES_COLOR_LUZ` (con tildes, para mostrar).

## v0.18.0 — 2026-11-04

- **`Carrusel3D` con `ajustar`: un deslizamiento corto pasa a la siguiente tarjeta.** Antes, arrastrar un ancho de lienzo giraba un radián: con 4 tarjetas había que deslizar casi un ancho y medio para pasar una, mucho en un celular, y un gesto corto volvía a la misma. Ahora basta con un gesto claro hacia el lado (más de un 15 % del ancho, al menos 48 px, y más horizontal que vertical); cada 80 % del ancho, o un gesto rápido y largo, suma otra. Hacia la izquierda trae la siguiente (en el eje horizontal, hacia arriba). Tocar y la rueda siguen igual. Sin `ajustar` (o con `autoGiro`) no cambia nada.
- **`pasosDeslizar`** (`@lucas-vergara/estilos/3d`): la cuenta anterior como función pura, para quien arme su propio carrusel.
- Ajustado en Placa (la app de mascotas), probando en el celular.

## v0.17.0 — 2026-11-04

- **Órdenes con forma hasta 10 luces** (antes 8), para la app de hábitos: equilibrio suma 4 sobre 5 y 3-4-3; figuras, una flor de ocho alrededor de una (9) y una pirámide 1-2-3-4 (10); piedras, dos jardines nuevos. Círculo y sendero ya servían para cualquier cantidad. `MAX_LUCES` dice cuántas sabe acomodar `acomodarLuces`.

## v0.16.0 — 2026-11-02

Fondos y órdenes para la línea luz, a partir de la vista Hoy de la app de hábitos.

- **Encendido lento por defecto**: el color llena la luz en ~1,4 s y el halo crece en ~2,2 s (`--l-encender`, `--l-halo`, `--l-curva-luz`); apagar sigue siendo rápido. El degradado de la luz encendida pasa a `::before` para poder animarlo. El ✓ (`.l-marca`) queda opcional y ya no se recomienda: encendida basta.
- **Fondos** (`@lucas-vergara/estilos/luz`): `CapaFondo` pinta uno de 14 fondos detrás de las luces en una capa `.l-fondo` (`.l-fondo-fijo` para la ventana entera). Agua (piscina, piscina al atardecer, estanque, reflejo en el muro, gotas), gradientes (amanecer, niebla, aurora, respiración, hora del día) y materia (madera clara, arena rastrillada que rodea las luces, papel washi). Lo que se mueve lo hace muy despacio y solo mientras se ve; respeta "reducir movimiento". En reposo el fondo se apaga. `.l-con-fondo` deja ver el fondo a través de las luces apagadas.
- **Órdenes con forma**: `acomodarLuces` (o el hook `useAcomodoLuces` con `lugarDeLuz`) pone cada luz en un punto según cuántas hay (1 a 8) y la forma del tablero: equilibrio, figuras, círculo, piedras y sendero, además de las filas de siempre. Elige el tamaño de luz más grande que no tape a otra ni a su nombre. Tablero: `.l-tablero.l-forma`.
- **`Luz`**: el botón que se enciende, con su destello, como componente.

## v0.15.0 — 2026-10-27

Navegación lateral para la línea panel, a partir de la app de inteligencia de datos de reciclaje (radar), tomando como referencia el "mini variant drawer" de MUI.

- **`NavegacionLateral`**: grupos con ícono y secciones anidadas, plegados hasta que se abren. El grupo de la página actual se marca aunque esté plegado, y uno de una sola sección es un enlace directo. Funciona sin enrutador: recibe `rutaActual` y, opcionalmente, un componente `Enlace`. También se exportan `useLateralCompacta`, `usePantallaAngosta` y `grupoDe`.
- **Expandida o compacta**: `.con-lateral` y `.con-lateral.compacta`, de 240 a 64 px con transición. En modo compacto solo se ven los íconos, y abrir un grupo expande la lateral.
- **Una sola pieza con la barra**: `.barra.barra-app` comparte fondo (`--fondo-app`) y borde con la lateral, y `.boton-menu` y el logo quedan sobre la columna de íconos.
- **Bajo 900 px** la lateral es un panel que se abre desde la barra y se cierra con Escape o tocando fuera (`.lateral-fondo`).
- Solo clases nuevas: los proyectos que no usan la navegación lateral se ven igual.

## v0.14.0 — 2026-10-27

Menos ruido y un look más actual en la línea panel, a partir de la exploración del monitor Sodimac (referencias: Stripe, Linear, Plausible, Our World in Data, FT Visual Vocabulary, Tufte y Few).

- **Inter con tamaño óptico**: el enlace de la fuente pasa a `Inter:opsz,wght@14..32,400..700`; las cifras grandes y los títulos usan el corte de pantalla (ver README).
- **`Ayuda`**: ícono (i) junto a un título, con la definición o la metodología en un tooltip (cursor o foco). Reemplaza las notas largas bajo los títulos, que quedan para el hallazgo.
- **`LineaTiempo`** y `.linea-tiempo`: cambios agrupados por día, con la fecha a la izquierda.
- **Indicadores unidos** (`.indicadores.indicadores-unidos`): una sola tarjeta con divisores finos en lugar de una caja por cifra. `Indicador` acepta un `ReactNode` como etiqueta (p. ej. con `Ayuda`).
- `Variacion` con `chipPorcentaje`: el chip lleva solo el porcentaje ("▲ 10,1%") y el monto pasa al texto ("+$670 vs. el 28 sept").
- `Sparkline fluido`: relleno en degradado y punto en el último valor.
- `GraficoLinea`: grilla punteada y nuevas opciones `cifra` (la cifra de hoy bajo el título, que pasa a etiqueta), `etiquetaFinal` (punto y valor al final de cada serie), `area` (degradado bajo la serie), `tope` (línea con el máximo real, p. ej. 72 tiendas) y `marcas` (cantidad de marcas del eje Y). `titulo` acepta un `ReactNode` en los tres gráficos.
- **Mapa de calor** en la biblioteca (`.calor`, `.calor-celda`, `.calor-fila-titulo`, `.calor-final`, `.calor-leyenda`): celdas con aire y esquinas redondeadas, y al final de cada fila cómo quedó. La paleta divergente clara (`--div-*`) baja un tono: lo "igual" casi desaparece y el rojo más fuerte deja de dominar.
- Tablas: encabezados con línea más suave, `.tenue` para columnas secundarias, `tr.grupo` para filas de grupo con subtotal y `.boton-marca` (estrella de favorito que aparece al pasar el cursor y queda fija si está marcada).

## v0.13.0 — 2026-10-27

Pulido de la línea panel en escritorio, a partir del monitor Sodimac.

- **Página más ancha y alineada**: `.contenido` pasa de 1200 px a `--ancho-pagina` (1440 px) con un margen lateral fluido `--margen-pagina` (16–40 px). La barra superior usa la misma columna, así el logo queda alineado con el contenido (antes iba pegado al borde). Las dos variables se pueden sobrescribir en `:root` desde el proyecto.
- La línea de `.barra-pestanas` queda del ancho de las tarjetas; antes sobresalía 16 px por lado.
- **Cifras más firmes**: el h1 y `.indicador-valor` pasan a peso 650 con un interletrado más cerrado (−0,022em y −0,03em). Requiere Inter en rango variable (`wght@400..700`); el README ya lo indica.
- **Títulos de tarjeta con más jerarquía**: `.tarjeta-cabecera h2` a peso 650, con más aire entre la cabecera y el contenido.
- `.chip.chip-contorno`: chip liviano, solo con borde fino, para listas largas de nombres. Si es enlace, toma el acento al pasar el cursor.
- Tablas: todas las filas se iluminan levemente al pasar el cursor; las clicables, como antes.
- Modo oscuro: las tarjetas llevan un brillo interior de 1 px arriba.
- `GraficoBarras`: barras con radio de 4 px y nueva opción `destacarMaximo`, que deja solo la barra más alta en color pleno y el resto al 60 %.

## v0.12.1 — 2026-10-27

- Línea panel: la leyenda de los gráficos (`.leyenda`) pasa a varias líneas cuando no cabe y cada serie queda en una sola línea. Con 3 o 4 series se salía de la pantalla en el celular (visto en el monitor Sodimac).

## v0.12.0 — 2026-10-24

- **Nueva línea "luz"** (`lineas/luz.css`, clases `l-` bajo `.luz`): interfaces de tocar y encender, inspiradas en la sensación del Every Day Calendar de Simone Giertz. Papel claro y cálido de día; **reposo** (`.l-reposo`) casi negro, con las luces tenues, para pantallas que pasan el día dormidas. Luces grandes (`.l-luz` con `aria-pressed`) con halo de su color, ✓ de cumplido (`.l-marca`) y destello corto al encender (`.l-destellando`); calendario de puntos (`.l-calendario`, `.l-punto`) para la semana, el mes o el año; filas por hábito (`.l-fila`); ocho colores (`.l-color-ambar` … `.l-color-lima`) o `--l-color` desde los datos. Nació con el proyecto de hábitos.
- Vitrina: página `luz.html`, con control de día, reposo y "dormir a los 8 s".

## v0.11.0 — 2026-10-23

Reglas adoptadas tras revisar dos skills de diseño externas (Impeccable y Taste); ver PREFERENCIAS.md.

- Tokens de movimiento: `--dur-rapida` (150 ms), `--dur` (200 ms), `--dur-lenta` (400 ms) y `--curva` (desaceleración, sin rebote). La línea panel los usa en todas sus transiciones (antes 120–180 ms sueltos).
- Línea panel: la selección de texto, el cursor de texto y las barras de desplazamiento toman la paleta; títulos con `text-wrap: balance` y notas y estados vacíos con `text-wrap: pretty`.
- Línea sitio: interletrado de `.s-display` y de la marquesina de −0,045em a −0,04em.
- Acento verde: `--tinta-3` claro de `#6a746e` a `#67716b` (sobre `--plano` quedaba en 4,44:1; ahora 4,64:1).
- `npm run contraste`: revisa los pares de tokens con cada acento y en ambos temas.
- README: cómo revisar una pantalla (contraste, tres anchos, casos extremos).

## v0.10.0 — 2026-10-15

- `Carrusel3D`: eje `horizontal` (gira como rueda, arriba y abajo), `proporcion` de las tarjetas (p. ej. 2/3 para fotos de producto), `ajustar` (se detiene con una tarjeta al frente), `rueda` (rueda del mouse sobre el lienzo, una tarjeta por paso), `activo` y `onActivo` para sincronizarlo con una ficha o una lista, y tocar una tarjeta la trae al frente. Las tarjetas lejos del frente se oscurecen.

## v0.9.0 — 2026-10-15

- `Silueta3D`: estilos `cromo` (metal oscuro iridiscente con dos luces de color que giran) y `holograma` (translúcido con bordes que brillan, barrido y cortes de glitch; tocar provoca uno), además de `neon`. Nuevos: `ondean` (formas que cuelgan y se mecen como cintas), `aleteo` (amplitud) y `colorSecundario`. Bisel en los bordes para cromo y holograma.
- Vitrina 3d: selector de estilo en la escena Silueta.

## v0.8.0 — 2026-10-15

- `@lucas-vergara/estilos/3d`: `Silueta3D`, que convierte trazos SVG (formas, líneas y nodos) en un objeto con volumen y contorno de neón que se dibuja al aparecer y al tocarlo; las formas indicadas en `aletean` se mueven como alas. Por defecto usa la tinta y el destello de la paleta; acepta colores propios (p. ej. los de una marca).
- Vitrina 3d: escena "Silueta" con una mariposa genérica.

## v0.7.0 — 2026-10-15

- **Nueva línea "3d"** (`lineas/3d.css`, clases `td-`, sobre la línea sitio): escenarios en caja, a todo el ancho y con recorrido por scroll; escena y texto lado a lado; panel translúcido para texto sobre la escena; selector de opciones.
- `@lucas-vergara/estilos/3d`: escenas nuevas `Orbe3D` (degradado con ruido en shader), `Vidrio3D` (vidrio con refracción y dispersión sobre un texto), `Particulas3D` (nube que se transforma entre esfera, cubo, toro, ola y espiral), `Terreno3D` (paisaje de puntos o malla), `Bloques3D` (piso de columnas), `Carrusel3D` (tarjetas en cilindro que se arrastran) y `Tunel3D` (túnel que avanza con el scroll). Se exportan `usarEscena`, `avanceEnPantalla`, `avanceRecorrido` y `texturaTexto` para escenas propias. Las texturas con texto se redibujan cuando cargan las fuentes.
- Vitrina: página `3d.html`. En `sitio.html` el hero ya no lleva el objeto 3D (ahora vive en la línea 3d); la paleta por defecto de la vitrina es grafito y va primera en el selector.

## v0.6.0 — 2026-10-15

- Línea sitio: **paletas** `s-paleta-indigo` (por defecto), `grafito`, `ciruela`, `coral`, `bosque`, `oceano` y `arena`. Todas claras; cada una trae su acento para el modo noche. Se ponen en `<body>` o en un contenedor y las secciones `.sitio` de adentro las heredan (los colores salen de variables `--p-…`).
- `Objeto3D` y `Grilla3D` toman los colores nuevos al cambiar de paleta o de modo noche (antes los leían una sola vez).
- Vitrina de la línea sitio: selector de paleta abajo a la izquierda; se recuerda en el navegador.

## v0.5.0 — 2026-10-15

- Línea sitio: se quita el cursor propio (punto que sigue al puntero en toda la página; clase `s-cursor`). `Cursor` queda solo para sitio diseñadora y su prefijo por defecto pasa a `"sd"`. `Proyecto` ya no marca su medio con `data-cursor`.
- Vitrina de la línea sitio: contenido genérico, sin nombres de personas ni referencias; ya no parece un portafolio personal.

## v0.4.0 — 2026-10-15

**Cambio que rompe:** la línea "sitio" anterior pasa a llamarse **"sitio diseñadora"** (creada junto con Franservice, https://franservice.cl): archivo `lineas/sitio-disenadora.css`, alcance `.sitio-disenadora`, clases `sd-…`, variables `--sd-…`, variante `sd-claro`. Quien la usaba debe renombrar clases (`s-` → `sd-`) o quedarse en v0.3.0. Ningún proyecto la usaba.

**Nueva línea "sitio" oficial**, clara por defecto, a partir de la revisión de 20 portafolios (ver PREFERENCIAS.md):
- `lineas/sitio.css`: paleta de día (índigo + amarillo de destello) y variantes `s-oscuro` y `s-simple`; tipografía Bricolage Grotesque + Geist; cabecera que se esconde al bajar; navegación en píldora; avatar; hero con fondo vivo; entrada al sitio; telón entre páginas; proyectos en marco de navegador; scroll horizontal; barra de progreso; tarjetas inclinables; botones magnéticos; y lo rescatado de sitio diseñadora (marquesina, galería editorial, lista de servicios, flotante, aviso, cursor).
- `@lucas-vergara/estilos/sitio`: `Entrada`, `Telon` + `irCon`, `NavPildora` + `useSeccionActiva`, `Avatar`, `FondoAnimado` (manchas, malla, ondas), `MarcoNavegador`, `Proyecto`, `Ola`, `sonidos` + `BotonSonido` (Web Audio, apagados por defecto), `iniciarInteracciones`. `iniciarMovimiento` suma scroll horizontal, progreso y cabecera ocultable. `Palabras`, `Acento` y `Cursor` aceptan `prefijo` ("s" o "sd").
- `@lucas-vergara/estilos/3d` (requiere `three`, dependencia opcional): `Objeto3D` (burbuja, nudo, anillos; rebota al tocarlo) y `Grilla3D`.
- `Palabras`: la puntuación pegada a una palabra destacada ya no se separa.
- Vitrina: `sitio.html` (línea nueva) y `sitio-disenadora.html` (la anterior).

## v0.3.0 — 2026-10-15

- **Licencia nueva: MIT con atribución visible.** Quien use la biblioteca en una web o app pública debe mostrar "Estilos: Lucas Vergara" enlazado al repo (pie de página o página de créditos). Rige desde esta versión.
- `<CreditoEstilos />` y la clase `.credito-estilos` (en `tokens.css`, sirve en todas las líneas; en la línea sitio va en mono mayúscula).
- Huella: comentario `/*! … */` y variable `--estilos-lv` con la versión, que sobreviven a la minificación.
- Sin cambios visuales en las líneas panel y sitio.

## v0.2.1 — 2026-10-15

- Los imports internos llevan extensión `.js`: el paquete también funciona en Node ESM estricto (SSR, pruebas), no solo con Vite o Next. Sin cambios visuales.

## v0.2.0 — 2026-10-15

Nueva **línea sitio** (webs de presentación), con ideas del rediseño de Franservice. Sin cambios en la línea panel.

- `lineas/sitio.css`: paleta oscura (y variante `.sitio-claro`), tipografía display (`s-display`, `s-titulo`, `s-manifiesto`, `s-wordmark`, `s-etiqueta`, `s-acento`), cabecera con desenfoque, píldoras, campos con línea inferior, hero con segmentos de progreso y REC, galería editorial de 12 columnas, lista de servicios, marquesina, botón flotante, aviso, menú móvil, cursor propio, trazo que se dibuja, movimiento con el scroll y transiciones de página.
- `@lucas-vergara/estilos/sitio`: `Palabras`, `Acento`, `Cursor`, `iniciarMovimiento` / `SCRIPT_MOVIMIENTO`, `conTransicion`.
- Dentro de `.sitio`, los tokens comunes toman los colores del sitio: se puede mezclar con la línea panel.
- `lineas/panel.css`: alias de `base.css` con nombre de línea.
- Vitrina: página nueva `sitio.html`.

## v0.1.0 — 2026-10-15

Primera versión, extraída de monitor Sodimac (meyer/scrap2.0/web) sin cambios visuales.

- Tokens comunes (`tokens.css`) y acentos `verde` (Sodimac, radar de reciclaje) y `azul` (monitor de proyectos, oportunidades).
- Clases de la línea panel (`base.css`).
- Componentes React y gráficos con Recharts.
- Puente para Tailwind v4 (`tailwind.css`).
- Respecto de Sodimac: `Frescura` acepta `umbrales`; `GraficoBarras` acepta `textoVacio`; `GraficoLinea` acepta `textoSinRespaldo`; los íconos de los gráficos son SVG propios (sin lucide).
