# Control de accesos del condominio

## Objetivo

Crear un programa instalado en una PC con Windows que permita **controlar quién entra y sale del condominio**, para reemplazar el cuaderno de portería. Así se puede saber rápidamente quién está dentro, a qué casa fue y cuándo.

## Actores y personas registradas

Los actores son quienes usan el programa:

| Actor | Qué hace |
|---|---|
| **Guardia** | Busca casas y residentes, registra ingresos y salidas, y ve quién está dentro, según sus permisos. |
| **Administrador** | Hace todo lo del guardia y, además, registra y edita casas, dueños y residentes; crea usuarios y gestiona roles. |
| **Usuario con rol personalizado** | Usa únicamente las funciones que el administrador haya habilitado para su rol. |

También hay personas que aparecen en los datos, pero no usan el programa:

- **Visitante:** quien entra y sale, como una visita, un repartidor o un técnico.
- **Dueño:** el propietario de una casa.
- **Residente:** quien vive en una casa; puede ser el dueño u otra persona.

## Qué hará el programa

### 1. Casas
Registro de todas las casas: número, bloque o calle, estado (ocupada, desocupada, etc.) y observaciones. Para las pruebas se usarán casas inventadas.

### 2. Dueños y residentes
De cada persona: nombre, carnet, teléfono y la casa a la que pertenece.

### 3. Ingresos
El guardia anota nombre, carnet, casa de destino y motivo (visita, entrega, servicio técnico, etc.). La fecha y la hora las pone el sistema.

### 4. Salidas
Lista de quién está dentro, con un botón para marcar la salida de cada persona.

### 5. Búsqueda e historial
Búsqueda por casa, nombre o carnet, y revisión de ingresos por fecha.

### 6. Inicio de sesión
Cada usuario inicia sesión con su propia cuenta. No habrá registro público: solo el administrador puede crear usuarios. El primer administrador se creará de forma controlada al configurar el sistema; las contraseñas se guardarán como hash, no en texto plano.

### 7. Roles y permisos
Habrá roles iniciales de **administrador** y **guardia**. El administrador podrá crear roles personalizados, asignarles permisos y asignar esos roles a los usuarios. Los permisos se elegirán de un catálogo de acciones implementadas en el programa; crear un rol no crea funcionalidades nuevas.

Los permisos distinguirán entre **ver** y **modificar** cada parte del sistema. Por ejemplo, un rol podrá ver casas sin poder editarlas, o ver quién está dentro sin poder registrar ingresos ni salidas. El administrador podrá configurar estas opciones para los roles personalizados.

La gestión de usuarios y roles quedará reservada al administrador: ningún rol personalizado podrá conceder esos permisos. Spring Boot comprobará los permisos en cada operación de la API; ocultar botones en las pantallas no será la única protección.

### 8. Pantalla principal
Tras iniciar sesión, cada usuario verá un dashboard. Las opciones visibles dependerán de sus permisos: accesos, personas dentro, búsquedas y gestión de casas o personas cuando corresponda. La gestión de usuarios y roles aparecerá solo para el administrador.

## Ejemplo de uso

1. Llega un repartidor para la casa 12.
2. El guardia busca la casa y ve quién vive ahí.
3. Registra nombre, carnet y motivo "entrega".
4. El repartidor aparece en la lista de personas dentro.
5. Al irse, el guardia marca la salida y queda guardado en el historial.

## Tecnologías

| Parte | Tecnología |
|---|---|
| Programa de escritorio | Electron |
| Pantallas | HTML, Bootstrap y JavaScript |
| Backend | Java 25 y Spring Boot |
| Base de datos | SQLite |
| Editor | VS Code |

```
Electron (HTML + Bootstrap)  →  Spring Boot (API)  →  SQLite
```

## Acuerdo sobre la base de datos

SQLite será la base de datos inicial porque el programa funcionará en una sola PC. El backend se organizará para que más adelante pueda usarse PostgreSQL si hace falta:

- Las pantallas de Electron hablarán con la API de Spring Boot; no accederán directamente a la base de datos.
- La lógica del programa accederá a los datos mediante entidades y repositorios de JPA, sin depender de clases del controlador JDBC de SQLite.
- La URL, el controlador y el dialecto de la base de datos se definirán en la configuración, no dentro del código Java.
- Evitaremos consultas y tipos de datos exclusivos de SQLite en la lógica principal. Si alguna función exige SQL específico, se aislará para poder reemplazarlo.
- Cuando se decida cambiar de base de datos, habrá que agregar el controlador de PostgreSQL, ajustar la configuración, adaptar las diferencias de esquema o consultas y migrar los datos existentes. El cambio no será automático.

## Plan de trabajo

- [x] Instalar Java 25, Node.js y npm
- [x] Crear el proyecto de Spring Boot
- [x] Conectar SQLite
- [ ] Administrador inicial e inicio de sesión
- [ ] Gestión de usuarios, roles y permisos
- [ ] Casas y dueños
- [ ] Ingresos y salidas
- [ ] Pantallas de login y dashboard con Bootstrap
- [ ] Integración con Electron
- [ ] Instalador y actualizaciones

## Para más adelante

- Placas de vehículos
- Visitantes frecuentes
- Visitas anunciadas
- Fotos del visitante o documento
- Exportación a Excel o PDF

## Fuera del alcance

Los alquileres, las multas y la versión web SaaS del primer planteamiento.
