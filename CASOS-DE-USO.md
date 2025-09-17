# Caso de uso en reacnative para autollenado de un formulario.

## Services - Conección a la API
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
```

## Component - Formulario

```Javascript
import React from 'react';
import { View, Text, TextInput, Button,StyleSheet } from 'react-native';
import { Picker } from '@react-native-picker/picker';
import { styles } from '../styles/formStyles';

// Este es un "componente tonto" (dumb component).
// No tiene lógica de negocio, solo recibe props y renderiza la UI.
const ProductForm = ({
  productData,
  setProductData,
  categories,
  selectedCategory,
  setSelectedCategory,
  handleAutofill,
  handleSubmit,
  onTakePhoto,      
  onChoosePhoto,    
  isRecognizing,    
}) => {
  const { name, description, price, stock, unitOfMeasure, state } = productData;

  const handleInputChange = (field, value) => {
    setProductData(prevData => ({ ...prevData, [field]: value }));
  };

  return (
    <View>
      <Text style={styles.title}>Registrar Nuevo Producto</Text>

      {/* SECCIÓN NUEVA: BOTONES DE IA */}
      <View style={localStyles.aiButtonContainer}>
        <View style={{ flex: 1, marginRight: 5 }}>
            <Button title="📸 Tomar Foto" onPress={onTakePhoto} disabled={isRecognizing} />
        </View>
        <View style={{ flex: 1, marginLeft: 5 }}>
            <Button title="🖼️ Elegir Foto" onPress={onChoosePhoto} disabled={isRecognizing} />
        </View>
      </View>
      {isRecognizing && <Text style={localStyles.loadingText}>Reconociendo imagen...</Text>}

      {/* FIN DE LA SECCIÓN NUEVA */}

      <View style={styles.buttonContainer}>
        <Button title="Simular Autollenado" onPress={handleAutofill} color="#6200ee" />
      </View>

      <Text style={styles.label}>Nombre del Producto</Text>
      <TextInput
        style={styles.input}
        value={name}
        onChangeText={(text) => handleInputChange('name', text)}
        placeholder="Ej: Tomates Cherry"
      />

      <Text style={styles.label}>Descripción</Text>
      <TextInput
        style={styles.input}
        value={description}
        onChangeText={(text) => handleInputChange('description', text)}
        placeholder="Descripción detallada del producto"
        multiline
      />

      <Text style={styles.label}>Precio</Text>
      <TextInput
        style={styles.input}
        value={price}
        onChangeText={(text) => handleInputChange('price', text)}
        placeholder="Ej: 2.50"
        keyboardType="numeric"
      />

      <Text style={styles.label}>Stock Disponible</Text>
      <TextInput
        style={styles.input}
        value={stock}
        onChangeText={(text) => handleInputChange('stock', text)}
        placeholder="Ej: 50"
        keyboardType="numeric"
      />

      <Text style={styles.label}>Unidad de Medida</Text>
      <View style={styles.pickerContainer}>
        <Picker
          selectedValue={unitOfMeasure}
          onValueChange={(value) => handleInputChange('unitOfMeasure', value)}
          style={styles.picker}
        >
          <Picker.Item label="Unidad" value="unidad" />
          <Picker.Item label="Kilogramos (kg)" value="kg" />
          <Picker.Item label="Gramos (g)" value="g" />
          <Picker.Item label="Litros (l)" value="l" />
          <Picker.Item label="Mililitros (ml)" value="ml" />
          <Picker.Item label="Libra (li)" value="li" />
        </Picker>
      </View>
      
      <Text style={styles.label}>Categoría</Text>
       <View style={styles.pickerContainer}>
        <Picker
          selectedValue={selectedCategory}
          onValueChange={(value) => setSelectedCategory(value)}
          enabled={categories.length > 0}
        >
          {categories.length > 0 ? (
            categories.map(cat => <Picker.Item key={cat.id} label={cat.name} value={cat.id} />)
          ) : (
            <Picker.Item label="Cargando categorías..." value={null} />
          )}
        </Picker>
      </View>

      <Text style={styles.label}>Estado del Producto</Text>
      <View style={styles.pickerContainer}>
        <Picker
          selectedValue={state}
          onValueChange={(value) => handleInputChange('state', value)}
          style={styles.picker}
        >
          <Picker.Item label="Disponible" value="disponible" />
          <Picker.Item label="Agotado" value="agotado" />
          <Picker.Item label="Inactivo" value="inactivo" />
        </Picker>
      </View>
      
      <View style={styles.buttonContainer}>
        <Button title="Registrar Producto" onPress={handleSubmit} />
      </View>
    </View>
  );
};

// Estilos locales solo para esta nueva sección
const localStyles = StyleSheet.create({
    aiButtonContainer: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        marginBottom: 20,
    },
    loadingText: {
        textAlign: 'center',
        marginBottom: 15,
        color: '#6200ee',
        fontStyle: 'italic',
    }
}) 

