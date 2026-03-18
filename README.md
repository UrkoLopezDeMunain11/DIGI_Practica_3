# DIGI_Practica_3

CONFIGURACION BASE DE DATOS
1- Abre tu gestor de base de datos phpmyadmin
2- Crear la base de datos --> Nueva --> Ponerle el nombre que quieras --> Crear
3- Crear la tabla --> Ponle el nombre a la tbalña y elige el numero de columnas
4- A cada columna ponerle sus datos , tipo de dato, longitud , fk o pk


CONFIGURACION LA API KEY
1- Registro: Entra en Groq Cloud Console
2- Generar Key: Haz clic en Create API Key, ponle un nombre y copia el código
3- Vincular en Java: Abre tu proyecto en IntelliJ --> Crea la carpeta utilidades en tu ejercicio y dentro crea la carpeta AnalizadorIA --> y pon: private static final String API_KEY = "tu_clave_aqui";

EJECUTACION DEL PROGRAMA
1- Conectar con phpMyadmin, haciendo la calse BDConnection en utilidades. Servidor activo: Asegúrate de que XAMPP/WAMP esté encendido y el servicio de MySQL esté en verde
2- Crear kla clase main. El punto de entrada del programa
3- Abre el proyecto en IntelliJ IDEA.
4- Localiza el archivo Main.java en la estructura de carpetas (normalmente en la raíz de src).
5- Haz clic derecho sobre el archivo y selecciona Run 'Main.main()'.
6- La consola de IntelliJ se abrirá en la parte inferior.
7- Interactúa con el menú: Escribe el número de la opción que desees (1 para crear, 2 para listar, etc.) y pulsa Enter.
8 - Al elegir Crear Tarea , el programa se detendrá un segundo mientras consulta a la IA de Groq.
9- Si la conexión es correcta, verás el mensaje: "Tarea guardada exitosamente".
10– Puedes entrar en phpMyAdmin y refrescar la tabla tarea para comprobar que los datos se han guardado con la prioridad asignada por la IA.
11- si falla algo puede ser por un error de conexcion o un error de la IA
