Tal como se mencionó en la arquitectura, existen distintos micro-servicios para la aplicación. Los servicios relacionados serían: el restaurante interactivo, que corresponde a la aplicación visual del cliente. El gestor de recomendaciones, encargado de recomendar al usuario un menú según una o dos selecciones del menú. El gestor de reservaciones, encargado de mantener el orden y control de las reservaciones en el restaurante.Finalmente, el gestor de retroalimentación, encargado de generar un texto basándonos en el sentimiento del usuario. Como forman una parte tan integral de la aplicación se describe que necesita como utilizarlos y qué podemos esperar en el retorno.

# Estructura de Salida
Las estructuras de salida se estandarizaron hasta cierto punto, pues cada cloud function debe devolver datos distintos, pero se estructuran de la misma forma. Esto hace referencia a que todas las cloud functions devuelve un Json con el siguiente formato. 

    "status_code": #numero,
    "message": #texto,
    "data": #datos

El valor de data es susceptible a cambios dependiendo del tipo de solicitud y a cual cloud function. Esto se verá a mayor detalle en la siguiente sección.
# Cloud Functions
## Gestor de recomendaciones

## Gestor de reservaciones

## Gestor de retroalimentación
Este Cloud Function está basado en una API HTTP, del cual solo contiene un tipo de solicitud definida, Get. 
### GET
Esta solicitud devuelve una respuesta basada en el sentimiento del texto de entrada. 
#### Entrada
La entrada del gestor viene dado por un Json con el siguiente formato:

    "texto": #texto

Un ejemplo:

    "texto": "I'm so happy!"

#### Salidas
Esta solicitud tiene 4 posibles respuestas.
1. Codigo 200:

Este código nos indica que todo se ejecutó correctamente. 

    "status_code": 200,
    "message": "OK",
    "data": String

Un ejemplo:

    "status_code": 200,
    "message": "OK",
    "data": "I understand. Thank you for sharing."



