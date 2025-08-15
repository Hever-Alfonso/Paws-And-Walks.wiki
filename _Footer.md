---

# 1. Introducción

**Paws\&Walks** es una plataforma web que conecta de forma segura y confiable a dueños de mascotas con paseadores y cuidadores verificados, ofreciendo una experiencia integral que cubre búsqueda, contratación, pago y seguimiento de servicios.

El sistema abarca todo el ciclo de interacción: registro de usuarios, gestión de mascotas, publicación de solicitudes, asignación de horarios, seguimiento en tiempo real y evaluación del servicio.

El desarrollo se realizará con **Django** como framework principal, garantizando una arquitectura robusta, escalable y segura, con un backend eficiente y un frontend adaptable a distintos dispositivos.

---

## 1.1 Perspectiva del producto

**Paws\&Walks** es un producto independiente, con potencial de integración a servicios externos como:

* Pasarelas de pago: PayU, Stripe.
* Geolocalización: Google Maps API.
* Mensajería instantánea: WebSockets.

El sistema funcionará como intermediario digital entre dueños de mascotas y paseadores, centralizando todo el proceso en un único entorno.

### Interfaces del sistema

* **System interfaces:** Integración con APIs de mapas, pagos y autenticación (Google/Facebook login).
* **User interfaces:** Interfaz web responsiva, intuitiva y optimizada para móviles.
* **Hardware interfaces:** Compatible con navegadores modernos en desktop y móviles; sin hardware especial.
* **Software interfaces:** Conexión con servicios de pago, GPS y almacenamiento en la nube.
* **Communications interfaces:** Uso de HTTPS para seguridad y WebSockets para actualizaciones en tiempo real.
* **Memory:** Almacenamiento en base de datos PostgreSQL.
* **Operations:** Operaciones CRUD para usuarios, mascotas, servicios, horarios y calificaciones.
* **Site adaptation requirements:** Despliegue en servidores cloud (Heroku, AWS) con configuración para desarrollo, pruebas y producción.

---

## 1.2 Funciones del producto

El sistema ofrecerá:

1. Registro y autenticación segura con roles diferenciados (dueño/paseador).
2. Gestión de perfiles y verificación de identidad.
3. Administración de información de mascotas.
4. Publicación y control de solicitudes de servicio.
5. Gestión de horarios y disponibilidad de paseos.
6. Configuración de tarifas según servicio.
7. Confirmación y seguimiento del estado de reservas.
8. Monitoreo en tiempo real de los paseos.
9. Historial detallado de servicios.
10. Calificaciones y reseñas de usuarios.
11. Promedio de valoraciones en el perfil del paseador.
12. Chat interno seguro.

---

## 1.3 Características de los usuarios

El sistema está dirigido a:

* **Dueños de mascotas:** Personas que requieren paseos seguros y confiables para sus perros. Nivel digital medio, uso frecuente de smartphones.
* **Cuidadores:** Personas que ofrecen servicios de cuidado con acceso a internet, que necesitan herramientas para gestionar reservas, pagos y reputación.

Ambos perfiles deberán tener conocimientos básicos de navegación web y uso de formularios. La interfaz será diseñada para reducir barreras tecnológicas y evitar elementos innecesariamente complejos.

---

## 1.4 Limitaciones

* **Regulatorias:** Cumplimiento de la Ley 1581 de 2012 (Colombia) sobre protección de datos personales y uso responsable de la información.
* **Técnicas:** Dependencia de conexión a internet para todas las funcionalidades.
* **Cobertura inicial:** Operación limitada inicialmente a áreas urbanas de Colombia, con proyección de expansión.
* **Hardware:** Garantía de funcionamiento únicamente en dispositivos con navegadores modernos compatibles con HTML5 y CSS3.

---

## 1.5 Diagrama de contexto

El sistema sigue un modelo **cliente-servidor**:
Los usuarios interactúan mediante navegadores en dispositivos móviles o de escritorio, mientras que el backend en **Django** se conecta a una base de datos PostgreSQL y a APIs externas para geolocalización, pagos y notificaciones.

### Descripción textual

* **Dueño de mascota:** Registra su perfil, añade mascotas, solicita servicios, realiza pagos y califica.
* **Cuidador:** Configura su perfil, define disponibilidad y tarifas, acepta solicitudes y recibe pagos.
* **Paws\&Walks (Django):** Procesa solicitudes, administra datos y coordina integraciones externas.
* **Base de datos PostgreSQL:** Guarda usuarios, mascotas, solicitudes, tarifas, calificaciones y horarios.
* **Pasarela de pagos:** Procesa transacciones seguras.
* **Servicio de mapas:** Facilita seguimiento GPS y ubicación de paseadores.

### Representación gráfica simplificada

```
[Dueño de mascota] <---> [Paws&Walks - Django] <---> [Base de datos PostgreSQL]
       ↑                            ↑                        ↑
       |                            |                        |
 [Pasarela de pago]          [Google Maps API]         [Sistema de mensajería]
       ↑
    [Cuidador]
```

---

## 1.6 Descripción de actores

### Actor principal: Dueño de mascota

* **Rol:** Cliente que contrata paseos.
* **Responsabilidades:**

  * Crear perfil y registrar mascotas.
  * Publicar solicitudes.
  * Realizar pagos y calificar servicios.

### Actor principal: Cuidador

* **Rol:** Proveedor de servicios.
* **Responsabilidades:**

  * Configurar perfil, tarifas y disponibilidad.
  * Aceptar o rechazar solicitudes.
  * Completar el servicio y recibir valoraciones.

### Actor de soporte: Administrador del sistema

* **Rol:** Gestiona aspectos técnicos y operativos.
* **Responsabilidades:**

  * Verificar identidad de usuarios.
  * Atender reportes y disputas.
  * Supervisar el funcionamiento del sistema.

### Actores externos

* **Pasarela de pagos:** Procesa pagos y abonos de forma segura.
* **API de geolocalización:** Proporciona ubicación y rutas para seguimiento en tiempo real.

---

