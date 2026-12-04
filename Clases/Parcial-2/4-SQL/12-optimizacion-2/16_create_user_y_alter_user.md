# Creación y administración de cuentas de usuario

## 1. Introducción

Una vez comprendido el funcionamiento de las cuentas y los privilegios de MySQL, el siguiente paso consiste en aprender a crear y administrar usuarios.

En un sistema real, las cuentas no deberían crearse de forma improvisada ni utilizarse indistintamente para todas las aplicaciones y trabajadores. Cada cuenta debe responder a una necesidad concreta y disponer de una configuración adecuada.

En TechShop podríamos necesitar, por ejemplo:

- Una cuenta para la aplicación web.
- Una cuenta para el personal de ventas.
- Una cuenta para el departamento de almacén.
- Una cuenta administrativa para gestionar la base de datos.

MySQL proporciona diferentes instrucciones para gestionar el ciclo de vida de estas cuentas. Las principales son:

- `CREATE USER`: crear una cuenta.
- `ALTER USER`: modificar una cuenta existente.
- `DROP USER`: eliminar una cuenta.
- `RENAME USER`: cambiar el nombre o el host asociado a una cuenta.

En esta ficha estudiaremos las operaciones básicas de creación y modificación.

## 2. Crear usuarios con CREATE USER

La instrucción `CREATE USER` permite registrar una nueva cuenta en el servidor MySQL.

Su sintaxis básica es:

```sql
CREATE USER 'usuario'@'host'
IDENTIFIED BY 'contraseña';
```

Por ejemplo, podemos crear una cuenta para el personal de ventas de TechShop:

```sql
CREATE USER 'usuario_ventas'@'localhost'
IDENTIFIED BY 'Ventas2026_Segura';
```

Esta sentencia crea una cuenta llamada `usuario_ventas` que podrá autenticarse desde el propio servidor.

Es importante recordar que la creación de una cuenta no concede automáticamente permisos para consultar o modificar las tablas de una aplicación. La cuenta existe, pero sus privilegios deben configurarse posteriormente.

### 2.1. Crear cuentas para diferentes orígenes

Podemos crear dos cuentas con el mismo nombre, pero asociadas a hosts diferentes:

```sql
CREATE USER 'usuario_ventas'@'localhost'
IDENTIFIED BY 'Ventas2026_Segura';

CREATE USER 'usuario_ventas'@'192.168.1.25'
IDENTIFIED BY 'Ventas2026_Remota';
```

Aunque el nombre es el mismo, MySQL las considera cuentas distintas.

La primera permite conexiones desde el propio servidor y la segunda desde la dirección IP indicada, siempre que la configuración de red permita esa conexión.

### 2.2. Crear una cuenta para una aplicación

Podemos crear una cuenta específica para la aplicación web de TechShop:

```sql
CREATE USER 'app_techshop'@'localhost'
IDENTIFIED BY 'Aplicacion2026_Segura';
```

La aplicación podrá utilizar esta cuenta para conectarse a MySQL, pero todavía no tendrá permisos para realizar operaciones sobre las tablas.

La concesión de privilegios se estudiará en la siguiente ficha.

### 2.3. Evitar errores cuando la cuenta ya existe

Si intentamos crear una cuenta que ya existe, MySQL devolverá un error.

Podemos utilizar `IF NOT EXISTS` para evitar que la sentencia falle por este motivo:

```sql
CREATE USER IF NOT EXISTS 'usuario_ventas'@'localhost'
IDENTIFIED BY 'Ventas2026_Segura';
```

Si la cuenta ya existe, MySQL no la vuelve a crear y genera una advertencia.

Hay que tener cuidado: `IF NOT EXISTS` no actualiza la contraseña ni modifica la configuración de una cuenta existente. Para realizar esos cambios debemos utilizar `ALTER USER`.

## 3. Contraseñas y autenticación

Las contraseñas forman parte de la configuración de autenticación de una cuenta.

Al crear usuarios, debemos evitar contraseñas triviales, compartidas o reutilizadas en diferentes aplicaciones.

Por ejemplo, estas contraseñas serían inadecuadas:

```text
123456
password
techshop
admin
```

Una contraseña robusta debe tener suficiente longitud y evitar patrones fáciles de adivinar.

En entornos reales, las contraseñas no deberían aparecer directamente en repositorios Git, scripts compartidos, documentación pública ni archivos de configuración versionados.

En su lugar, las aplicaciones deben obtener las credenciales de mecanismos de configuración protegidos, como variables de entorno gestionadas adecuadamente o sistemas de gestión de secretos.

### 3.1. Plugins de autenticación

MySQL utiliza plugins de autenticación para comprobar las credenciales de las cuentas.

En MySQL 8, el mecanismo habitual es `caching_sha2_password`.

Podemos especificarlo expresamente al crear una cuenta:

```sql
CREATE USER 'app_techshop'@'localhost'
IDENTIFIED WITH caching_sha2_password
BY 'Aplicacion2026_Segura';
```

