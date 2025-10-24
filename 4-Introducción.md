# **4. Introducción**

## **4.1 Propósito**

### **Objetivo del Documento**

---

El objetivo de este documento es proporcionar una descripción completa del sistema **AgroLink**, una plataforma digital que conecta directamente a campesinos con grandes distribuidores y consumidores finales, eliminando intermediarios y promoviendo el comercio justo.

En este documento se detallan los **requisitos funcionales y no funcionales**, la arquitectura general del sistema, las tecnologías empleadas y los casos de uso principales.
Su propósito es servir como guía técnica para el desarrollo, implementación y mantenimiento de la aplicación, asegurando que cumpla con las necesidades de las comunidades rurales y los estándares de calidad exigidos.

Este documento está dirigido a los desarrolladores, gerentes de proyecto, entidades académicas y demás partes interesadas, garantizando una visión clara y común de los objetivos del sistema.

---

### **Descripción General de AgroLink**

AgroLink es una **plataforma digital inclusiva** creada para **empoderar al campesino colombiano**, ofreciendo un espacio donde pueda vender directamente sus productos agrícolas sin intermediarios, aumentar sus ingresos y fortalecer la economía rural.

* **Conexión directa:** Permite que los campesinos ofrezcan productos frescos directamente a distribuidores y consumidores.
* **Inclusión tecnológica:** Incluye un asistente virtual con inteligencia artificial que guía al usuario paso a paso.
* **Transparencia y comercio justo:** Los precios y ganancias son visibles y justos para todas las partes.
* **Logística eficiente:** Integración con servicios de transporte local y programas de conectividad satelital.
* **Educación digital:** Facilita la alfabetización tecnológica de comunidades rurales mediante el uso guiado del sistema.

---

## **4.2 Convenciones del Documento**

---

* **Tipografía:**

  * **Negrita:** Para destacar palabras clave, títulos y nombres de módulos.
  * *Cursiva:* Para aclaraciones o notas secundarias.
  * `Monoespaciado:` Para nombres de funciones, comandos o fragmentos de código.

* **Requisitos Funcionales:**
  Identificados con el prefijo `RQMF`, seguidos de un número secuencial.

* **Requisitos No Funcionales:**
  Identificados con el prefijo `RQMNF`, seguidos de un número secuencial.

* **Historias de Usuario:**
  Identificadas con el prefijo `HU`, seguidas de un número secuencial.
  Ejemplo: “Como campesino, quiero subir fotos de mis productos para venderlos directamente”.

---

## **4.3 Audiencia Destinada y Sugerencias de Lectura**

---

### **Entorno Técnico**

* **Campesinos y distribuidores:** Usuarios principales del sistema que realizarán las ventas y compras agrícolas.
* **Desarrolladores:** Encargados de construir, probar y mantener la plataforma.
* **Gerentes del Proyecto:** Responsables de la planificación, seguimiento y entrega del sistema.
* **Entidades Aliadas:** Instituciones o empresas que colaboran en temas de conectividad, transporte o pagos digitales.

### **Entorno Académico**

* **Profesor Encargado del Proyecto:** Evaluará los avances técnicos y documentales del sistema AgroLink.
* **Compañeros de Clase:** Analizarán los resultados y metodologías aplicadas, fomentando la retroalimentación y la colaboración académica.

---

# **4.4 Requerimientos del Sistema**

## **Alcance del Producto**

---

* **Registro y Autenticación:**

  * Registro mediante correo electrónico o redes sociales.
  * Inicio y cierre de sesión.
  * Recuperación de contraseña por correo electrónico.

* **Gestión de Perfiles:**

  * Perfiles de campesino y distribuidor con información básica, ubicación, tipo de producto y foto de perfil.
  * Edición o eliminación de datos y control del inventario agrícola.

* **Gestión de Productos:**

  * Publicación de productos agrícolas con nombre, descripción, precio, cantidad y fotografías.
  * Posibilidad de pausar o eliminar productos.

* **Compra y Venta Directa:**

  * Sistema de pedidos con pagos digitales o simulados.
  * Confirmaciones automáticas y notificaciones en tiempo real.

