# ParkFlow — Sistema de Gestión de Parqueadero Universitario
 
> Proyecto de Diseño de Software — Universidad  
> **Entrega 2:** Persistencia, Seguridad, Resiliencia y Observabilidad
 
---
 
## Tabla de Contenidos
 
- [Presentación del Proyecto](#-presentación-del-proyecto)
- [Solución Propuesta](#-solución-propuesta)
- [Stack Tecnológico](#-stack-tecnológico)
- [Arquitectura y Patrones de Diseño](#-arquitectura-y-patrones-de-diseño)
- [Principios SOLID](#-principios-solid)
- [Seguridad — JWT + Spring Security](#-seguridad--jwt--spring-security)
- [Resiliencia — Circuit Breaker + Retry](#-resiliencia--circuit-breaker--retry)
- [Observabilidad — Prometheus, Grafana y Jaeger](#-observabilidad--prometheus-grafana-y-jaeger)
- [Base de Datos — Supabase PostgreSQL](#-base-de-datos--supabase-postgresql)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Endpoints del Backend](#-endpoints-del-backend)
- [Roles y Flujos](#-roles-y-flujos)
- [Cómo Correr el Proyecto](#-cómo-correr-el-proyecto)
- [Pruebas en Vivo](#-pruebas-en-vivo)
- [Equipo](#-equipo)
 
---
 
##  Presentación del Proyecto
 
En los campus universitarios, la gestión de parqueaderos suele realizarse de forma manual o con herramientas poco integradas. Esto provoca plazas mal registradas, tiempos de espera innecesarios, errores en el cobro y falta de trazabilidad sobre los vehículos que ingresan y salen.
 
Estas dificultades afectan tanto a estudiantes y visitantes como al personal encargado del control, generando congestión, inconformidad y desorganización operativa.
 
 **Video demostrativo (Entrega 1):** (https://www.youtube.com/watch?v=HIEpZoa6D1E)  
 **Diseño Figma:** (https://www.figma.com/design/lzqDhzwhprifXqrRjUsh3d/Dise%C3%B1o-ParkingSpot?node-id=0-1&t=f7Ubp4le5roUrhxE-1)
 
---
 
## Solución Propuesta
 
**ParkFlow** es una aplicación diseñada para apoyar la gestión de parqueaderos universitarios mediante un sistema centralizado, modular y extensible. Permite:
 
- Registrar entradas y salidas de vehículos
- Asignar plazas automáticamente según tipo de vehículo
- Calcular tarifas y procesar pagos
- Gestionar usuarios por roles (Admin, Celador, Usuario)
- Mantener control claro y auditable del flujo vehicular
 
---
 
##  Stack Tecnológico
 
### Backend
| Tecnología | Versión | Uso |
|---|---|---|
| Spring Boot | 3.5.13 | Framework principal |
| Java | 17 | Lenguaje |
| Spring Security + JWT | jjwt 0.12.3 | Autenticación y autorización |
| Spring Data JPA | — | Persistencia |
| PostgreSQL (Supabase) | — | Base de datos en la nube |
| Micrometer + Prometheus | — | Métricas |
| OpenTelemetry + Jaeger | — | Trazas distribuidas |
| BCryptPasswordEncoder | — | Hash de contraseñas |
 
### Frontend
| Tecnología | Uso |
|---|---|
| TypeScript puro | Lenguaje, sin framework |
| Vite | Bundler |
| Fetch API + AbortController | Peticiones HTTP con timeout |
| localStorage | Gestión de sesión JWT |
 
### Observabilidad (Docker)
| Servicio | Puerto | Función |
|---|---|---|
| Prometheus | 9090 | Recolección de métricas |
| Grafana | 3001 | Visualización de dashboards |
| Jaeger | 16686 | Trazas distribuidas |
 
---
 
##  Arquitectura y Patrones de Diseño
 
### Diagrama UML
 
> *(Insertar diagrama UML aquí)*
 
### Patrones implementados
 
**Factory Method**  
Centraliza la creación de vehículos mediante `VehicleFactory`, evitando dependencias directas con clases concretas.
 
**Strategy**  
Utilizado para el cálculo de tarifas (`PricingService`) y procesamiento de pagos (`PaymentService`), permitiendo intercambiar comportamientos en tiempo de ejecución sin modificar la lógica central.
 
**Singleton**  
`ParkingManager` actúa como punto único de coordinación del sistema, garantizando una única instancia que orquesta los flujos principales.
 
**Facade**  
`ParkingFacade` encapsula toda la lógica de negocio de la capa JPA, exponiendo una interfaz simple a los controllers. Los controllers nunca acceden directamente a los repositorios.
 
---
 
##  Principios SOLID
 
| Principio | Aplicación en ParkFlow |
|---|---|
| **SRP** | `TicketService` solo crea y cierra tickets. `SpotService` solo gestiona plazas. `AuthService` solo controla permisos. |
| **OCP** | Se pueden agregar nuevos tipos de tarifas o métodos de pago sin modificar la lógica central. |
| **LSP** | `Car`, `Truck` y `Motorcycle` son intercambiables como `Vehicle` sin afectar el comportamiento del sistema. |
| **ISP** | Interfaces pequeñas y específicas: `PricingService`, `PaymentService`, `SpotService`. |
| **DIP** | Los controllers dependen de `ParkingFacade` (abstracción), no de repositorios concretos. |
 
---
 
##  Seguridad — JWT + Spring Security
 
La autenticación es completamente propia, sin dependencia de servicios externos de auth.
 
### Flujo de autenticación
 
```
Cliente → POST /api/auth/login
       ← JWT firmado con HS256 (expira en 24h)
 
Siguientes requests → Authorization: Bearer <token>
                    → JwtFilter valida firma y extrae username + role
                    → Spring Security inyecta Authentication en el contexto
```
 
### Implementación clave
 
**`JwtUtil.java`** — Genera y valida tokens:
- Firma con `HMAC-SHA256` usando clave secreta configurable
- Incluye `username` y `role` en el payload
- Expiración configurable vía `application.properties`
 
**`JwtFilter.java`** — Intercepta cada request:
- Extrae el token del header `Authorization`
- Valida firma y expiración
- Inyecta el contexto de seguridad si es válido
 
**`SecurityConfig.java`** — Define reglas de acceso:
- `/api/auth/login` y `/api/auth/register` → públicos
- `/actuator/health` y `/actuator/prometheus` → públicos
- Todo lo demás → requiere JWT válido
- Sesiones **stateless** — el servidor no guarda estado de sesión
- CORS configurado para orígenes permitidos del frontend
 
### Roles del sistema
 
| Rol | Acceso |
|---|---|
| `ADMIN` | Panel admin, gestión de celadores, stats globales |
| `ATTENDANT` | Registrar entradas, ver reportes, dar salida a vehículos |
| `USER` | Ver ticket activo, pagar, gestionar placas |
 
---
 
##  Resiliencia — Circuit Breaker + Retry
 
Implementados manualmente en `PaymentController.java` sin librerías externas, demostrando comprensión profunda del patrón.
 
### Circuit Breaker
 
```
Estado CLOSED (normal)
  └─ Si ocurren 5 fallos consecutivos → estado OPEN
 
Estado OPEN (cortocircuito)
  └─ Responde HTTP 503 inmediatamente con retryAfterMs
  └─ Después de 30 segundos → vuelve a CLOSED automáticamente
```
 
El circuit breaker protege el sistema de cascadas de fallos: si el procesador de pagos está caído, en lugar de que cada request espere y falle, el sistema responde inmediatamente informando cuándo volver a intentar.
 
### Retry con Backoff Exponencial
 
Antes de contar un fallo, el sistema reintenta automáticamente con esperas crecientes:
 
```
Intento 1 → falla → espera 1 segundo
Intento 2 → falla → espera 2 segundos  
Intento 3 → falla → espera 4 segundos
          → si todos fallan → incrementa contador del Circuit Breaker
```
 
### Timeout en Frontend
 
`api.ts` implementa timeout con `AbortController`:
- **10 segundos** por defecto en todas las llamadas
- **2 segundos** específicamente en `/api/spots/available` para no bloquear la UI
 
---
 
##  Observabilidad — Prometheus, Grafana y Jaeger
 
El sistema implementa las tres capas de observabilidad modernas:
 
> **Prometheus/Grafana** → *QUÉ está pasando en el sistema (métricas agregadas)*  
> **Jaeger** → *CÓMO se comportó cada request individual (trazas)*
 
### Prometheus
 
Scrapeа `/actuator/prometheus` cada 15 segundos. Métricas disponibles:
 
- `http_server_requests_seconds_count` — volumen de requests por endpoint
- `http_server_requests_seconds_sum` — tiempo acumulado de respuesta
- `jvm_memory_used_bytes` — consumo de memoria del JVM
- `jvm_threads_live_threads` — threads activos
 
### Grafana
 
Dashboard **"ParkFlow Observabilidad"** con 4 paneles:
 
| Panel | Query | Interpreta |
|---|---|---|
| Requests HTTP | `rate(http_server_requests_seconds_count[1m])` | Tráfico en tiempo real |
| Tiempo de Respuesta | `rate(http_server_requests_seconds_sum[1m])` | Latencia promedio |
| Memoria JVM | `jvm_memory_used_bytes{area="heap"}` | Salud de la JVM |
| Requests de Pago | filtrado por `/api/payments` | Monitoreo del endpoint crítico |
 
### Jaeger
 
Recibe trazas vía **OTLP gRPC** en puerto 4317. El servicio aparece como `parkflow-backend`. Cada request genera un span con:
- Endpoint llamado y método HTTP
- Tiempo exacto de cada operación
- Queries a la base de datos (spans hijos)
- Resultado y posibles errores
 
---
 
##  Base de Datos — Supabase PostgreSQL
 
Base de datos PostgreSQL en la nube (Supabase). Las tablas se gestionan vía JPA.
 
### Tablas
 
| Tabla | Descripción |
|---|---|
| `users` | id (UUID), username, email, password (BCrypt), role, full_name |
| `user_plates` | id, user_id (FK), plate, vehicle_type |
| `spots` | id, type (CAR/MOTORCYCLE/TRUCK/HANDICAPPED), occupied, hourly_rate |
| `tickets` | id, license_plate, vehicle_type, spot_id, created_by, entry_time, exit_time, paid, released, amount, created_at |
 
### Usuarios por defecto
 
Se crean automáticamente al arrancar si no existen:
 
| Usuario | Contraseña | Rol |
|---|---|---|
| `celador` | `1234` | ATTENDANT |
| `admin` | `admin123` | ADMIN |
| `usuario` | `user123` | USER |
 
---
 
---
 
##  Endpoints del Backend
 
| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| POST | `/api/auth/login` | No | Login, devuelve JWT + user object |
| POST | `/api/auth/register` | No | Registro de usuario |
| GET | `/api/auth/workers` | JWT | Lista celadores |
| DELETE | `/api/auth/workers/{username}` | JWT | Elimina celador |
| GET | `/api/spots` | JWT | Todas las plazas |
| GET | `/api/spots/available?type=CAR` | JWT | Plazas disponibles por tipo |
| GET | `/api/spots/stats` | JWT | Stats para dashboard |
| POST | `/api/tickets` | JWT | Crear ticket de entrada |
| GET | `/api/tickets/active` | JWT | Tickets activos |
| GET | `/api/tickets/pending-release` | JWT | Tickets pagados pendientes de salida |
| GET | `/api/tickets/{id}` | JWT | Ticket por ID |
| POST | `/api/tickets/{id}/exit` | JWT | Registrar salida |
| POST | `/api/tickets/{id}/release` | JWT | Liberar plaza (celador) |
| POST | `/api/payments` | JWT | Procesar pago (Circuit Breaker + Retry) |
| GET | `/api/users/me` | JWT | Perfil del usuario actual |
| POST | `/api/users/plates` | JWT | Agregar placa al perfil |
| DELETE | `/api/users/plates/{plate}` | JWT | Quitar placa |
| GET | `/api/users/plates/check/{plate}` | JWT | Verificar si placa está registrada |
| GET | `/api/users/tickets` | JWT | Tickets del usuario por sus placas |
| GET | `/actuator/health` | No | Health check |
| GET | `/actuator/prometheus` | No | Métricas para Prometheus |
 
---
 
##  Cómo Correr el Proyecto
 
### Prerequisitos
- Java 17
- Node.js 18+
- Docker Desktop
 
### 1. Stack de Observabilidad
 
```bash
cd Proyecto-Diseño
docker compose up -d
```
 
Servicios disponibles:
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3001 (admin / parkflow123)
- Jaeger: http://localhost:16686
 
### 2. Backend
 
```bash
cd Back-end/backend
./mvnw spring-boot:run
```
 
El backend arranca en http://localhost:8080
 
### 3. Frontend
 
```bash
cd parkflow-frontend
npm install
npm run dev
```
 
El frontend arranca en http://localhost:3000
 
---
 
##  Pruebas en Vivo
 
### Prueba de Seguridad JWT
 
1. Intentar acceder a `http://localhost:8080/api/spots` sin token → `401 Unauthorized`
2. Login con `celador / 1234` → recibir JWT
3. Usar el JWT en el header `Authorization: Bearer <token>` → acceso concedido
4. Intentar acceder a un endpoint de ADMIN con JWT de celador → `403 Forbidden`
 
### Prueba de Resiliencia (Circuit Breaker + Retry)
 
El flujo completo de pago demuestra los patrones:
 
1. Login como usuario → ir a **Ticket & Pago**
2. Procesar pago → el sistema realiza hasta 3 intentos con backoff exponencial (1s, 2s, 4s)
3. En caso de 5 fallos consecutivos → el circuito se abre y responde `503` con `retryAfterMs`
4. Después de 30 segundos → el circuito se cierra automáticamente
 
### Prueba de Observabilidad
 
**Paso 1 — Verificar Prometheus**
1. Abrir http://localhost:9090/targets
2. Confirmar que `parkflow-backend` aparece como `UP`
3. Ejecutar query: `rate(http_server_requests_seconds_count[1m])`
 
**Paso 2 — Generar tráfico real**
1. Login como celador → registrar entrada de un vehículo
2. Login como usuario → pagar desde Ticket & Pago
 
**Paso 3 — Ver métricas en Grafana**
1. Abrir http://localhost:3001
2. Abrir dashboard **"ParkFlow Observabilidad"**
3. Los picos en los paneles corresponden al tráfico generado en el paso 2
 
**Paso 4 — Trazas en Jaeger**
1. Abrir http://localhost:16686
2. Seleccionar servicio `parkflow-backend` → **Find Traces**
3. Abrir la traza del `POST /api/payments`
4. Visualizar el recorrido completo: validación JWT → consulta DB → procesamiento → respuesta
 
---
 
##  Equipo
 
| Nombre | Rol |
|---|---|
| Ana Sofía Rodríguez Ferro | Diseño UML y lógica de negocio |
| Juan Camilo Silva Velasco | Implementación de patrones y backend |
| Santiago Barrera | Creatividad y presentación |
 
---
 
##  Notas Técnicas
 
- Los patrones de la **Entrega 1** (`domain/`, `factory/`, `manager/`, `repository/` en memoria) se preservan intactos. La Entrega 2 extiende el sistema con una capa JPA paralela.
- La limpieza automática de tickets pagados con más de 30 días se ejecuta vía `@Scheduled` en `TicketCleanupService.java`.
- El pool de conexiones HikariCP está limitado a 2 conexiones para compatibilidad con el plan gratuito de Supabase.
- Las contraseñas se almacenan con **BCrypt** — nunca en texto plano.