La elección del mecanismo de autenticación debe ser compatible con los conectores y controladores utilizados por la aplicación.

No conviene cambiar el plugin de autenticación únicamente para resolver problemas de conexión sin analizar antes la compatibilidad del cliente y las implicaciones de seguridad.

## 4. Modificar usuarios con ALTER USER

La instrucción `ALTER USER` permite modificar la configuración de una cuenta existente.

Su sintaxis básica para cambiar una contraseña es:

```sql
ALTER USER 'usuario'@'host'
IDENTIFIED BY 'nueva_contraseña';
```

Por ejemplo:

```sql
ALTER USER 'usuario_ventas'@'localhost'
IDENTIFIED BY 'NuevaClave2026_Segura';
```

Esta operación cambia la contraseña de la cuenta indicada.

No crea una cuenta nueva ni modifica los privilegios que ya tenía concedidos.

### 4.1. Cambiar la contraseña de una cuenta

Podemos cambiar la contraseña de una cuenta administrativa o de aplicación cuando sea necesario:

```sql
ALTER USER 'app_techshop'@'localhost'
IDENTIFIED BY 'NuevaAplicacion2026_Segura';
```

Después del cambio, las nuevas conexiones deberán utilizar la contraseña actualizada.

Las aplicaciones que mantengan las credenciales antiguas en sus archivos de configuración dejarán de poder establecer nuevas conexiones hasta que se actualicen esos datos.

Por tanto, la rotación de contraseñas debe coordinarse con los sistemas que utilizan la cuenta.

### 4.2. Forzar el cambio de contraseña

MySQL permite establecer que una contraseña haya caducado y deba cambiarse.

Por ejemplo:

```sql
ALTER USER 'usuario_ventas'@'localhost'
PASSWORD EXPIRE;
```

Esta opción puede utilizarse cuando se desea obligar al usuario a establecer una nueva contraseña.

También podemos establecer una política de caducidad para una cuenta:

```sql
ALTER USER 'usuario_ventas'@'localhost'
PASSWORD EXPIRE INTERVAL 90 DAY;
```

En este caso, la contraseña tendrá una duración de 90 días.

La caducidad debe planificarse teniendo en cuenta las necesidades de las aplicaciones. Una cuenta técnica utilizada por un servicio automatizado no puede tratarse exactamente igual que una cuenta personal utilizada de forma interactiva.

### 4.3. Bloquear y desbloquear cuentas

MySQL permite bloquear temporalmente una cuenta sin eliminarla.

Para bloquearla:

```sql
ALTER USER 'usuario_ventas'@'localhost'
ACCOUNT LOCK;
```

Para volver a permitir conexiones:

```sql
ALTER USER 'usuario_ventas'@'localhost'
ACCOUNT UNLOCK;
```

El bloqueo resulta útil cuando una cuenta deja de necesitar acceso temporalmente o cuando se desea suspender su utilización mientras se investiga una incidencia.

Bloquear una cuenta no equivale a eliminarla ni a revocar individualmente sus privilegios. Es una medida relacionada con la posibilidad de autenticarse.

## 5. Consultar las cuentas existentes

Para consultar las cuentas registradas en el servidor podemos utilizar:

```sql
SELECT
    User,
    Host
FROM mysql.user
ORDER BY
    User,
    Host;
```

Esta consulta muestra los nombres y los hosts asociados a las cuentas.

La tabla `mysql.user` pertenece al sistema interno de MySQL. Su consulta requiere los permisos adecuados y no debe confundirse con una tabla de aplicación.

No debemos modificar directamente su contenido para crear, cambiar o eliminar usuarios. Para ello utilizaremos las instrucciones específicas del lenguaje SQL de administración de MySQL.

## 6. Eliminar usuarios con DROP USER

Cuando una cuenta deja de ser necesaria, podemos eliminarla mediante `DROP USER`.

Su sintaxis es:

```sql
DROP USER 'usuario'@'host';
```

Por ejemplo:

```sql
DROP USER 'usuario_ventas'@'localhost';
```

Esta instrucción elimina la cuenta indicada del servidor.

Debemos especificar correctamente el nombre y el host, ya que ambos forman parte de la identidad de la cuenta.

### 6.1. Evitar errores si la cuenta no existe

Podemos utilizar `IF EXISTS`:

```sql
DROP USER IF EXISTS 'usuario_ventas'@'localhost';
```

Si la cuenta no existe, MySQL genera una advertencia en lugar de producir un error por esa circunstancia.

### 6.2. Eliminar varias cuentas

También podemos eliminar varias cuentas mediante una única sentencia:

```sql
DROP USER
    'usuario_ventas'@'localhost',
    'usuario_almacen'@'localhost';
```

Esta operación debe utilizarse con cuidado, especialmente en servidores compartidos por diferentes aplicaciones o departamentos.

Antes de eliminar una cuenta conviene comprobar qué aplicaciones, servicios o usuarios dependen de ella.

