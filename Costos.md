Para este apartado se utilizó la **calculadora de costos de Google Cloud**, en la cual se ingresaron los recursos utilizados en el proyecto. Se consideró el uso de tres Google Cloud Functions; una para cada feature de la página del restaurante. En el caso del FrontEnd no se utilizó una Cloud Function, sino Github Actions. Por ende, no se incluye en el presupuesto.

En cada Cloud Function se estimó un uso máximo de _500 mil personas por mes_ y un _tiempo de respuesta de 500 ms por petición_. Estos valores permiten preveer una alza en el uso de la página del restaurante y, al mismo tiempo, mantienen los costos en un precio bajo.

A continuación, se presenta una imagen con el detalle de costo estimado para cada Cloud Function.

