# Ejercicios de administración de usuarios y seguridad en MySQL

## 1. Introducción

En las fichas anteriores hemos estudiado cómo administrar cuentas de usuario, conceder y retirar privilegios, organizar permisos mediante roles y revisar la configuración de seguridad de MySQL.

En esta ficha aplicaremos esos conocimientos mediante una serie de ejercicios prácticos basados en la base de datos `techshop`.

El objetivo es construir una configuración de seguridad coherente para una empresa que utiliza MySQL como sistema gestor de bases de datos.

Los ejercicios están organizados de forma progresiva. Primero trabajaremos con cuentas individuales y privilegios básicos. Después utilizaremos roles para organizar los permisos y terminaremos realizando una auditoría de seguridad.

## 2. Consideraciones para realizar los ejercicios

Todos los ejercicios utilizan MySQL 8 y la base de datos `techshop`.

Se supone que ya existe la base de datos y que contiene, al menos, las siguientes tablas:

- `productos`
- `clientes`
- `pedidos`
- `pagos`

La tabla `productos` dispone de una columna `stock`.

La tabla `pedidos` contiene información de los pedidos realizados por los clientes.

La tabla `pagos` almacena información de los pagos asociados a las operaciones comerciales.

Si el esquema utilizado en el entorno de prácticas tiene nombres de tablas o columnas diferentes, deben adaptarse las instrucciones a la estructura real.

Para ejecutar las operaciones de administración será necesaria una cuenta que tenga los privilegios suficientes para crear usuarios, conceder permisos y gestionar roles.

Las contraseñas utilizadas en los ejercicios deben ser ficticias. En un entorno real deben utilizarse credenciales robustas y gestionadas de forma segura.

## 3. Ejercicio 1. Crear cuentas de usuario

TechShop ha incorporado tres trabajadores:

- Un empleado del departamento de ventas.
- Un empleado del departamento de almacén.
- Un empleado del departamento financiero.

El administrador de bases de datos debe crear una cuenta individual para cada trabajador.

### Tareas

1. Crear la cuenta `ventas1`, limitada a conexiones desde `localhost`.
2. Crear la cuenta `almacen1`, limitada a conexiones desde `localhost`.
3. Crear la cuenta `finanzas1`, limitada a conexiones desde `localhost`.
4. Utilizar contraseñas diferentes para cada cuenta.
5. Consultar las cuentas existentes para comprobar que se han creado correctamente.

### Requisitos

- Utilizar `CREATE USER`.
- Especificar el host de cada cuenta.
- No conceder todavía ningún privilegio.
- No utilizar una cuenta administrativa compartida para representar a los tres trabajadores.

### Comprobación

Cada cuenta debe aparecer en el listado de usuarios del servidor.

## 4. Ejercicio 2. Conceder privilegios individuales

Cada departamento necesita acceder a una parte diferente de la información.

El administrador debe configurar los siguientes permisos.

### Personal de ventas

Necesita:

- Consultar los productos.
- Consultar los clientes.
- Consultar los pedidos.
- Insertar nuevos pedidos.
- Modificar pedidos existentes.

### Personal de almacén

Necesita:

- Consultar los productos.
- Modificar exclusivamente la columna `stock` de los productos.

### Personal financiero

Necesita:

- Consultar los pedidos.
- Consultar los pagos.

### Tareas

1. Conceder a `ventas1` los privilegios necesarios sobre las tablas indicadas.
2. Conceder a `almacen1` los permisos necesarios sobre `productos`.
3. Conceder a `finanzas1` los permisos necesarios sobre `pedidos` y `pagos`.
4. No conceder permisos sobre tablas que no necesite cada departamento.
5. Consultar los privilegios de cada cuenta.

### Requisitos

- Utilizar `GRANT`.
- Aplicar los privilegios sobre tablas concretas.
- Utilizar permisos por columna cuando corresponda.
- No utilizar `ALL PRIVILEGES`.
- No utilizar privilegios globales.

### Comprobación

Las cuentas deben disponer de los permisos necesarios para sus funciones, sin recibir permisos adicionales injustificados.

## 5. Ejercicio 3. Modificar privilegios

La dirección de TechShop ha decidido cambiar algunas responsabilidades.

El empleado de ventas seguirá consultando productos y clientes, pero dejará de registrar nuevos pedidos. El empleado de almacén ya no podrá modificar las existencias. El empleado financiero seguirá consultando pedidos y pagos.

### Tareas

