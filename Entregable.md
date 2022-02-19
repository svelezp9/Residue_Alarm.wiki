1.	ALCANCE
El programa permitirá al usuario ingresar con usuario y contraseña, le permitirá al usuario tomar una foto al tiempo y enviarla al servidor, el servidor recibirá y procesará la imagen y guardará en una base de datos el id del usuario, la ubicación, la dir o la imagen (si se guarda localmente o en db), el status y la prioridad para enviar al recolector de basura a la ubicación.

2.	DESCRIPCIÓN DE COMPONENTES
Front-End = Este componente es aquel que muestra al usuario la data y envía peticiones al Backend para introducir, o recibir data. Dentro están las ventanas que ve el usuario.

Login = Componente perteneciente al Front-End. Pestaña que permitirá al usuario ingresar a la app si ya tiene usuario creado.

Register = Componente perteneciente al Front-End. Pestaña que permitirá al usuario registrarse a la app.

Home = Componente perteneciente al Front-End. Pestaña principal de la app con logo de empresa, mensaje de bienvenida, botón de logout y botón para ir a la pestaña de enviar imagen.

Enviar imagen = Componente perteneciente al Front-End. Pestaña de la app con logo de empresa que con un botón permitirá al usuario tomar una foto y con otro botón permitirá al usuario enviar la imagen.

Back-End = Componente encargado del manejo de la data, procesamiento de la información enviada por el front-end y conexión con la base de datos

Views = Componente encargado de definir las pestañas de la API para la comunicación con el front, se define que métodos http recibirá (GET, POST, PUT,etc), la data que se devolverá con el response y se conecta con la base de datos.

Models = Componente encargado de la creación de las tablas y la lógica de la app para la conexión con la base de datos, se crean los modelos de datos y se ejecutan las migraciones para hacer los cambios en la db

Reconocimiento AI = es el componente encargado de realizar el procesamiento de la imagen, este extrae de la bd la imagen o la dirección de la imagen y la procesa y edita la prioridad de recolección

3.	DIMENSIÓN DEL SISTEMA
Se espera que el sistema no se tarde más de 2 segundos en responderle al usuario móvil, los mesajes http/Rest son usualmente rapidos, para el lado del servidor se espera que se guarde la imagen en menos de 1 seg y se haga el reconocimiento en menos de 10 segundos. En cuanto a volumen de clientes no se espera que hallan excesivas peticiones, se puede esperar en una ciudad como Medellín un máximo de unas 10000 personas que usen la app (depende también del presupuesto para repartir los teléfonos con la app) y al tiempo se esperarían no más de unas 2000 peticiones. Se puede escalar si se distribuye la app por la playstore o la Ios store, agregando más servidores o aumentando los recursos del servidor ya existente.
Depende también de que tan sucia esté la ciudad, Medellín por ejemplo es una ciudad “Limpia” una persona no se suele encontrar grandes concentraciones de basura muy seguido

1 ) [Documento Base de Arquitectura.docx](https://github.com/svelezp9/Residue_Alarm/files/8102718/Documento.Base.de.Arquitectura.docx)

