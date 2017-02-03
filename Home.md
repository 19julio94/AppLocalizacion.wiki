Welcome to the AppLocalizacion wiki!

Desarrollo de un proyecto para Android usando la API de Google Maps ,este proyecto dispone de marcas ocultas y calculando la distancia entre las coordenadas y encontrandose a menos de 20 metros ,mostrará dichas marcas.

1º Creamos nuestro proyecto usando la platilla de GoogleMaps.
2º Vamos al SDK Manager e instalamos Google Play Services para las diversas funcionalidades de la API de Google.
3º Nos dirigimos a la pagina de Google Console Developers para obtener una Key de la api y vincularla en el Manifest.xml de nuestra APP.
4º En la pagina de de Google Console Developers creamos un nuevo proyecto y solicitamos una api_key.
5º Ya en nuestro proyecto y con la api_key vinculada en nuestro proyecto procedemos a crear los metodos necesarios para obtener una vista del mapa,crear etiquetas (marcas),obtner nuesta localizacion,calcular las distancias etc
6º Implementamos en FirstMapActivity la interfaz OnMapReadyCallback y sobrescribimos el controlador onMapReady() y en el onCreate cargamos el fragment para visualizar el mapa.

7º En el OnMapReady creamos nuestra primera marca con la longitud y latitud correspondiente,despues modificaremos esto para guardar en variables la longitud y latitud  de nuestra marca para calcular la distancia.

8ºEl metodo onMapReady es un metodo que pregunta al usuario si le da permisos para usar la ubicacion,dicha ubicación hay que habilitarla en el metodo onMapReadyCallback y ponemos mMap.setMyLocationEnabled(true); para que nos muestre los botones de la UI como zoom,posicion,brujula etc etc.
9º Usamos el metodo onMapClick para calcular la distancia,este metodo hace que al tocar en nuestro punto calcule la distancia con nuestra marca,y si no tocamos en el punto y tocamos en otra zona ,nos lanza un Toast con un mensaje diciendo coordenadas erroneas,para que nos salga esto de coordenadas erroneas ,creamos un metodo llamado updateUI,el cual dentro de  un if le preguntamos que si nuestra posicion es distinta de null  nos muestre nuestras coordenadas y si no que nos lance el mensaje.
10º El metodo Calcular Distancias realiza la funcion de calcular la ditancia entre nostros ,usamos una formula de java ,que nos manda usar el radio de la tierra y nos manda calcular unas operaciones entre las posiciones.

11º Por ultimo tenemos tres metodos onConnected que es un metodo que nos dice si estamos correctamente conectado a Google Play Services,onConnectionSuspended que nos dice que la conexion con Google Play Services se ha suspendido, y onConnectionFailed que nos dice que la conexion con Google Play Services no se puede solucionar.






