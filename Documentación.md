Welcome to the ideas-y-conexiones wiki!

A continuación se presenta la documentación del código proporcionado. Este es un proyecto escrito en Python que utiliza PyQt5 para crear una aplicación de escritorio que permite a los usuarios crear y conectar visualmente ideas. La aplicación permite a los usuarios agregar, mover, conectar, editar y eliminar ideas representadas como cuadros en un área gráfica. También incluye funcionalidades para guardar y cargar proyectos, así como para exportar el mapa de ideas a un archivo PDF.
Índice de Contenidos

    [Resumen](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#resumen)
    [Clases Principales](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#clases-principales)
        [EditableTextItem](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#clase-editabletextitem)
        [IdeaItem](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#clase-ideaitem)
        [ConnectionItem](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#clase-connectionitem)
        [HelpWindow](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#clase-helpwindow)
        [MainWindow](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#clase-mainwindow)
    [Funciones Principales](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#funciones-principales)
        [add_idea](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#add_idea)
        [add_connection](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#add_connection)
        [change_color](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#change_color)
        [save_file](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#save_file)
        [load_file](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#load_file)
        [export_to_pdf](https://github.com/sapoclay/ideas-y-conexiones/wiki/_new#export_to_pdf)

Resumen

Este código implementa una aplicación de escritorio que permite crear y gestionar ideas y sus conexiones. Las ideas se representan como cuadros amarillos movibles en un área gráfica y se pueden conectar entre sí mediante líneas. La interfaz de usuario está construida utilizando PyQt5, y permite operaciones como agregar, mover, editar, conectar, eliminar ideas, y guardar/cargar el proyecto en un archivo JSON. También ofrece la opción de exportar el mapa de ideas a un archivo PDF.
Clases Principales
Clase EditableTextItem

Esta clase hereda de QGraphicsTextItem y se utiliza para crear elementos de texto que pueden ser editados en el lugar. Proporciona la funcionalidad para editar el texto con un doble clic y finalizar la edición al perder el foco.

    Métodos:
        __init__(self, text, parent=None): Inicializa un elemento de texto editable.
        mouseDoubleClickEvent(self, event): Permite la edición del texto al hacer doble clic.
        focusOutEvent(self, event): Finaliza la edición al perder el foco.

Clase IdeaItem

Esta clase hereda de QGraphicsRectItem y representa una idea en la interfaz gráfica. Cada idea es un rectángulo amarillo que puede moverse, editarse y cambiar de tamaño según el contenido del texto.

    Métodos:
        __init__(self, number, text, x, y, window): Inicializa un objeto IdeaItem con un número identificador, texto y posición.
        update_size(self, event=None): Ajusta el tamaño del rectángulo en función del texto contenido.
        keyPressEvent(self, event): Gestiona eventos de teclado para editar o eliminar la idea.
        mouseDoubleClickEvent(self, event): Permite editar el texto al hacer doble clic.
        mouseReleaseEvent(self, event): Actualiza las conexiones al soltar el ratón.
        set_color(self, color): Cambia el color del rectángulo de la idea.
        to_dict(self): Serializa la idea en un diccionario para guardar.
        from_dict(cls, data, window): Método de clase para crear una IdeaItem a partir de un diccionario.

Clase ConnectionItem

Esta clase hereda de QGraphicsPathItem y representa una conexión visual entre dos IdeaItem. Las conexiones pueden ser líneas rectas o bucles si conectan una idea consigo misma.

    Métodos:
        __init__(self, start_item, end_item, scene, text="[Editar]"): Inicializa una conexión entre dos IdeaItem.
        update_position(self): Actualiza la posición de la conexión cuando se mueven las ideas conectadas.
        draw_straight_connection(self, start_point, end_point): Dibuja una línea recta entre dos ideas.
        draw_loop_connection(self, rect_center): Dibuja un bucle cuando una idea se conecta consigo misma.
        update_arrow_and_text(self, end_point, angle, midpoint=None): Actualiza la posición de la flecha y el texto asociado con la conexión.
        keyPressEvent(self, event): Gestiona eventos de teclado para eliminar la conexión.
        to_dict(self): Serializa la conexión en un diccionario para guardar.
        from_dict(cls, data, scene, item_dict): Método de clase para crear una ConnectionItem a partir de un diccionario.

Clase HelpWindow

Esta clase hereda de QWidget y proporciona una ventana de ayuda que muestra las instrucciones de uso de la aplicación.

    Métodos:
        __init__(self): Inicializa la ventana de ayuda con instrucciones HTML.

Clase MainWindow

Esta clase hereda de QMainWindow y es la ventana principal de la aplicación. Contiene la interfaz de usuario, incluyendo menús, barra de herramientas y el área gráfica donde se manejan las ideas y sus conexiones.

    Métodos:
        __init__(self): Inicializa la ventana principal y configura la interfaz de usuario.
        initUI(self): Configura los menús y la barra de herramientas.
        create_toolbar(self): Crea y configura la barra de herramientas.
        add_idea(self): Añade una nueva idea a la escena.
        add_connection(self): Conecta dos ideas en la escena.
        change_color(self): Cambia el color de las ideas seleccionadas.
        update_connections(self): Actualiza todas las conexiones al mover una idea.
        remove_idea(self, idea_item): Elimina una idea y sus conexiones asociadas.
        remove_connection(self, connection_item): Elimina una conexión.
        clear_all(self): Limpia la escena de todas las ideas y conexiones.
        save_file(self): Guarda el proyecto actual en un archivo JSON.
        load_file(self): Carga un proyecto desde un archivo JSON.
        show_about(self): Muestra una ventana "Acerca de" con información sobre la aplicación.
        export_to_pdf(self): Exporta la escena a un archivo PDF.
        closeEvent(self, event): Maneja el cierre de la aplicación, mostrando un diálogo de confirmación.

Funciones Principales
add_idea

Añade una nueva idea a la escena. El texto de la idea se toma del campo de entrada correspondiente, y la nueva idea se posiciona automáticamente en una ubicación libre en la escena.
add_connection

Conecta dos ideas en la escena, dibujando una línea entre ellas. Los números de las ideas a conectar se introducen en campos de entrada específicos.
change_color

Permite al usuario cambiar el color de las ideas seleccionadas. Abre un cuadro de diálogo para seleccionar un color.
save_file

Guarda el proyecto actual en un archivo JSON. El archivo contiene la información de todas las ideas y conexiones, permitiendo cargar el proyecto posteriormente.
load_file

Carga un proyecto desde un archivo JSON. Restaura todas las ideas y conexiones guardadas previamente en la escena.
export_to_pdf

Exporta el contenido actual de la escena a un archivo PDF. Esto permite imprimir o compartir el mapa de ideas en formato PDF.

Este código constituye una aplicación completa para crear, visualizar y gestionar ideas y sus conexiones en un formato gráfico. Las funcionalidades incluidas permiten un alto grado de personalización y flexibilidad en el manejo de ideas, haciendo de esta aplicación una herramienta útil para el brainstorming y la organización visual de conceptos.
