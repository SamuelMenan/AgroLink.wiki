## 3. Requisitos de Interfaces Externas

### 3.1 Interfaces de Usuario

La interfaz de usuario de **AgroLink** está diseñada para ser **intuitiva, accesible y adaptable al contexto rural**, asegurando que campesinos y distribuidores puedan utilizar la plataforma sin necesidad de experiencia técnica previa.
Se sigue una línea de diseño **simple, visual y educativa**, basada en principios de **usabilidad universal y diseño inclusivo**, priorizando la legibilidad, el contraste y la navegación guiada por IA.

* **Pantallas Principales**:
  Incluyen botones visibles como “Ayuda”, “Asistente IA” y “Mis Productos”, presentes en todas las secciones. Esto permite que el usuario navegue fácilmente y acceda a las funciones más relevantes, como la carga de productos o la consulta de pedidos.

* **Diseño de Pantallas**:

  * **Colores Primarios y Secundarios:** Tonos verdes y tierra que evocan naturaleza, sostenibilidad y agricultura.
  * **Tipografías Consistentes:** Fuentes sans-serif legibles, adaptadas tanto a pantallas de escritorio como móviles.
  * **Espaciado y Márgenes:** Uso de amplios márgenes y elementos grandes para mejorar la experiencia en dispositivos táctiles.
  * **Iconografía Educativa:** Íconos simples y reconocibles (cesta, hoja, mano, conexión) para guiar la interacción.
  * **Compatibilidad con modo offline:** Permite cargar y visualizar datos básicos incluso con conectividad limitada.

![Interfaz de ejemplo - AgroLink](https://github.com/user-attachments/assets/cf1d4a5b-7831-4f0f-9e4b-eccdaa94c37c)

---

### 3.2 Interfaces de Hardware

**AgroLink** está diseñada para funcionar eficientemente en una amplia gama de dispositivos, incluyendo aquellos utilizados en zonas rurales con recursos limitados.

* **Dispositivos Soportados:**
  Computadoras de escritorio, portátiles, tabletas y teléfonos móviles Android o iOS.
  Se prioriza la compatibilidad con equipos de gama media-baja y acceso por navegador.

* **Interacción con Hardware:**

  * **Red Eficiente:** Optimización para conexiones intermitentes o lentas. Los datos se sincronizan automáticamente cuando la red se restablece.
  * **Dispositivos de Entrada:** Soporte para pantallas táctiles, teclado y mouse.
  * **GPS Integrado:** Para facilitar la geolocalización de campesinos y la asignación logística de entregas.

* **Protocolos de Comunicación con Hardware:**
  Uso de **APIs nativas del navegador** y bibliotecas ligeras para garantizar compatibilidad, eficiencia y bajo consumo de recursos.

---

### 3.3 Interfaces de Software

Para ofrecer una experiencia robusta y escalable, **AgroLink** se integrará con diversos componentes de software y servicios externos.

* **Base de Datos:**
  AgroLink utilizará **Supabase** (alternativamente Firebase) para almacenamiento de datos de usuarios, productos, pedidos y transacciones.
  Características clave:

  * **Escalabilidad:** Soporte a miles de registros sin pérdida de rendimiento.
  * **Respaldo Automático:** Recuperación ante fallos o interrupciones.
  * **Seguridad:** Cifrado AES-256 en datos sensibles.

* **Tecnologías Usadas:**

  * **Frontend:** React.js con TypeScript y TailwindCSS para una interfaz responsiva y modular.
  * **Backend:** Node.js con Express o Python (FastAPI) para manejo de lógica de negocio.
  * **Base de Datos:** Supabase (PostgreSQL gestionado).
  * **IA Asistente:** OpenAI API o modelo local de NLP entrenado para asesoramiento guiado.

* **Integraciones Externas:**

  * **Autenticación:** OAuth 2.0 y Supabase Auth (login con correo y Google).
  * **Pasarelas de Pago:** Integración con PayU, Wompi o MercadoPago.
  * **Geolocalización:** Google Maps API o OpenStreetMap.
  * **Logística:** APIs de empresas de transporte local o nacional.

* **Intercambio de Datos:**

  * Comunicación entre frontend y backend mediante **RESTful API** con formato **JSON**.
  * Los datos de productos, usuarios y transacciones se cifran en tránsito mediante **HTTPS/TLS**.

---

### 3.4 Interfaces de Comunicaciones

Las comunicaciones entre los módulos del sistema **AgroLink** están diseñadas para garantizar **seguridad, eficiencia y compatibilidad con redes rurales**.

* **Protocolos de Comunicación:**
  Todas las transmisiones se realizan bajo **HTTPS**, garantizando confidencialidad e integridad de los datos.
  El backend podrá usar **WebSockets** para notificaciones en tiempo real (pedidos, mensajes, actualizaciones).

* **Formato de Mensajes:**
  Estructura basada en **JSON**, permitiendo un intercambio rápido y legible de datos como pedidos, perfiles o inventarios.

* **Seguridad de la Comunicación:**

  * **Cifrado SSL/TLS:** para proteger la información de usuario y transacciones.
  * **Autenticación de Dos Factores (2FA):** para accesos críticos (por ejemplo, transferencias o edición de perfil).
  * **Tokens JWT:** para mantener sesiones seguras y verificables.

* **Transferencia de Datos:**

  * **Sincronización en Tiempo Real:** entre campesinos, compradores y administradores mediante suscripción a eventos en Supabase o WebSockets.
  * **Compresión de Datos:** Uso de GZIP para minimizar el consumo de ancho de banda y optimizar la velocidad.
  * **Respaldo Programado:** Envío automático de registros críticos a la nube cada 24 horas.