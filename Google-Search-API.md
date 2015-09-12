# Google Search API

***


Para poder configurar esta API necesitaremos el código *CX* y la *API KEY*. Esto posibilitará que se nos autorice a hacer búsquedas. Para poder realizar dichas busquedas, debemos entender cómo _Google Search_ hace las querys de las búsquedas, por lo que con hacer unas pocas podremos ver cómo funciona:

Busco: Juguete de tiza

Query: Juguete+de+tiza

Nos dirijiremos a [Developers Console](https://console.developers.google.com/)  con nuestra cuenta de _Google_ y nos iremos al apartado _APIs y Autenticación_ > _APIs_. Una vez ahí, escogeremos *Custom Search API* y la activaremos. Luego, crearemos en la pestaña _Credenciales_ una *Clave API* y escogeremos posteriormente _Servidor_ (Si operamos desde un servidor, en caso de PHP usaríamos web)

Dentro de [*Custom Search API*](https://developers.google.com/apis-explorer/?hl=es#p/customsearch/v1/) podemos ver cómo funcionan las _querys_ y las distintas opciones que nos ofrece.

Necesitaremos un codigo *CX* ya que la *API KEY* la hemos obtenido del contenido anterior. Accedemos a [Custom Search Engine](https://cse.google.es/cse/all) y creamos un motor de búsqueda. Una vez finalizado la creación de dicho motor, tendremos un *ID de motor búsqueda* que será nuestro código *CX*