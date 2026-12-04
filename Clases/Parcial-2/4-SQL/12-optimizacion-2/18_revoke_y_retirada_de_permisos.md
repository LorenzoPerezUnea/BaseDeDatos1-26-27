# Retirada de privilegios con REVOKE

## 1. Introducción

En la ficha anterior aprendimos a conceder privilegios mediante `GRANT`. Esta operación permite establecer qué acciones puede realizar una cuenta sobre las bases de datos y sus objetos.

Sin embargo, la administración de permisos no termina cuando se conceden los accesos. En un sistema real, las responsabilidades de los usuarios cambian, las aplicaciones dejan de necesitar determinadas operaciones y algunas cuentas deben perder permisos que anteriormente tenían.

Por ejemplo, en TechShop puede ocurrir que:

- Un empleado de ventas cambie al departamento financiero.
- Una aplicación deje de utilizar una tabla.
- Un usuario ya no necesite modificar los pedidos.
- Una cuenta haya recibido permisos excesivos durante una configuración inicial.
- Un servicio deje de utilizar una base de datos.

En estas situaciones debemos retirar los privilegios que ya no sean necesarios.

MySQL proporciona la instrucción `REVOKE` para retirar privilegios previamente concedidos.

## 2. Sintaxis de REVOKE

La sintaxis básica para retirar privilegios es:

```sql
REVOKE privilegios
ON objeto
FROM 'usuario'@'host';
```

Sus componentes son:

- `REVOKE`: indica que se van a retirar privilegios.
- `privilegios`: permisos que se desean retirar.
- `ON`: introduce el ámbito sobre el que se aplican.
- `objeto`: base de datos, tabla u otro ámbito admitido.
- `FROM`: identifica la cuenta a la que se retirarán los permisos.

Por ejemplo, si anteriormente concedimos permiso de lectura sobre los productos:

```sql
GRANT
    SELECT
ON techshop.productos
TO 'usuario_ventas'@'localhost';
```

Podemos retirarlo mediante:

```sql
REVOKE
    SELECT
ON techshop.productos
FROM 'usuario_ventas'@'localhost';
```

Después de ejecutar la segunda sentencia, la cuenta deja de disponer de ese privilegio concedido sobre la tabla indicada, siempre que no conserve otro permiso que también le permita realizar la misma operación.

## 3. Retirar varios privilegios

Podemos retirar varios privilegios mediante una única sentencia.

Supongamos que una cuenta tiene permisos para consultar, insertar y modificar pedidos:

```sql
GRANT
    SELECT,
    INSERT,
    UPDATE
ON techshop.pedidos
TO 'usuario_ventas'@'localhost';
```

Si el usuario deja de registrar pedidos, pero todavía necesita consultar y modificar los existentes, podemos retirar únicamente `INSERT`:

```sql
REVOKE
    INSERT
ON techshop.pedidos
FROM 'usuario_ventas'@'localhost';
```

Si posteriormente deja de necesitar modificar pedidos, retiramos también `UPDATE`:

```sql
REVOKE
    UPDATE
ON techshop.pedidos
FROM 'usuario_ventas'@'localhost';
```

Finalmente, si ya no necesita consultar esa tabla:

```sql
REVOKE
    SELECT
ON techshop.pedidos
FROM 'usuario_ventas'@'localhost';
```

La retirada selectiva permite modificar la configuración de seguridad sin eliminar la cuenta ni afectar necesariamente a otros permisos.

## 4. Retirar privilegios sobre una base de datos

Al igual que `GRANT`, `REVOKE` permite trabajar con diferentes ámbitos.

Si una cuenta recibió permisos sobre toda la base de datos:

```sql
GRANT
    SELECT,
    INSERT,
    UPDATE
ON techshop.*
TO 'app_techshop'@'localhost';
```

Podemos retirar esos mismos privilegios:

```sql
REVOKE
    SELECT,
    INSERT,
    UPDATE
ON techshop.*
FROM 'app_techshop'@'localhost';
```

Esta operación retira la concesión correspondiente al ámbito de base de datos.

Es importante recordar que los permisos pueden haberse concedido también sobre otros ámbitos. Retirar un privilegio de `techshop.*` no elimina automáticamente una concesión global ni otra concesión independiente sobre una tabla.

Por tanto, si un usuario sigue pudiendo consultar una tabla después de ejecutar `REVOKE`, debemos revisar si conserva otro privilegio que le proporcione ese acceso.

## 5. Retirar privilegios sobre columnas

También podemos retirar permisos concedidos sobre columnas concretas.

Supongamos que el responsable comercial puede consultar los datos públicos de los productos:

