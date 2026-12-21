Somos Lucía Ruiz, Andrea Briones y Judith Barea
# UniVision

UniVision es una aplicación móvil, compatible con Android, diseñada por nuestro equipo para centralizar y facilitar la búsqueda de universidades y grados universitarios en España. Nuestra plataforma integra en un único lugar datos relevantes y actualizados como notas de corte, ramas de estudio, asignaturas, ubicación, enlaces oficiales, etc., junto a la opinión de estudiantes reales. Además, brinda una herramienta de comparación entre titulaciones y centros y un sistema de valoraciones. 

#Acceso UniVisión

En la primera pantalla se ha diseñado la interfaz de inicio de sesión y además va a presentar la aplicación. Está diseñada con LinearLayout dividida en varias secciones:

- cabecera: Titulo de la aplicación.
- imagen: Muestra una simple imagen para introducir la aplicación.
- Eslogan: Justo debajo de la imagen se muestra el eslogan de la aplicación (Encuentra tu universidad).
- 2 campos: En estos campos que van acompañados de etiquetas descriptivas, el usuario va entrar con el correo y con una   contraseña. Hay una opción por si te has olvidado de la contraseña.
- Botón: Botón para iniciar sesión.
- Crear cuenta: En esta opción un nuevo usuario se puede registrar.

#Registro UniVisión

Es la segunda pantalla se ha diseñado la interfaz del registro para que los nuevos usuario puedan crearse una cuenta en la aplicación. Está diseñada con LinearLayout dentro de un ScrollView, que va permitir el desplazamiento y que está dividida en varias secciones:

- cabecera: Titulo de la pantalla junto a un icono de una flecha para volver al inicio.
- 5 campos: Campos que van acompañados de etiquetas descriptivas, el usuario rellena esos campos para crear la cuenta.
- Selector de etapa: Son dos opciones para indicar si el usuario es futuro estudiante o estudiante universitario.
- Botón: Botón para completar el registro.
- Iniciar sesión: En esta opción un usuario que ya tenga una cuenta puede ir a el inicio de sesión.

#Inicio UniVisión

Es la tercera pantalla, es la interfaz que se ha diseñado para explorar, buscar y filtrar universidades dentro de la aplicación. Está diseñada con ConstraintLayot y utiliza un NestedScrollView para permitir el desplazamiento del contenido, y esta dividida en las siguientes secciones:

- cabecera: Muestra el título y el subtítulo de la pantalla acompañados de un icono de una brújula.
- Barra de búsqueda: Permite escribir las búsquedas e incluye un acceso directo a los filtros con iconos.
- Filtros: Son varias etiquetas varias organizadas de forma automática con Flow, para filtrar por tipo de universidad y por    ubicación.
- Encabezado de resultados: Presenta el título de la lista de resultados junto a una opción desplegable para ordenarlos.
- Tarjetas de universidades: Muestra cada universidad en una tarjeta con MaterialCardView junto a una fotografía del campus,   etiqueta de tipo de centro, botón para marcar como favorita, nombre, ciudad y valoración con puntuación.
- Navegación principal: En una barra interior fija que esta en todas las pantallas (exceptuando el inicio y el registro) que 
  mediante 4 opciones va permitir al usuario navegar por las diferentes secciones del aplicación.
  
#Búsqueda de universidades

Esta actividad está dividida en dos: una zona para explorar las universidades y otra para navegar dentro de la aplicación. Respecto a la primera, se compone de un LinearLayout con seis secciones:

- cabecera: aquí se incluye el título y una frase indicando qué se hace en esta actividad junto a un ícono.
- barra de búsqueda: se muestra una sección para introducir datos para la búsqueda, junto a un ícono para iniciar la búsqueda.
- filtros de universidades: es una sección con botones para añadir filtros a la búsqueda antes de iniciarla.
- resultados: contiene un título descriptivo y, a la derecha, una opción para ordenar la lista con una flecha hacia abajo.
- universidad resultante 1: tarjeta con la fotografía del campus, una etiqueta con el tipo de centro, un botón de favorito arriba a la derecha y, debajo, el nombre, la ciudad con un ícono de ubicación y la puntuación con una estrella.
- universidad resultante 2: tarjeta con la misma estructura que la anterior, para mostrar otra universidad.
  
Todo esto está dentro de un NestedScrollView para poder desplazarse por los resultados. La segunda zona es la navegación, una barra fija abajo con cuatro botones con ícono y texto: Inicio, Universidades (resaltado porque es donde estamos), Grados y Perfil.

#Búsqueda de grados

Esta actividad tiene la misma estructura que la anterior: un ConstraintLayout con un NestedScrollView para explorar y la barra de navegación abajo. Dentro del scroll hay un LinearLayout con las siguientes secciones:

