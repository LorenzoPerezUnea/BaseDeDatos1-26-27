# Concesión de privilegios con GRANT

## 1. Introducción

En la ficha anterior aprendimos a crear y administrar cuentas de usuario. Sin embargo, una cuenta recién creada no dispone automáticamente de permisos para trabajar con las tablas de una aplicación.

Para que un usuario pueda consultar, insertar, modificar o eliminar información, debemos concederle los privilegios correspondientes.

MySQL proporciona la instrucción `GRANT` para asignar privilegios a cuentas y roles.

En TechShop, por ejemplo, podríamos necesitar que:

- El personal de ventas consulte los productos y registre pedidos.
- El personal de almacén consulte los productos y actualice sus existencias.
- El departamento financiero consulte los pagos.
- La aplicación web pueda ejecutar las operaciones necesarias para funcionar.

No sería correcto conceder todos los permisos a todas las cuentas. Cada usuario debe disponer únicamente de las operaciones necesarias para realizar su trabajo.

## 2. Sintaxis de GRANT

La estructura general de una concesión de privilegios es:

```sql
GRANT privilegios
ON objeto
TO 'usuario'@'host';
```

Sus componentes son:

- `GRANT`: indica que se van a conceder privilegios.
- `privilegios`: operaciones que podrá realizar la cuenta.
- `ON`: introduce el ámbito sobre el que se aplican los privilegios.
- `objeto`: base de datos, tabla u otro ámbito admitido.
- `TO`: identifica la cuenta que recibirá los permisos.

Por ejemplo:

```sql
GRANT SELECT
ON techshop.productos
TO 'usuario_ventas'@'localhost';
```

Esta sentencia concede al usuario `usuario_ventas` permiso para consultar la tabla `productos` de la base de datos `techshop`.

No le concede permiso para insertar, modificar o eliminar registros.

## 3. Conceder varios privilegios

Una cuenta puede recibir varios privilegios en una misma sentencia.

Por ejemplo, el personal de ventas podría necesitar consultar productos y registrar pedidos.

```sql
GRANT
    SELECT,
    INSERT
ON techshop.pedidos
TO 'usuario_ventas'@'localhost';
```

Esta sentencia concede dos privilegios sobre la tabla `pedidos`:

- `SELECT`: permite consultar sus registros.
- `INSERT`: permite insertar nuevos registros.

Podemos hacer lo mismo con otra tabla:

```sql
GRANT
    SELECT
ON techshop.productos
TO 'usuario_ventas'@'localhost';
```

De esta forma, la cuenta puede consultar el catálogo y registrar pedidos, pero no puede modificar ni eliminar los productos.

Los privilegios concedidos sobre una tabla no se extienden automáticamente a las demás tablas de la base de datos.

## 4. Conceder privilegios sobre una base de datos

Cuando una cuenta necesita trabajar con varias tablas de una misma base de datos, podemos conceder privilegios sobre todo el ámbito de la base de datos.

Por ejemplo:

```sql
GRANT
    SELECT,
    INSERT,
    UPDATE
ON techshop.*
TO 'app_techshop'@'localhost';
```

La expresión `techshop.*` indica que los privilegios se aplican a los objetos de esa base de datos para los que sean válidos.

La cuenta podrá consultar, insertar y actualizar datos en las tablas correspondientes, pero no tendrá automáticamente permisos para eliminar registros ni modificar la estructura de las tablas.

Este tipo de concesión resulta práctico para aplicaciones que necesitan operar con diferentes tablas de una misma base de datos.

Sin embargo, debemos evitar conceder permisos innecesarios. Si una aplicación únicamente necesita consultar dos tablas, puede ser preferible limitar los privilegios a esas tablas concretas.

## 5. Conceder privilegios globales

También es posible conceder privilegios sobre todas las bases de datos del servidor.

La sintaxis utiliza:

```sql
*.*
```

Por ejemplo:

```sql
GRANT
    SELECT
ON *.*
TO 'analista'@'localhost';
```