```sql
GRANT
    SELECT (
        producto_id,
        nombre,
        categoria,
        precio
    )
ON techshop.productos
TO 'responsable_comercial'@'localhost';
```

Si deja de necesitar consultar el precio, podemos retirar el permiso sobre esa columna:

```sql
REVOKE
    SELECT (precio)
ON techshop.productos
FROM 'responsable_comercial'@'localhost';
```

De forma similar, podemos retirar un permiso de actualización limitado a una columna:

```sql
REVOKE
    UPDATE (stock)
ON techshop.productos
FROM 'usuario_almacen'@'localhost';
```

Esta operación no implica que la cuenta pierda necesariamente todos sus permisos sobre la tabla. Los privilegios restantes continúan aplicándose si no han sido retirados.

## 6. Retirar el privilegio GRANT OPTION

En la ficha anterior estudiamos `GRANT OPTION`, que permite a una cuenta conceder a otras cuentas los privilegios que está autorizada a transmitir.

Podemos retirar esa capacidad sin eliminar necesariamente el privilegio original.

Supongamos que concedimos a un responsable de ventas permiso para consultar productos y transmitir ese permiso:

```sql
GRANT
    SELECT
ON techshop.productos
TO 'responsable_ventas'@'localhost'
WITH GRANT OPTION;
```

Si ya no debe poder conceder permisos a otros usuarios, podemos ejecutar:

```sql
REVOKE GRANT OPTION
ON techshop.productos
FROM 'responsable_ventas'@'localhost';
```

La cuenta conserva el privilegio `SELECT`, pero deja de disponer de la capacidad de transmitirlo mediante esa concesión.

Esta distinción es importante: consultar información y administrar los permisos de otras cuentas son responsabilidades diferentes.

## 7. Retirar todos los privilegios de un ámbito

MySQL permite utilizar `ALL PRIVILEGES` para retirar todos los privilegios concedidos directamente a una cuenta sobre un ámbito determinado.

Por ejemplo:

```sql
REVOKE ALL PRIVILEGES
ON techshop.*
FROM 'app_techshop'@'localhost';
```

Esta sentencia retira los privilegios concedidos directamente sobre el ámbito `techshop.*`.

Si también queremos retirar la capacidad de transmitir esos privilegios, podemos utilizar:

```sql
REVOKE ALL PRIVILEGES, GRANT OPTION
ON techshop.*
FROM 'app_techshop'@'localhost';
```

Hay que tener presente que esta operación no elimina la cuenta ni necesariamente todos sus permisos.

Si existen concesiones globales, concesiones sobre tablas concretas o privilegios heredados mediante roles, deberán revisarse por separado.

## 8. Diferencia entre REVOKE y DROP USER

Es importante no confundir la retirada de privilegios con la eliminación de una cuenta.

`REVOKE` retira permisos, pero mantiene la cuenta registrada en el servidor.

```sql
REVOKE
    SELECT
ON techshop.productos
FROM 'usuario_ventas'@'localhost';
```

En cambio, `DROP USER` elimina la cuenta:

```sql
DROP USER 'usuario_ventas'@'localhost';
```

Podemos comparar ambas operaciones:

| Instrucción | Efecto |
|---|---|
| `REVOKE SELECT` | Retira un permiso de lectura. |
| `REVOKE ALL PRIVILEGES` | Retira los privilegios directos del ámbito indicado. |
| `ALTER USER ... ACCOUNT LOCK` | Bloquea la autenticación de la cuenta. |
| `DROP USER` | Elimina la cuenta del servidor. |

La elección depende de lo que necesitemos conseguir.

Si un trabajador cambia de departamento, normalmente será preferible conservar su cuenta y ajustar sus permisos.

Si una aplicación deja de existir y su cuenta ya no tiene ninguna finalidad, puede ser apropiado eliminarla.

## 9. Los privilegios concedidos desde diferentes ámbitos

Uno de los aspectos más importantes al utilizar `REVOKE` es comprender que los permisos pueden acumularse.

Imaginemos que una cuenta tiene estos dos privilegios:

```sql
GRANT
    SELECT
ON techshop.*
TO 'usuario_ventas'@'localhost';

GRANT
    INSERT
ON techshop.pedidos
TO 'usuario_ventas'@'localhost';
```

La cuenta puede consultar las tablas de `techshop` e insertar registros en `pedidos`.

Ahora ejecutamos:

```sql
REVOKE
    SELECT
ON techshop.*
FROM 'usuario_ventas'@'localhost';
```

La cuenta pierde el privilegio de lectura concedido sobre toda la base de datos, pero conserva el privilegio `INSERT` sobre `pedidos`.

También podría seguir teniendo permiso de lectura si dispone de otra concesión independiente, por ejemplo, sobre una tabla concreta.

