
# Instalación y configuración

## 1. Introducción

Esta guía describe los pasos necesarios para configurar el entorno de desarrollo, instalar las dependencias y ejecutar VetCare.

La configuración está basada en la rama feature/service-pricing del repositorio.

## 2. Requisitos previos

Antes de instalar VetCare, se recomienda disponer de las siguientes herramientas:

| Herramienta | Versión o requisito |
|---|---|
| Java JDK | 25 LTS |
| Amazon Corretto | 25.0.4.1 |
| Apache Maven | 3.10.0, versión utilizada en desarrollo |
| Git | Instalado |
| Visual Studio Code | Recomendado |
| Supabase | Proyecto configurado |
| Sistema operativo | Windows 11, entorno utilizado |
| Internet | Conexión disponible |

### Enlaces de instalación

- [Amazon Corretto](https://aws.amazon.com/corretto/)
- [Apache Maven](https://maven.apache.org/download.cgi)
- [Git](https://git-scm.com/downloads)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Supabase](https://supabase.com/)

## 3. Verificar el entorno

Abrir una terminal y ejecutar los siguientes comandos:

```powershell
java -version
mvn -version
git --version
```

Verificar que Maven esté utilizando Java 25.

## 4. Clonar el repositorio

Ejecutar:

```powershell
git clone https://github.com/ArturoVarona/vetcare.git
cd vetcare
```

Para utilizar la rama documentada en esta guía:

```powershell
git switch feature/service-pricing
```

Verificar la rama actual:

```powershell
git branch --show-current
```

Abrir el proyecto en Visual Studio Code:

```powershell
code .
```

## 5. Configurar Supabase

### 5.1. Crear un proyecto

1. Acceder a Supabase.
2. Iniciar sesión o crear una cuenta.
3. Crear un nuevo proyecto.
4. Configurar una contraseña segura para PostgreSQL.
5. Seleccionar una región disponible.
6. Esperar a que finalice la creación del proyecto.

### 5.2. Preparar la base de datos

Los scripts SQL se encuentran en el directorio database:

```text
database/
├── 01_schema.sql
└── 02_seed.sql
```

Desde el SQL Editor de Supabase:

1. Abrir el archivo 01_schema.sql.
2. Copiar su contenido.
3. Ejecutar el script en una base de datos nueva.
4. Revisar el contenido de 02_seed.sql.
5. Ejecutar los datos iniciales respetando sus dependencias.

> [!WARNING]
> El esquema SQL del repositorio todavía debe sincronizarse con las funcionalidades de presupuestos y cobros por servicios. La instalación completa de estas funcionalidades requiere actualizar el esquema antes de utilizarse.

No ejecutar nuevamente los scripts de creación sobre una base de datos existente sin revisar previamente su contenido.

### 5.3. Configurar la autenticación

Desde el panel de Supabase:

1. Acceder a Authentication.
2. Seleccionar Users.
3. Crear los usuarios de prueba.
4. Obtener el identificador UUID de cada usuario.
5. Registrar su perfil correspondiente en la tabla app_users.

Ejemplo de registro de un perfil:

```sql
INSERT INTO app_users (
    id,
    username,
    full_name,
    role
)
VALUES (
    'UUID_DEL_USUARIO',
    'admin',
    'Administrador VetCare',
    'ADMIN'
);
```

Reemplazar UUID_DEL_USUARIO por el identificador real generado por Supabase Auth.

Los roles disponibles en el esquema son:

- ADMIN
- VET
- RECEPTIONIST

Si el script de datos iniciales ya registra perfiles, revisar sus identificadores para evitar duplicados.

## 6. Configurar las variables de entorno

VetCare utiliza Dotenv Java para cargar la configuración desde un archivo .env.

El repositorio incluye una plantilla denominada .env.example.

### 6.1. Crear el archivo de configuración

En PowerShell:

```powershell
Copy-Item .env.example .env
```

En Linux o macOS:

```bash
cp .env.example .env
```

### 6.2. Completar las variables

```env
# PostgreSQL - Supabase
DB_URL=jdbc:postgresql://YOUR_HOST:5432/postgres?sslmode=require
DB_USER=YOUR_DATABASE_USER
DB_PASSWORD=YOUR_DATABASE_PASSWORD

# Supabase Authentication
SUPABASE_URL=https://YOUR_PROJECT.supabase.co
SUPABASE_ANON_KEY=YOUR_ANON_KEY

# Integration tests (optional)
SUPABASE_TEST_EMAIL=
SUPABASE_TEST_PASSWORD=
```

### 6.3. Descripción de las variables

| Variable | Descripción |
|---|---|
| DB_URL | URL JDBC de conexión a PostgreSQL |
| DB_USER | Usuario de la base de datos |
| DB_PASSWORD | Contraseña de la base de datos |
| SUPABASE_URL | URL del proyecto de Supabase |
| SUPABASE_ANON_KEY | Clave pública anon del proyecto |
| SUPABASE_TEST_EMAIL | Correo del usuario de pruebas |
| SUPABASE_TEST_PASSWORD | Contraseña del usuario de pruebas |

Las variables de integración son opcionales para la ejecución normal, pero pueden ser necesarias para determinadas pruebas.

### 6.4. Obtener los datos de conexión

Utilizar la opción Connect del proyecto de Supabase para consultar los parámetros de conexión a PostgreSQL.

La URL JDBC debe seguir una estructura como la siguiente:

```text
jdbc:postgresql://HOST:PUERTO/postgres?sslmode=require
```

El host, puerto y usuario deben corresponder al mismo método de conexión.

Si la conexión directa no está disponible debido a restricciones de IPv6, se puede evaluar el uso del Session Pooler de Supabase.

La URL del proyecto y la clave anon se obtienen desde la configuración de API del proyecto.

## 7. Funcionamiento de la configuración

La clase AppConfig administra la lectura de las variables de configuración.

El método get() busca primero la variable en el entorno del sistema operativo. Si no está disponible, consulta la configuración cargada mediante Dotenv.

El método require() verifica que la variable exista y que su contenido no esté vacío.

Si falta una variable obligatoria, se genera una excepción IllegalStateException.

```mermaid
flowchart TD
    A[Solicitar variable] --> B[Consultar entorno del sistema]
    B --> C{Variable disponible?}
    C -- Si --> D[Obtener valor]
    C -- No --> E[Consultar archivo .env]
    E --> F{Valor disponible?}
    F -- Si --> D
    F -- No --> G[Error si es obligatoria]
    D --> H[Utilizar configuracion]
```

## 8. Conexión a PostgreSQL

La clase DatabaseConnection administra la conexión JDBC utilizando el patrón Singleton.

Las variables requeridas por esta clase son:

- DB_URL
- DB_USER
- DB_PASSWORD

La conexión se establece mediante DriverManager.getConnection().

```mermaid
sequenceDiagram
    participant A as Aplicacion
    participant D as DatabaseConnection
    participant C as AppConfig
    participant P as PostgreSQL

    A->>D: getInstance()
    alt Instancia no creada
        D->>C: require(DB_URL)
        D->>C: require(DB_USER)
        D->>C: require(DB_PASSWORD)
        C-->>D: Configuracion
        D->>P: DriverManager.getConnection()
        P-->>D: Connection
    end
    D-->>A: Instancia compartida
```

La clase también proporciona el método close() para cerrar la conexión cuando ya no se necesita.

## 9. Protección de credenciales

El archivo .gitignore contiene las siguientes reglas:

```gitignore
.env
.env.*
!.env.example
```

Estas reglas permiten excluir los archivos locales de configuración y mantener disponible la plantilla .env.example.

También se excluyen:

- Archivos generados por Maven.
- Configuraciones locales del editor.
- Archivos temporales del sistema operativo.
- Copias locales del código fuente.

Verificar que el archivo .env esté ignorado:

```powershell
git check-ignore .env
```

El resultado esperado es:

```text
.env
```

No se deben publicar contraseñas de PostgreSQL, claves privadas ni credenciales de usuarios de prueba.

La exclusión mediante .gitignore no elimina archivos que ya hayan sido registrados previamente en Git.

## 10. Compilar el proyecto

Desde el directorio que contiene pom.xml:

```powershell
mvn clean compile
```

Maven descargará las dependencias necesarias y compilará el código fuente.

Si la compilación finaliza correctamente, se mostrará:

```text
BUILD SUCCESS
```

## 11. Ejecutar VetCare

Ejecutar el siguiente comando:

```powershell
mvn clean javafx:run
```

La clase principal configurada en Maven es:

```text
com.vetcare.App
```

Si las variables de entorno, la base de datos y la autenticación están correctamente configuradas, la aplicación deberá iniciar y permitir el acceso mediante un usuario registrado.

## 12. Ejecutar pruebas automatizadas

VetCare utiliza JUnit 5 para ejecutar pruebas automatizadas.

Para ejecutar las pruebas de patrones de diseño:

```powershell
mvn -Dtest=PatternsTest test
```

Para ejecutar las pruebas de conexión:

```powershell
mvn -Dtest=DatabaseConnectionTest test
```

Para ejecutar el conjunto completo:

```powershell
mvn test
```

Las pruebas de integración deben ejecutarse utilizando una base de datos y usuarios de prueba, evitando utilizar información real de clientes.

## 13. Generar el paquete del proyecto

Ejecutar:

```powershell
mvn clean package
```

El archivo JAR generado se encontrará en:

```text
target/
```

El nombre esperado es:

```text
vetcare-1.0-SNAPSHOT.jar
```

El empaquetado JAR actual no garantiza una distribución independiente con todas las dependencias y el entorno JavaFX incluidos.

Por este motivo, el método de ejecución documentado es Maven.

## 14. Solución de problemas frecuentes

| Error | Posible causa | Solución |
|---|---|---|
| mvn no se reconoce | Maven no está en PATH | Configurar las variables del sistema |
| java no se reconoce | JDK no configurado | Instalar Java y configurar PATH |
| Invalid target release: 25 | Maven utiliza otro JDK | Verificar mvn -version y JAVA_HOME |
| MissingProjectException | Directorio incorrecto | Ejecutar Maven donde se encuentra pom.xml |
| Falta la variable de configuracion | Variable ausente o vacía | Revisar el archivo .env |
| Connection refused | Host o puerto incorrecto | Revisar los parámetros de conexión |
| UnknownHostException | Problema de DNS o dirección incorrecta | Verificar el host de Supabase |
| Password authentication failed | Credenciales incorrectas | Revisar DB_USER y DB_PASSWORD |
| Error de autenticación | Usuario o credenciales incorrectas | Revisar Supabase Auth |
| Relation does not exist | Tabla no creada | Revisar los scripts SQL |
| Column does not exist | Esquema desactualizado | Sincronizar el esquema con el código |
| BUILD FAILURE | Error de compilación o pruebas | Revisar los mensajes de Maven |

## 15. Lista de verificación

- [ ] Java 25 instalado.
- [ ] Maven instalado.
- [ ] Git instalado.
- [ ] Repositorio clonado.
- [ ] Rama de trabajo seleccionada.
- [ ] Proyecto de Supabase creado.
- [ ] Esquema SQL actualizado.
- [ ] Datos iniciales registrados.
- [ ] Usuarios de autenticación configurados.
- [ ] Perfiles registrados en app_users.
- [ ] Archivo .env configurado.
- [ ] Credenciales excluidas de Git.
- [ ] Compilación exitosa.
- [ ] Pruebas verificadas.
- [ ] Aplicación ejecutada.
- [ ] Inicio de sesión exitoso.

## 16. Consideraciones de seguridad

La configuración actual utiliza una conexión JDBC directa desde la aplicación de escritorio hacia PostgreSQL.

Este enfoque es adecuado para el entorno académico y de desarrollo controlado del proyecto.

Para una futura implementación en producción, se recomienda evaluar una API backend que centralice el acceso a la base de datos y evite distribuir credenciales de PostgreSQL a los equipos de los usuarios.

## 17. Estado de la instalación

La guía describe la configuración existente en el repositorio.

La reproducción completa de la instalación desde cero queda pendiente de verificar después de actualizar los scripts SQL correspondientes a los presupuestos y cobros por servicios.

---

[Anterior: Tecnologías utilizadas](Tecnologias-utilizadas) | [Inicio](Home) | [Siguiente: Manual de usuario](Manual-de-usuario)
