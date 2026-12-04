# Consulta de privilegios y auditoría de permisos

## 1. Introducción

Crear usuarios, conceder privilegios y organizar permisos mediante roles permite construir una configuración de seguridad para MySQL.

Sin embargo, una administración correcta también exige comprobar qué permisos tiene realmente cada cuenta.

En una organización como TechShop, los responsables de la base de datos deben poder responder preguntas como:

- ¿Qué privilegios tiene un usuario concreto?
- ¿Puede consultar la tabla de pagos?
- ¿Qué roles tiene concedidos?
- ¿Qué roles se activan automáticamente?
- ¿Puede modificar el stock de los productos?
- ¿Una cuenta conserva permisos administrativos innecesarios?
- ¿Qué accesos deben revisarse cuando un empleado cambia de departamento?

MySQL dispone de instrucciones y vistas de información que permiten consultar los privilegios concedidos y revisar la configuración de seguridad.

En esta ficha estudiaremos `SHOW GRANTS`, `CURRENT_ROLE()` y algunas vistas de `INFORMATION_SCHEMA` útiles para realizar comprobaciones.

## 2. Consultar los privilegios con SHOW GRANTS

La instrucción `SHOW GRANTS` permite consultar los privilegios concedidos a una cuenta.

Su sintaxis básica es:

```sql
SHOW GRANTS FOR 'usuario'@'host';
```

Por ejemplo:

```sql
SHOW GRANTS FOR 'ventas1'@'localhost';
```

MySQL devuelve las sentencias de concesión que representan los privilegios de la cuenta y los roles que tiene concedidos.

El resultado permite identificar qué permisos se han asignado directamente y qué roles forman parte de la configuración de la cuenta.

Esta instrucción es una de las herramientas más importantes para revisar la seguridad de un servidor.

## 3. Consultar los privilegios del usuario actual

Si queremos consultar los privilegios de la cuenta con la que estamos conectados, podemos utilizar:

```sql
SHOW GRANTS;
```

También podemos indicar explícitamente:

```sql
SHOW GRANTS FOR CURRENT_USER();
```

Ambas formas permiten consultar las concesiones correspondientes a la cuenta autenticada en la sesión actual.

Esta operación resulta útil cuando estamos comprobando la configuración de una cuenta desde su propia conexión.

Hay que recordar que consultar los privilegios de la cuenta actual no equivale necesariamente a consultar los privilegios efectivos de todos los roles activos. Para ello podemos utilizar la variante con `USING`.

## 4. Consultar privilegios efectivos mediante USING

Cuando una cuenta tiene roles concedidos, sus privilegios pueden proceder tanto de concesiones directas como de los roles activos.

MySQL permite indicar qué roles deben tenerse en cuenta mediante la cláusula `USING`.

Su sintaxis es:

```sql
SHOW GRANTS
FOR 'usuario'@'host'
USING 'rol';
```

Por ejemplo:

```sql
SHOW GRANTS
FOR 'ventas1'@'localhost'
USING 'rol_ventas';
```

Esta consulta permite examinar los privilegios de la cuenta considerando el rol indicado.

Si una cuenta utiliza varios roles, podemos especificarlos:

```sql
SHOW GRANTS
FOR 'responsable_departamento'@'localhost'
USING
    'rol_ventas',
    'rol_finanzas';
```

Es importante indicar los roles relevantes para la comprobación. La cláusula `USING` no debe interpretarse como una consulta automática de cualquier combinación posible de permisos.

La configuración de roles concedidos, roles predeterminados y roles activos debe revisarse también por separado.

## 5. Consultar los roles activos

La función `CURRENT_ROLE()` permite conocer los roles activos en la sesión actual.

```sql
SELECT CURRENT_ROLE();
```

Por ejemplo, un usuario de ventas podría obtener un resultado similar a:

```text
+----------------+
| CURRENT_ROLE() |
+----------------+
| `rol_ventas`@`%` |
+----------------+
```

El formato concreto del resultado depende de los roles activos.

Si no hay ningún rol activo, la función devuelve `NONE`.

Podemos utilizar esta consulta para comprobar si los privilegios asociados a un rol están disponibles en la sesión actual.

## 6. Consultar los roles concedidos a una cuenta

La base de datos `INFORMATION_SCHEMA` contiene vistas que permiten consultar información sobre los privilegios y roles.

Una de ellas es `APPLICABLE_ROLES`.

