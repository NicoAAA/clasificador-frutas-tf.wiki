# Caso de uso en reacnative para autollenado de un formulario.

## Estructura del proyecto
```Shell

├── components
│   ├── ImagePickerModal.js
│   └── ProductForm.js
├── screens
│   └── ProductRegistrationScreen.js
├── services
│   └── apiService.js
└── styles
    └── formStyles.js
```

## Services - Conexión a la API
```Javascript

/**
 * @file apiService.js
 * @description Centraliza la comunicación con los servicios backend de la aplicación.
 * Contiene la llamada real a la API de IA y funciones simuladas para el resto del backend.
 */

// ===================================================================================
// SERVICIO REAL DE INTELIGENCIA ARTIFICIAL
// ===================================================================================

/**
 * URL del endpoint del servicio de reconocimiento.
 * @constant {string}
 * @example Para desarrollo local: 'http://192.168.1.10:8000/api/v1/classify/'
 */
const AI_API_URL = 'https://cru5oqtv92.execute-api.us-east-2.amazonaws.com/api/v1/classify/';

/**
 * Envía una imagen a la API de IA y devuelve la sugerencia de producto.
 * @async
 * @param {string} imageUri - La URI local de la imagen seleccionada (ej. 'file:///...').
 * @returns {Promise<object|null>} Una promesa que resuelve con el objeto de la sugerencia.
 */
export const recognizeImage = async (imageUri) => {
  const formData = new FormData();
  const uriParts = imageUri.split('.');
  const fileType = uriParts[uriParts.length - 1];
  const fileName = imageUri.split('/').pop();

  // La API espera un campo 'file' de tipo multipart/form-data.
  formData.append('file', {
    uri: imageUri,
    name: fileName,
    type: `image/${fileType}`,
  });

  try {
    const response = await fetch(AI_API_URL, {
      method: 'POST',
      body: formData,
      headers: {
        'Content-Type': 'multipart/form-data',
      },
    });

    const responseData = await response.json();

    if (!response.ok) {
      throw new Error(responseData.detail || "Error en la clasificación de la imagen.");
    }
    
    return responseData.sugerencia_principal;

  } catch (error) {
    console.error("Error en recognizeImage:", error);
    // Relanza el error para que sea manejado por el componente que llama a esta función.
    throw error;
  }
};


// ===================================================================================
// SERVICIOS SIMULADOS PARA EL BACKEND DE PRODUCTOS
// (Estas funciones deben ser reemplazadas por llamadas reales a la API principal)
// ===================================================================================

/**
 * [SIMULADO] Obtiene la lista de categorías de productos.
 * @returns {Promise<Array<{id: number, name: string}>>} Una promesa que resuelve con una lista de categorías.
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
    }, 500);
  });
};

/**
 * [SIMULADO] Registra un nuevo producto en el sistema.
 * @param {object} productData - Objeto con los datos del producto a registrar.
 * @returns {Promise<object>} Una promesa que resuelve con el objeto del producto creado (incluyendo un ID falso).
 */
export const createProduct = (productData) => {
  console.log("SIMULANDO llamada a createProduct con:", productData);
  return new Promise(resolve => {
    setTimeout(() => {
      resolve({
        ...productData,
        id: Math.floor(Math.random() * 1000),
      });
    }, 800);
  });
};
```

## Component - Formulario