export default ProductForm;
```

## Screen - Logica de llenado del formulario

```Javascript
import React from 'react';
import { View, Text, TextInput, Button,StyleSheet } from 'react-native';
import { Picker } from '@react-native-picker/picker';
import { styles } from '../styles/formStyles';

// Este es un "componente tonto" (dumb component).
// No tiene lógica de negocio, solo recibe props y renderiza la UI.
const ProductForm = ({
  productData,
  setProductData,
  categories,
  selectedCategory,
  setSelectedCategory,
  handleAutofill,
  handleSubmit,
  onTakePhoto,      
  onChoosePhoto,    
  isRecognizing,    
}) => {
  const { name, description, price, stock, unitOfMeasure, state } = productData;

  const handleInputChange = (field, value) => {
    setProductData(prevData => ({ ...prevData, [field]: value }));
  };

  return (
    <View>
      <Text style={styles.title}>Registrar Nuevo Producto</Text>

      {/* SECCIÓN NUEVA: BOTONES DE IA */}
      <View style={localStyles.aiButtonContainer}>
        <View style={{ flex: 1, marginRight: 5 }}>
            <Button title="📸 Tomar Foto" onPress={onTakePhoto} disabled={isRecognizing} />
        </View>
        <View style={{ flex: 1, marginLeft: 5 }}>
            <Button title="🖼️ Elegir Foto" onPress={onChoosePhoto} disabled={isRecognizing} />
        </View>
      </View>
      {isRecognizing && <Text style={localStyles.loadingText}>Reconociendo imagen...</Text>}

      {/* FIN DE LA SECCIÓN NUEVA */}

      <View style={styles.buttonContainer}>
        <Button title="Simular Autollenado" onPress={handleAutofill} color="#6200ee" />
      </View>

      <Text style={styles.label}>Nombre del Producto</Text>
      <TextInput
        style={styles.input}
        value={name}
        onChangeText={(text) => handleInputChange('name', text)}
        placeholder="Ej: Tomates Cherry"
      />

      <Text style={styles.label}>Descripción</Text>
      <TextInput
        style={styles.input}
        value={description}
        onChangeText={(text) => handleInputChange('description', text)}
        placeholder="Descripción detallada del producto"
        multiline
      />

      <Text style={styles.label}>Precio</Text>
      <TextInput
        style={styles.input}
        value={price}
        onChangeText={(text) => handleInputChange('price', text)}
        placeholder="Ej: 2.50"
        keyboardType="numeric"
      />

      <Text style={styles.label}>Stock Disponible</Text>
      <TextInput
        style={styles.input}
        value={stock}
        onChangeText={(text) => handleInputChange('stock', text)}
        placeholder="Ej: 50"
        keyboardType="numeric"
      />

      <Text style={styles.label}>Unidad de Medida</Text>
      <View style={styles.pickerContainer}>
        <Picker
          selectedValue={unitOfMeasure}
          onValueChange={(value) => handleInputChange('unitOfMeasure', value)}
          style={styles.picker}
        >
          <Picker.Item label="Unidad" value="unidad" />
          <Picker.Item label="Kilogramos (kg)" value="kg" />
          <Picker.Item label="Gramos (g)" value="g" />
          <Picker.Item label="Litros (l)" value="l" />
          <Picker.Item label="Mililitros (ml)" value="ml" />
          <Picker.Item label="Libra (li)" value="li" />
        </Picker>
      </View>
      
      <Text style={styles.label}>Categoría</Text>
       <View style={styles.pickerContainer}>
        <Picker
          selectedValue={selectedCategory}
          onValueChange={(value) => setSelectedCategory(value)}
          enabled={categories.length > 0}
        >
          {categories.length > 0 ? (
            categories.map(cat => <Picker.Item key={cat.id} label={cat.name} value={cat.id} />)
          ) : (
            <Picker.Item label="Cargando categorías..." value={null} />
          )}
        </Picker>
      </View>

      <Text style={styles.label}>Estado del Producto</Text>
      <View style={styles.pickerContainer}>
        <Picker
          selectedValue={state}
          onValueChange={(value) => handleInputChange('state', value)}
          style={styles.picker}
        >
          <Picker.Item label="Disponible" value="disponible" />
          <Picker.Item label="Agotado" value="agotado" />
          <Picker.Item label="Inactivo" value="inactivo" />
        </Picker>
      </View>
      
      <View style={styles.buttonContainer}>
        <Button title="Registrar Producto" onPress={handleSubmit} />
      </View>
    </View>
  );
};

// Estilos locales solo para esta nueva sección
const localStyles = StyleSheet.create({
    aiButtonContainer: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        marginBottom: 20,
    },
    loadingText: {
        textAlign: 'center',
        marginBottom: 15,
        color: '#6200ee',
        fontStyle: 'italic',
    }
}) 

export default ProductForm;
``