Por tanto, retirar un privilegio en un ámbito no significa que se eliminen todas las formas de acceso a ese objeto.

### 9.1. Los privilegios de roles

Los privilegios también pueden llegar a una cuenta mediante roles.

Si una cuenta recibe el rol `rol_ventas` y ese rol dispone de permiso `SELECT` sobre `techshop.productos`, el usuario podrá utilizar ese permiso cuando el rol esté activo.

Retirar un privilegio directamente de la cuenta no elimina el permiso que recibe a través del rol.

Para modificar ese acceso será necesario revisar los privilegios del propio rol o retirar el rol de la cuenta.

Estudiaremos la gestión de roles en la siguiente ficha.

## 10. Ejemplo práctico: cambio de responsabilidades en TechShop

Supongamos que un empleado deja el departamento de ventas y pasa al departamento financiero.

Inicialmente dispone de estos permisos:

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

Como ahora trabaja en finanzas, debemos retirar los permisos que ya no necesita:

```sql
REVOKE
    SELECT
ON techshop.productos
FROM 'usuario_ventas'@'localhost';

REVOKE
    SELECT
ON techshop.clientes
FROM 'usuario_ventas'@'localhost';

REVOKE
    SELECT,
    INSERT,
    UPDATE
ON techshop.pedidos
FROM 'usuario_ventas'@'localhost';
```

A continuación, le concedemos los permisos necesarios para su nueva responsabilidad:

```sql
GRANT
    SELECT
ON techshop.pagos
TO 'usuario_ventas'@'localhost';

GRANT
    SELECT
ON techshop.pedidos
TO 'usuario_ventas'@'localhost';
```

En este ejemplo hemos conservado la cuenta, pero hemos adaptado sus permisos a las nuevas tareas.

En un sistema profesional también podría ser conveniente cambiar el nombre de la cuenta o crear una cuenta personal vinculada al empleado. La decisión dependerá de la política de identidades de la organización.

## 11. Errores frecuentes

### 11.1. Utilizar TO en lugar de FROM

La instrucción `GRANT` utiliza `TO` porque concede privilegios:

```sql
GRANT SELECT
ON techshop.productos
TO 'usuario_ventas'@'localhost';
```

En cambio, `REVOKE` utiliza `FROM` porque retira privilegios:

```sql
REVOKE SELECT
ON techshop.productos
FROM 'usuario_ventas'@'localhost';
```

### 11.2. Pensar que REVOKE elimina la cuenta

`REVOKE` no elimina usuarios. Para eliminar una cuenta se utiliza `DROP USER`.

### 11.3. Pensar que retirar un permiso garantiza la pérdida de acceso

Una cuenta puede conservar el mismo privilegio desde otro ámbito o mediante un rol activo.

Después de ejecutar `REVOKE`, debemos comprobar los privilegios efectivos.

### 11.4. Retirar permisos en un ámbito incorrecto

No es equivalente retirar un permiso sobre `techshop.*` que hacerlo sobre `techshop.productos`.

Antes de ejecutar una sentencia debemos comprobar dónde se concedió originalmente el privilegio.

### 11.5. Confundir REVOKE con bloquear una cuenta

Si queremos impedir temporalmente que una cuenta se conecte, podemos utilizar:

```sql
ALTER USER 'usuario_ventas'@'localhost'
ACCOUNT LOCK;
```

No necesitamos retirar todos sus privilegios para suspender su autenticación.

## 12. Buenas prácticas

- Retirar los privilegios cuando dejan de ser necesarios.
- Revisar los diferentes ámbitos antes de concluir que un permiso ha desaparecido.
- Comprobar los privilegios heredados mediante roles.
- Diferenciar la retirada de permisos del bloqueo y la eliminación de cuentas.
- Retirar `GRANT OPTION` cuando una cuenta ya no deba transmitir privilegios.
- Evitar retirar permisos globales sin analizar las consecuencias.
- Revisar los accesos después de cambios organizativos.
- Documentar los cambios relevantes en la configuración de seguridad.

## 13. Resumen

La instrucción `REVOKE` permite retirar privilegios previamente concedidos.

Su estructura general es:

```sql
REVOKE privilegios
ON objeto
FROM 'usuario'@'host';
```

Hemos estudiado cómo:

- Retirar privilegios individuales.
- Retirar varios privilegios simultáneamente.
- Retirar permisos sobre bases de datos, tablas y columnas.
- Retirar `GRANT OPTION`.
- Retirar todos los privilegios de un ámbito.
- Diferenciar `REVOKE`, `ALTER USER ... ACCOUNT LOCK` y `DROP USER`.

La administración segura de MySQL requiere tanto conceder los permisos adecuados como retirar aquellos que dejan de ser necesarios.

