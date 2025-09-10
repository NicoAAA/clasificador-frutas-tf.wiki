# Caso de uso en reacnative para autollenado de un formulario.


```Javascript

// IMPORTANTE: URL por de la API de FastAPI.
const AI_API_URL = 'https://cru5oqtv92.execute-api.us-east-2.amazonaws.com/api/v1/classify/';
// --- Servicio REAL de IA ---
/**
 * Envía una imagen a la API de IA para su reconocimiento.
 * @param {string} imageUri - La URI local de la imagen seleccionada.
 * @returns {Promise<Array<string>>} Un array de nombres de productos detectados.
 */
export const recognizeImage = async (imageUri) => {
  const formData = new FormData();
  const uriParts = imageUri.split('.');
  const fileType = uriParts[uriParts.length - 1];
  const fileName = imageUri.split('/').pop();

  formData.append('file', { uri: imageUri, name: fileName, type: `image/${fileType}` });

  try {
    const response = await fetch(AI_API_URL, {
      method: 'POST',
      body: formData,
      headers: { 'Content-Type': 'multipart/form-data' },
    });
    const responseData = await response.json();
    if (!response.ok) {
      // Usamos "detail" porque es lo que FastAPI suele devolver en errores HTTP
      throw new Error(responseData.detail || "Error en la clasificación.");
    }
    
    // MODIFICADO: Ahora esperamos una propiedad "sugerencia_principal".
    // Esta puede ser un objeto o null, según tu lógica en la API.
    console.log("Sugerencia recibida:", responseData.sugerencia_principal);
    return responseData.sugerencia_principal; 

  } catch (error) {
    console.error("Error en recognizeImage:", error);
    throw error;
  }
  
};

// --- SIMULACIÓN del Backend de Django ---

/**
 * SIMULACIÓN: Devuelve una lista de categorías falsas después de un breve retraso.
 * @returns {Promise<Array<object>>} Un array de objetos de categoría.
 */
export const fetchCategories = () => {
  console.log("SIMULANDO llamada a fetchCategories...");
  return new Promise(resolve => {
    setTimeout(() => {
      resolve([
        { id: 1, name: 'Frutas' },
        { id: 2, name: 'Verduras' },
        { id: 3, name: 'Lácteos' },
        { id: 4, name: 'Carnes' },
      ]);
    }, 500); // Retraso de 0.5 segundos para simular la red
  });
};

/**
 * SIMULACIÓN: Finge que guarda un producto y devuelve una respuesta exitosa.
 * @param {object} productData - Los datos del producto a "crear".
 * @returns {Promise<object>} Los mismos datos del producto, como si vinieran del backend.
 */
export const createProduct = (productData) => {
  console.log("SIMULANDO llamada a createProduct con:", productData);
  return new Promise(resolve => {
    setTimeout(() => {
      // Devolvemos los mismos datos que enviamos para confirmar
      resolve({
        ...productData,
        id: Math.floor(Math.random() * 1000), // Asignamos un ID falso
      });
    }, 800); // Retraso de 0.8 segundos
  });
};

``