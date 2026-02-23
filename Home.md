# PARKFLOW — Proyecto de Diseño de Software (Corte Uno)

---

## 1. Inicio / Presentación del proyecto

### Presentación del Problema

En los campus universitarios, la gestión de parqueaderos suele realizarse de forma manual o con herramientas poco integradas. Esto provoca problemas como plazas mal registradas, tiempos de espera innecesarios, errores en el cobro y falta de trazabilidad sobre los vehículos que ingresan y salen.

Estas dificultades afectan tanto a estudiantes y visitantes como al personal encargado del control del parqueadero, generando congestión, inconformidad y desorganización operativa.

### Solución Propuesta

**ParkFlow** es una aplicación diseñada para apoyar la gestión de parqueaderos universitarios mediante un sistema centralizado, modular y extensible. La aplicación permite registrar entradas y salidas de vehículos, asignar plazas, calcular tarifas y procesar pagos, manteniendo un control claro y auditable del flujo vehicular.

El sistema está pensado como una herramienta de apoyo al celador y a la administración, priorizando claridad, control y facilidad de mantenimiento.

---

## 2. Creatividad en la Presentación

La presentación del proyecto se realiza mediante un **video demostrativo** con un enfoque narrativo, donde se muestra:

- La problemática real en un parqueadero universitario.
- El rol del celador en horas pico.
- Cómo ParkFlow simplifica el registro de entradas, salidas y cobros.
- Una demostración breve del funcionamiento general del sistema.

 **Video de presentación:** (https://www.youtube.com/watch?v=HIEpZoa6D1E)

---

## 3. Fundamentos de Ingeniería de Software

El diseño de ParkFlow prioriza los siguientes atributos de calidad:

- **Usabilidad:** interfaz clara y directa para el personal del parqueadero.
- **Mantenibilidad:** arquitectura modular que facilita cambios y correcciones.
- **Reusabilidad:** componentes desacoplados que pueden reutilizarse en otros sistemas.
- **Escalabilidad:** posibilidad de extender el sistema (nuevos tipos de vehículos, tarifas o métodos de pago).
- **Seguridad y control:** gestión de roles y trazabilidad de acciones.

Estos atributos guían tanto el diseño como la implementación del sistema.

---

## 4. Diseño de Software

### Principios SOLID Aplicados

- **SRP (Single Responsibility Principle):**  
  Cada clase tiene una única responsabilidad.  
  Ejemplos:
  - `TicketService` se encarga únicamente de crear y cerrar tickets.
  - `SpotService` gestiona exclusivamente las plazas del parqueadero.
  - `AuthService` controla los permisos de los usuarios.

- **OCP (Open/Closed Principle):**  
  El sistema está abierto a extensiones y cerrado a modificaciones.  
  Ejemplo: se pueden agregar nuevos tipos de tarifas o métodos de pago sin modificar la lógica central.

- **LSP (Liskov Substitution Principle):**  
  Las clases `Car`, `Truck` y `Motorcycle` pueden usarse indistintamente como `Vehicle` sin afectar el comportamiento del sistema.

- **ISP (Interface Segregation Principle):**  
  Las interfaces son pequeñas y específicas (`PricingService`, `PaymentService`, `SpotService`).

- **DIP (Dependency Inversion Principle):**  
  Las clases de alto nivel dependen de abstracciones y no de implementaciones concretas, facilitando pruebas y cambios futuros.

---

### Patrones de Diseño Utilizados

- **Factory Method:**  
  Centraliza la creación de vehículos mediante `VehicleFactory`, evitando dependencias directas con clases concretas.

- **Strategy:**  
  Utilizado para el cálculo de tarifas (`PricingService`) y procesamiento de pagos (`PaymentService`), permitiendo intercambiar comportamientos en tiempo de ejecución.

- **Singleton:**  
  `ParkingManager` actúa como punto único de coordinación del sistema, garantizando una única instancia que orquesta los flujos principales.

---

### UML

 **Diagrama UML del sistema:**  

![alt](url)
<img width="1451" height="822" alt="diseño2 drawio" src="https://github.com/user-attachments/assets/72fa8552-a507-489d-817e-785e32484cbd" />


---

## 5. Implementación

### Estructura General del Código

El proyecto está organizado en paquetes según su responsabilidad:

- **`domain/`**  
  Contiene las entidades del dominio como `Vehicle`, `ParkingSlot`, `Ticket`, `User`.

- **`factory/`**  
  Implementa el patrón Factory para la creación de vehículos.

- **`repository/`**  
  Maneja la persistencia en memoria de plazas, tickets y usuarios.

- **`service/`**  
  Contiene la lógica de negocio dividida por contexto:
  - autenticación
  - gestión de plazas
  - tickets
  - tarifas
  - pagos

- **`manager/`**  
  Incluye `ParkingManager`, encargado de coordinar todos los servicios.


---

## 6. Prueba del Backend

Para validar el funcionamiento del backend se implementó una **prueba de flujo completo** desde consola, sin necesidad de interfaz gráfica.

### Flujo de Prueba

En la terminal sale como deberia hacerse el proceso de entrada y salida en texto plano, aun no se implementa la conexion con el front, simplementa se demustra que funciona con los patrones de diseño implementados.

### Evidencia del Patrón y SOLID

- El flujo no depende de clases concretas, solo de interfaces.
- Cambiar la estrategia de tarifa o pago no afecta el flujo principal.
- La prueba valida el correcto desacoplamiento del backend.

Este flujo se ejecuta desde la clase `Main.java`, permitiendo verificar la lógica de negocio sin UI.

---

## 7. Análisis Técnico

- **Alta cohesión:** cada clase cumple una función clara y bien definida.
- **Bajo acoplamiento:** uso extensivo de interfaces y patrones de diseño.
- **Facilidad de pruebas:** el backend puede probarse sin interfaz gráfica.
- **Extensibilidad:** el sistema permite agregar nuevas funcionalidades sin refactorizaciones profundas.

---

## 8. Créditos y Roles del Equipo

- **Ana Sofia Rodriguez Ferro** — Diseño UML y lógica de negocio  
- **Juan Camilo Silva Velasco** — Implementación de patrones y backend  
- **Santiago Barrera** — Creatividad y video de presentación  

---

## 9. Conclusión

ParkFlow demuestra la aplicación práctica de principios SOLID y patrones de diseño en un problema real, logrando un sistema mantenible, extensible y alineado con buenas prácticas de ingeniería de software. El proyecto sienta bases sólidas para futuras extensiones como persistencia en base de datos, integración web y despliegue en producción.

## 10. Adicionales
- LINK FIGMA FRONT_VIEW: https://www.figma.com/design/lzqDhzwhprifXqrRjUsh3d/Dise%C3%B1o-ParkingSpot?node-id=0-1&t=f7Ubp4le5roUrhxE-1