Podemos utilizarla para consultar los roles disponibles para la cuenta actual:

```sql
SELECT
    ROLE_NAME,
    ROLE_HOST,
    IS_GRANTABLE,
    IS_DEFAULT
FROM INFORMATION_SCHEMA.APPLICABLE_ROLES
ORDER BY
    ROLE_NAME,
    ROLE_HOST;
```

Entre sus columnas encontramos:

- `ROLE_NAME`: nombre del rol.
- `ROLE_HOST`: host asociado al rol.
- `IS_GRANTABLE`: indica si el rol puede concederse a otras cuentas.
- `IS_DEFAULT`: indica si el rol forma parte de los roles predeterminados.

Esta vista resulta útil para distinguir entre los roles que una cuenta tiene disponibles y aquellos que se activan automáticamente al conectarse.

La información se refiere al contexto de la cuenta que ejecuta la consulta y está sujeta a las reglas de visibilidad del sistema.

## 7. Consultar los roles activos mediante INFORMATION_SCHEMA

También podemos consultar la vista `ENABLED_ROLES`:

```sql
SELECT
    ROLE_NAME,
    ROLE_HOST
FROM INFORMATION_SCHEMA.ENABLED_ROLES
ORDER BY
    ROLE_NAME,
    ROLE_HOST;
```

Esta vista muestra los roles activos en la sesión actual.

Podemos utilizar ambas vistas para comparar la configuración:

```sql
SELECT
    ROLE_NAME,
    ROLE_HOST,
    IS_DEFAULT
FROM INFORMATION_SCHEMA.APPLICABLE_ROLES
ORDER BY
    ROLE_NAME;
```

```sql
SELECT
    ROLE_NAME,
    ROLE_HOST
FROM INFORMATION_SCHEMA.ENABLED_ROLES
ORDER BY
    ROLE_NAME;
```

La primera consulta permite revisar los roles aplicables a la cuenta. La segunda muestra los que se encuentran activos en ese momento.

## 8. Consultar privilegios globales

MySQL proporciona la vista `USER_PRIVILEGES` dentro de `INFORMATION_SCHEMA`.

Esta vista permite consultar los privilegios globales concedidos a las cuentas visibles para el usuario que ejecuta la consulta.

```sql
SELECT
    GRANTEE,
    PRIVILEGE_TYPE,
    IS_GRANTABLE
FROM INFORMATION_SCHEMA.USER_PRIVILEGES
ORDER BY
    GRANTEE,
    PRIVILEGE_TYPE;
```

Sus columnas principales son:

- `GRANTEE`: cuenta a la que se aplica el privilegio.
- `PRIVILEGE_TYPE`: tipo de privilegio.
- `IS_GRANTABLE`: indica si el privilegio puede transmitirse a otras cuentas.

Esta consulta resulta útil para detectar concesiones globales que podrían proporcionar un acceso excesivo al servidor.

Por ejemplo, una cuenta de aplicación que dispone de privilegios globales debería revisarse cuidadosamente.

## 9. Consultar privilegios sobre bases de datos

La vista `SCHEMA_PRIVILEGES` permite consultar privilegios concedidos sobre bases de datos.

Por ejemplo:

```sql
SELECT
    GRANTEE,
    TABLE_SCHEMA,
    PRIVILEGE_TYPE,
    IS_GRANTABLE
FROM INFORMATION_SCHEMA.SCHEMA_PRIVILEGES
WHERE TABLE_SCHEMA = 'techshop'
ORDER BY
    GRANTEE,
    PRIVILEGE_TYPE;
```

Esta consulta permite revisar los privilegios concedidos sobre el ámbito de la base de datos `techshop`.

Es útil para identificar cuentas que disponen de permisos generales sobre una base de datos.

No debe confundirse con los privilegios globales ni con los concedidos individualmente sobre tablas.

## 10. Consultar privilegios sobre tablas

La vista `TABLE_PRIVILEGES` permite consultar los permisos concedidos sobre tablas concretas.

Por ejemplo:

```sql
SELECT
    GRANTEE,
    TABLE_SCHEMA,
    TABLE_NAME,
    PRIVILEGE_TYPE,
    IS_GRANTABLE
FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES
WHERE TABLE_SCHEMA = 'techshop'
ORDER BY
    GRANTEE,
    TABLE_NAME,
    PRIVILEGE_TYPE;
```

Podemos utilizarla para identificar qué cuentas tienen acceso a cada tabla.

