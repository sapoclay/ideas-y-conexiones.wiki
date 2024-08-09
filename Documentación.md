Documentación del Proyecto "Ideas y Conexiones" Versión 0.5

Descripción General

"Ideas y Conexiones" es una aplicación que permite a los usuarios crear, visualizar y conectar ideas de manera visual. La aplicación permite añadir bloques de texto (ideas) en un espacio de trabajo y conectarlas mediante líneas, lo que facilita la organización y el análisis de conceptos relacionados. La interfaz es interactiva y ofrece la posibilidad de guardar y cargar mapas de ideas, así como exportar el resultado a un archivo PDF.
Características Principales

    Creación de Ideas: Añade bloques de ideas en la interfaz gráfica.
    Conexión de Ideas: Conecta ideas entre sí para mostrar relaciones.
    Edición: Edita el texto de las ideas y de las conexiones directamente en la interfaz.
    Personalización: Cambia el color de los bloques de ideas.
    Guardado y Carga: Guarda tus mapas de ideas en un archivo JSON y cárgalos en cualquier momento.
    Exportación: Exporta tus mapas de ideas a un archivo PDF.
    Ayuda y Acerca de: Instrucciones de uso incluidas y opción de visualizar la información sobre la aplicación.

Clases Principales
Clase EditableTextItem

Hereda de QGraphicsTextItem y permite la creación de elementos de texto editables dentro de la escena gráfica.
Métodos:

    __init__(self, text, parent=None): Inicializa un elemento de texto editable con interacciones limitadas por defecto.
    mouseDoubleClickEvent(self, event): Permite la edición del texto al hacer doble clic sobre él.
    focusOutEvent(self, event): Termina la edición del texto cuando pierde el foco.

Clase IdeaItem

Hereda de QGraphicsRectItem y representa un bloque de idea en la escena. Este bloque incluye texto editable y es movible, seleccionable y puede cambiar de tamaño en función del contenido.
Métodos:

    __init__(self, number, text, x, y, window): Inicializa un bloque de idea en la posición dada.
    update_size(self, event=None): Actualiza el tamaño del bloque en función del contenido del texto.
    keyPressEvent(self, event): Gestiona eventos de teclado como la confirmación de texto o la eliminación del bloque.
    mouseDoubleClickEvent(self, event): Permite la edición del texto del bloque al hacer doble clic.
    mouseReleaseEvent(self, event): Actualiza las conexiones relacionadas cuando se mueve el bloque.
    set_color(self, color): Cambia el color de fondo del bloque.
    to_dict(self): Serializa el bloque de idea a un diccionario para guardar en JSON.
    from_dict(cls, data, window): Deserializa un bloque de idea desde un diccionario.

Clase ConnectionItem

Hereda de QGraphicsPathItem y representa una conexión entre dos bloques de ideas. Incluye una flecha que indica la dirección de la relación y un texto editable.
Métodos:

    __init__(self, start_item, end_item, scene, text="[Editar]"): Inicializa una conexión entre dos bloques de ideas.
    update_position(self): Actualiza la posición de la conexión en función de la posición de los bloques conectados.
    draw_straight_connection(self, start_point, end_point): Dibuja una conexión recta entre dos bloques de ideas diferentes.
    draw_loop_connection(self, rect_center): Dibuja una conexión en bucle para conectar un bloque consigo mismo.
    update_arrow_and_text(self, end_point, angle, midpoint=None): Actualiza la posición de la flecha y del texto asociado a la conexión.
    keyPressEvent(self, event): Gestiona eventos de teclado como la eliminación de la conexión.
    to_dict(self): Serializa la conexión a un diccionario para guardar en JSON.
    from_dict(cls, data, scene, item_dict): Deserializa una conexión desde un diccionario.

Clase HelpWindow

Hereda de QWidget y muestra una ventana con instrucciones de uso de la aplicación.
Métodos:

    __init__(self): Inicializa la ventana de ayuda con el texto de las instrucciones.

Clase MainWindow

Hereda de QMainWindow y constituye la ventana principal de la aplicación, donde se manejan las ideas, conexiones y diversas acciones del usuario.
Métodos:

    __init__(self): Inicializa la ventana principal y la escena gráfica.
    initUI(self): Configura la interfaz de usuario, incluyendo la barra de menú y la barra de herramientas.
    create_toolbar(self): Crea y configura la barra de herramientas con los botones y campos de entrada necesarios.
    add_idea(self): Añade un nuevo bloque de idea a la escena.
    find_free_position(self, width, height): Encuentra una posición libre en la escena para colocar un nuevo bloque de idea.
    add_connection(self): Crea una nueva conexión entre dos bloques de ideas.
    change_color(self): Cambia el color del bloque de idea seleccionado.
    update_connections(self): Actualiza la posición de todas las conexiones existentes.
    remove_idea(self, idea_item): Elimina un bloque de idea y sus conexiones asociadas.
    remove_connection(self, connection_item): Elimina una conexión de la escena.
    clear_all(self): Limpia la escena y reinicia los contadores.
    save_file(self): Guarda el mapa de ideas actual en un archivo JSON.
    load_file(self): Carga un mapa de ideas desde un archivo JSON.
    show_about(self): Muestra una ventana con información sobre la aplicación.
    closeEvent(self, event): Pregunta al usuario si desea salir antes de cerrar la aplicación.
    export_to_pdf(self): Exporta el mapa de ideas actual a un archivo PDF.

Instrucciones de Uso
Añadir Ideas

    Escribe el texto en el campo "Idea" en la barra de herramientas.
    Haz clic en "Añadir Idea" para crear un nuevo bloque de idea.

Conectar Ideas

    Introduce los números correspondientes a las ideas en los campos "Conectar de (número)" y "a (número)".
    Haz clic en "Añadir Conexión" para crear una conexión entre las ideas seleccionadas.

Modificar Ideas y Conexiones

    Cambiar Color: Selecciona una idea y haz clic en "Cambiar Color" para personalizar su color.
    Eliminar: Selecciona una idea o conexión y presiona la tecla "Suprimir" para eliminarla.

Guardar y Cargar

    Guardar: Selecciona "Guardar" en el menú "Archivo" para guardar el mapa de ideas en un archivo JSON.
    Cargar: Selecciona "Cargar" en el menú "Archivo" para cargar un mapa de ideas desde un archivo JSON.
    Exportar a PDF: Selecciona "Exportar a PDF" en el menú "Archivo" para guardar el mapa de ideas como un archivo PDF.

Instrucciones de Uso

Puedes acceder a las instrucciones detalladas de uso a través del menú "Ayuda" en la opción "Cómo usar el programa".
Acerca del Proyecto

Este proyecto es mantenido y desarrollado por [Nombre del Equipo/Desarrollador]. Puedes encontrar más información y acceder al código fuente en [Repositorio de GitHub](https://github.com/sapoclay/ideas-y-conexiones).

Esta documentación está diseñada para ser clara y fácil de seguir, proporcionando una descripción completa de las funcionalidades y métodos principales del proyecto. Puedes copiar y pegar este contenido en la Wiki de tu proyecto en GitHub.