```Javascript
/**
 * @file ProductForm.js
 * @description Componente presentacional (UI) que renderiza el formulario de registro de producto.
 * Es un componente "tonto" que depende de un padre para la gestión del estado y la lógica.
 */
import React from 'react';
import { View, Text, TextInput, Button, StyleSheet } from 'react-native';
import { Picker } from '@react-native-picker/picker';
import { styles } from '../styles/formStyles';

/**
 * Renderiza la interfaz de usuario del formulario de producto.
 *
 * @param {{
 * productData: object,          // Objeto con los valores de los campos del formulario.
 * setProductData: function,     // Función para actualizar el estado `productData`.
 * categories: Array<object>,    // Lista de categorías para el Picker.
 * selectedCategory: any,        // ID de la categoría seleccionada.
 * setSelectedCategory: function,// Función para actualizar la categoría seleccionada.
 * handleSubmit: function,       // Callback para el botón "Registrar Producto".
 * onAiFillRequest: function,    // Callback para el botón de autollenado con IA.
 * isRecognizing: boolean,       // Flag para mostrar el estado de carga de la IA.
 * }} props
 */
const ProductForm = ({
  productData,
  setProductData,
  categories,
  selectedCategory,
  setSelectedCategory,
  handleSubmit,
  onAiFillRequest,
  isRecognizing,
}) => {
  const { name, description, price, stock, unitOfMeasure, state } = productData;

  // Manejador genérico para actualizar cualquier campo del estado del producto.
  const handleInputChange = (field, value) => {
    setProductData(prevData => ({ ...prevData, [field]: value }));
  };

  return (
    <View>
      <Text style={styles.title}>Registrar Nuevo Producto</Text>

      <View style={localStyles.aiButtonContainer}>
        <Button
          title="🤖 Llenar Formulario con IA"
          onPress={onAiFillRequest}
          disabled={isRecognizing}
          color="#6200ee"
        />
      </View>
      {isRecognizing && <Text style={localStyles.loadingText}>Reconociendo imagen...</Text>}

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

// Estilos locales específicos para este componente.
const localStyles = StyleSheet.create({
  aiButtonContainer: {
    marginBottom: 20,
  },
  loadingText: {
    textAlign: 'center',
    marginBottom: 15,
    color: '#6200ee',
    fontStyle: 'italic',
  }
});

export default ProductForm;

```
## Component - Alert

