# 1. Introducción

## 1.1 Propósito

El propósito de este documento es especificar los requisitos del software para el desarrollo de una plataforma web llamada **“AgroLink”**, diseñada para conectar directamente a campesinos con consumidores y grandes distribuidores, eliminando intermediarios que reducen sus ganancias.
El objetivo de AgroLink es promover el **comercio justo**, la **inclusión digital rural** y el **uso de tecnologías inteligentes** que ayuden al campesino a gestionar sus ventas, mejorar su alcance y fortalecer la economía agrícola local.

La plataforma busca convertirse en un punto de encuentro entre productores y compradores, ofreciendo un sistema eficiente, seguro y educativo, apoyado por un **asistente con inteligencia artificial (IA)** que orienta a los usuarios durante todo el proceso de uso.

## 1.2 Convenciones del Documento

Este documento sigue las siguientes convenciones de estructura y formato:

* **Títulos y subtítulos:** Se presentan jerárquicamente para una lectura ordenada y clara.
* **Historias de usuario:** Se redactan bajo el formato estándar: “Como [rol de usuario], quiero [necesidad] para [objetivo]”.
* **Requisitos funcionales y no funcionales:** Se numeran por separado (REQ y REQNF), para diferenciarlos claramente.
* **Prioridades:** Cada requisito indica su nivel de prioridad (alta, media o baja).
* **Entradas y salidas:** En las historias de usuario, las entradas (acciones del usuario) y salidas (respuestas del sistema) están claramente definidas.

## 1.3 Audiencia Destinada y Sugerencias de Lectura

Este documento de **Especificación de Requisitos de Software (ERS)** está dirigido a:

* **Miembros del equipo AgroLink:** Los integrantes responsables del diseño, desarrollo e implementación de la plataforma digital.
* **Profesor:** Encargado de la evaluación del proyecto académico, validando los avances técnicos y conceptuales.
* **Compañeros de clase:** Estudiantes que podrán comparar enfoques, soluciones y avances en proyectos similares.

Se recomienda comenzar la lectura desde la **Introducción** para entender el alcance general del proyecto, seguido de los **Requisitos Funcionales** y **No Funcionales** para conocer las especificaciones técnicas y de comportamiento del sistema.

## 1.4 Requisitos del Sistema

### 1.4.1 Requisitos Funcionales

* **REQ001:** Registro de campesinos y distribuidores.
* **REQ002:** Autenticación de usuarios mediante correo electrónico.
* **REQ003:** Recuperación de contraseña mediante correo.
* **REQ004:** Perfil de usuario con información básica (nombre, ubicación, tipo de productor).
* **REQ005:** Subida de productos agrícolas (nombre, foto, precio, descripción, cantidad disponible).
* **REQ006:** Visualización de productos por parte de los consumidores o distribuidores.
* **REQ007:** Sistema de búsqueda de productos por nombre, categoría o región.
* **REQ008:** Filtros avanzados (tipo de producto, precio, ubicación, disponibilidad).
* **REQ009:** Sistema de compra directa con confirmación de pedido.
* **REQ010:** Notificación en tiempo real al campesino cuando se realiza una compra.
* **REQ011:** Integración con pasarela de pago o simulador de pago digital.
* **REQ012:** Panel de control del campesino con estadísticas de ventas.
* **REQ013:** Asistente virtual con inteligencia artificial para orientar al usuario.
* **REQ014:** Sistema de calificación y comentarios de productos.
* **REQ015:** Gestión de inventario y actualización automática de stock.
* **REQ016:** Gestión de pedidos y seguimiento de entregas.
* **REQ017:** Integración con servicios de logística locales o simulados.
* **REQ018:** Envío de correos automáticos con confirmaciones o recordatorios.
* **REQ019:** Panel de administración para gestionar usuarios y productos.
* **REQ020:** Opción de contacto directo entre comprador y vendedor dentro de la plataforma.
* **REQ021:** Historial de transacciones y facturación básica.
* **REQ022:** Página de inicio con presentación de beneficios, impacto social y ambiental.
* **REQ023:** Sistema de registro guiado por IA (explicaciones paso a paso).
* **REQ024:** Modo offline limitado para zonas con baja conectividad.
* **REQ025:** Visualización de métricas sobre impacto económico y ambiental (opcional futuro).

### 1.4.2 Requisitos No Funcionales

* **REQNF001:** Escalabilidad del sistema para soportar múltiples usuarios simultáneamente.
* **REQNF002:** Alta disponibilidad y desempeño estable incluso con conexiones lentas.
* **REQNF003:** Interfaz intuitiva y accesible para usuarios con poca experiencia digital.
* **REQNF004:** Cumplimiento de estándares de seguridad en almacenamiento y transmisión de datos.
* **REQNF005:** Adaptabilidad a dispositivos móviles, tabletas y computadoras.
* **REQNF006:** Accesibilidad para usuarios con limitaciones visuales o de conectividad.
* **REQNF007:** Uso eficiente de recursos del navegador y del servidor.
* **REQNF008:** Mantenibilidad y modularidad del código fuente.
* **REQNF009:** Resiliencia ante fallos de conexión o interrupciones del servicio.
* **REQNF010:** Soporte multilenguaje (español principal, inglés opcional).
* **REQNF011:** Capacidad de actualización sin pérdida de información del usuario.
* **REQNF012:** Protección de datos personales conforme a la legislación vigente.
* **REQNF013:** Integración con APIs externas (mapas, logística, conectividad satelital).
* **REQNF014:** Monitoreo constante del rendimiento y tiempo de respuesta del sistema.
* **REQNF015:** Experiencia de usuario adaptada al contexto rural (simplicidad y claridad visual).
