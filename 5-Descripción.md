# 2. Descripción

## 2.1 Perspectiva del Producto

**AgroLink** se concibe como una plataforma web independiente destinada a conectar directamente a los campesinos productores con grandes distribuidores, minoristas y consumidores finales, eliminando intermediarios que reducen los ingresos de los agricultores.

El sistema está inspirado en modelos de comercio electrónico, pero adaptado al contexto rural latinoamericano, ofreciendo una interfaz sencilla, un asistente con inteligencia artificial (IA) educativa y un sistema logístico integrado.

AgroLink puede funcionar como un producto autónomo o integrarse dentro de un **ecosistema agrícola digital más amplio**, mediante el uso de **APIs** que permitan conectarse con aplicaciones móviles, servicios de transporte, soluciones de pago en línea y plataformas de conectividad satelital (como Starlink).

---

## 2.2 Funciones del Producto

El sistema permitirá realizar las siguientes funciones principales:

* Registro de campesinos, distribuidores y consumidores.
* Creación y edición de perfiles con datos básicos, ubicación y tipo de producción.
* Carga de productos agrícolas con imágenes, precios y descripciones.
* Visualización de un catálogo nacional de productos.
* Compra directa entre consumidores o distribuidores y productores.
* Sistema de pago y confirmación de pedido.
* Asistente virtual con IA para guiar al campesino en el uso de la plataforma.
* Calificación y comentarios sobre los productos y vendedores.
* Gestión de pedidos, inventario y entregas.
* Panel administrativo para monitoreo de usuarios y transacciones.
* Estadísticas sobre ventas, impacto económico y sostenibilidad ambiental.
* Comunicación directa entre comprador y campesino.

![Interfaz de ejemplo del sistema AgroLink](https://github.com/user-attachments/assets/20b4e925-5a63-4182-b4bc-ddfcbd8368af)

---

## 2.3 Clases de Usuarios y Características

### Clases de Usuarios

1. **Campesino/Productor:**
   Usuario principal del sistema. Publica productos agrícolas, gestiona pedidos, controla inventarios y recibe pagos directamente. Puede apoyarse en el asistente de IA para aprender el uso de la plataforma.

2. **Distribuidor/Consumidor:**
   Usuario comprador que puede acceder al catálogo, realizar pedidos, calificar productores y generar comentarios o reseñas.

3. **Administrador del Sistema:**
   Supervisa las operaciones de la plataforma, valida registros, monitorea transacciones y mantiene la seguridad e integridad de los datos.

4. **Asistente Virtual con IA:**
   Agente conversacional integrado que orienta al campesino en tareas básicas, resuelve dudas frecuentes y promueve el aprendizaje digital.

![Diagrama de usuarios - AgroLink](https://github.com/user-attachments/assets/f31c0831-e016-4431-8ec2-06d520ceab34)

---

## 2.4 Entorno de Operación

La aplicación funcionará en un entorno **web multiplataforma**, accesible desde zonas urbanas y rurales mediante conexión terrestre o satelital.

* **Plataformas de Hardware:** Computadoras de escritorio, portátiles, tabletas y dispositivos móviles.
* **Sistemas Operativos:** Windows, macOS, Linux y Android.
* **Navegadores Compatibles:** Google Chrome, Mozilla Firefox, Microsoft Edge y Safari.
* **Conectividad:** Compatible con redes 3G, 4G, 5G y satelital (Starlink o equivalentes).

---

## 2.5 Restricciones de Diseño e Implementación

### Restricciones de Diseño

* **Lenguaje de Backend:** Node.js (recomendado) o Python (alternativo).
* **Framework de Frontend:** React.js con TypeScript y TailwindCSS (para interfaz adaptada al entorno rural).
* **Base de Datos:** Supabase o Firebase, según la disponibilidad de conexión.
* **Normativas de Seguridad:** Cumplimiento con el **RGPD** y la **Ley 1581 de 2012 (Protección de Datos Personales en Colombia)**.
* **Interoperabilidad:** Debe permitir integración con servicios de pago, logística y conectividad.
* **Sostenibilidad:** Minimizar el uso de recursos de red y almacenamiento para facilitar el acceso desde zonas de baja conectividad.

---

## 2.6 Documentación del Usuario

La documentación incluirá:

* **Manual del Usuario:** Guía paso a paso sobre registro, carga de productos y gestión de pedidos.
* **Centro de Ayuda en Línea:** Accesible directamente desde la aplicación, con respuestas rápidas y soporte del asistente IA.
* **Tutoriales Interactivos:** Videos y guías breves diseñadas para usuarios rurales con poca experiencia digital.
* **FAQ (Preguntas Frecuentes):** Sección con soluciones comunes y enlaces a recursos educativos.

---

## 2.7 Supuestos y Dependencias

### Supuestos

* Los usuarios cuentan con **algún tipo de conexión a Internet**, aunque sea limitada.
* Los campesinos poseen **dispositivos móviles o computadores básicos** capaces de acceder al sistema.
* Los distribuidores y consumidores utilizarán navegadores actualizados.

### Dependencias

* **Servicios de Terceros:**

  * APIs de pasarelas de pago (por ejemplo, Wompi o PayU).
  * APIs de geolocalización y mapas (Google Maps, OpenStreetMap).
  * Programas de conectividad satelital (Starlink, HughesNet).
  * Plataformas de transporte local o nacional para gestión logística.
