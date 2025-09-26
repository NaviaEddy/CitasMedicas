# 🏥 Sistema de Gestión de Citas Médicas

## 👨‍💻 Autor
- **Nombre:** Navía Condori Eddy  
- **Carrera:** Ing. en Ciencias de la Computación  
- **Universidad:** San Francisco Xavier de Chuquisaca  
- **Año:** 2023  

---

## 📖 Descripción del Proyecto
Este sistema permite gestionar de manera eficiente la reserva y seguimiento de citas médicas entre pacientes y médicos. Incluye módulos de autenticación, gestión de usuarios y médicos, historial médico, pagos y notificaciones, proporcionando una experiencia segura y centralizada tanto para pacientes como para profesionales de la salud.  

El sistema está diseñado con una arquitectura limpia, asegurando escalabilidad y mantenibilidad, y utiliza colas de mensajería para el manejo de notificaciones vía correo electrónico y SMS.  

---

## ✨ Características del Proyecto
- 🧑‍⚕️ **Gestión de médicos y usuarios**: registro, actualización y administración de información.  
- 📅 **Reserva y cancelación de citas** de manera rápida y segura.  
- 📜 **Historial médico del paciente** centralizado y accesible.  
- 💳 **Gestión de pagos** de las citas.  
- ✉️ **Notificaciones** vía SMS y correo electrónico.  
- 🐇 **Colas de mensajería con RabbitMQ** para manejo de correos electrónicos.  
- 🐳 **Orquestación de servicios con Docker** para backend, frontend, bases de datos y RabbitMQ.  
- 🌐 **API REST** para comunicación entre módulos.  

---

## 🛠️ Tecnologías Utilizadas

### Backend
- **Node.js** → Desarrollo del backend con Clean Architecture  
- **TypeORM** → Gestión de base de datos MySQL  
- **Mongoose** → Gestión de base de datos MongoDB  
- **RabbitMQ** → Colas de mensajería  

### Frontend
- **Vue.js** → Desarrollo de la interfaz web  
- **API REST** → Comunicación entre frontend y backend  

### Contenerización
- **Docker** → Orquestación de servicios (backend, frontend, bases de datos y RabbitMQ)  

---

## 🖼️ Imágenes del Sistema

### 💻 Frontend
<img width="1452" height="892" alt="image" src="https://github.com/user-attachments/assets/f4376337-e944-4c81-935f-52e8e1c57117" />

*Pantalla de inicio de sesión del sistema.*

<img width="597" height="823" alt="image" src="https://github.com/user-attachments/assets/8bb33dd5-3e08-4c0d-a5fb-897bdbafb5a9" />

*Pantalla para crear cuenta*

<img width="1901" height="896" alt="image" src="https://github.com/user-attachments/assets/2536c39a-bbe0-4654-808b-91eb80b9c4a1" />

*Pantalla de inicio*

---

## 📌 Estado del Proyecto
✅ Backend y frontend completamente desarrollados  
✅ Integración de bases de datos MySQL y MongoDB  
✅ Implementación de colas de mensajería con RabbitMQ  
⚙️ Pruebas finales y ajustes de rendimiento en curso  
📌 Documentación y despliegue en ambiente de producción pendiente  

---

> [!IMPORTANT]  
> Por motivos de confidencialidad, no es posible compartir el código fuente ni el funcionamiento del sistema debido a la protección de los datos de los usuarios, pero se puede discutir sobre el proceso de desarrollo y las decisiones técnicas tomadas.
