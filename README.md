# UniVision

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
- resultados: contiene un título descriptivo y un
