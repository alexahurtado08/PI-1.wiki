**Product definition and Software Requirements Specification**
# 1. Introduction

## 1.1 Purpose

The project consists of developing an anti-theft system for a university to address the problem of stolen computers in computer rooms. The device will use radio frequency signals to detect when a computer leaves the room and will have an authentication system based on facial recognition with AI or NFC technology.

Additionally, it will be connected to IoT to send real-time information, allowing security personnel to act quickly, such as locking the university doors if a computer is taken out of the room. A GPS system will also be included to track the device’s location.

The purpose of the software is to improve university security, prevent theft, and ensure that there is no shortage of devices for students.


## 1.2 Scope
> **a) Software Products to be Developed**

The SafeDesk system will include the following software components:
1. **Web Monitoring and Management Application:** A centralized platform to view alerts, manage monitored devices, and access historical records.

2. **Facial Recognition and NFC Authentication System:** Software for identifying and validating authorized users via facial recognition and/or NFC cards.

3. **Real-Time Alert Module:** A notification service that will send alerts to university security personnel when a device is moved outside the permitted area.

4. **Device Tracking System:** A geolocation feature to track the location of devices in case of theft attempts.

5. **API for IoT Device Communication:** Middleware that enables integration between sensors, cameras, and the SafeDesk application.

> **b) Software Functionality**

The SafeDesk system is designed to prevent computer theft within university laboratories through the following key functions:

* Continuous monitoring of device location within classrooms.
* Automatic detection of unauthorized device movement.
* Real-time alert notifications to security personnel.
* Capture of photographic evidence of potential incidents via facial recognition.
* Access control for devices using NFC or biometric authentication.
* Tracking and locating devices in case of loss or theft.

> **c) Application, Benefits, Objectives, and Goals**

SafeDesk is a digital security and IoT solution designed for academic environments to protect computing equipment from theft and unauthorized access.

**Benefits:**
* Theft prevention: Detects and deters theft attempts in real time.
* Automated security: Reduces the need for manual surveillance in laboratories.
* Efficient access control: Ensures that only authorized personnel can use and move the devices.
* Evidence backup: Captures images and data to facilitate the identification of intruders or theft attempts.
* Improved asset management: Allows tracking and administration of devices from a centralized platform.

**Objectives:**
* Implement a real-time monitoring system for computing equipment in university classrooms.
* Develop an immediate notification mechanism for unauthorized removal attempts.
* Integrate a biometric and NFC authentication system to enhance security.
* Ensure a response time of less than 2 seconds for security alerts.

**Goals:**
* Achieve a 90% accuracy rate in facial recognition to minimize false positives.
* Reduce incidents of computer theft or loss by 80% within the first year of operation.

> **d) Consistency with Higher-Level Specifications**

The development of SafeDesk aligns with university security requirements and regulations. It will ensure compatibility with the existing network infrastructure and comply with data privacy regulations regarding biometric information and device tracking.

## 1.3 Prodcut overview 
### 1.3.1 Product perspective
SafeDesk is a digital security and IoT solution designed for academic environments to protect computing equipment from theft and unauthorized access. It has a web application which will be developed using the Django web framework. Bootstrap on the other hand, will provide an easy to use interface improving the managing efficiency of the product. Since there is a lot of critical data involved in a security system, we will be using  MySQL to have an organized and secure database. Our system involves helpful and vital features like a tracking system, IoT device communication and a real time alert model all of which will be developed using Arduino Cloud and external APIs provided by Google or OpenAI. Authentication will also be a very big part in our project, we are planning to incorporate an NFC system along with facial recognition in order to ensure security in our implementation.

### 1.3.2 Product functions
* **Notification System:** Detects unauthorized computer movements and sends alerts to security personnel.

* **Facial Recognition:** Verifies authorized personnel for maintenance-related removals.

* **Geolocation Tracking:** Provides real-time computer location tracking via GPS.

* **User Management:** Manages profiles of authorized personnel.

