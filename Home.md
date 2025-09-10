API de Clasificación de Productos Agrícolas (AWS Serverless)
Esta API permite clasificar productos agrícolas de Cundinamarca en categorías predefinidas usando un modelo de IA real desplegado en Amazon Rekognition. El proyecto está construido con FastAPI y desplegado en una arquitectura serverless en AWS, lo que la hace escalable, segura y costo-eficiente.

Está diseñada para ser consumida fácilmente desde aplicaciones frontend (como React Native) y otros clientes HTTP.

Arquitectura de Despliegue ☁️
La API está desplegada en AWS utilizando los siguientes servicios:

Amazon API Gateway: Proporciona un endpoint HTTP público, seguro y escalable.

AWS Lambda: Ejecuta el código de la aplicación dentro de un contenedor Docker sin necesidad de gestionar servidores.

Amazon ECR (Elastic Container Registry): Almacena la imagen de Docker de la aplicación.

Amazon Rekognition: El servicio de IA que analiza las imágenes y detecta las etiquetas de los productos.

Uso de la API Desplegada
La API está disponible a través de un endpoint público proporcionado por API Gateway.

URL Base: https://{api-id}.execute-api.{region}.amazonaws.com

Reemplaza {api-id} y {region} con los valores específicos de tu despliegue.

Ejemplo de uso con cURL
Puedes probar el endpoint de clasificación directamente desde tu terminal:

curl -X POST \
  -F "file=@/ruta/a/tu/imagen.jpg" \
  "https://{api-id}.execute-api.{region}[.amazonaws.com/api/v1/classify/](https://.amazonaws.com/api/v1/classify/)"

Ejemplo de uso con Postman
Establece el método en POST.

Introduce la URL completa del endpoint.

Ve a la pestaña Body y selecciona form-data.

En la columna KEY, escribe file, y cambia el tipo de "Text" a "File".

En la columna VALUE, selecciona tu archivo de imagen y envía la petición.

Endpoints Principales
1. Bienvenida
GET /

Descripción: Endpoint de prueba para verificar que la API está activa.

URL de Producción: https://{api-id}.execute-api.{region}.amazonaws.com/

Respuesta: { "message": "Bienvenido a la API de Clasificación de Productos" }

2. Clasificación de Producto
POST /api/v1/classify/

Descripción: Recibe una imagen y devuelve la categoría y nombre del producto detectado.

URL de Producción: https://{api-id}.execute-api.{region}.amazonaws.com/api/v1/classify/

Body: multipart/form-data con el campo file conteniendo la imagen.

Respuesta Exitosa:

{
  "sugerencia_principal": {
    "nombre_producto": "Papa",
    "categoria": "Verduras",
    "confianza": 0.98,
    "caja_coordenadas": [0.1, 0.2, 0.3, 0.4]
  },
  "sugerencias_alternativas": [
    {
      "nombre_producto": "Zanahoria",
      "confianza": 0.85,
      "caja_coordenadas": [0.5, 0.6, 0.2, 0.3]
    }
  ]
}

Integración con React Native
Para consumir el endpoint desde React Native, simplemente reemplaza la URL local por la de API Gateway.

const formData = new FormData();
formData.append('file', {
  uri: imageUri, // Ruta local de la imagen en el dispositivo
  type: 'image/jpeg',
  name: 'producto.jpg',
});

// Reemplaza con la URL de tu API Gateway
const apiUrl = 'https://{api-id}.execute-api.{region}[.amazonaws.com/api/v1/classify/](https://.amazonaws.com/api/v1/classify/)';

fetch(apiUrl, {
  method: 'POST',
  body: formData,
  headers: {
    // 'Content-Type': 'multipart/form-data' es añadido automáticamente por fetch
  },
})
  .then(response => response.json())
  .then(data => {
    console.log("¡Clasificación exitosa!", data);
  })
  .catch(error => {
    console.error("Error al clasificar:", error);
  });

Desarrollo Local 💻
Si quieres modificar o extender la API, puedes ejecutarla en tu máquina local.

Clona el repositorio y crea un entorno virtual.

Instala las dependencias:

pip install -r requirements.txt

Configura las credenciales de AWS: Asegúrate de tener tus credenciales de AWS configuradas localmente para que boto3 pueda acceder a Rekognition.

Ejecuta el servidor de desarrollo:

uvicorn main:app --reload

La API estará disponible en http://127.0.0.1:8000.

Estructura del Proyecto
.
├── api/
│   └── router.py           # Define los endpoints principales
├── data/
│   └── mappings.py         # Mapeo y traducción de etiquetas
├── services/
│   └── classifier.py       # Lógica de clasificación con AWS Rekognition
├── main.py                 # Punto de entrada de la API (FastAPI)
├── Dockerfile              # Instrucciones para construir la imagen para Lambda
└── requirements.txt        # Dependencias del proyecto

Licencia
Este proyecto es de uso libre para fines educativos y de desarrollo.