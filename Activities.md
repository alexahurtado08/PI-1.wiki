## 1. Team Members
Alexandra Hurtado David<br>
Isabella Camacho Monsalve<br>
Mariana Valderrama Castañeda<br>
Luis Angel Nerio Pereira<br>
## 2. Project Vision 
Is a service that includes a product for EAFIT which has to ensure the university computers, it´s called SafeDesk, which is a web application accompanied by IoT Hardware. This provides security to the University. Unlike the traditional security cameras that can only be used when the robbery is already made, our service sends real-time alerts. The project also includes a camera for facial recognition ofthe person who steals the equipment using an IA API
## 3. Product Vision Board

![Product Vision Board](https://github.com/user-attachments/assets/f8984f98-031b-4e00-b239-22f4b132247e)

## 4. Domain Model 

![Domain Model](https://github.com/user-attachments/assets/1fca49d3-bf8b-4b0f-acdc-e44cdfb25240)

## 5. Functional Requirements
* FN-01- The safeDesk system shall be able to detect the proximity of the computers to the door using sensors.
* FN-02- If a computer is taken out of the classroom then the safeDesk system shall be able to send an alert to the security of the university within 5 seconds.
* FN-03- The safeDesk system should allow real-time geolocation of the computer in case of theft or unauthorized movement.
* FN-04- If a computer is taken out of the classroom, the safeDesk system shall take a photograph of the person who removed the laptop.
* FN-05- The safeDesk system shall have a database of authorized personnel for facial recognition.
* FN-06- The safeDesk system could store a history of alerts, including the date, time, location, and user identified in each event.
* FN-07- If a computer is taken out of the classroom, the safeDesk system shall send the photograph of the person who stole the computer along with the security alert.
* FN-08- The SafeDesk system shall generate an audible alert in the classroom when a computer is moved without authorization.
* FN-09- The safeDesk system shall have wireless connectivity to send the notifications.
* FN-10- The safeDesk system should register, delete, and, modify, profiles of authorized personnel. 
* FN-11- The SafeDesk system shall provide a web interface for system management.
* FN-12- The safedesk should allow access only to users who have a username and password.
* FN-13- The safeDesk system must allow for the configuration of times when a computer can be removed. 
* FN-14- If a computer is taken out of the classroom, then the safeDesk system shall do a facial recognition of the authorized personnel within 3 minutes.
* FN-15- The safeDesk system could register or delete computers.
* FN-16- The SafeDesk system could display a confirmation message when an authorized user profile is registered, deleted, or modified.
* FN-17- The SafeDesk could allow integration with messaging services such as telegram messages for alerts
* FN-18-The SafeDesk system could send a notification each time an authorized user profile is created.
* FN-19- The safeDesk system could store information regarding the registered computers, like date of purchase, model, and previous reparations.
* FN-20-TheSafeDesk system should display the total number of registered user profiles.

## 6. Elevator Pitch

Did you know that 80% of university equipment thefts go unresolved due to lack of real-time tracking? SafeDesk changes that. It’s an advanced security solution for EAFIT, combining a web application with IoT hardware to protect university computers in real time. Unlike traditional security cameras that only help after a theft, SafeDesk prevents incidents by detecting unauthorized movements and sending instant alerts to security personnel.

Key Features:

* Real-time monitoring with IoT sensors that detect unauthorized access.
* Instant alerts with photos – Security staff receive a notification within seconds, including the photo of the person who removed the computer.
* Facial recognition AI to identify unauthorized users and store their data.
* Remote lockdown to immediately disable stolen devices.
* Data-driven security insights for better protection and resource optimization.

With SafeDesk, theft prevention becomes proactive. Security teams receive real-time alerts with critical evidence, allowing them to act immediately and ensure a safer university environment.

## 7. High Level Diagram

![20250212_143545](https://github.com/user-attachments/assets/2f4b0e18-1de7-44f2-b65a-96ebbe98be96)


## 8. UI kit Activity

## 9. Brand Manual

### Logo

***

![LogoSafeDesk](https://github.com/user-attachments/assets/f8b6d483-b566-4a69-be91-e9d2fb28ce27)


### Slogan 

***

"Smart security for a connected campus"

### Mission

***

To protect university technological resources through an intelligent security solution based on IoT, facial recognition, enabling real-time monitoring, immediate response to theft attempts, and efficient device management.

### Vision

***

To become the leading security system for academic environments, recognized for our innovation, reliability, and adaptability to the evolving needs of educational institutions, ensuring safer and more protected learning spaces.


### Color palette

***

![AdobeColor-SafeDesk](https://github.com/user-attachments/assets/dd262b70-2b24-4a31-a2e0-d4284a7c0705)

# 10. Usabilidad 
***

### Tarjeta de Usabilidad #1: Visibilidad del Estado del Sistema



* **Idea Clave:** Mantenerse informado 📊

* **¿Qué significa?** El sistema siempre debe comunicar al usuario lo que está ocurriendo (cargas, procesos, éxitos, errores) mediante retroalimentación clara y en tiempo razonable.

* **Ejemplo:** Una barra de progreso al subir un archivo, un mensaje de "Correo enviado".

* **Nuestro proyecto:** 🔐💻

En este momento este principio no se ve reflejado en nuestra pagina web pero si en nuestro entorno IoT cuando se da notificación de que el sistema se activó, cuando llegan las notificaciones al telegram etc. La idea es implementarlo a la pagina web al momento de realizar la ingtregación.

---



### Tarjeta de Usabilidad #2: Utilizar el Lenguaje del Usuario



* **Idea Clave:** Hablar claro 🗣️

* **¿Qué significa?** Usar palabras y conceptos familiares para el usuario, no jerga técnica interna del sistema. La comunicación debe ser natural.

* **Ejemplo:** Usar "Añadir al carrito" en vez de "Insertar ítem en contenedor temporal".


* **Nuestro proyecto:** 🔐💻

Consideramos que actualmente esta tarejta si se esta aplicando en nuestro desarrollo ya que en toda la página web se usa un lenguaje natural y adecuado para el futuro publico objetivo de la misma, haciendola de facil entendimiento y bastante intuitiva.


---



### Tarjeta de Usabilidad #3: Control y Libertad para el Usuario



* **Idea Clave:** Salidas de emergencia 🚪

* **¿Qué significa?** Permitir a los usuarios deshacer acciones (como borrar algo) o salirse de un estado no deseado fácilmente. Dar control y opciones como "Cancelar" o "Deshacer".

* **Ejemplo:** El botón "Deshacer" después de archivar un correo, o poder cancelar una descarga.

* **Nuestro proyecto:** 🔐💻

En nuestro desarrollo esta tarjeta aun no esta implemnteada, sin embargo, consideramos que es una parte importante y planeamos implementarla en un futuro  por ejmplo con el team de confirmar la inscripción y eliminación de personal Autorizado o desactivación de alertas. 


---



### Tarjeta de Usabilidad #4: Consistencia y Estándares



* **Idea Clave:** Seguir las reglas 📏

* **¿Qué significa?** Mantener la coherencia dentro del propio sistema y seguir las convenciones de la plataforma (web, iOS, Android). Los usuarios no deben preguntarse si palabras o acciones diferentes significan lo mismo.

* **Ejemplo:** Usar el mismo icono para la misma acción en todo el sitio, colocar la navegación principal siempre en el mismo lugar.

* **Nuestro proyecto:** 🔐💻

Actualmente nuestra platarforma solo esta en servidor local y de froma web, por ende esta tarjeta no se ha implementado, sin embargo lo ideal sería hacerlo de ser necesario en un futuro para mantener la coherencia de la misma. 

---



### Tarjeta de Usabilidad #5: Prevención de Errores



* **Idea Clave:** Mejor prevenir que curar 🛡️

* **¿Qué significa?** Diseñar la interfaz de forma que se eviten los errores antes de que ocurran, o confirmar acciones potencialmente problemáticas.

* **Ejemplo:** Deshabilitar un botón hasta que se llenen los campos necesarios, preguntar "¿Estás seguro de que quieres eliminar esto?".

* **Nuestro proyecto:** 🔐💻

Actualmente esta tarjeta aún no se implementa puesto que nuestro desarrollo aún es bastante basico, sin embargo en un futuro se podría implementar a acciones como agregar o eliminar Autorizados y desactivación de alertas. 

---



### Tarjeta de Usabilidad #6: Minimizar la Carga de Memoria (Reconocimiento sobre Recuerdo)



* **Idea Clave:** No me hagas pensar (ni recordar) 🧠

* **¿Qué significa?** Hacer visibles los elementos, acciones y opciones importantes. El usuario no debería tener que recordar información de una parte a otra de la interfaz.

* **Ejemplo:** Mostrar los pasos de un proceso de pago, mantener el menú principal siempre visible.

* **Nuestro proyecto:** 🔐💻

Consideramos que cumplimos con lo establecido en esta tarjeta, siempre procuramos tener una interfaz bastante intuitiva y con todas las herramientas necesarias a la vista del usuario en todo momento, sin necesidad de tener rutas extensas o complejas. 

---



### Tarjeta de Usabilidad #7: Flexibilidad y Eficiencia de Uso



* **Idea Clave:** Atajos para expertos 🚀

* **¿Qué significa?** Ofrecer aceleradores (como atajos de teclado o gestos) para usuarios experimentados, permitiendo un uso más rápido. El sistema debe ser útil para novatos y expertos.

* **Ejemplo:** Atajos como Ctrl+S para guardar, permitir personalizar barras de herramientas.

* **Nuestro proyecto:** 🔐💻

Actualmente no tenemos esta tarjeta implemnetada y la verdad no esta dentro de nuestras prioridades de desarrollo ya que es una herramienta que no consideramos tan necesaria o primordial para nuestro proyecto. 


---



### Tarjeta de Usabilidad #8: Diálogos Estéticos y Diseño Minimalista



* **Idea Clave:** Menos es más ✨

* **¿Qué significa?** Evitar mostrar información irrelevante o raramente necesaria. Cada elemento extra compite por la atención y reduce la visibilidad de lo importante.

* **Ejemplo:** Interfaces limpias, centradas en la tarea principal, sin desorden visual.

* **Nuestro proyecto:** 🔐💻

En lo que hemos desarrollado hemos procurado mantener una interfaz limpia, clara y concisa, pero manteniendo la amigabilidad y facil navegación para el usuario con el fin de brindarle una experiencia satisfactoria a la hora de navegar en la web. 

---



### Tarjeta de Usabilidad #9: Ayudar a Reconocer, Diagnosticar y Recuperarse de Errores



* **Idea Clave:** Ayuda útil en errores 🛠️

* **¿Qué significa?** Los mensajes de error deben ser claros (sin códigos), explicar el problema y sugerir una solución de forma constructiva.

* **Ejemplo:** "Contraseña incorrecta. Inténtalo de nuevo o haz clic en 'Olvidé mi contraseña'" en lugar de "Error de autenticación".

* **Nuestro proyecto:** 🔐💻

Esta tarejta aún no se encuentra implementada, sin embargo sería potecnialmente util en nuestro proyecto para el tema de contraseñas a la hora de inicio de sesión o con el tema de errores al intentar agregar un nuevo item a la base de datos. 


---



### Tarjeta de Usabilidad #10: Ayuda y Documentación



* **Idea Clave:** Ayuda fácil de encontrar ❓

* **¿Qué significa?** Si se necesita ayuda, esta debe ser fácil de localizar, enfocada en las tareas del usuario, concisa y listar los pasos a seguir.

* **Ejemplo:** Una sección de FAQ bien organizada, tooltips explicativos en iconos complejos, tutoriales paso a paso.

* **Nuestro proyecto:** 🔐💻


Esta tarjeta aun no se implementa, sin embargo lo ideal es crear un apartado en la web donde se puedan encontrar posibles preguntas frecuentes, un video tutorial de uso y otras cosas.
Aunque este desarrollo es para usuarios muy especificos consideramos que sería un plus y buena practica hacer esto. 