* **Access Control:** Secures system access with username and password authentication.

* **Web Interface:** Enables system management and alert monitoring.

* **Audible Alerts:** Triggers warnings for unauthorized computer movements.

### 1.3.3 User characterisitcs

The anti-theft security system is designed to be implemented in a university to prevent the theft of computers in computer rooms. The main user groups that will interact with the system in different ways include:

> a) Security Staff
- **Education level:** Technical training or security certifications.  
- **Experience:** Responsible for campus surveillance and monitoring, with experience in security but limited knowledge of advanced IoT systems.  
- **Disabilities:** Visual or hearing impairments should be considered.  
- **Technical experience:** Basic to intermediate. They need a clear interface to receive real-time alerts and act quickly in case of theft.  

> b) University Technical and Infrastructure Staff
- **Education level:** Training in computer science, electronics, telecommunications, or related fields.  
- **Experience:** Responsible for installing, configuring, and maintaining the security system.  
- **Disabilities:** Visual, hearing, and motor impairments should be considered.  
- **Technical experience:** Advanced. They manage IoT devices, integrate them into the university’s infrastructure, and fix technical issues.  

> c) Professors and Students (Computer Users)
- **Education level:** Basic.  
- **Experience:** Frequent use of computers in computer rooms for academic activities.  
- **Disabilities:** They do not interact with the device.  
- **Technical experience:** No advanced knowledge is required since they do not interact directly with the anti-theft system, only with the protected computers.  

  
### 1.3.4 Limitations
The SafeDesk system is subject to various limitations that may affect its design, implementation, and operation. 
> a) **Regulatory Policies**
* The system must comply with data protection regulations regarding biometric authentication (e.g., university privacy policies).
* Facial recognition must adhere to ethical guidelines and ensure user privacy and consent.
* NFC authentication must be securely encrypted to prevent unauthorized cloning or access.
> **b) Hardware Limitations**
* The facial recognition module requires cameras with a minimum of 720p resolution for accurate identification.
* NFC authentication requires compatible card readers and RFID/NFC tags.
* Devices must be connected to a stable power source to ensure continuous operation.
> **c) Interfaces with Other Applications**
* Compatibility with existing security management software is required.
* The system must support integration with IoT tracking devices and sensors.
> **d) Parallel Operation**
* The system should not interfere with the normal operation of computers in the laboratory.
**> e) Audit Functions**
* The system must log all authentication attempts, unauthorized access attempts, and device movement history.
* Audit logs must be stored securely.
**> f) Control Functions**
* The system should allow remote activation and deactivation of security measures.
> **g) Signal Link Protocols**
* Alerts must be sent via secure push notifications, SMS, or email.
> **h) Quality Requirements**
* The system must achieve a 99.5% uptime to ensure continuous security monitoring.
> **i) Application Criticality**
* SafeDesk is a high-priority security system for university equipment protection.
> **j) Security and Protection Considerations**
* Only authorized users can access the system with verified credentials.
* Users must create strong passwords and administrators should change them periodically.
> **k) Physical/Mental Considerations**
* The system must be designed to minimize distractions and avoid interfering with normal classroom activities.
* Facial recognition should work under various lighting conditions to ensure usability.


## 1.4 Definitions

* **AI:** Artificial Intelligence. In this case, we are referring to an external AI we are planning to use for the facial recognition part of our application.

* **IoT:** Internet of Things. It is a net of devices and objects with internet connection which allow to send and receive data.

* **API:** Application Programming Interface. Interface that brings an external given functionality or data to the application.

* **Database:** Server where the application's data is stored for later reading in order to display something to the user or authentication.

* **NFC:** Near Field Communication.  Technology based in electromagnetic induction and RFID used to transfer data wirelessly between close devices.

* **RFID:** Radio Frequency Identification. Technology which allows objects to be identified using radio waves.

* **GPS:** Global Positioning System. It is a space-based radio-navigation system that uses satellites to broadcast navigation signals. Used for the monitoring and control in the application.