1. Retirar a `ventas1` el privilegio `INSERT` sobre `pedidos`.
2. Mantener el resto de sus permisos.
3. Retirar a `almacen1` el privilegio `UPDATE` sobre la columna `stock`.
4. Mantener su permiso de consulta sobre `productos`.
5. Comprobar los privilegios después de los cambios.

### Requisitos

- Utilizar `REVOKE`.
- No eliminar ninguna cuenta.
- No retirar privilegios que deban mantenerse.
- Comprobar que los permisos restantes continúan disponibles.

### Comprobación

La cuenta de ventas debe poder consultar pedidos, pero no insertar nuevos registros.

La cuenta de almacén debe poder consultar productos, pero no modificar su stock.

## 6. Ejercicio 4. Cambiar y bloquear cuentas

Uno de los trabajadores de TechShop va a ausentarse temporalmente y su cuenta debe quedar bloqueada.

Además, la política interna de seguridad exige actualizar la contraseña de otra cuenta.

### Tareas

1. Bloquear temporalmente la cuenta `almacen1`.
2. Comprobar que la configuración de la cuenta refleja el bloqueo.
3. Cambiar la contraseña de `ventas1`.
4. Desbloquear posteriormente `almacen1`.
5. Consultar las cuentas para comprobar su configuración.

### Requisitos

- Utilizar `ALTER USER`.
- Diferenciar el bloqueo de una cuenta de la retirada de sus privilegios.
- No eliminar ni recrear las cuentas.

### Comprobación

Las cuentas deben conservar sus privilegios, pero el estado de bloqueo debe modificarse según lo solicitado.

## 7. Ejercicio 5. Crear roles departamentales

La dirección de TechShop quiere simplificar la administración de permisos.

En lugar de conceder individualmente los mismos privilegios a todos los trabajadores de un departamento, se decide utilizar roles.

Se deben crear los siguientes roles:

- `rol_ventas`
- `rol_almacen`
- `rol_finanzas`

### Tareas

1. Crear los tres roles.
2. Conceder a `rol_ventas` los permisos de consulta sobre productos y clientes.
3. Conceder a `rol_ventas` permisos de consulta, inserción y actualización sobre pedidos.
4. Conceder a `rol_almacen` permiso de consulta sobre productos.
5. Conceder a `rol_almacen` permiso de actualización exclusivamente sobre `stock`.
6. Conceder a `rol_finanzas` permisos de consulta sobre pedidos y pagos.
7. Consultar los privilegios de cada rol.

### Requisitos

- Utilizar `CREATE ROLE`.
- Conceder los privilegios a los roles, no directamente a los usuarios.
- No conceder privilegios globales.
- Mantener la separación de responsabilidades.

### Comprobación

Cada rol debe representar un conjunto de permisos coherente con las funciones de su departamento.

## 8. Ejercicio 6. Asignar roles a los usuarios

Una vez creados los roles, el administrador debe asignarlos a las cuentas correspondientes.

### Tareas

1. Asignar `rol_ventas` a `ventas1`.
2. Asignar `rol_almacen` a `almacen1`.
3. Asignar `rol_finanzas` a `finanzas1`.
4. Configurar cada rol como predeterminado para su cuenta.
5. Consultar los roles concedidos.
6. Consultar los roles activos desde cada sesión.

### Requisitos

- Utilizar `GRANT` para asignar roles.
- Utilizar `SET DEFAULT ROLE` para configurar los roles predeterminados.
- Utilizar `CURRENT_ROLE()` para comprobar los roles activos.
- No asumir que un rol concedido está necesariamente activo en cualquier sesión.

### Comprobación

Al iniciar una nueva sesión con cada cuenta, debe activarse el rol predeterminado correspondiente.

## 9. Ejercicio 7. Incorporar un responsable de departamento

TechShop ha creado un nuevo puesto: responsable de ventas.

Este usuario debe disponer de todos los permisos del departamento comercial y, además, debe poder conceder el rol de ventas a otros trabajadores.

### Tareas

1. Crear la cuenta `jefe_ventas`.
2. Asignarle el rol `rol_ventas`.
3. Concederle el rol utilizando `ADMIN OPTION`.
4. Configurar `rol_ventas` como rol predeterminado.
5. Consultar los privilegios y roles de la cuenta.

### Requisitos

- No conceder privilegios administrativos globales.
- Utilizar `WITH ADMIN OPTION`.
- Diferenciar la administración de roles de la transmisión de privilegios individuales.
- Mantener el principio de mínimo privilegio.

### Comprobación

El responsable debe disponer de los permisos del departamento comercial y de la capacidad de conceder el rol a otras cuentas.

## 10. Ejercicio 8. Retirar un rol

