# Usuarios y privilegios en MySQL

## 1. Introducción a la seguridad de las bases de datos

Hasta ahora hemos trabajado principalmente con la estructura de las bases de datos y con las operaciones que permiten almacenar, modificar y consultar información. Sin embargo, en un sistema real no basta con definir correctamente las tablas y las relaciones: también es necesario controlar quién puede acceder a la información y qué operaciones puede realizar.

Imaginemos TechShop, una empresa que utiliza una base de datos MySQL para gestionar sus clientes, productos, pedidos, pagos y empleados. No todos los trabajadores necesitan acceder a toda la información ni realizar las mismas operaciones:

- Un empleado de ventas necesita consultar productos y registrar pedidos.
- Un responsable de almacén necesita consultar productos y actualizar sus existencias.
- El departamento financiero necesita consultar pagos y generar informes.
- Un administrador necesita gestionar la estructura de la base de datos y las cuentas de usuario.

Si todos estos usuarios accedieran a MySQL mediante una misma cuenta con permisos completos, cualquier persona podría modificar o eliminar información que no le corresponde. Además, sería imposible distinguir qué operaciones ha realizado cada usuario.

MySQL incorpora un sistema de seguridad basado en **cuentas de usuario y privilegios**. Las cuentas permiten identificar a quienes se conectan al servidor, mientras que los privilegios determinan qué operaciones pueden ejecutar y sobre qué objetos de la base de datos.

## 2. Autenticación y autorización

La seguridad de acceso a MySQL se apoya en dos conceptos relacionados, pero diferentes.

### 2.1. Autenticación

La autenticación es el proceso mediante el cual MySQL comprueba la identidad de quien intenta conectarse.

Para ello, una cuenta puede utilizar diferentes mecanismos de autenticación. El más habitual en instalaciones sencillas consiste en proporcionar un nombre de usuario y una contraseña.

Por ejemplo, una conexión podría realizarse con:

```bash
mysql -u usuario_ventas -p
```

El parámetro `-u` indica el nombre de usuario y `-p` solicita la contraseña de forma interactiva.

La autenticación responde a la pregunta:

**¿Quién está intentando conectarse?**

### 2.2. Autorización

Una vez autenticado el usuario, MySQL determina qué operaciones tiene permitido realizar.

Por ejemplo, una cuenta podría tener permiso para consultar productos, pero no para eliminarlos. Otra podría registrar pedidos, pero no modificar los datos de los clientes.

La autorización responde a la pregunta:

**¿Qué puede hacer este usuario?**

Esta separación es importante. Que una persona pueda conectarse correctamente al servidor no significa que tenga permiso para consultar todas las bases de datos o modificar sus tablas.

## 3. Las cuentas de usuario de MySQL

En MySQL, una cuenta no se identifica únicamente mediante un nombre de usuario. Se identifica mediante la combinación de un nombre y un origen de conexión, representado por un host.

Su estructura es:

```sql
'usuario'@'host'
```

Por ejemplo:

```sql
'usuario_ventas'@'localhost'
```

Esta cuenta permite identificar a `usuario_ventas` cuando se conecta desde el propio servidor.

En cambio:

```sql
'usuario_ventas'@'%'
```

representa una cuenta con ese mismo nombre que puede conectarse desde cualquier host permitido por la configuración de red y las reglas de acceso del servidor.

Por tanto, estas dos cuentas son identidades diferentes:

```sql
'usuario_ventas'@'localhost'
'usuario_ventas'@'%'
```

Pueden tener contraseñas y privilegios distintos.

### 3.1. El significado del host

El componente `host` permite restringir desde dónde puede conectarse una cuenta.

Algunos valores habituales son:

| Host | Significado |
|---|---|
| `localhost` | Conexiones desde el propio servidor, según el mecanismo de conexión utilizado. |
| `192.168.1.25` | Conexiones desde una dirección IP concreta. |
| `192.168.1.%` | Conexiones desde direcciones que coincidan con ese patrón. |
| `%` | Cualquier host que pueda alcanzar el servidor y esté permitido por su configuración. |