```Javascript

/**
 * @file ImagePickerModal.js
 * @description Componente de UI reutilizable que presenta un modal para que el usuario elija una fuente de imagen (cámara o galería).
 * @exports ImagePickerModal
 *
 * @summary
 * Este es un componente presentacional y autocontenido. Su apariencia y comportamiento
 * (visibilidad y acciones de los botones) son controlados enteramente desde el componente
 * padre a través de `props`. Esto lo hace flexible y fácil de usar en cualquier parte de la aplicación
 * donde se necesite una selección de imagen.
 */

// src/components/ImagePickerModal.js
import React from 'react';
import { Modal, View, Text, StyleSheet, Button, TouchableOpacity } from 'react-native';

/**
 * Renderiza un modal personalizado para la selección de imagen.
 * @param {object} props - Las propiedades pasadas al componente.
 * @param {boolean} props.visible - Controla si el modal está visible o no.
 * @param {function} props.onClose - Callback que se ejecuta cuando el modal solicita cerrarse (ej. al presionar la 'X' o el botón de atrás en Android).
 * @param {function} props.onCameraPress - Callback que se ejecuta al presionar el botón "Cámara".
 * @param {function} props.onGalleryPress - Callback que se ejecuta al presionar el botón "Galería".
 * @returns {JSX.Element | null} El modal renderizado o null si no está visible.
 */
const ImagePickerModal = ({ visible, onClose, onCameraPress, onGalleryPress }) => {
  return (
    // El componente base de React Native que permite presentar contenido por encima de la vista principal.
    <Modal
      transparent={true} // Permite que el fondo de la pantalla sea visible a través del modal.
      animationType="fade" // Define la animación al aparecer/desaparecer.
      visible={visible} // Controla la visibilidad del modal a través de una prop.
      onRequestClose={onClose} // Se invoca cuando el usuario presiona el botón de 'atrás' en Android.
    >
      {/* Fondo semitransparente que cubre toda la pantalla para dar foco al modal. */}
      <View style={styles.modalOverlay}>
        {/* Contenedor blanco donde reside todo el contenido del modal. */}
        <View style={styles.modalContainer}>
          
          {/* --- Encabezado con el Título y la X de cierre --- */}
          <View style={styles.header}>
            <Text style={styles.title}>Llenar con IA</Text>
            {/* TouchableOpacity hace que cualquier elemento anidado sea "presionable". */}
            <TouchableOpacity onPress={onClose} style={styles.closeButton}>
              <Text style={styles.closeButtonText}>X</Text>
            </TouchableOpacity>
          </View>
          
          <Text style={styles.subtitle}>Elige una fuente para la imagen:</Text>

          {/* --- Contenedor para los botones de opción --- */}
          <View style={styles.buttonContainer}>
            <View style={{ marginBottom: 10 }}>
              <Button title="Cámara" onPress={onCameraPress} />
            </View>
            <Button title="Galería" onPress={onGalleryPress} />
          </View>

        </View>
      </View>
    </Modal>
  );
};

// Estilos encapsulados y optimizados específicos para este componente.
// Usar StyleSheet.create mejora el rendimiento y la organización.
const styles = StyleSheet.create({
  modalOverlay: {
    flex: 1,
    backgroundColor: 'rgba(0, 0, 0, 0.5)', // Negro con 50% de opacidad.
    justifyContent: 'center', // Centra el contenido verticalmente.
    alignItems: 'center',     // Centra el contenido horizontalmente.
  },
  modalContainer: {
    width: '80%',
    backgroundColor: 'white',
    borderRadius: 10,
    padding: 20,
    elevation: 10, // Sombra para Android.
    shadowColor: '#000', // Sombra para iOS.
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.25,
    shadowRadius: 4,
  },
  header: {
    flexDirection: 'row',
    justifyContent: 'space-between', // Coloca el título a la izquierda y la 'X' a la derecha.
    alignItems: 'center',
    marginBottom: 10,
  },
  title: {
    fontSize: 20,
    fontWeight: 'bold',
  },
  subtitle: {
    fontSize: 16,
    marginBottom: 20,
    textAlign: 'center',
  },
  closeButton: {
    // Un poco de padding hace que el área presionable sea más grande y fácil de tocar.
    padding: 5,
  },
  closeButtonText: {
    fontSize: 22,
    color: 'red',
    fontWeight: 'bold',
  },
  buttonContainer: {
    marginTop: 10,
  },
});

export default ImagePickerModal;

```

## Screen - Logica de llenado del formulario