Uno de los empleados de ventas cambia al departamento financiero.

La empresa ha decidido que debe dejar de disponer de los permisos comerciales.

### Tareas

1. Retirar `rol_ventas` de `ventas1`.
2. Crear o utilizar la cuenta correspondiente al nuevo puesto si fuera necesario.
3. Asignar `rol_finanzas` a la cuenta que desempeñará las nuevas funciones.
4. Configurar el rol financiero como predeterminado.
5. Comprobar los roles concedidos y activos.

### Requisitos

- Utilizar `REVOKE` para retirar el rol.
- No eliminar el rol `rol_ventas`.
- No modificar los permisos del rol para afectar a los demás trabajadores.
- Comprobar que la nueva cuenta recibe únicamente los permisos financieros necesarios.

### Comprobación

El cambio de responsabilidades no debe afectar a los demás usuarios que utilizan `rol_ventas`.

## 11. Ejercicio 9. Consultar y auditar privilegios

El responsable de seguridad de TechShop debe revisar los permisos del servidor.

Se necesita identificar qué privilegios tienen las cuentas y qué accesos están asociados a los roles.

### Tareas

1. Consultar los privilegios de `ventas1`.
2. Consultar los privilegios de `almacen1`.
3. Consultar los privilegios de `finanzas1`.
4. Consultar los privilegios de `rol_ventas`.
5. Consultar los roles aplicables a la cuenta actual.
6. Consultar los roles activos.
7. Consultar los privilegios concedidos sobre la tabla `pagos`.
8. Consultar los privilegios concedidos sobre la base de datos `techshop`.
9. Identificar las cuentas que tienen privilegios globales.
10. Comprobar si existen cuentas con `GRANT OPTION` o roles con `ADMIN OPTION`.

### Requisitos

- Utilizar `SHOW GRANTS`.
- Utilizar `CURRENT_ROLE()`.
- Consultar las vistas de `INFORMATION_SCHEMA` correspondientes.
- No modificar los permisos durante la auditoría.

### Comprobación

El resultado debe permitir explicar qué cuentas pueden consultar cada tabla y qué permisos reciben mediante roles.

## 12. Ejercicio 10. Detectar una configuración insegura

Durante una revisión de seguridad se detecta la siguiente configuración:

```sql
CREATE USER 'app_web'@'%'
IDENTIFIED BY '123456';

GRANT ALL PRIVILEGES
ON *.*
TO 'app_web'@'%'
WITH GRANT OPTION;
```

El responsable de seguridad considera que esta configuración es excesiva para una aplicación web.

### Tareas

1. Identificar todos los problemas de seguridad de la configuración.
2. Explicar por qué el uso de `%` puede resultar inadecuado.
3. Explicar por qué la contraseña es insegura.
4. Explicar el alcance de `ALL PRIVILEGES` sobre `*.*`.
5. Explicar el riesgo de conceder `GRANT OPTION`.
6. Proponer una configuración alternativa para una aplicación que consulta productos y clientes, y registra pedidos.
7. Escribir las instrucciones SQL necesarias para sustituir la configuración insegura.
8. Comprobar los privilegios finales de la cuenta.

### Requisitos

- Aplicar el principio de mínimo privilegio.
- Utilizar una cuenta con un origen de conexión restringido.
- No conceder permisos administrativos innecesarios.
- Justificar las decisiones de seguridad.

### Comprobación

La nueva configuración debe permitir que la aplicación realice sus operaciones habituales sin disponer de privilegios globales ni capacidad para administrar otras cuentas.

## 13. Ejercicio 11. Auditoría de una tabla sensible

La tabla `pagos` contiene información financiera y debe tener un acceso especialmente restringido.

El responsable de seguridad necesita identificar todas las cuentas y roles que pueden acceder a ella.

### Tareas

1. Consultar los privilegios concedidos directamente sobre `pagos`.
2. Identificar los permisos concedidos sobre toda la base de datos `techshop`.
3. Identificar los privilegios globales que podrían proporcionar acceso a la tabla.
4. Revisar los roles que tienen permisos sobre `pagos`.
5. Revisar qué cuentas tienen concedidos esos roles.
6. Identificar los accesos que no estén justificados por las responsabilidades de los usuarios.
7. Proponer las modificaciones necesarias.
8. Documentar la configuración final.

### Requisitos

- Diferenciar los permisos concedidos sobre tablas, bases de datos y servidor.
- Tener en cuenta los privilegios heredados mediante roles.
- No considerar que la ausencia de una concesión directa implica ausencia de acceso.
- Utilizar consultas de auditoría antes de modificar la configuración.

