
# Tecnologías utilizadas

## 1. Introducción

VetCare utiliza un conjunto de tecnologías orientadas al desarrollo de aplicaciones de escritorio, programación orientada a objetos, persistencia de datos y seguridad.

Las tecnologías y versiones documentadas corresponden a la configuración de la rama feature/service-pricing.

## 2. Stack tecnológico

| Tecnología | Versión | Propósito |
|---|---|---|
| Java | 25 LTS | Lenguaje de programación |
| Amazon Corretto | 25.0.4.1 | Entorno de desarrollo Java |
| JavaFX | 25 | Interfaz gráfica |
| FXML | 25 | Definición de interfaces |
| CSS | No aplica | Estilos visuales |
| PostgreSQL | Por verificar | Base de datos relacional |
| PostgreSQL JDBC | 42.7.3 | Conexión a la base de datos |
| Supabase | Servicio en la nube | Alojamiento y autenticación |
| Apache Maven | 3.10.0 | Gestión y construcción del proyecto |
| Jackson Databind | 2.21.9 | Procesamiento de JSON |
| Dotenv Java | 3.0.0 | Configuración de variables de entorno |
| JUnit Jupiter | 5.10.2 | Pruebas automatizadas |
| Git | Por verificar | Control de versiones |
| GitHub | Plataforma web | Repositorio y documentación |
| Visual Studio Code | Por verificar | Entorno de desarrollo |
| Windows | 11, 64 bits | Sistema operativo de desarrollo |

## 3. Lenguaje de programación

### Java 25 LTS

Java es el lenguaje principal utilizado para desarrollar VetCare.

Permite implementar conceptos de programación orientada a objetos como:

- Encapsulamiento.
- Abstracción.
- Herencia.
- Polimorfismo.
- Interfaces.
- Manejo de excepciones.

El proyecto utiliza Amazon Corretto como distribución del JDK.

La versión de compilación configurada en Maven es Java 25.

## 4. Interfaz gráfica

### JavaFX 25

JavaFX permite desarrollar interfaces gráficas para aplicaciones de escritorio.

En VetCare se utiliza para implementar las ventanas, formularios, tablas, botones y componentes visuales del sistema.

### FXML

FXML permite definir la estructura de las interfaces mediante archivos XML, separando el diseño visual de la lógica implementada en los controladores Java.

### CSS

CSS permite personalizar la apariencia visual de los componentes de JavaFX, incluyendo colores, tipografías y estilos.

## 5. Base de datos y persistencia

### PostgreSQL

PostgreSQL es el sistema gestor de bases de datos relacionales utilizado para almacenar la información de VetCare.

Permite trabajar con:

- Tablas relacionales.
- Claves primarias y foráneas.
- Restricciones de integridad.
- Consultas SQL.
- Transacciones.
- Tipos de datos decimales exactos.

### Supabase

Supabase proporciona la infraestructura en la nube utilizada por VetCare.

Sus principales funciones dentro del proyecto son:

- Alojamiento de PostgreSQL.
- Autenticación de usuarios mediante Supabase Auth.
- Administración de la base de datos.

### JDBC

Java Database Connectivity permite establecer comunicación entre Java y PostgreSQL.

VetCare utiliza el controlador PostgreSQL JDBC en su versión 42.7.3.

Sus operaciones incluyen:

- Establecimiento de conexiones.
- Ejecución de consultas SQL.
- Consultas parametrizadas mediante PreparedStatement.
- Procesamiento de resultados.
- Gestión de transacciones.

## 6. Gestión de dependencias

### Apache Maven

Maven permite administrar las dependencias, compilar el código fuente, ejecutar pruebas y gestionar el ciclo de construcción de VetCare.

La configuración se encuentra en el archivo pom.xml.

### Identificación del proyecto

| Propiedad | Valor |
|---|---|
| Group ID | com.vetcare |
| Artifact ID | vetcare |
| Versión | 1.0-SNAPSHOT |
| Empaquetado | JAR |
| Java Release | 25 |
| Codificación | UTF-8 |
| Clase principal | com.vetcare.App |

## 7. Dependencias del proyecto