Por ejemplo, una revisión de la tabla `pagos` podría realizarse así:

```sql
SELECT
    GRANTEE,
    PRIVILEGE_TYPE,
    IS_GRANTABLE
FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES
WHERE TABLE_SCHEMA = 'techshop'
  AND TABLE_NAME = 'pagos'
ORDER BY
    GRANTEE,
    PRIVILEGE_TYPE;
```

Esta información es especialmente importante cuando una tabla contiene datos que requieren un control de acceso más restrictivo.

## 11. Consultar privilegios sobre columnas

Cuando se han concedido permisos sobre columnas concretas, podemos utilizar `COLUMN_PRIVILEGES`.

Por ejemplo:

```sql
SELECT
    GRANTEE,
    TABLE_SCHEMA,
    TABLE_NAME,
    COLUMN_NAME,
    PRIVILEGE_TYPE,
    IS_GRANTABLE
FROM INFORMATION_SCHEMA.COLUMN_PRIVILEGES
WHERE TABLE_SCHEMA = 'techshop'
ORDER BY
    GRANTEE,
    TABLE_NAME,
    COLUMN_NAME,
    PRIVILEGE_TYPE;
```

Esta consulta permite identificar los permisos asociados a columnas concretas.

Podemos utilizarla para comprobar, por ejemplo, que el usuario de almacén solo tiene permiso para actualizar la columna `stock` y no otras columnas de la tabla `productos`.

Es importante recordar que los privilegios pueden proceder de diferentes ámbitos. La ausencia de una concesión por columna no garantiza por sí sola que la cuenta no pueda acceder a esa columna: podría disponer de un permiso más amplio sobre la tabla, la base de datos o el servidor.

## 12. Consultar los privilegios concedidos a roles

Las vistas de `INFORMATION_SCHEMA` también permiten revisar los privilegios asociados a roles.

Por ejemplo, podemos consultar los privilegios de tabla concedidos a roles:

```sql
SELECT
    GRANTEE,
    TABLE_SCHEMA,
    TABLE_NAME,
    PRIVILEGE_TYPE
FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES
WHERE GRANTEE LIKE '''rol_%''@''%'''
ORDER BY
    GRANTEE,
    TABLE_NAME,
    PRIVILEGE_TYPE;
```

El campo `GRANTEE` contiene la identidad de la cuenta o del rol al que se aplica el privilegio.

En MySQL, la representación textual de este campo incluye las comillas y el host de la identidad. Por eso, los filtros sobre `GRANTEE` deben ajustarse a ese formato.

Para una comprobación general, también podemos consultar los resultados sin filtrar:

```sql
SELECT
    GRANTEE,
    TABLE_SCHEMA,
    TABLE_NAME,
    PRIVILEGE_TYPE
FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES
WHERE TABLE_SCHEMA = 'techshop'
ORDER BY
    GRANTEE,
    TABLE_NAME,
    PRIVILEGE_TYPE;
```

Esta última consulta suele ser más sencilla para una auditoría inicial.

## 13. Diferenciar privilegios concedidos y privilegios efectivos

Una auditoría debe distinguir entre los permisos que aparecen concedidos directamente y los que una cuenta puede utilizar realmente.

Por ejemplo, supongamos que:

- `ventas1` tiene concedido el rol `rol_ventas`.
- `rol_ventas` dispone de `SELECT` sobre `techshop.productos`.
- El rol está activo en la sesión.
- `ventas1` no tiene concedido directamente ese privilegio.

La cuenta puede consultar productos aunque el permiso no aparezca como una concesión directa a `ventas1`.

Por tanto, no es suficiente con revisar únicamente las concesiones directas de cada cuenta.

Una comprobación completa debe considerar:

1. Los privilegios concedidos directamente al usuario.
2. Los roles concedidos al usuario.
3. Los roles configurados como predeterminados.
4. Los roles activos en la sesión.
5. Los privilegios concedidos a esos roles.
6. Los privilegios heredados a través de otros roles.

También debemos tener en cuenta que las vistas de `INFORMATION_SCHEMA` muestran información según la cuenta que realiza la consulta y sus permisos de visibilidad.

## 14. Ejemplo práctico: auditoría de usuarios de TechShop

Vamos a realizar una revisión básica de las cuentas y permisos utilizados por los departamentos de TechShop.

### 14.1. Consultar los privilegios de ventas

```sql
SHOW GRANTS FOR 'ventas1'@'localhost';
```