### Comprobación

Debe existir una explicación clara de qué cuentas pueden acceder a la información financiera y por qué.

## 14. Ejercicio 12. Diseñar una política de seguridad completa

TechShop quiere establecer una política de seguridad para un nuevo entorno de producción.

La organización cuenta con los siguientes perfiles:

| Perfil | Necesidades |
|---|---|
| Aplicación web | Consultar productos y clientes, registrar pedidos y consultar pedidos. |
| Almacén | Consultar productos y modificar existencias. |
| Ventas | Consultar productos, clientes y pedidos, además de registrar y modificar pedidos. |
| Finanzas | Consultar pedidos y pagos. |
| Administrador de base de datos | Gestionar estructura, cuentas, roles y privilegios. |

### Tareas

Diseñar una configuración completa que incluya:

1. Las cuentas necesarias.
2. Los roles necesarios.
3. Los privilegios de cada rol.
4. La asignación de roles a las cuentas.
5. La configuración de roles predeterminados.
6. La restricción de los orígenes de conexión.
7. La política de contraseñas y credenciales.
8. Las comprobaciones de privilegios.
9. El procedimiento para retirar accesos cuando un trabajador cambia de departamento.
10. El procedimiento para bloquear o eliminar cuentas que dejan de utilizarse.

### Requisitos

- Utilizar roles siempre que permitan simplificar la administración.
- Separar las cuentas administrativas de las cuentas de aplicación.
- Aplicar el principio de mínimo privilegio.
- Evitar privilegios globales innecesarios.
- No utilizar `ALL PRIVILEGES` de forma indiscriminada.
- Documentar las decisiones de diseño.

### Comprobación

La configuración debe ser coherente, reproducible y justificable desde el punto de vista de la seguridad.

## 15. Ejercicio 13. Escenario de revisión y corrección

Una auditoría interna ha detectado los siguientes problemas:

- La aplicación web utiliza una cuenta con privilegios globales.
- Dos trabajadores comparten la misma cuenta.
- El usuario de almacén puede modificar todas las columnas de productos.
- El responsable de ventas puede conceder privilegios a otras cuentas.
- Existe una cuenta de un antiguo trabajador que continúa habilitada.
- El rol financiero tiene permisos sobre la tabla de clientes que no necesita.

### Tareas

1. Analizar cada problema.
2. Clasificar los problemas según su impacto.
3. Proponer una solución para cada uno.
4. Escribir las sentencias SQL necesarias para corregir la configuración.
5. Comprobar que las modificaciones no eliminan permisos necesarios para otros usuarios.
6. Preparar una consulta de auditoría que permita verificar la nueva configuración.

### Requisitos

- No resolver todos los problemas mediante la eliminación indiscriminada de cuentas.
- Diferenciar entre retirar privilegios, retirar roles, bloquear cuentas y eliminar cuentas.
- Revisar los privilegios heredados mediante roles.
- Mantener la continuidad de las operaciones de la empresa.

### Comprobación

La configuración final debe eliminar los accesos injustificados sin impedir que cada departamento realice sus tareas.

## 16. Entrega de los ejercicios

La entrega debe incluir:

1. Un archivo SQL con las instrucciones de creación de cuentas y roles.
2. Un archivo SQL con las concesiones y retiradas de privilegios.
3. Un archivo SQL con las consultas de auditoría.
4. Una breve documentación que explique la finalidad de cada cuenta y rol.
5. Una justificación de las decisiones de seguridad adoptadas.

Los scripts deben estar organizados por bloques y utilizar comentarios para identificar las operaciones.

No deben incluirse contraseñas reales ni credenciales utilizadas en otros sistemas.

## 17. Resumen de competencias

Al finalizar estos ejercicios, el estudiante debe ser capaz de:

- Crear y modificar cuentas de MySQL.
- Bloquear y desbloquear usuarios.
- Conceder privilegios sobre diferentes ámbitos.
- Retirar permisos mediante `REVOKE`.
- Crear y administrar roles.
- Asignar roles y configurar su activación predeterminada.
- Consultar los privilegios mediante `SHOW GRANTS`.
- Utilizar `INFORMATION_SCHEMA` para auditar permisos.
- Detectar configuraciones inseguras.
- Diseñar una política básica de seguridad basada en el mínimo privilegio.

La administración de usuarios y privilegios es una responsabilidad esencial en cualquier sistema de bases de datos. Una configuración correcta permite proteger la información, limitar el impacto de los errores y garantizar que cada usuario accede únicamente a los recursos necesarios para realizar su trabajo.