| Group ID | Artifact ID | Versión |
|---|---|---|
| org.postgresql | postgresql | 42.7.3 |
| io.github.cdimascio | dotenv-java | 3.0.0 |
| org.openjfx | javafx-controls | 25 |
| org.openjfx | javafx-fxml | 25 |
| com.fasterxml.jackson.core | jackson-databind | 2.21.9 |
| org.junit.jupiter | junit-jupiter | 5.10.2 |

### Jackson Databind

Permite procesar información en formato JSON, incluyendo la conversión entre objetos Java y estructuras JSON.

### Dotenv Java

Permite cargar configuraciones desde archivos .env, facilitando la separación entre las credenciales y el código fuente.

### JUnit Jupiter

Permite desarrollar y ejecutar pruebas automatizadas para verificar el comportamiento de los componentes del sistema.

Esta dependencia está configurada con alcance test.

## 8. Plugins de Maven

| Plugin | Versión | Función |
|---|---|---|
| maven-compiler-plugin | 3.13.0 | Compilación del código Java |
| maven-surefire-plugin | 3.2.5 | Ejecución de pruebas |
| javafx-maven-plugin | 0.0.8 | Ejecución de la aplicación JavaFX |
| exec-maven-plugin | 3.5.0 | Ejecución de programas Java |

## 9. Comandos principales de Maven

| Comando | Descripción |
|---|---|
| mvn validate | Validar la configuración del proyecto |
| mvn clean | Eliminar archivos generados anteriormente |
| mvn compile | Compilar el código fuente |
| mvn test | Ejecutar las pruebas automatizadas |
| mvn package | Generar el paquete JAR |
| mvn clean javafx:run | Compilar y ejecutar la aplicación |

## 10. Control de versiones

### Git

Git permite mantener un historial de los cambios realizados en el código fuente, administrar ramas y facilitar el desarrollo colaborativo.

### GitHub

GitHub se utiliza como plataforma de alojamiento del repositorio y documentación técnica del proyecto.

Entre sus funcionalidades se encuentran:

- Repositorios.
- Ramas de desarrollo.
- Commits.
- Pull Requests.
- Wiki.
- Seguimiento de cambios.

## 11. Entorno de desarrollo

| Componente | Configuración |
|---|---|
| Editor | Visual Studio Code |
| Sistema operativo | Windows 11 |
| Arquitectura | AMD64 |
| Terminal | PowerShell |
| JDK | Amazon Corretto 25.0.4.1 LTS |
| Maven | 3.10.0 |
| Codificación | UTF-8 |

## 12. Integración tecnológica

```mermaid
flowchart TD
    A[Usuario] --> B[JavaFX - FXML - CSS]
    B --> C[Java 25]
    C --> D[Logica de negocio]
    D --> E[JDBC]
    E --> F[(PostgreSQL)]
    D --> G[Jackson - JSON]
    G --> H[Supabase Auth]
    D --> I[Dotenv Java]
    F --> J[Supabase Cloud]
    H --> J
    K[Maven] -. Gestion de dependencias .-> C
    L[JUnit 5] -. Pruebas .-> D
```

## 13. Justificación de las tecnologías

La selección de estas tecnologías permite desarrollar una aplicación de escritorio organizada, mantenible y conectada a una infraestructura de datos en la nube.

Java proporciona las herramientas necesarias para implementar programación orientada a objetos y patrones de diseño.

JavaFX facilita la construcción de interfaces gráficas, mientras que PostgreSQL permite mantener la integridad de los datos.

Maven facilita la administración del proyecto y JUnit permite verificar el comportamiento del código mediante pruebas automatizadas.

## 14. Referencias oficiales

- [Java](https://dev.java/)
- [Amazon Corretto](https://aws.amazon.com/corretto/)
- [JavaFX](https://openjfx.io/)
- [PostgreSQL](https://www.postgresql.org/)
- [PostgreSQL JDBC](https://jdbc.postgresql.org/)
- [Supabase](https://supabase.com/docs)
- [Apache Maven](https://maven.apache.org/)
- [JUnit](https://junit.org/)
- [Git](https://git-scm.com/)
- [GitHub](https://github.com/)

---

[Anterior: Diagramas UML](Diagramas-UML) | [Inicio](Home) | [Siguiente: Instalación y configuración](Instalacion-y-configuracion)