Esta consulta permite comprobar las concesiones asociadas a la cuenta.

### 14.2. Consultar los roles disponibles

```sql
SELECT
    ROLE_NAME,
    ROLE_HOST,
    IS_DEFAULT,
    IS_GRANTABLE
FROM INFORMATION_SCHEMA.APPLICABLE_ROLES
ORDER BY
    ROLE_NAME;
```

Podemos comprobar si `rol_ventas` está configurado como predeterminado.

### 14.3. Consultar los roles activos

```sql
SELECT CURRENT_ROLE();
```

Esta consulta permite comprobar qué roles están activos en la sesión.

### 14.4. Revisar los permisos sobre pagos

```sql
SELECT
    GRANTEE,
    PRIVILEGE_TYPE,
    IS_GRANTABLE
FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES
WHERE TABLE_SCHEMA = 'techshop'
  AND TABLE_NAME = 'pagos'
ORDER BY
    GRANTEE,
    PRIVILEGE_TYPE;
```

Esta consulta permite revisar las concesiones visibles sobre la tabla `pagos`.

### 14.5. Revisar los permisos de toda la base de datos

```sql
SELECT
    GRANTEE,
    TABLE_NAME,
    PRIVILEGE_TYPE
FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES
WHERE TABLE_SCHEMA = 'techshop'
ORDER BY
    GRANTEE,
    TABLE_NAME,
    PRIVILEGE_TYPE;
```

Con esta información podemos identificar concesiones que deben analizarse con mayor detalle.

## 15. Lista de comprobación para una auditoría básica

Una revisión de seguridad no debería limitarse a ejecutar una única consulta.

Podemos utilizar la siguiente lista como guía:

- Identificar las cuentas existentes.
- Comprobar el host desde el que puede conectarse cada cuenta.
- Revisar los privilegios globales.
- Revisar los privilegios concedidos sobre cada base de datos.
- Identificar las cuentas con acceso a tablas sensibles.
- Revisar los permisos concedidos por columnas.
- Identificar los roles concedidos a cada cuenta.
- Comprobar qué roles son predeterminados.
- Revisar qué roles están activos.
- Identificar cuentas con `GRANT OPTION` o `ADMIN OPTION`.
- Comprobar si existen cuentas que ya no se utilizan.
- Retirar los privilegios que no estén justificados.

Una auditoría debe producir una configuración comprensible y justificable. No basta con que las conexiones funcionen: también debemos poder explicar por qué cada cuenta tiene cada permiso.

## 16. Buenas prácticas

- Utilizar `SHOW GRANTS` para revisar las concesiones de una cuenta.
- Consultar `CURRENT_ROLE()` para comprobar los roles activos.
- Utilizar `INFORMATION_SCHEMA` para realizar consultas estructuradas sobre privilegios.
- Revisar tanto los permisos directos como los heredados mediante roles.
- Prestar especial atención a los privilegios globales.
- Comprobar los accesos a tablas que contienen información sensible.
- Revisar periódicamente los permisos de las cuentas de aplicación.
- Documentar las auditorías y los cambios realizados.
- No interpretar la ausencia de una concesión por columna como prueba de ausencia de acceso.
- Ejecutar las comprobaciones con una cuenta que disponga de visibilidad suficiente.

## 17. Resumen

MySQL proporciona diferentes mecanismos para consultar y revisar los privilegios de las cuentas.

Las herramientas principales estudiadas son:

- `SHOW GRANTS`: consulta las concesiones de una cuenta.
- `CURRENT_ROLE()`: muestra los roles activos en la sesión.
- `INFORMATION_SCHEMA.APPLICABLE_ROLES`: permite consultar los roles aplicables.
- `INFORMATION_SCHEMA.ENABLED_ROLES`: muestra los roles activos.
- `INFORMATION_SCHEMA.USER_PRIVILEGES`: consulta privilegios globales.
- `INFORMATION_SCHEMA.SCHEMA_PRIVILEGES`: consulta privilegios sobre bases de datos.
- `INFORMATION_SCHEMA.TABLE_PRIVILEGES`: consulta privilegios sobre tablas.
- `INFORMATION_SCHEMA.COLUMN_PRIVILEGES`: consulta privilegios sobre columnas.

La auditoría de permisos permite comprobar que la configuración de seguridad sigue siendo adecuada y que cada cuenta dispone únicamente de los accesos necesarios para desarrollar su función.