* **CPU usage:** Percentage of a computer's Central Processing Unit capacity that is being used to run the application.

***
# 2. References
> **Examples of Input/Output Formats and Analysis Studies**

**Input format:** Authorized user data for facial authentication (name, ID, position, photo in JPEG format).
**Output format:** Alert notifications with the following content:

json
CopyEdit
{
"date": "2025-02-06",
"time": "15:30",
"location": "Classroom B101",
"detected_user": "Unauthorized",
"evidence_image": "Image_URL"
}

> **Background Information**

* **System Purpose:** Protect university computer inventory through monitoring, alerts, and facial authentication.
* **Expected Benefits:** Improved security and optimized hardware maintenance.

> **Description of Problems the Software Will Solve**

* **Prevent computer theft:** Immediate notification and device tracking.
* **Maintenance Control:** Ensure that only authorized personnel handle computers.

> **Technologies and Libraries:**

In terms of development, we will be using the following technologies and libraries. They can slightly change over time due to punctual needs found during development.

**Django**
* Django-REST-framework (library-package)
* [https://docs.djangoproject.com/en/5.0/ ](https://docs.djangoproject.com/en/5.0/ )
* [https://www.django-rest-framework.org/](https://www.django-rest-framework.org/)

**HTML**
* [https://developer.mozilla.org/en-US/docs/Web/HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)

**CSS**
* [https://developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
 
**JavaScript**
* [https://developer.mozilla.org/en-US/docs/Web/javascript](https://developer.mozilla.org/en-US/docs/Web/javascript)



***
# 3. Specific requirements 

## 3.1  External Interfaces

> Google Vision API

* **Purpose:** Process facial recognition for user authentication.

* **Input:** Image captured from the device’s camera.

* **Output:** Identity confirmation with a percentage of accuracy.

> SQL/MongoDB Database

* **Purpose:** Store user information, access logs, and events.

* **Input:** Authentication data, usage logs, and system configurations.

* **Output:** Response with requested information for reports or validations.

> SMTP Email Server/Push Notifications

* **Purpose:** Send alerts and notifications about unauthorized access or system failures.

* **Input:** Alert data (type, user, location).**

* **Output:** Email or notification sent to the administrator.

> Google Maps API (Optional)

* **Purpose:** Display the location of devices if they are moved without authorization.

* **Input:** Device geolocation data.

* **Output:** Map location with a visual alert.

> NFC/Bluetooth Protocol

* **Purpose:** Allow authentication using NFC cards or paired devices.

* **Input:** NFC card data or ID of an authorized Bluetooth device.

* **Output:** Access validation.

> Arduino Cloud IoT

* **Purpose:** Monitor hardware security components such as motion sensors, tamper detection, and remote access control.

* **Input:** Sensor data (e.g., movement, unauthorized device disconnection).

* **Output:** Alerts and logs stored in the cloud, triggering notifications or automated security actions.


## 3.2 Functions
* **FN-01**- The safeDesk system shall be able to detect the proximity of the computers to the door using sensors.
* **FN-02**- If a computer is taken out of the classroom then the safeDesk system shall be able to send an alert to the security of the university within 5 seconds.
* **FN-03**- The safeDesk system should allow real-time geolocation of the computer in case of theft or unauthorized movement.
* **FN-04**- If a computer is taken out of the classroom, the safeDesk system shall take a photograph of the person who removed the laptop.
* **FN-05**- The safeDesk system shall have a database of authorized personnel for facial recognition.
* **FN-06**- The safeDesk system could store a history of alerts, including the date, time, location, and user identified in each event.
* **FN-07**- If a computer is taken out of the classroom, the safeDesk system shall send the photograph of the person who stole the computer along with the security alert.
* **FN-08**- The SafeDesk system shall generate an audible alert in the classroom when a computer is moved without authorization.
* **FN-09**- The safeDesk system shall have wireless connectivity to send the notifications.
* **FN-10**- The safeDesk system should register, delete, and, modify, profiles of authorized personnel. 
* **FN-11**- The SafeDesk system shall provide a web interface for system management.
* **FN-12**- The safedesk should allow access only to users who have a username and password.
* **FN-13**- The safeDesk system must allow for the configuration of times when a computer can be removed. 
* **FN-14**- If a computer is taken out of the classroom, then the safeDesk system shall do a facial recognition of the authorized personnel within 3 minutes.
* **FN-15**- The safeDesk system could register or delete computers.
* **FN-16**- The SafeDesk system could display a confirmation message when an authorized user profile is registered, deleted, or modified.
* **FN-17**- The SafeDesk could allow integration with messaging services such as telegram messages for alerts
* **FN-18**-The SafeDesk system could send a notification each time an authorized user profile is created.
* **FN-19**- The safeDesk system could store information regarding the registered computers, like date of purchase, model, and previous reparations.
* **FN-20**-TheSafeDesk system should display the total number of registered user profiles.

## 3.3 Usability requirements
* **US-01: Compact and Portable Design** – The system hardware could be small to facilitate installation in any computer room without taking up unnecessary space or affecting the mobility of university equipment.
* **US-02: Memory and CPU Usage Optimization** – The application could minimize memory and processing consumption, ensuring efficient device performance.
* **US-03: User-Friendly and Easy-to-Use Design** – The platform should have a clear and organized interface that facilitates navigation without requiring training.
* **US-04: Easy Installation** – The system could have a simple and fast installation process that does not require advanced technical knowledge, allowing university staff to configure it in less than 30 minutes.
* **US-05: Function Identification and Accessibility**– All system functions must be clearly labeled and accessible within a few clicks or interactions.

## 3.4 Performance requirements

* **PF-01: Terminal Support** – The system could support up to 50 computers being monitored simultaneously per network node.
* **PF-02: Authentication Time** – Facial recognition or NFC processes should be completed in less than 3 minutes to avoid delays in operation.
* **PF-03: Failure Recovery Time** – In the event of a critical failure, the could restore its operation in less than 60 seconds without manual intervention.
* **PF-04: Maximum Server Load** – The server should be able to handle up to 1000 simultaneous alerts without the response time exceeding 5 seconds.
* **PF-05: Network Consumption** – The system could use less than 1 Mbps of bandwidth per monitored device to ensure optimal operation on university networks.

## 3.5 Logical database requirements

* **DB-01:** All authorized user profiles in the database shall have a unique identifier (ID number or email) to ensure data integrity and avoid duplicate records.
* **DB-2:** SafeDesk administrators shall have the ability to query events stored in the database to generate reports and analyze security incidents.
* **DB-03:** The Manager entity shall be linked to the Authentication entity, allowing verification of the manager's identity when performing actions on computers.
* **BD-04:** The database shall be updated for the creation or modification of user-profiles and computer data.
* **BD-5:** Caretakers should have access only to view alerts and mark events as attended to.


## 3.6 Design constraints
> **a) Compatibility with Existing Infrastructure**

The system must integrate with the university's network and security infrastructure without requiring significant changes to existing equipment.


> **b) Use of Specific Hardware**

The monitoring devices must be compatible with NFC sensors and facial recognition cameras previously selected.


> **c) Operating System Integration**

The system should be designed to interact optimally with the operating systems on which it will run, leveraging the specific features of each platform.

> **d) Maximum Response Time**

All security alerts must be processed and sent within 2 seconds to ensure real-time response.


> **e)System Availability**

The system must guarantee 99.5% availability, ensuring minimal downtime.


***
# 4. Video
[Video link](https://youtu.be/tSBbfhxJqms?si=9EW7y8G_7eg9C77B)

***
# 5. Project management
This content can be found in the [Weekly](https://github.com/alexahurtado08/PI-1/wiki/Weekly) and [1. Retrospective Delivery 1](https://github.com/alexahurtado08/PI-1/wiki/Retrospective-reports#1-retrospective-delivery-1) pages.

