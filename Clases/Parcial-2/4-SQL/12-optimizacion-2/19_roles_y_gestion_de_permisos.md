# Roles y gestión agrupada de privilegios

## 1. Introducción

En las fichas anteriores hemos aprendido a crear cuentas y conceder o retirar privilegios mediante `GRANT` y `REVOKE`.

Este enfoque funciona correctamente cuando el número de usuarios es reducido. Sin embargo, en una organización puede haber decenas o cientos de cuentas que necesitan permisos similares.

Imaginemos TechShop con los siguientes empleados:

- Diez trabajadores del departamento de ventas.
- Cinco trabajadores del departamento de almacén.
- Tres trabajadores del departamento financiero.
- Dos responsables de administración.

Si concedemos individualmente todos los permisos a cada cuenta, tendremos que repetir numerosas instrucciones. Además, cuando cambien las responsabilidades de un departamento, tendremos que modificar los privilegios de cada usuario.

MySQL permite simplificar esta gestión mediante **roles**.

Un rol es un conjunto de privilegios que puede concederse a una o varias cuentas. De esta manera, podemos definir los permisos correspondientes a una función y asignar ese rol a todos los usuarios que la desempeñan.

## 2. Qué es un rol

Un rol agrupa privilegios bajo una identidad que puede concederse a otras cuentas.

Por ejemplo, podemos crear un rol llamado `rol_ventas` que contenga los permisos necesarios para el departamento comercial.

Ese rol podría incluir:

- Consultar productos.
- Consultar clientes.
- Consultar pedidos.
- Insertar pedidos.
- Modificar pedidos.

En lugar de conceder todos estos privilegios a cada empleado, los concedemos una vez al rol y después asignamos el rol a las cuentas correspondientes.

La estructura conceptual sería:

```text
rol_ventas
                         |
             -------------------------
             |           |           |
          usuario1    usuario2    usuario3
```

Los tres usuarios reciben los privilegios asociados al rol cuando este se encuentra activo.

La principal ventaja es que podemos administrar los permisos del departamento desde una única identidad.

## 3. Crear roles con CREATE ROLE

La instrucción `CREATE ROLE` permite crear un nuevo rol.

Su sintaxis básica es:

```sql
CREATE ROLE 'nombre_rol';
```

Por ejemplo:

```sql
CREATE ROLE 'rol_ventas';
```

También podemos crear varios roles mediante una única sentencia:

```sql
CREATE ROLE
    'rol_ventas',
    'rol_almacen',
    'rol_finanzas';
```

Al igual que sucede con las cuentas de usuario, los roles tienen una identidad formada por un nombre y un host.

Si no se especifica el host, MySQL utiliza `%` como valor predeterminado.

Por tanto, el rol anterior equivale a:

```sql
'rol_ventas'@'%'
```

Los roles son identidades utilizadas para agrupar permisos. No representan necesariamente personas ni aplicaciones que vayan a conectarse directamente al servidor.

## 4. Conceder privilegios a un rol

Una vez creado el rol, podemos asignarle privilegios mediante `GRANT`.

Por ejemplo, vamos a configurar los permisos del departamento de ventas:

```sql
GRANT
    SELECT
ON techshop.productos
TO 'rol_ventas';

GRANT
    SELECT
ON techshop.clientes
TO 'rol_ventas';

GRANT
    SELECT,
    INSERT,
    UPDATE
ON techshop.pedidos
TO 'rol_ventas';
```

El rol `rol_ventas` dispone ahora de los privilegios indicados.

Podemos crear también un rol para el departamento de almacén:

```sql
GRANT
    SELECT
ON techshop.productos
TO 'rol_almacen';

GRANT
    UPDATE (stock)
ON techshop.productos
TO 'rol_almacen';
```

Y otro para el departamento financiero:

```sql
GRANT
    SELECT
ON techshop.pagos
TO 'rol_finanzas';

GRANT
    SELECT
ON techshop.pedidos
TO 'rol_finanzas';
```

De esta forma, cada rol representa un conjunto de permisos relacionado con una función empresarial.

## 5. Asignar roles a usuarios

Para que una cuenta pueda utilizar los privilegios de un rol, debemos concedérselo mediante `GRANT`.

La sintaxis es:

```sql
GRANT 'nombre_rol'
TO 'usuario'@'host';
```

Por ejemplo:

```sql
GRANT 'rol_ventas'
TO 'usuario_ventas1'@'localhost';

GRANT 'rol_ventas'
TO 'usuario_ventas2'@'localhost';
```

Ambos usuarios reciben el rol `rol_ventas`.

Podemos asignar varios roles a una cuenta:

```sql
GRANT
    'rol_ventas',
    'rol_finanzas'
TO 'responsable_departamento'@'localhost';
```

Esta cuenta recibe ambos roles y podrá utilizar los privilegios correspondientes cuando estén activos.

Los roles permiten separar dos tareas:

1. Definir qué permisos corresponden a cada función.
2. Asignar esas funciones a las cuentas que deben desempeñarlas.

## 6. Activación de roles