* **Asistente con IA:**

  * Asistente conversacional que guía al campesino en el uso de la plataforma y en educación digital básica.

* **Comentarios y Reseñas:**

  * Sistema de calificaciones y opiniones sobre los productos vendidos.

* **Logística y Entregas:**

  * Integración con APIs de transporte y geolocalización para coordinar despachos.

* **Panel Administrativo:**

  * Gestión centralizada de usuarios, productos y transacciones.

---

# **Requerimientos Funcionales**

## **Registro y Autenticación**

* **RQMF1:** Los usuarios podrán registrarse usando correo electrónico o redes sociales.
* **RQMF2:** El sistema permitirá inicio y cierre de sesión.
* **RQMF3:** Deberá ofrecer recuperación de contraseña vía correo.

## **Gestión de Perfiles**

* **RQMF4:** Los campesinos podrán crear, editar y eliminar sus perfiles.
* **RQMF5:** Los distribuidores podrán crear un perfil de empresa.
* **RQMF6:** Los perfiles incluirán foto, descripción, ubicación y tipo de producto.
* **RQMF7:** Los usuarios podrán actualizar su inventario.

## **Gestión de Productos**

* **RQMF8:** Permitir publicar productos con nombre, precio, descripción y foto.
* **RQMF9:** Permitir eliminar o pausar productos.
* **RQMF10:** Mostrar el catálogo en una vista pública y filtrable.

## **Compra y Venta Directa**

* **RQMF11:** Permitir que los consumidores compren directamente productos agrícolas.
* **RQMF12:** Generar notificaciones automáticas para ambas partes.
* **RQMF13:** Confirmar pedidos y registrar transacciones.

## **Asistente con IA**

* **RQMF14:** El sistema debe integrar un asistente virtual educativo.
* **RQMF15:** El asistente podrá responder preguntas y guiar en el proceso de registro y publicación.

## **Reseñas y Calificaciones**

* **RQMF16:** Los usuarios podrán calificar productos y dejar comentarios.
* **RQMF17:** Las calificaciones se mostrarán junto a los productos.

## **Logística y Entregas**

* **RQMF18:** El sistema podrá conectarse a APIs logísticas para rastrear pedidos.
* **RQMF19:** Permitir visualizar el estado de entrega del pedido.

## **Panel Administrativo**

* **RQMF20:** Los administradores podrán supervisar usuarios, productos y pedidos.

---

# **Requerimientos No Funcionales**

## **Desempeño y Escalabilidad**

* **RQMNF01:** El sistema debe ser escalable para soportar un número creciente de usuarios y productos.
* **RQMNF02:** Las búsquedas deben responder en menos de 2 segundos.
* **RQMNF03:** Los pedidos y notificaciones deben generarse en tiempo real.

## **Seguridad**

* **RQMNF04:** Todos los datos deben cifrarse mediante HTTPS y JWT.
* **RQMNF05:** Implementar autenticación segura y protección contra inyecciones SQL.
* **RQMNF06:** Cumplir con la Ley 1581 de 2012 (Protección de Datos Personales).

## **Usabilidad**

* **RQMNF07:** La interfaz debe ser intuitiva, legible y accesible para usuarios rurales.
* **RQMNF08:** Debe ser responsive, funcionando en móviles, tabletas y PC.
* **RQMNF09:** Integrar iconografía clara y botones grandes para facilitar la interacción.

## **Mantenibilidad y Portabilidad**

* **RQMNF10:** El código debe seguir una arquitectura modular y documentada.
* **RQMNF11:** Las actualizaciones no deben afectar los datos del usuario.
* **RQMNF12:** Compatibilidad con navegadores modernos y dispositivos Android.

## **Conectividad y Fiabilidad**

* **RQMNF13:** El sistema debe tolerar caídas temporales de red y sincronizar datos al reconectarse.
* **RQMNF14:** Realizar copias de seguridad automáticas semanalmente.
* **RQMNF15:** Permitir el uso parcial sin conexión (modo offline limitado).

---

# **Referencias**

No aplica.