Esta sentencia permite a la cuenta consultar los objetos sobre los que se aplique el privilegio `SELECT` en todas las bases de datos del servidor.

Los privilegios globales tienen un alcance mucho mayor que los concedidos sobre una única base de datos.

Por ese motivo, deben reservarse para necesidades justificadas. Una cuenta utilizada por una aplicación de TechShop normalmente no necesita consultar las bases de datos internas de MySQL ni otras aplicaciones alojadas en el mismo servidor.

## 6. Conceder privilegios sobre columnas

MySQL permite limitar determinados privilegios a columnas concretas de una tabla.

Esto resulta útil cuando una cuenta necesita consultar o modificar solo una parte de la información.

Imaginemos que la tabla `productos` contiene las siguientes columnas:

```text
producto_id
nombre
categoria
precio
coste_interno
stock
```

Un usuario del departamento comercial puede necesitar consultar el nombre, la categoría y el precio, pero no el coste interno.

Podemos concederle permiso de lectura únicamente sobre determinadas columnas:

```sql
GRANT
    SELECT (
        producto_id,
        nombre,
        categoria,
        precio
    )
ON techshop.productos
TO 'usuario_comercial'@'localhost';
```

La cuenta podrá consultar las columnas autorizadas, pero no dispondrá de permiso para consultar `coste_interno` mediante ese privilegio.

Los permisos por columna también pueden utilizarse con operaciones de modificación que admitan esta granularidad.

Por ejemplo:

```sql
GRANT
    UPDATE (precio)
ON techshop.productos
TO 'responsable_comercial'@'localhost';
```

Esta sentencia permite modificar la columna `precio` de los productos, pero no concede permiso para actualizar libremente el resto de columnas.

Es importante recordar que los privilegios concedidos en distintos ámbitos pueden acumularse. Por tanto, si una cuenta recibe un permiso global de lectura, una restricción adicional a nivel de columna no elimina el acceso que ya tenía por el permiso global.

## 7. Privilegios habituales en aplicaciones

Los permisos deben elegirse teniendo en cuenta las operaciones que realmente necesita realizar cada cuenta.

Podemos clasificar algunos privilegios habituales según su finalidad:

| Finalidad | Privilegios |
|---|---|
| Consultar información | `SELECT` |
| Registrar información | `INSERT` |
| Modificar información | `UPDATE` |
| Eliminar información | `DELETE` |
| Crear tablas | `CREATE` |
| Modificar tablas | `ALTER` |
| Eliminar tablas | `DROP` |
| Crear índices | `INDEX` |
| Crear vistas | `CREATE VIEW` |
| Consultar definiciones de vistas | `SHOW VIEW` |
| Ejecutar procedimientos | `EXECUTE` |
| Crear procedimientos | `CREATE ROUTINE` |
| Crear disparadores | `TRIGGER` |

No debemos interpretar esta tabla como una lista de permisos que deban concederse conjuntamente. Cada privilegio debe asignarse de acuerdo con las necesidades de la cuenta.

## 8. Privilegios sobre tablas y estructura

Es importante diferenciar entre los permisos que permiten trabajar con los datos y los que permiten modificar la estructura de la base de datos.

Por ejemplo, una aplicación que registra pedidos puede necesitar:

```sql
GRANT
    SELECT,
    INSERT,
    UPDATE
ON techshop.pedidos
TO 'app_techshop'@'localhost';
```

Sin embargo, no necesita necesariamente:

```sql
GRANT
    ALTER,
    DROP,
    CREATE
ON techshop.*
TO 'app_techshop'@'localhost';
```

Los primeros privilegios permiten realizar operaciones habituales sobre los registros.

Los segundos permiten modificar o crear estructuras de la base de datos. Concederlos a una aplicación que solo necesita gestionar información puede aumentar innecesariamente el riesgo de errores o modificaciones no autorizadas.