Un aspecto importante de los roles en MySQL es que conceder un rol a una cuenta no significa necesariamente que sus privilegios estén activos en todas las sesiones.

MySQL permite controlar qué roles se activan mediante la instrucción `SET ROLE`.

Por ejemplo:

```sql
SET ROLE 'rol_ventas';
```

Esta sentencia activa el rol `rol_ventas` para la sesión actual, siempre que haya sido concedido a la cuenta.

Para activar todos los roles concedidos que puedan utilizarse:

```sql
SET ROLE ALL;
```

Para desactivar todos los roles:

```sql
SET ROLE NONE;
```

Para recuperar la configuración de activación predeterminada:

```sql
SET ROLE DEFAULT;
```

La activación de roles afecta a la sesión actual. Por tanto, si un usuario abre una nueva conexión, se aplicará la configuración predeterminada de sus roles.

## 7. Establecer los roles predeterminados

Si queremos que un usuario tenga determinados roles activos automáticamente al conectarse, debemos configurarlos como roles predeterminados.

La sintaxis es:

```sql
SET DEFAULT ROLE
    'nombre_rol'
TO 'usuario'@'host';
```

Por ejemplo:

```sql
SET DEFAULT ROLE
    'rol_ventas'
TO 'usuario_ventas1'@'localhost';
```

A partir de entonces, el rol `rol_ventas` se activará de forma predeterminada en las nuevas sesiones de esa cuenta.

Podemos configurar varios roles predeterminados:

```sql
SET DEFAULT ROLE
    'rol_ventas',
    'rol_finanzas'
TO 'responsable_departamento'@'localhost';
```

También podemos configurar todos los roles concedidos como predeterminados:

```sql
SET DEFAULT ROLE ALL
TO 'usuario_ventas1'@'localhost';
```

Y podemos establecer que ninguno se active automáticamente:

```sql
SET DEFAULT ROLE NONE
TO 'usuario_ventas1'@'localhost';
```

En un entorno profesional conviene definir explícitamente los roles predeterminados para evitar que una cuenta tenga permisos activos que no necesita durante su actividad habitual.

## 8. Consultar los roles activos

Podemos consultar los roles activos en la sesión actual mediante:

```sql
SELECT CURRENT_ROLE();
```

La función devuelve los roles que se encuentran activos para la sesión.

También podemos consultar los roles concedidos y su estado mediante las vistas de información de MySQL, que estudiaremos en la siguiente ficha.

Esta distinción es importante:

- Un rol puede estar concedido a una cuenta.
- Un rol puede estar configurado como predeterminado.
- Un rol puede estar activo en una sesión concreta.

No son exactamente la misma situación.

## 9. Retirar roles con REVOKE

Los roles también pueden retirarse de las cuentas mediante `REVOKE`.

La sintaxis es:

```sql
REVOKE 'nombre_rol'
FROM 'usuario'@'host';
```

Por ejemplo:

```sql
REVOKE 'rol_ventas'
FROM 'usuario_ventas1'@'localhost';
```

La cuenta deja de tener concedido ese rol.

También podemos retirar varios roles simultáneamente:

```sql
REVOKE
    'rol_ventas',
    'rol_finanzas'
FROM 'responsable_departamento'@'localhost';
```

Es importante distinguir esta operación de retirar privilegios del rol.

Si ejecutamos:

```sql
REVOKE
    SELECT
ON techshop.productos
FROM 'rol_ventas';
```

Retiramos el permiso de lectura del rol, afectando a todos los usuarios que utilicen ese permiso a través de él.

En cambio:

```sql
REVOKE 'rol_ventas'
FROM 'usuario_ventas1'@'localhost';
```

Retira el rol de una cuenta concreta, sin modificar los privilegios del rol ni los accesos de los demás usuarios.

## 10. Eliminar roles con DROP ROLE

Cuando un rol deja de ser necesario, podemos eliminarlo mediante:

```sql
DROP ROLE 'rol_ventas';
```

También podemos eliminar varios roles:

```sql
DROP ROLE
    'rol_ventas',
    'rol_almacen';
```

Antes de eliminar un rol debemos revisar qué cuentas lo utilizan y comprobar que su eliminación no provoque una pérdida de permisos necesaria para el funcionamiento de la organización.

Eliminar un rol no elimina las cuentas de usuario a las que se había concedido.

## 11. Conceder roles a otros roles

MySQL permite conceder un rol a otro rol.

Esta capacidad permite construir jerarquías de permisos.

Por ejemplo, podemos crear un rol de supervisión que incluya los permisos de ventas:

```sql
CREATE ROLE 'rol_supervisor_ventas';

GRANT
    'rol_ventas'
TO
    'rol_supervisor_ventas';
```

A continuación, podemos asignar el rol de supervisión a un usuario:

```sql
GRANT
    'rol_supervisor_ventas'
TO
    'supervisor_ventas'@'localhost';
```

El usuario recibe los privilegios del rol de supervisión y, mediante él, los del rol de ventas.

La composición de roles facilita la reutilización de conjuntos de permisos, aunque las jerarquías deben mantenerse sencillas y documentadas para evitar configuraciones difíciles de entender.

