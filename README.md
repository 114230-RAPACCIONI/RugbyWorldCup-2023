# Rugby World Cup 2023 - API de Estadísticas

[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-24ddc0f5d75046c5622901739e7c5dd533143b0c8e959d652212380cedb1ea36.svg)](https://classroom.github.com/a/qvAhrl0a)
[![Open in Codespaces](https://classroom.github.com/assets/launch-codespace-7f7980b617ed060a017424585567c406b6ee15c891e84e1186181d67ecf80aa0.svg)](https://classroom.github.com/open-in-codespaces?assignment_repo_id=12263814)

## 📋 Descripción

API REST desarrollada con Spring Boot que proporciona estadísticas y clasificaciones de los equipos participantes en la Copa del Mundo de Rugby 2023. La aplicación consume datos de una API externa, procesa los resultados de los partidos y calcula las estadísticas de cada pool (grupo) del torneo.

### ¿Qué es la Copa del Mundo de Rugby?

La Copa del Mundo de Rugby es uno de los torneos internacionales de rugby más prestigiosos y seguidos. Se celebra cada cuatro años y reúne a los mejores equipos nacionales de rugby de todo el mundo para competir por el título de Campeón del Mundo. El torneo presenta partidos emocionantes, momentos icónicos y una rica historia que se remonta a su creación en 1987.

## 🚀 Características

- **API de Clasificaciones por Pool**: Obtén las estadísticas completas de cualquier pool del torneo
- **Cálculo Automático de Estadísticas**: Procesa resultados de partidos y calcula:
  - Partidos jugados, ganados, empatados y perdidos
  - Puntos a favor y en contra
  - Diferencia de puntos
  - Ensayos realizados
  - Tarjetas amarillas y rojas
  - Puntos de bonus
  - Puntos totales del pool
- **Documentación Swagger/OpenAPI**: Documentación interactiva de la API
- **Circuit Breaker Pattern**: Implementación de Resilience4j para manejo de fallos
- **Docker Support**: Contenedorización lista para despliegue

## 🛠️ Tecnologías Utilizadas

- **Java 17**: Lenguaje de programación
- **Spring Boot 3.3.4**: Framework principal
- **Maven**: Gestor de dependencias
- **Spring Web**: Para la construcción de la API REST
- **RestTemplate**: Cliente REST para consumir APIs externas
- **Resilience4j**: Para implementar el patrón Circuit Breaker
- **ModelMapper**: Para mapeo de objetos
- **Lombok**: Para reducir código boilerplate
- **SpringDoc OpenAPI**: Para documentación Swagger
- **H2 Database**: Base de datos en memoria (para desarrollo)
- **JUnit 5 & Mockito**: Para testing
- **Docker**: Para contenedorización

## 📦 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Java 17** o superior
- **Maven 3.6+**
- **Docker** (opcional, solo si quieres ejecutar con Docker)
- **Git**

### Verificar Instalación

```bash
java -version    # Debe mostrar versión 17 o superior
mvn -version     # Debe mostrar versión 3.6 o superior
docker --version # Opcional
```

## 📁 Estructura del Proyecto

```
RugbyWorldCup-2023/
├── src/
│   ├── main/
│   │   ├── java/com/tomas/miproyecto/
│   │   │   ├── Application.java                    # Clase principal
│   │   │   ├── clients/                            # Clientes REST
│   │   │   │   ├── MatchClientRestTemplate.java
│   │   │   │   ├── TeamClientRestTemplate.java
│   │   │   │   └── dtos/                           # DTOs de los clientes
│   │   │   ├── config/                             # Configuraciones
│   │   │   │   ├── MappersConfig.java
│   │   │   │   ├── RestClientConfig.java
│   │   │   │   └── SpringDocConfig.java
│   │   │   ├── controllers/                        # Controladores REST
│   │   │   │   ├── RugbyWorldCupController.java
│   │   │   │   └── ControllerExceptionHandler.java
│   │   │   ├── dtos/                               # DTOs de respuesta
│   │   │   │   ├── RugbyWorldCupResponseDTO.java
│   │   │   │   ├── TeamDTO.java
│   │   │   │   └── ErrorApi.java
│   │   │   └── services/                           # Lógica de negocio
│   │   │       ├── RugbyWolrdCupServiceInterface.java
│   │   │       └── impl/
│   │   │           └── RugbyWorldCupServiceImplementation.java
│   │   └── resources/
│   │       ├── application.properties              # Configuración local
│   │       └── application-docker.properties       # Configuración Docker
│   └── test/                                       # Tests
├── docs/
│   ├── img.png                                     # Imagen de ejemplo
│   └── specs/
│       └── swagger.json                            # Especificación OpenAPI
├── Dockerfile                                      # Configuración Docker
├── pom.xml                                         # Configuración Maven
└── README.md                                       # Este archivo
```

## 🚀 Instalación y Ejecución

### Opción 1: Ejecución Local (Recomendado para desarrollo)

1. **Clonar el repositorio**

```bash
git clone <url-del-repositorio>
cd RugbyWorldCup-2023
```

2. **Compilar el proyecto**

```bash
mvn clean install
```

3. **Ejecutar la aplicación**

```bash
mvn spring-boot:run
```

O usando el wrapper de Maven:

```bash
./mvnw spring-boot:run
```

En Windows:

```bash
mvnw.cmd spring-boot:run
```

4. **Verificar que la aplicación está corriendo**

La aplicación estará disponible en: `http://localhost:8080`

### Opción 2: Ejecución con Docker

1. **Compilar el proyecto primero**

```bash
mvn clean package
```

2. **Construir la imagen Docker**

```bash
docker build -t rugby-world-cup-2023 .
```

3. **Ejecutar el contenedor**

```bash
docker run -p 8080:8080 rugby-world-cup-2023
```

4. **Verificar que el contenedor está corriendo**

```bash
docker ps
```

## 📡 Endpoints de la API

### Obtener Clasificación de un Pool

Obtiene las estadísticas completas de todos los equipos de un pool específico.

**Endpoint:**
```
GET /rwc/2023/pools/{pool_id}
```

**Parámetros:**
- `pool_id` (path): Identificador del pool (A, B, C, D, etc.)

**Ejemplo de petición:**
```bash
curl http://localhost:8080/rwc/2023/pools/A
```

**Ejemplo de respuesta:**
```json
{
  "pool_id": "A",
  "teams": [
    {
      "id": 1,
      "team_name": "Team A",
      "country": "Country A",
      "matches_played": 4,
      "wins": 2,
      "draws": 1,
      "losses": 1,
      "points_for": 120,
      "points_against": 90,
      "points_differential": 30,
      "tries_made": 15,
      "bonus_points": 2,
      "points": 12,
      "total_yellow_cards": 2,
      "total_red_cards": 0
    }
  ]
}
```

## 📚 Documentación de la API (Swagger)

Una vez que la aplicación esté ejecutándose, puedes acceder a la documentación interactiva de Swagger en:

```
http://localhost:8080/swagger-ui.html
```

La documentación incluye:
- Descripción de todos los endpoints
- Parámetros requeridos
- Ejemplos de peticiones y respuestas
- Posibilidad de probar los endpoints directamente desde el navegador

## ⚙️ Configuración

### Archivo `application.properties`

El archivo de configuración principal se encuentra en `src/main/resources/application.properties`:

```properties
# Configuración de la aplicación
spring.application.name=Application
app.url=http://localhost:8080

# Configuración de Swagger/OpenAPI
springdoc.packages-to-scan=com.tomas.miproyecto.controllers
springdoc.swagger-ui.path=/swagger-ui.html

# Configuración de base de datos H2 (en memoria)
spring.datasource.url=jdbc:h2:mem:test
spring.datasource.username=sa
spring.datasource.password=

# Configuración JPA
spring.jpa.show-sql=true
spring.jpa.defer-datasource-initialization=true
```

### Puerto de la Aplicación

Por defecto, la aplicación corre en el puerto **8080**. Para cambiarlo, modifica el archivo `application.properties`:

```properties
server.port=8080
```

### Fuente de Datos Externa

La aplicación consume datos de la siguiente API externa:

```
https://my-json-server.typicode.com/LCIV-2023/fake-api-rwc2023
```

Endpoints utilizados:
- `/matches`: Lista de partidos
- `/db`: Información de equipos

## 🧪 Testing

### Ejecutar Tests

Para ejecutar todos los tests:

```bash
mvn test
```

### Cobertura de Código

El proyecto requiere un mínimo del **60% de cobertura de código**. Para verificar la cobertura:

```bash
mvn test jacoco:report
```

Los reportes se generarán en: `target/site/jacoco/index.html`

### Estructura de Tests

Los tests están organizados en:
- Tests de controladores: `src/test/java/com/tomas/miproyecto/controllers/`
- Tests de servicios: `src/test/java/com/tomas/miproyecto/implementations/`
- Tests de clientes: `src/test/java/com/tomas/miproyecto/clients/`
- Tests de DTOs: `src/test/java/com/tomas/miproyecto/clients/dtos/`

## 📊 Cálculo de Estadísticas

La aplicación calcula automáticamente las siguientes estadísticas:

### Sistema de Puntos

- **4 puntos** por victoria
- **2 puntos** por empate
- **0 puntos** por derrota
- **1 punto de bonus** por anotar 4 o más ensayos en un partido
- **1 punto de bonus** por perder por 7 puntos o menos

### Estadísticas Calculadas

- **Partidos jugados**: Total de partidos del equipo en el pool
- **Victorias/Empates/Derrotas**: Conteo de resultados
- **Puntos a favor**: Suma de puntos anotados
- **Puntos en contra**: Suma de puntos recibidos
- **Diferencia de puntos**: Puntos a favor - Puntos en contra
- **Ensayos realizados**: Suma total de ensayos
- **Tarjetas**: Suma de tarjetas amarillas y rojas

## 🐳 Docker

### Construir la Imagen

```bash
docker build -t rugby-world-cup-2023:latest .
```

### Ejecutar el Contenedor

```bash
docker run -d -p 8080:8080 --name rugby-api rugby-world-cup-2023:latest
```

### Ver Logs

```bash
docker logs -f rugby-api
```

### Detener el Contenedor

```bash
docker stop rugby-api
docker rm rugby-api
```

## 🔧 Solución de Problemas

### La aplicación no inicia

1. Verifica que Java 17 esté instalado: `java -version`
2. Verifica que el puerto 8080 esté disponible
3. Revisa los logs en la consola

### Error al consumir la API externa

1. Verifica tu conexión a internet
2. Comprueba que la API externa esté disponible: `https://my-json-server.typicode.com/LCIV-2023/fake-api-rwc2023`
3. Revisa los logs de la aplicación para más detalles

### Error en Docker

1. Asegúrate de haber compilado el proyecto primero: `mvn clean package`
2. Verifica que el archivo JAR se haya generado en `target/`
3. Revisa los logs del contenedor: `docker logs rugby-api`

## 📝 Requisitos del Proyecto

Este proyecto cumple con los siguientes requisitos:

- ✅ Microservicio implementado con Spring Boot
- ✅ Java 17
- ✅ Maven como gestor de dependencias
- ✅ RestTemplate para clientes REST
- ✅ Circuit Breaker Pattern con Resilience4j
- ✅ Testing con JUnit 5 y Mockito
- ✅ Cobertura de código del 60% mínimo
- ✅ Docker para despliegue

---

**¡Disfruta explorando las estadísticas de la Copa del Mundo de Rugby 2023! 🏉**
