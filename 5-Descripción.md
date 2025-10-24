# **2. Descripción**

## **2.1. Perspectiva del Producto**

---

La perspectiva del producto para **AgroLink** se centra en ofrecer una plataforma integral que conecte a campesinos, distribuidores, asociaciones rurales y consumidores finales dentro de un ecosistema agrícola digital.
AgroLink busca **modernizar el proceso de comercialización agrícola**, eliminando intermediarios, garantizando precios justos y promoviendo la sostenibilidad económica de las comunidades rurales.

La plataforma se integra como un sistema independiente, pero escalable, que puede comunicarse con aplicaciones móviles, servicios logísticos y entidades gubernamentales a través de **APIs**.
Su diseño prioriza la **accesibilidad, facilidad de uso y estabilidad en entornos rurales**, incluso con conectividad limitada.

---

## **2.2. Funciones del Producto**

---

AgroLink proporcionará las siguientes funciones principales:

* **Gestión de Usuarios:** Registro y autenticación de campesinos, distribuidores y compradores.
* **Gestión de Productos:** Publicación, edición y eliminación de productos agrícolas con detalles como precio, descripción, cantidad y fotografías.
* **Gestión de Pedidos:** Compra directa entre usuarios, con notificaciones automáticas de confirmación.
* **Chat y Soporte:** Sistema de mensajería directa y asistente virtual basado en IA para guiar a los usuarios.
* **Panel Administrativo:** Control y supervisión de usuarios, productos y transacciones.
* **Integraciones Externas:** APIs de logística, mapas y pasarelas de pago.
* **Educación Digital:** Módulo interactivo de aprendizaje para campesinos sobre uso del sistema y buenas prácticas agrícolas digitales.

### *Flujo General del Sistema*

#### Diagrama de Contexto — Versión 2.0

![Diagrama de Contexto AgroLink](https://github.com/user-attachments/assets/9f08c70f-80d2-4a01-aa89-6323e3bc1dc9)

---

## **2.3. Clases de Usuario y Características**

---

### *Clases de Usuario*

1. **Campesino:**

   * Publica productos agrícolas.
   * Administra su inventario.
   * Recibe notificaciones de ventas y calificaciones.

2. **Distribuidor / Comprador:**

   * Busca productos por tipo, precio o ubicación.
   * Realiza pedidos y califica a los productores.

3. **Administrador del Sistema:**

   * Supervisa usuarios, productos y reportes.
   * Gestiona alertas y soporte técnico.

4. **Asistente Virtual (IA):**

   * Brinda orientación al usuario.
   * Explica funciones básicas y responde preguntas.

#### Diagrama de Clases — Versión 2.0

![Diagrama de Clases AgroLink](https://github.com/user-attachments/assets/700eeb3a-bbe3-4473-9914-e3dc4e9791f2)

---

## **2.4. Entorno de Operación**

---

El sistema **AgroLink** está diseñado para operar en entornos rurales y urbanos con acceso a internet variable, optimizado para equipos de bajo rendimiento.

**Sistemas Operativos Compatibles:**

* `Windows`, `macOS`, `Linux` (plataformas de escritorio).
* `Android` y `iOS` (dispositivos móviles).

**Navegadores Compatibles:**

* `Google Chrome`, `Mozilla Firefox`, `Opera`, `Microsoft Edge`, `Safari`.

**Dispositivos Compatibles:**

* Computadores de escritorio, portátiles, tablets y teléfonos móviles.

**Requisitos Técnicos:**

* Conexión mínima recomendada de 1 Mbps.
* Resolución mínima: 1024x768 píxeles.
* 2 GB de RAM como mínimo para operación estable.

---

## **2.5. Restricciones de Diseño e Implementación**

---

### *Restricciones de Diseño*

* **Lenguaje de Programación:**
  El sistema será desarrollado con `TypeScript` y `React` para el frontend, junto con un backend en `Node.js` y `Express`.
* **Base de Datos:**
  Se utilizará `PostgreSQL` como gestor de base de datos principal.
* **Seguridad:**
  Implementación de cifrado `AES` y autenticación basada en `JWT`.
* **Accesibilidad Rural:**
  Interfaz ligera y optimizada para baja conectividad, con un modo de carga diferida.
* **Interfaz de Usuario:**
  Diseño basado en `Material UI` y `ShadCN/UI`, con tipografía legible y elementos grandes.
* **Compatibilidad:**
  Compatible con navegadores modernos y versiones móviles optimizadas.

---

## **2.6. Documentación del Usuario**

---

* **Manual del Usuario:**
  Incluye guías detalladas sobre registro, publicación de productos y gestión de pedidos.
* **Guía de Inicio Rápido:**
  Instrucciones resumidas para nuevos usuarios rurales.
* **Asistencia en Línea:**
  Chat interactivo con IA para resolver dudas dentro de la aplicación.
* **Actualizaciones Regulares:**
  Publicación de documentación digital (`PDF` y `Markdown`) con cada versión del sistema.
* **Tutoriales Interactivos:**
  Videos cortos y simulaciones prácticas sobre las principales funcionalidades.

---

## **2.7. Suposiciones y Dependencias**

---

### *Suposiciones*

* Los usuarios disponen de conexión a internet intermitente o de baja velocidad.
* Los campesinos cuentan con acceso a dispositivos móviles o computadores básicos.
* Los distribuidores usarán la plataforma para compras en volumen.
* Se respetan las regulaciones de comercio electrónico y protección de datos en Colombia.
* El sistema tendrá mantenimiento continuo y soporte remoto.

### *Dependencias*

* **Servicios Externos:** APIs de transporte, mapas y pasarelas de pago.
* **Base de Datos:** PostgreSQL como base principal.
* **Hosting:** Dependencia de servicios en la nube (`Render`, `Vercel` o `Railway`).
* **Frameworks:** React, Node.js, Express, ShadCN/UI y Tailwind CSS.
* **Compatibilidad:** Navegadores actualizados y soporte progresivo para versiones anteriores.

---