## 12. Administración de roles mediante ADMIN OPTION

Cuando concedemos un rol a una cuenta, podemos utilizar `WITH ADMIN OPTION` para permitir que esa cuenta pueda conceder el mismo rol a otras cuentas.

Por ejemplo:

```sql
GRANT
    'rol_ventas'
TO
    'jefe_ventas'@'localhost'
WITH ADMIN OPTION;
```

El usuario recibe el rol y, además, la capacidad de administrarlo concediéndolo a otras cuentas.

No debemos confundir esta opción con `WITH GRANT OPTION`.

| Opción | Finalidad |
|---|---|
| `WITH GRANT OPTION` | Permite transmitir privilegios concedidos. |
| `WITH ADMIN OPTION` | Permite conceder un rol a otras cuentas o roles. |

Ambas opciones representan capacidades administrativas adicionales y deben concederse únicamente cuando estén justificadas.

## 13. Ejemplo completo: organización de permisos en TechShop

Vamos a construir una configuración basada en roles para los tres departamentos de TechShop.

### 13.1. Crear las cuentas

```sql
CREATE USER IF NOT EXISTS 'ventas1'@'localhost'
IDENTIFIED BY 'Ventas1_2026_Segura';

CREATE USER IF NOT EXISTS 'ventas2'@'localhost'
IDENTIFIED BY 'Ventas2_2026_Segura';

CREATE USER IF NOT EXISTS 'almacen1'@'localhost'
IDENTIFIED BY 'Almacen1_2026_Segura';

CREATE USER IF NOT EXISTS 'finanzas1'@'localhost'
IDENTIFIED BY 'Finanzas1_2026_Segura';
```

### 13.2. Crear los roles

```sql
CREATE ROLE
    'rol_ventas',
    'rol_almacen',
    'rol_finanzas';
```

### 13.3. Conceder privilegios a los roles

```sql
GRANT
    SELECT
ON techshop.productos
TO 'rol_ventas';

GRANT
    SELECT
ON techshop.clientes
TO 'rol_ventas';

GRANT
    SELECT,
    INSERT,
    UPDATE
ON techshop.pedidos
TO 'rol_ventas';
```

```sql
GRANT
    SELECT
ON techshop.productos
TO 'rol_almacen';

GRANT
    UPDATE (stock)
ON techshop.productos
TO 'rol_almacen';
```

```sql
GRANT
    SELECT
ON techshop.pagos
TO 'rol_finanzas';

GRANT
    SELECT
ON techshop.pedidos
TO 'rol_finanzas';
```

### 13.4. Asignar roles a los usuarios

```sql
GRANT
    'rol_ventas'
TO
    'ventas1'@'localhost',
    'ventas2'@'localhost';

GRANT
    'rol_almacen'
TO
    'almacen1'@'localhost';

GRANT
    'rol_finanzas'
TO
    'finanzas1'@'localhost';
```

### 13.5. Configurar roles predeterminados

```sql
SET DEFAULT ROLE
    'rol_ventas'
TO
    'ventas1'@'localhost',
    'ventas2'@'localhost';

SET DEFAULT ROLE
    'rol_almacen'
TO
    'almacen1'@'localhost';

SET DEFAULT ROLE
    'rol_finanzas'
TO
    'finanzas1'@'localhost';
```

Al conectarse de nuevo, cada cuenta tendrá activo de forma predeterminada el rol correspondiente.

### 13.6. Comprobar la configuración

Desde una sesión de cada usuario podemos ejecutar:

```sql
SELECT CURRENT_ROLE();
```

La consulta permite comprobar qué roles están activos en esa sesión.

## 14. Buenas prácticas

- Definir roles según las funciones reales de la organización.
- Conceder privilegios a los roles en lugar de repetir las mismas concesiones para muchos usuarios.
- Asignar a cada cuenta únicamente los roles necesarios.
- Configurar explícitamente los roles predeterminados.
- Revisar periódicamente las cuentas que tienen roles administrativos.
- Evitar jerarquías de roles excesivamente complejas.
- Utilizar `ADMIN OPTION` únicamente cuando sea necesario delegar la administración de roles.
- Diferenciar la retirada de un rol de la retirada de sus privilegios.
- Documentar la finalidad de cada rol y las cuentas que lo utilizan.

## 15. Resumen

Los roles permiten agrupar privilegios y asignarlos a diferentes cuentas.

Las principales instrucciones estudiadas son:

- `CREATE ROLE`: crear roles.
- `GRANT privilegios TO rol`: conceder permisos al rol.
- `GRANT rol TO usuario`: asignar un rol a una cuenta.
- `SET ROLE`: activar o desactivar roles en una sesión.
- `SET DEFAULT ROLE`: configurar los roles predeterminados.
- `REVOKE rol FROM usuario`: retirar un rol.
- `DROP ROLE`: eliminar un rol.

El uso de roles facilita la administración de permisos en organizaciones con numerosos usuarios y permite mantener una política de seguridad más coherente.

En la siguiente ficha estudiaremos cómo consultar los privilegios y roles para comprobar la configuración efectiva de seguridad.