El uso de `%` resulta cómodo durante determinadas pruebas, pero no debería convertirse en la configuración predeterminada de producción. Siempre que sea posible, conviene limitar las conexiones a los equipos o redes que realmente necesitan acceder al servidor.

También hay que recordar que el host de una cuenta no sustituye a la configuración de red ni al cortafuegos. Para conectarse remotamente, el servidor debe aceptar conexiones de red y el puerto correspondiente debe estar accesible.

## 4. Los privilegios de MySQL

Los privilegios representan las operaciones que una cuenta puede realizar. MySQL dispone de distintos privilegios para consultar, modificar y administrar los datos y la estructura de las bases de datos.

Entre los más habituales se encuentran:

| Privilegio | Operación permitida |
|---|---|
| `SELECT` | Consultar datos. |
| `INSERT` | Insertar registros. |
| `UPDATE` | Modificar registros existentes. |
| `DELETE` | Eliminar registros. |
| `CREATE` | Crear bases de datos u objetos, según el ámbito concedido. |
| `ALTER` | Modificar la estructura de determinados objetos. |
| `DROP` | Eliminar bases de datos u objetos. |
| `INDEX` | Crear y eliminar índices. |
| `EXECUTE` | Ejecutar procedimientos y funciones almacenados. |
| `CREATE VIEW` | Crear vistas. |
| `SHOW VIEW` | Consultar la definición de vistas. |
| `CREATE ROUTINE` | Crear procedimientos y funciones almacenados. |
| `TRIGGER` | Crear y eliminar disparadores. |

No todos los privilegios se aplican de la misma manera a todos los objetos. Por ejemplo, `SELECT` puede concederse sobre una base de datos, una tabla o incluso determinadas columnas, mientras que otros privilegios tienen restricciones de ámbito.

## 5. Ámbitos de los privilegios

Un aspecto fundamental del sistema de permisos de MySQL es que los privilegios pueden concederse sobre diferentes ámbitos.

Esto permite establecer permisos generales o limitar las operaciones a objetos concretos.

### 5.1. Ámbito global

Un privilegio global afecta a todas las bases de datos del servidor.

Se representa mediante:

```sql
*.*
```

El primer asterisco representa cualquier base de datos y el segundo cualquier objeto dentro de ellas.

Por ejemplo, un permiso global de lectura permitiría consultar tablas de distintas bases de datos, siempre que no existan otras restricciones aplicables.

Este ámbito debe utilizarse con especial cuidado porque puede proporcionar acceso a información que no pertenece a la aplicación para la que se creó la cuenta.

### 5.2. Ámbito de base de datos

Un privilegio concedido sobre una base de datos afecta a los objetos incluidos en ella.

Se representa mediante:

```sql
techshop.*
```

Por ejemplo, una cuenta con privilegio `SELECT` sobre `techshop.*` podría consultar las tablas de la base de datos `techshop`, pero no necesariamente las de otras bases de datos del servidor.

Este ámbito es habitual cuando una aplicación utiliza una base de datos específica.

### 5.3. Ámbito de tabla

También es posible conceder privilegios sobre una tabla concreta.

Se representa mediante:

```sql
techshop.productos
```

Una cuenta podría consultar la tabla `productos` sin tener acceso a las tablas `clientes`, `pedidos` o `pagos`.

Esta granularidad resulta útil cuando diferentes departamentos trabajan con partes distintas de la información.

### 5.4. Ámbito de columna

MySQL permite restringir determinados privilegios a columnas concretas.

Por ejemplo, una cuenta podría consultar el nombre y la categoría de los productos, pero no su coste interno.

La concesión de privilegios por columna utiliza una sintaxis específica que estudiaremos en la ficha dedicada a `GRANT`.