En un entorno profesional suele ser conveniente separar la cuenta utilizada por la aplicación de las cuentas empleadas durante los despliegues y las tareas de administración.

## 9. El privilegio GRANT OPTION

MySQL dispone de un privilegio especial llamado `GRANT OPTION`.

Este privilegio permite que una cuenta pueda conceder a otras cuentas los privilegios que tiene autorizados para transmitir.

Por ejemplo:

```sql
GRANT
    SELECT
ON techshop.productos
TO 'responsable_ventas'@'localhost'
WITH GRANT OPTION;
```

La cuenta `responsable_ventas` recibe permiso para consultar los productos y, además, puede conceder ese privilegio a otras cuentas dentro del alcance que le permita su autorización.

No debe confundirse `GRANT OPTION` con un permiso para administrar todos los usuarios del servidor.

Es una capacidad adicional que debe concederse únicamente cuando existe una necesidad administrativa concreta.

En la mayoría de las cuentas de aplicación no es necesario utilizarla.

## 10. Conceder todos los privilegios

MySQL permite utilizar `ALL PRIVILEGES` para conceder todos los privilegios aplicables al ámbito indicado.

Por ejemplo:

```sql
GRANT ALL PRIVILEGES
ON techshop.*
TO 'administrador_techshop'@'localhost';
```

Esta sentencia concede todos los privilegios aplicables sobre los objetos de la base de datos `techshop`.

Sin embargo, hay dos aspectos importantes:

1. `ALL PRIVILEGES` no significa que la cuenta reciba automáticamente todos los privilegios administrativos posibles del servidor.
2. `ALL PRIVILEGES` no incluye por sí mismo el privilegio `GRANT OPTION`.

Por tanto, no debemos utilizar esta opción como una solución genérica para evitar analizar qué permisos necesita una cuenta.

Una aplicación web, un usuario de ventas o un analista no deberían recibir todos los privilegios simplemente porque necesitan ejecutar varias consultas.

## 11. Ejemplo práctico: permisos para los departamentos de TechShop

Vamos a crear una configuración sencilla para tres cuentas de TechShop.

Supondremos que las cuentas ya existen:

```sql
CREATE USER IF NOT EXISTS 'usuario_ventas'@'localhost'
IDENTIFIED BY 'Ventas2026_Segura';

CREATE USER IF NOT EXISTS 'usuario_almacen'@'localhost'
IDENTIFIED BY 'Almacen2026_Segura';

CREATE USER IF NOT EXISTS 'usuario_finanzas'@'localhost'
IDENTIFIED BY 'Finanzas2026_Segura';
```

### 11.1. Personal de ventas

El departamento de ventas necesita consultar productos y clientes, además de registrar y modificar pedidos.

```sql
GRANT
    SELECT
ON techshop.productos
TO 'usuario_ventas'@'localhost';

GRANT
    SELECT
ON techshop.clientes
TO 'usuario_ventas'@'localhost';

GRANT
    SELECT,
    INSERT,
    UPDATE
ON techshop.pedidos
TO 'usuario_ventas'@'localhost';
```

No se concede permiso para eliminar productos, clientes o pedidos.

### 11.2. Personal de almacén

El departamento de almacén necesita consultar los productos y actualizar las existencias.

Suponiendo que la tabla `productos` contiene la columna `stock`, podemos configurar sus permisos así:

```sql
GRANT
    SELECT
ON techshop.productos
TO 'usuario_almacen'@'localhost';

GRANT
    UPDATE (stock)
ON techshop.productos
TO 'usuario_almacen'@'localhost';
```

De esta manera, el usuario puede consultar los productos y actualizar exclusivamente la columna `stock`.

### 11.3. Departamento financiero

El departamento financiero necesita consultar los pagos y los pedidos para elaborar informes.

```sql
GRANT
    SELECT
ON techshop.pagos
TO 'usuario_finanzas'@'localhost';

GRANT
    SELECT
ON techshop.pedidos
TO 'usuario_finanzas'@'localhost';
```

