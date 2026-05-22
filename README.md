# Sistema de Gestión de Pedidos Integrado

Proyecto desarrollado con Java 17 y Spring Boot 3 aplicando integración de patrones de diseño y arquitectura desacoplada orientada a dominio.

## Objetivo del Proyecto

El sistema implementa un flujo de procesamiento de pedidos para los tipos:

- ESTANDAR
- EXPRESS
- INTERNACIONAL

La solución integra patrones de diseño Strategy, Factory, Observer y Facade con separación por capas y principios de bajo acoplamiento.

---

# Arquitectura del Proyecto

```text
src/main/java/com/empresa/pedidos/
├── dominio/
├── aplicacion/
├── infraestructura/
├── adaptadores/
│   ├── facade/
│   ├── procesadores/
│   └── rest/
```

La arquitectura mantiene separación entre dominio, servicios de aplicación, adaptadores y persistencia siguiendo principios de Clean Architecture y puertos/adaptadores.

---

# Patrones Implementados

## Strategy

Cada tipo de pedido posee su propio algoritmo de cálculo encapsulado.

- ProcesadorPedidoEstandar
- ProcesadorPedidoExpress
- ProcesadorPedidoInternacional

Beneficios:

- Eliminación de condicionales extensos.
- Mayor mantenibilidad.
- Escalabilidad para nuevos tipos de pedido.

---

## Factory

La clase `ProcesadorPedidoFactory` selecciona dinámicamente la estrategia adecuada según el tipo de pedido recibido.

Se evita el uso de:

```java
if / else
switch
```

---

## Observer

El sistema publica eventos usando Spring Events mediante:

```java
PedidoProcesadoEvent
```

Los listeners reaccionan de forma desacoplada:

- NotificacionEmail
- NotificacionLog

---

## Facade

`FachadaPedidos` centraliza el acceso al flujo completo:

- procesamiento
- persistencia
- publicación de eventos
- respuesta REST

El controlador REST únicamente depende de la fachada.

---

# Endpoints REST

## Crear Pedido

```http
POST /api/pedidos
```

### Body

```json
{
  "tipo": "EXPRESS",
  "subtotal": 150.0,
  "correoCliente": "cliente@correo.com"
}
```

---

## Consultar Pedido

```http
GET /api/pedidos/{id}
```

---

# Métricas de Calidad

| Métrica | Resultado |
|---|---|
| Reliability | A |
| Security | A |
| Maintainability | A |
| Cobertura de líneas | 96.94% |
| Cobertura de instrucciones | 96.79% |
| Tests ejecutados | 18 |
| Vulnerabilidades | 0 |
| Bugs | 0 |

---

# Capturas de Evidencia

## Quality Gate

<img width="403" height="252" alt="image" src="https://github.com/user-attachments/assets/afd6d5aa-2cf0-4717-8bbd-ff5aa86c575e" />


---

## Complejidad Ciclomática

<img width="407" height="254" alt="image" src="https://github.com/user-attachments/assets/c1d980c1-5a8f-45c5-919e-d6cbb7e21617" />


---

## Cobertura y Pruebas

<img width="399" height="254" alt="image" src="https://github.com/user-attachments/assets/4875bfee-3575-4629-aa78-961e3c60ce9a" />

---

# Comparación Arquitectónica

| Antes | Después |
|---|---|
| Dependencia directa a JpaRepository | Uso de puertos |
| Dependencia directa a JavaMailSender | Observer desacoplado |
| Alta complejidad cognitiva | Complejidad reducida |
| Servicio monolítico | Arquitectura modular |

---

# Pruebas Implementadas

El proyecto incluye:

- pruebas unitarias de Strategy
- pruebas unitarias de Factory
- pruebas de integración con SpringBootTest
- pruebas de arquitectura con ArchUnit
- pruebas de Facade
- pruebas de Controller

---

# Ejecución del Proyecto

## Ejecutar pruebas

```bash
mvn test
```

## Compilar proyecto

```bash
mvn clean package
```

## Ejecutar análisis SonarQube

```bash
mvn clean verify sonar:sonar ^
-Dsonar.projectKey=pedidos-integrado ^
-Dsonar.host.url=http://localhost:9000 ^
-Dsonar.login=TOKEN
```

---

# Tecnologías Utilizadas

- Java 17
- Spring Boot 3
- Maven
- JUnit 5
- Mockito
- JaCoCo
- SonarQube
- ArchUnit

---

# Resultado Final

La solución cumple con los requisitos de integración de patrones y desacoplamiento arquitectónico solicitados en la actividad académica.

Se logró:

- reducción de complejidad
- cobertura superior al 80%
- separación por responsabilidades
- eventos desacoplados
- arquitectura mantenible
