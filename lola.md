# API de Clasificación de Productos Agrícolas (AWS Serverless)

Esta API permite clasificar productos agrícolas de Cundinamarca en categorías predefinidas usando un modelo de IA real desplegado en **Amazon Rekognition**. El proyecto está construido con **FastAPI** y desplegado en una **arquitectura serverless** en AWS, lo que la hace escalable, segura y costo-eficiente.

Está diseñada para ser consumida fácilmente desde aplicaciones frontend (como React Native) y otros clientes HTTP.

---

## Arquitectura de Despliegue ☁️

La API está desplegada en AWS utilizando los siguientes servicios:

-   **Amazon API Gateway**: Proporciona un endpoint HTTP público, seguro y escalable.
-   **AWS Lambda**: Ejecuta el código de la aplicación dentro de un contenedor Docker sin necesidad de gestionar servidores.
-   **Amazon ECR (Elastic Container Registry)**: Almacena la imagen de Docker de la aplicación.
-   **Amazon Rekognition**: El servicio de IA que analiza las imágenes y detecta las etiquetas de los productos.

---

## Uso de la API Desplegada

La API está disponible a través de un endpoint público proporcionado por API Gateway.

-   **URL Base**: `https://{api-id}.execute-api.{region}.amazonaws.com`

Reemplaza `{api-id}` y `{region}` con los valores específicos de tu despliegue.

### Ejemplo de uso con cURL

Puedes probar el endpoint de clasificación directamente desde tu terminal:
```bash
curl -X POST \
  -F "file=@/ruta/a/tu/imagen.jpg" \
  "https://{api-id}.execute-api.{region}[.amazonaws.com/api/v1/classify/](https://.amazonaws.com/api/v1/classify/)"                                               
```

### Ejemplo de uso con Postman

<img width="1050" height="512" alt="image" src="https://github.com/user-attachments/assets/686d1319-6460-4337-a5cd-fd90fdbcf989" />