## 7. Cambiar el nombre de una cuenta con RENAME USER

MySQL también permite modificar el nombre o el host de una cuenta mediante `RENAME USER`.

Su sintaxis básica es:

```sql
RENAME USER
    'usuario_antiguo'@'localhost'
TO
    'usuario_nuevo'@'localhost';
```

Por ejemplo:

```sql
RENAME USER
    'ventas_antiguo'@'localhost'
TO
    'usuario_ventas'@'localhost';
```

Esta instrucción cambia la identidad de la cuenta.

No debe confundirse con crear un usuario nuevo y eliminar el anterior. `RENAME USER` permite realizar el cambio mediante una instrucción específica de administración.

## 8. Ejemplo completo de administración de una cuenta

Vamos a realizar una secuencia sencilla de operaciones para gestionar la cuenta de un empleado de TechShop.

Primero, creamos la cuenta:

```sql
CREATE USER 'usuario_almacen'@'localhost'
IDENTIFIED BY 'Almacen2026_Seguro';
```

A continuación, cambiamos su contraseña:

```sql
ALTER USER 'usuario_almacen'@'localhost'
IDENTIFIED BY 'NuevaClaveAlmacen2026';
```

Si necesitamos suspender temporalmente el acceso:

```sql
ALTER USER 'usuario_almacen'@'localhost'
ACCOUNT LOCK;
```

Cuando vuelva a necesitar acceso:

```sql
ALTER USER 'usuario_almacen'@'localhost'
ACCOUNT UNLOCK;
```

Finalmente, si la cuenta deja de ser necesaria:

```sql
DROP USER 'usuario_almacen'@'localhost';
```

Cada operación tiene una finalidad diferente:

| Instrucción | Finalidad |
|---|---|
| `CREATE USER` | Crear una cuenta. |
| `ALTER USER` | Modificar su configuración. |
| `ACCOUNT LOCK` | Bloquear el acceso de la cuenta. |
| `ACCOUNT UNLOCK` | Volver a permitir el acceso. |
| `DROP USER` | Eliminar la cuenta. |
| `RENAME USER` | Cambiar su identidad. |

## 9. Errores frecuentes

### 9.1. Confundir el nombre de usuario con la cuenta completa

No es suficiente con identificar una cuenta por su nombre.

Estas dos cuentas son diferentes:

```sql
'usuario_ventas'@'localhost'
'usuario_ventas'@'%'
```

Al modificar o eliminar una cuenta debemos indicar el host correcto.

### 9.2. Pensar que CREATE USER concede permisos

La siguiente sentencia crea una cuenta:

```sql
CREATE USER 'app_techshop'@'localhost'
IDENTIFIED BY 'Aplicacion2026_Segura';
```

Pero no le concede permisos para consultar las tablas de TechShop.

La creación de cuentas y la concesión de privilegios son operaciones independientes.

### 9.3. Intentar modificar una cuenta que no existe

La instrucción `ALTER USER` necesita que la cuenta ya esté registrada.

Si no existe, debemos crearla previamente mediante `CREATE USER`.

### 9.4. Compartir cuentas entre aplicaciones

Utilizar una única cuenta para varios servicios dificulta la administración y aumenta el impacto de una filtración de credenciales.

Es preferible utilizar cuentas diferenciadas y asignar a cada una los privilegios estrictamente necesarios.

### 9.5. Guardar contraseñas en repositorios

Las contraseñas no deben almacenarse en archivos SQL, documentación pública o repositorios Git compartidos.

Los ejemplos de esta ficha utilizan contraseñas ilustrativas. En un entorno real deben sustituirse por credenciales robustas y gestionarse mediante mecanismos seguros.

## 10. Buenas prácticas

- Crear cuentas específicas para cada aplicación, servicio o necesidad administrativa.
- Utilizar hosts restrictivos siempre que sea posible.
- Evitar cuentas compartidas entre diferentes aplicaciones.
- Utilizar contraseñas robustas y mecanismos de autenticación compatibles.
- Bloquear las cuentas que deban suspenderse temporalmente.
- Eliminar las cuentas que ya no tengan ninguna finalidad.
- Revisar periódicamente las cuentas existentes.
- No modificar directamente las tablas internas de privilegios.
- No almacenar credenciales en repositorios de código.
- Coordinar los cambios de contraseña con las aplicaciones que utilizan las cuentas.

## 11. Resumen

La administración de usuarios permite controlar las identidades que pueden conectarse a un servidor MySQL.

Las instrucciones fundamentales son:

- `CREATE USER` para crear cuentas.
- `ALTER USER` para modificar contraseñas y configuración.
- `ACCOUNT LOCK` y `ACCOUNT UNLOCK` para bloquear y desbloquear cuentas.
- `DROP USER` para eliminar cuentas.
- `RENAME USER` para cambiar su identidad.

Crear una cuenta no significa concederle permisos sobre las bases de datos. Esa tarea se realiza mediante las instrucciones de gestión de privilegios, que estudiaremos a continuación.