No necesita permisos para registrar pedidos ni modificar pagos.

### 11.4. Comparación de permisos

| Cuenta | Productos | Clientes | Pedidos | Pagos |
|---|---|---|---|---|
| `usuario_ventas` | SELECT | SELECT | SELECT, INSERT, UPDATE | Sin acceso |
| `usuario_almacen` | SELECT, UPDATE(stock) | Sin acceso | Sin acceso | Sin acceso |
| `usuario_finanzas` | Sin acceso | Sin acceso | SELECT | SELECT |

Este ejemplo muestra cómo los permisos pueden adaptarse a las responsabilidades de cada departamento.

## 12. Consideraciones importantes sobre GRANT

### 12.1. GRANT no crea usuarios en MySQL 8

En versiones antiguas de MySQL era posible encontrar configuraciones en las que se utilizaba `GRANT` para crear implícitamente una cuenta.

En MySQL 8 debemos crear primero la cuenta mediante `CREATE USER` y después concederle los privilegios mediante `GRANT`.

Por tanto, la secuencia correcta es:

```sql
CREATE USER 'usuario_ventas'@'localhost'
IDENTIFIED BY 'Ventas2026_Segura';

GRANT
    SELECT
ON techshop.productos
TO 'usuario_ventas'@'localhost';
```

Separar ambas operaciones facilita comprender y administrar las cuentas.

### 12.2. No es necesario ejecutar FLUSH PRIVILEGES

Cuando utilizamos instrucciones como `CREATE USER`, `ALTER USER`, `GRANT` o `REVOKE`, MySQL actualiza directamente su información de privilegios.

Por tanto, no es necesario ejecutar:

```sql
FLUSH PRIVILEGES;
```

Esta instrucción está relacionada con la recarga de las tablas de privilegios del sistema y no debe añadirse de forma rutinaria después de cada operación de administración.

### 12.3. Los permisos pueden acumularse

Una cuenta puede recibir privilegios desde diferentes ámbitos.

Por ejemplo, puede tener `SELECT` sobre toda la base de datos y, además, `INSERT` sobre una tabla concreta.

Los privilegios concedidos no deben interpretarse como una lista de permisos exclusivos. La autorización efectiva depende de los distintos privilegios que la cuenta tenga concedidos.

Por eso es importante revisar las concesiones existentes antes de considerar que una cuenta tiene un acceso limitado.

## 13. Buenas prácticas

- Crear la cuenta antes de concederle privilegios.
- Conceder únicamente los permisos necesarios.
- Preferir el ámbito de tabla cuando una aplicación no necesita acceder a toda la base de datos.
- Evitar los privilegios globales salvo que estén justificados.
- No conceder `ALL PRIVILEGES` de forma indiscriminada.
- Evitar `GRANT OPTION` en cuentas de aplicación.
- Utilizar permisos por columna cuando sea necesario limitar el acceso a determinados datos.
- Separar los permisos de lectura, escritura y administración.
- Revisar los privilegios existentes antes de modificar una configuración.
- No utilizar `FLUSH PRIVILEGES` después de cada `GRANT`.

## 14. Resumen

La instrucción `GRANT` permite conceder privilegios a las cuentas y controlar qué operaciones pueden realizar sobre los objetos de MySQL.

Su estructura general es:

```sql
GRANT privilegios
ON objeto
TO 'usuario'@'host';
```

Los privilegios pueden concederse sobre diferentes ámbitos:

- Global: `*.*`.
- Base de datos: `techshop.*`.
- Tabla: `techshop.productos`.
- Columnas: `techshop.productos` con una lista de columnas.

También hemos estudiado el privilegio especial `GRANT OPTION`, que permite transmitir determinados permisos a otras cuentas.

La correcta utilización de `GRANT` permite adaptar el acceso a las responsabilidades de cada usuario y aplicar el principio de mínimo privilegio.

En la siguiente ficha estudiaremos `REVOKE`, la instrucción que permite retirar privilegios previamente concedidos.