- cabecera: muestra el título ("Elige tu camino") y la frase "Descubre el grado ideal para ti" junto a un ícono de brújula.
- barra de búsqueda: muestra el texto "¿Qué te gustaría estudiar?" con una lupa a la izquierda y un ícono de filtros a la derecha.
- filtros por categoría: etiquetas organizadas con Flow para filtrar por rama: Ingeniería, Salud, Ciencias, Artes y Ciencias Sociales.
- resultados: título descriptivo que encabeza la lista.
- grado resultante 1: tarjeta con un ícono de código, el nombre con una flecha, la universidad, la categoría y la nota de corte.
- grado resultante 2: tarjeta con un ícono de cerebro, el nombre con una flecha, la universidad, la categoría y la nota de corte.
- grado resultante 3: tarjeta con un ícono de paleta, el nombre con una flecha, la universidad, la categoría y la nota de corte.

La barra de navegación es la misma, pero aquí el botón resaltado es Grados.

#Detalle de universidad

Esta actividad muestra la información completa de una universidad. Se compone de un ConstraintLayout con un NestedScrollView para el contenido y una barra de acciones fija abajo. Dentro del scroll hay un LinearLayout con las siguientes secciones:

- campus: fotografía grande con una flecha para volver arriba a la izquierda, un botón de favorito arriba a la derecha y una etiqueta abajo con la zona del campus.
- información general: el nombre de la universidad y, debajo, la ciudad y el tipo de centro separados por un punto.
- estadísticas: tres datos con ícono, número y etiqueta: grados, valoración sobre 5 y facultades.
- descripción: un título ("Un campus lleno de posibilidades") y un texto breve sobre la universidad.
- opinión 1: avatar con iniciales, autor y grado, cinco estrellas y su comentario.
- opinión 2: avatar con iniciales, autor y grado, cinco estrellas y su comentario.
- barra de acciones: dos botones fijos abajo: "Web oficial", con un ícono de enlace, y "Ver grados", con una flecha.


#Detalle del grado

Esta actividad muestra la información completa de un grado universitario. Se compone de un ConstraintLayout con un NestedScrollView para el contenido y la barra de navegación fija abajo. Dentro del scroll hay un LinearLayout con las siguientes secciones:

- cabecera: muestra el nombre de la aplicación y el título principal.
- presentación del grado: tarjeta destacada con el lema, el nombre del grado y una frase breve, junto a una fotografía de estudiantes a la derecha y un botón de favorito arriba.
- datos clave: fila con cuatro bloques informativos que indican la duración, los créditos, la rama y la modalidad.
- nota de corte: tarjeta destacada en azul claro que muestra Nota de corte, la etiqueta orientativa "Desde · acceso orientativo" y la calificación en grande a la derecha.
- dónde estudiarlo: encabezado con el título de la sección y el contador de resultados a la derecha.
- universidad 1: tarjeta con un recuadro con las siglas, el nombre, la ciudad y el tipo de centro separados por un punto  y su nota de corte a la derecha.
- universidad 2: tarjeta con un recuadro con las siglas, el nombre, la ciudad y el tipo de centro separados por un punto y su nota de corte a la derecha.
- botón de acción: botón principal azul con el texto "Comparar universidades", situado justo encima de la barra de navegación.


#Mi perfil

Esta actividad muestra la información personal y los ajustes del usuario. Se compone de un ConstraintLayout con un NestedScrollView para el contenido y la barra de navegación fija abajo. Dentro del scroll hay un LinearLayout con las siguientes secciones:

- cabecera: muestra el nombre de la aplicación y el título principal "Mi perfil".
- tarjeta de perfil: muestra la fotografía de la usuaria a la izquierda, su nombre completo, su correo electrónico , su curso actual junto a un ícono de birrete y un ícono de lápiz a la derecha para editar los datos.
- mis intereses: encabezado con el título de la sección y el botón "Editar" a la derecha, seguido de etiquetas en azul claro con sus áreas de interés .
- mis favoritos: encabezado con el título de la sección y el contador a la derecha, seguido de dos tarjetas lado a lado: una para los grados y otra para las universidade.
- configuración: título de la sección seguido de una tarjeta con las opciones de ajuste: idioma, notificaciones y cambio de contraseña.


#Comparador

Esta actividad permite comparar dos universidades lado a lado. Se compone de un ConstraintLayout con un NestedScrollView para el contenido y la barra de navegación fija abajo. Dentro del scroll hay un LinearLayout con las siguientes secciones:

- cabecera: incluye una flecha para volver a la izquierda, el nombre de la aplicación y el título principal "Comparador".
- tarjetas comparativas: dos tarjetas situadas en paralelo para cada universidad; la izquierda muestra la fotografía del campus, las siglas, el nombre y la ciudad, mientras que la derecha muestra su fotografía del campus, las siglas, el nombre  y la ciudad .
- tabla comparativa: cuadro con el encabezado en azul claro "De un vistazo", "UPM" y "UPV" seguido de cinco filas con los datos principales:
- Ubicación
- Tipo
- Valoración
- N.º de grados
- Nota de corte media