```Javascript

/**
 * @file ProductRegistrationScreen.js
 * @description Pantalla principal para el registro de nuevos productos.
 * Este componente actúa como un "contenedor inteligente" que gestiona todo el estado,
 * la lógica de negocio y las interacciones con los servicios de API. Se encarga de:
 * - Gestionar los datos del formulario.
 * - Cargar las categorías de productos.
 * - Manejar la selección de imágenes (cámara/galería) y el procesamiento con IA.
 * - Orquestar el autollenado del formulario.
 * - Gestionar el envío final del formulario.
 */

// src/screens/ProductRegistrationScreen.js
import React, { useState, useEffect } from 'react';
import {
  ScrollView,
  Alert,
  Platform,
  KeyboardAvoidingView,
  SafeAreaView,
} from 'react-native';
import * as ImagePicker from 'expo-image-picker';

// --- Importación de Componentes y Servicios ---
import ProductForm from '../components/ProductForm'; // Componente visual del formulario (UI)
import ImagePickerModal from '../components/ImagePickerModal'; // Modal personalizado para elegir imagen
import { fetchCategories, createProduct, recognizeImage } from '../services/apiService'; // Funciones de comunicación con el backend
import { styles } from '../styles/formStyles'; // Estilos compartidos

/**
 * @constant {object} initialProductState
 * @description Define la estructura y los valores por defecto para el estado del formulario.
 * Se utiliza para inicializar el formulario y para limpiarlo después de un envío exitoso.
 */
const initialProductState = {
  name: '',
  description: '',
  price: '',
  stock: '',
  unitOfMeasure: 'unidad',
  state: 'disponible',
};

/**
 * Componente funcional para la pantalla de registro de productos.
 * @returns {JSX.Element} El componente renderizado.
 */
const ProductRegistrationScreen = () => {
  // --- Estados del Componente ---
  const [productData, setProductData] = useState(initialProductState); // Almacena los datos actuales del formulario.
  const [categories, setCategories] = useState([]); // Almacena la lista de categorías obtenidas de la API.
  const [selectedCategory, setSelectedCategory] = useState(null); // Almacena el ID de la categoría seleccionada en el Picker.
  const [isRecognizing, setIsRecognizing] = useState(false); // Controla el estado de carga durante el análisis de la imagen.
  const [isModalVisible, setIsModalVisible] = useState(false); // Controla la visibilidad del modal de selección de imagen.

  /**
   * Hook de efecto que se ejecuta una sola vez al montar el componente.
   * Su propósito es cargar la lista de categorías desde el backend.
   */
  useEffect(() => {
    /**
     * Función asíncrona interna para obtener y establecer las categorías.
     */
    const loadCategories = async () => {
      try {
        const data = await fetchCategories();
        setCategories(data);
        // Si se reciben categorías, selecciona la primera por defecto.
        if (data.length > 0) {
          setSelectedCategory(data[0].id);
        }
      } catch (error) {
        Alert.alert("Error", "No se pudieron cargar las categorías.");
      }
    };
    loadCategories();
  }, []); // El array vacío asegura que se ejecute solo al montar.

  /**
   * Procesa la imagen enviándola al servicio de IA y gestiona la respuesta.
   * @param {string} imageUri - La URI local de la imagen seleccionada.
   * @returns {Promise<void>}
   */
  const processImage = async (imageUri) => {
    if (!imageUri) return; // Salida temprana si no hay URI
    setIsRecognizing(true); // Activa el indicador de carga
    try {
      const sugerencia = await recognizeImage(imageUri);
      if (sugerencia) {
        handleAutofill(sugerencia); // Si hay sugerencia, autollena el formulario
      } else {
        Alert.alert("Sin resultados", "No se pudo clasificar el producto en la imagen.");
      }
    } catch (error) {
      Alert.alert("Error de IA", `Hubo un problema al procesar la imagen: ${error.message}`);
    } finally {
      setIsRecognizing(false); // Desactiva el indicador de carga en cualquier caso (éxito o error)
    }
  };
  
  /**
   * Solicita permisos de cámara, la abre y procesa la foto tomada.
   * @returns {Promise<void>}
   */
  const handleTakePhoto = async () => {
    const permissionResult = await ImagePicker.requestCameraPermissionsAsync();
    if (!permissionResult.granted) {
      Alert.alert("Permiso denegado", "Necesitas dar permiso a la cámara para continuar.");
      return;
    }
    const result = await ImagePicker.launchCameraAsync();
    if (!result.canceled) {
      processImage(result.assets[0].uri);
    }
  };

  /**
   * Solicita permisos de galería, la abre y procesa la imagen seleccionada.
   * @returns {Promise<void>}
   */
  const handleChoosePhoto = async () => {
    const permissionResult = await ImagePicker.requestMediaLibraryPermissionsAsync();
     if (!permissionResult.granted) {
      Alert.alert("Permiso denegado", "Necesitas dar permiso a la galería para continuar.");
      return;
    }
    const result = await ImagePicker.launchImageLibraryAsync();
    if (!result.canceled) {
      processImage(result.assets[0].uri);
    }
  };

  /**
   * Maneja el clic en el botón "Llenar Formulario con IA".
   * Su única responsabilidad es abrir el modal de selección de imagen.
   */
  const handleAiFillRequest = () => {
    setIsModalVisible(true);
  };

  /**
   * Rellena el estado del formulario con los datos recibidos de la API de IA.
   * @param {object} sugerencia - El objeto de sugerencia devuelto por la API.
   */
  const handleAutofill = (sugerencia) => {
    const isAiFill = typeof sugerencia === 'object' && sugerencia !== null;
    setProductData({
      name: isAiFill ? sugerencia.nombre_producto : '',
      description: isAiFill ? sugerencia.descripcion_sugerida || '' : '',
      price: '', // El precio y stock se dejan vacíos para el usuario
      stock: '',
      unitOfMeasure: isAiFill ? sugerencia.unidad_medida_sugerida || 'unidad' : 'unidad',
      state: 'disponible',
    });

    // Busca y selecciona la categoría correspondiente en el Picker.
    if (isAiFill && categories.length > 0) {
        const categoriaEncontrada = categories.find(cat => 
            cat.name && sugerencia.categoria && cat.name.toLowerCase() === sugerencia.categoria.toLowerCase()
        );
        if (categoriaEncontrada) {
            setSelectedCategory(categoriaEncontrada.id);
        }
    }
    if(isAiFill) {
        Alert.alert('¡Formulario Autollenado!', `Producto detectado: ${sugerencia.nombre_producto}`);
    }
  };

  /**
   * Maneja el envío final del formulario.
   * Realiza validaciones, formatea los datos y los envía al servicio de API.
   * @returns {Promise<void>}
   */
  const handleSubmit = async () => {
    const { name, price, stock } = productData;
    if (!name || !price || !stock || !selectedCategory) {
      Alert.alert('Error', 'Por favor, completa los campos obligatorios.');
      return;
    }
    
    // Formatea los datos para que coincidan con lo que espera el backend.
    const dataToSend = {
      ...productData,
      price: parseFloat(price),
      stock: parseInt(stock, 10),
      category: [selectedCategory],
      producer: 1, // ID de productor simulado/fijo
    };

    try {
      const responseData = await createProduct(dataToSend);
      Alert.alert('¡Producto Creado!', `El producto "${responseData.name}" se registró con éxito (simulado).`);
      setProductData(initialProductState); // Limpia el formulario
    } catch (error) {
      Alert.alert('Error al crear el producto', error.message);
    }
  };


  // --- Renderizado del Componente ---
  return (
    // SafeAreaView asegura que el contenido no se solape con elementos del OS (ej. notch)
    <SafeAreaView style={styles.container}>
      {/* KeyboardAvoidingView ajusta la pantalla para que el teclado no oculte los inputs */}
      <KeyboardAvoidingView
        behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
        style={{ flex: 1 }}
      >
        {/* ScrollView permite que el formulario sea desplazable si el contenido es muy largo */}
        <ScrollView contentContainerStyle={styles.innerContainer}>
          {/* Componente de UI que renderiza los campos del formulario.
              Se le pasan el estado y las funciones manejadoras como props. */}
          <ProductForm
            productData={productData}
            setProductData={setProductData}
            categories={categories}
            selectedCategory={selectedCategory}
            setSelectedCategory={setSelectedCategory}
            handleSubmit={handleSubmit}
            onAiFillRequest={handleAiFillRequest}
            isRecognizing={isRecognizing}
          />
        </ScrollView>
        
        {/* Modal personalizado para la selección de imagen.
            Es invisible por defecto y se controla con el estado 'isModalVisible'. */}
        <ImagePickerModal
          visible={isModalVisible}
          onClose={() => setIsModalVisible(false)}
          onCameraPress={() => {
            setIsModalVisible(false); // Cierra el modal primero
            handleTakePhoto();       // Luego, ejecuta la acción
          }}
          onGalleryPress={() => {
            setIsModalVisible(false); // Cierra el modal primero
            handleChoosePhoto();     // Luego, ejecuta la acción
          }}
        />

      </KeyboardAvoidingView>
    </SafeAreaView>
  );
};

export default ProductRegistrationScreen;

``