## 6. El principio de mínimo privilegio

La administración de permisos debe seguir un criterio fundamental: **cada usuario debe disponer únicamente de los privilegios que necesita para realizar sus tareas**.

Este principio se conoce como mínimo privilegio.

Supongamos que una aplicación de TechShop necesita mostrar el catálogo de productos y registrar pedidos. No necesita eliminar tablas, modificar la estructura de la base de datos ni administrar cuentas de MySQL.

Concederle todos los privilegios disponibles sería innecesario y aumentaría el impacto de un posible error o compromiso de seguridad.

Podemos comparar dos planteamientos:

**Configuración excesiva:**

- La cuenta puede consultar todas las bases de datos.
- Puede insertar, modificar y eliminar cualquier registro.
- Puede crear y eliminar tablas.
- Puede administrar otros usuarios.

**Configuración limitada:**

- Puede consultar los productos.
- Puede consultar los clientes cuando sea necesario.
- Puede registrar pedidos.
- Puede insertar los detalles de los pedidos.
- No puede eliminar tablas ni administrar usuarios.

La segunda configuración reduce las operaciones que podrían ejecutarse accidentalmente o mediante una conexión comprometida.

## 7. Usuarios administrativos y usuarios de aplicación

Conviene distinguir entre las cuentas destinadas a administrar MySQL y las utilizadas por las aplicaciones.

### 7.1. Usuarios administrativos

Los usuarios administrativos realizan tareas como:

- Crear y eliminar bases de datos.
- Crear y modificar tablas.
- Gestionar usuarios y privilegios.
- Realizar tareas de mantenimiento.
- Configurar determinados aspectos del servidor.

Estas cuentas deben utilizarse únicamente cuando sea necesario realizar tareas administrativas.

### 7.2. Usuarios de aplicación

Las aplicaciones deberían conectarse mediante cuentas específicas, con permisos limitados a las operaciones que necesitan.

Por ejemplo, una aplicación web de TechShop podría utilizar una cuenta llamada `app_techshop`.

Esta cuenta no debería tener privilegios administrativos sobre el servidor. Su función sería ejecutar las operaciones SQL requeridas por la aplicación.

Además, no es recomendable compartir la misma cuenta entre aplicaciones diferentes. Separar las cuentas facilita la gestión de permisos, la identificación de conexiones y la revocación del acceso cuando una aplicación deja de utilizarse.

## 8. Dónde almacena MySQL la información de seguridad

MySQL mantiene internamente información relacionada con las cuentas y sus privilegios mediante las tablas del sistema, principalmente dentro de la base de datos `mysql`.

Entre ellas se encuentra `mysql.user`, que contiene información de las cuentas.

Es posible consultar información administrativa mediante sentencias SQL, pero no se deben modificar directamente estas tablas mediante operaciones `INSERT`, `UPDATE` o `DELETE`.

La gestión de usuarios y privilegios debe realizarse mediante las instrucciones específicas de MySQL, como:

- `CREATE USER`
- `ALTER USER`
- `DROP USER`
- `GRANT`
- `REVOKE`

Estas instrucciones permiten que el servidor gestione correctamente la información de seguridad.

## 9. Resumen conceptual

El sistema de seguridad de MySQL permite identificar a los usuarios y controlar las operaciones que pueden realizar.

Los conceptos fundamentales son:

- **Cuenta:** identidad utilizada para conectarse al servidor.
- **Autenticación:** comprobación de la identidad del usuario.
- **Autorización:** determinación de las operaciones permitidas.
- **Privilegio:** permiso para realizar una operación.
- **Ámbito:** conjunto de objetos sobre los que se aplica un privilegio.
- **Mínimo privilegio:** principio que limita los permisos a los estrictamente necesarios.

La correcta separación de cuentas y privilegios permite reducir riesgos, proteger la información y administrar una base de datos de forma controlada.

