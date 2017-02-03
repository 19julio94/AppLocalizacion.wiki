Welcome to the AppLocalizacion wiki!

Desarrollo de un proyecto para Android usando la API de Google Maps ,este proyecto dispone de marcas ocultas y calculando la distancia entre las coordenadas y encontrandose a menos de 20 metros ,mostrará dichas marcas.

1º Creamos nuestro proyecto usando la platilla de GoogleMaps.
2º Vamos al SDK Manager e instalamos Google Play Services para las diversas funcionalidades de la API de Google.
3º Nos dirigimos a la pagina de Google Console Developers para obtener una Key de la api y vincularla en el Manifest.xml de nuestra APP.
4º En la pagina de de Google Console Developers creamos un nuevo proyecto y solicitamos una api_key.
5º Ya en nuestro proyecto y con la api_key vinculada en nuestro proyecto procedemos a crear los metodos necesarios para obtener una vista del mapa,crear etiquetas (marcas),obtner nuesta localizacion,calcular las distancias etc
6º Implementamos en FirstMapActivity la interfaz OnMapReadyCallback y sobrescribimos el controlador onMapReady() y en el onCreate cargamos el fragment para visualizar el mapa.

7º En el OnMapReady creamos nuestra primea marca con la longitud y latitud correspondiente




