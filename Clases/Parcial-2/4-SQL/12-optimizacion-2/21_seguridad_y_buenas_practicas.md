# Seguridad y buenas prácticas en la administración de MySQL

## 1. Introducción

La seguridad de una base de datos no depende únicamente de las restricciones definidas en sus tablas ni de la correcta utilización de las instrucciones SQL. También depende de cómo se administran las cuentas, cómo se conceden los privilegios, desde dónde se permiten las conexiones y cómo se protegen las credenciales.

En una organización como TechShop, la base de datos contiene información de diferente naturaleza:

- Datos personales de clientes.
- Información comercial y precios de productos.
- Pedidos y operaciones de venta.
- Información de pagos.
- Datos de empleados.
- Información interna de la empresa.

No todas estas informaciones deben estar disponibles para cualquier usuario o aplicación. Además, una cuenta comprometida no debería permitir acceder automáticamente a toda la información del servidor.

La administración segura de MySQL debe aplicar una serie de principios que permitan limitar los accesos, reducir los riesgos y mantener una configuración controlada.

En esta ficha estudiaremos las principales buenas prácticas relacionadas con la gestión de usuarios, privilegios, roles, contraseñas y conexiones.

## 2. Aplicar el principio de mínimo privilegio

El principio de mínimo privilegio establece que cada cuenta debe disponer únicamente de los permisos necesarios para realizar las tareas que tiene asignadas.

Este criterio debe aplicarse tanto a los usuarios humanos como a las aplicaciones y servicios que se conectan al servidor.

Supongamos que la aplicación web de TechShop necesita:

- Consultar productos.
- Consultar clientes.
- Registrar pedidos.
- Consultar los pedidos registrados.

No necesita necesariamente:

- Eliminar tablas.
- Crear bases de datos.
- Modificar la estructura de las tablas.
- Administrar usuarios.
- Conceder privilegios a otras cuentas.
- Consultar las bases de datos de otras aplicaciones.

Por tanto, una configuración como la siguiente sería excesiva:

```sql
GRANT ALL PRIVILEGES
ON *.*
TO 'app_techshop'@'localhost';
```

La cuenta recibiría un conjunto de privilegios globales mucho más amplio del que necesita una aplicación comercial.

Una configuración más restrictiva sería:

```sql
GRANT
    SELECT
ON techshop.productos
TO 'app_techshop'@'localhost';

GRANT
    SELECT
ON techshop.clientes
TO 'app_techshop'@'localhost';

GRANT
    SELECT,
    INSERT,
    UPDATE
ON techshop.pedidos
TO 'app_techshop'@'localhost';
```

De esta manera, los permisos se ajustan a las operaciones previstas.

El principio de mínimo privilegio no consiste simplemente en conceder pocos permisos. Consiste en conceder exactamente los permisos que necesita cada cuenta.

## 3. Separar las cuentas administrativas de las cuentas de aplicación

Una de las decisiones más importantes consiste en evitar que las aplicaciones utilicen cuentas administrativas.

En una instalación de MySQL pueden existir diferentes tipos de cuentas:

### 3.1. Cuentas administrativas

Se utilizan para realizar tareas como:

- Crear y eliminar bases de datos.
- Crear y modificar tablas.
- Administrar usuarios y roles.
- Configurar privilegios.
- Realizar tareas de mantenimiento.
- Gestionar determinados aspectos del servidor.

Estas cuentas deben utilizarse únicamente para tareas administrativas.

### 3.2. Cuentas de aplicación

Son utilizadas por programas y servicios que necesitan acceder a la base de datos.

Por ejemplo:

```sql
CREATE USER 'app_techshop'@'localhost'
IDENTIFIED BY 'Aplicacion2026_Segura';
```

La aplicación debería utilizar esta cuenta con privilegios limitados a las operaciones que necesita.

### 3.3. Cuentas personales

En una organización también puede ser conveniente que cada trabajador disponga de una cuenta individual.

Esto facilita:

- Identificar las conexiones de cada persona.
- Retirar los permisos cuando cambia de responsabilidad.
- Suspender el acceso de un trabajador.
- Investigar incidencias.
- Evitar el uso compartido de credenciales.

No es recomendable que todo un departamento utilice una única cuenta compartida si se necesita identificar individualmente las operaciones realizadas.

## 4. Evitar el uso de cuentas administrativas para aplicaciones

Una aplicación no debería conectarse utilizando la cuenta administrativa principal de MySQL.

Por ejemplo, utilizar una cuenta con privilegios completos para ejecutar consultas de una tienda online introduce riesgos innecesarios.

Si la aplicación contiene una vulnerabilidad, un atacante podría aprovechar las credenciales disponibles para realizar operaciones mucho más peligrosas que las necesarias para gestionar pedidos.

Es preferible separar las cuentas:

| Cuenta | Finalidad |
|---|---|
| `admin_bd` | Administración de MySQL. |
| `app_techshop` | Operaciones de la aplicación web. |
| `usuario_ventas` | Acceso del departamento comercial. |
| `usuario_almacen` | Gestión de existencias. |
| `usuario_finanzas` | Consulta de información financiera. |

Cada cuenta debe disponer de los privilegios adecuados a su función.

## 5. Restringir los orígenes de conexión

Las cuentas de MySQL se identifican mediante el nombre de usuario y el host desde el que pueden conectarse.

Por ejemplo:

```sql
CREATE USER 'app_techshop'@'localhost'
IDENTIFIED BY 'Aplicacion2026_Segura';
```

Esta cuenta está limitada a conexiones locales.

En cambio:

```sql
CREATE USER 'app_techshop'@'%'
IDENTIFIED BY 'Aplicacion2026_Segura';
```

permite conexiones desde cualquier host que pueda alcanzar el servidor y esté permitido por su configuración.

El uso de `%` puede resultar cómodo durante determinadas pruebas, pero aumenta los posibles orígenes de conexión.

Siempre que sea posible, debemos limitar el host a las direcciones o redes que realmente necesitan conectarse.

Por ejemplo:

```sql
CREATE USER 'app_techshop'@'192.168.1.25'
IDENTIFIED BY 'Aplicacion2026_Segura';
```

Esta cuenta está asociada a una dirección concreta.

La restricción por host debe complementarse con otras medidas:

- Configuración adecuada del cortafuegos.
- Limitación de los puertos accesibles.
- Configuración correcta de la red.
- Uso de conexiones cifradas.
- Protección de los servidores desde los que se conecta la aplicación.

El control de host de MySQL no sustituye a la seguridad de red.

## 6. Utilizar contraseñas robustas

Las contraseñas son una parte fundamental del proceso de autenticación.

Una contraseña débil puede permitir que una persona no autorizada obtenga acceso a una cuenta legítima.

Debemos evitar contraseñas:

- Demasiado cortas.
- Basadas únicamente en nombres.
- Formadas por secuencias numéricas sencillas.
- Reutilizadas entre diferentes aplicaciones.
- Compartidas entre varios usuarios.
- Incluidas en documentación pública.

MySQL permite establecer políticas de contraseñas mediante sus mecanismos de validación, como el componente `validate_password` cuando está instalado y configurado.

También debemos tener en cuenta que una contraseña robusta no compensa una cuenta con privilegios excesivos.

La seguridad requiere combinar una autenticación adecuada con una autorización correctamente configurada.

## 7. Proteger las credenciales de las aplicaciones

Las aplicaciones necesitan disponer de credenciales para conectarse a MySQL.

Sin embargo, esas credenciales no deberían incorporarse directamente al código fuente.

Por ejemplo, no es recomendable escribir una contraseña real dentro de una aplicación:

```python
DB_USER = "app_techshop"
DB_PASSWORD = "Aplicacion2026_Segura"
```

Si el código se publica en un repositorio o se comparte con terceros, las credenciales podrían quedar expuestas.

Es preferible utilizar mecanismos externos de configuración y gestión de secretos.

Entre las alternativas habituales se encuentran:

- Variables de entorno protegidas.
- Archivos de configuración excluidos del control de versiones.
- Sistemas de gestión de secretos.
- Servicios de almacenamiento seguro de credenciales.

En entornos profesionales, las credenciales deben gestionarse de forma centralizada siempre que la infraestructura lo permita.

### 7.1. No almacenar credenciales en Git

Un repositorio de código no debe contener contraseñas reales, claves privadas ni otros secretos.

Podemos utilizar un archivo de configuración de ejemplo:

```text
.env.example
```

con valores ficticios:

```text
DB_HOST=localhost
DB_PORT=3306
DB_USER=app_techshop
DB_PASSWORD=CAMBIAR_ESTA_CREDENCIAL
DB_NAME=techshop
```

El archivo real con las credenciales debe mantenerse fuera del repositorio y protegerse adecuadamente.

Añadir un archivo a `.gitignore` evita que se incorpore en futuras operaciones normales de Git, pero no elimina automáticamente un secreto que ya se haya publicado en el historial del repositorio.

Si una credencial se expone, debe considerarse comprometida y sustituirse.

## 8. Utilizar conexiones cifradas

Cuando una aplicación se conecta a MySQL a través de una red, las comunicaciones pueden contener:

- Credenciales de autenticación.
- Consultas SQL.
- Resultados de consultas.
- Información personal.
- Datos comerciales y financieros.

Si la conexión no está protegida, esa información podría quedar expuesta durante su transmisión.

MySQL admite conexiones cifradas mediante TLS.

En entornos donde los datos circulan por redes no confiables, debemos configurar y utilizar conexiones cifradas, verificando correctamente los certificados cuando corresponda.

Podemos consultar información relacionada con la configuración TLS del servidor mediante:

```sql
SHOW VARIABLES LIKE 'require_secure_transport';
```

Esta variable permite comprobar si el servidor exige que las conexiones de transporte sean seguras.

También podemos consultar información sobre las variables SSL:

```sql
SHOW VARIABLES LIKE 'ssl%';
```

El resultado depende de la configuración concreta del servidor.

La utilización de TLS debe planificarse teniendo en cuenta los certificados, los clientes y los conectores que utilizan las aplicaciones.

## 9. Bloquear las cuentas que ya no deben conectarse

Cuando una cuenta deja de necesitar acceso temporalmente, podemos bloquearla sin eliminarla.

Por ejemplo:

```sql
ALTER USER 'usuario_ventas'@'localhost'
ACCOUNT LOCK;
```

Para volver a permitir conexiones:

```sql
ALTER USER 'usuario_ventas'@'localhost'
ACCOUNT UNLOCK;
```

Esta operación resulta útil cuando:

- Un trabajador deja temporalmente de utilizar el sistema.
- Se investiga una incidencia de seguridad.
- Una aplicación está en mantenimiento.
- Se necesita suspender una cuenta sin eliminar su configuración.

El bloqueo de una cuenta afecta a la autenticación, pero no sustituye a la retirada de privilegios.

Si la cuenta deja de necesitar determinados permisos, debemos revisar también sus concesiones y roles.

## 10. Revisar periódicamente las cuentas y los privilegios

La configuración de seguridad no debería permanecer sin revisión durante años.

Con el tiempo pueden acumularse cuentas antiguas, permisos innecesarios y roles que ya no representan las responsabilidades actuales.

Una revisión periódica debería comprobar:

- Qué cuentas existen.
- Qué cuentas se utilizan realmente.
- Desde qué hosts pueden conectarse.
- Qué privilegios globales tienen.
- A qué bases de datos pueden acceder.
- Qué tablas pueden consultar o modificar.
- Qué roles tienen concedidos.
- Qué roles se activan automáticamente.
- Qué cuentas pueden transmitir privilegios.
- Qué cuentas deben bloquearse o eliminarse.

Podemos utilizar:

```sql
SELECT
    User,
    Host
FROM mysql.user
ORDER BY
    User,
    Host;
```

Para consultar los privilegios de una cuenta:

```sql
SHOW GRANTS FOR 'app_techshop'@'localhost';
```

Para consultar los roles activos de una sesión:

```sql
SELECT CURRENT_ROLE();
```

Estas comprobaciones deben realizarse con una cuenta que disponga de los permisos de administración y visibilidad necesarios.

## 11. Evitar privilegios administrativos innecesarios

Algunos privilegios tienen un impacto especialmente elevado.

Entre ellos encontramos:

- `CREATE USER`: permite gestionar cuentas.
- `DROP`: permite eliminar determinados objetos.
- `ALTER`: permite modificar estructuras.
- `GRANT OPTION`: permite transmitir privilegios.
- `SYSTEM_USER`: proporciona capacidades administrativas relacionadas con cuentas de sistema.
- `FILE`: permite determinadas operaciones de lectura y escritura de archivos en el servidor.
- `PROCESS`: permite consultar información sobre procesos del servidor.

No debemos conceder estos privilegios a cuentas de aplicación sin una necesidad justificada.

Por ejemplo, una aplicación web que registra pedidos no necesita normalmente crear usuarios ni administrar las conexiones del servidor.

La separación entre las tareas de aplicación y las tareas administrativas reduce el impacto de errores y accesos no autorizados.

## 12. Cuidado con las operaciones de administración remota

Permitir conexiones remotas a MySQL puede ser necesario cuando la aplicación y el servidor de bases de datos están en máquinas diferentes.

Sin embargo, no significa que debamos exponer el servidor indiscriminadamente a Internet.

Una arquitectura más segura suele utilizar:

- Redes privadas entre la aplicación y MySQL.
- Reglas de cortafuegos restrictivas.
- Cuentas con hosts limitados.
- Conexiones cifradas.
- Credenciales protegidas.
- Acceso administrativo separado del tráfico de aplicación.

En entornos cloud, estos controles se complementan con grupos de seguridad, redes virtuales, listas de control de acceso y mecanismos equivalentes del proveedor.

## 13. Seguridad de los datos y seguridad de los permisos

Es importante comprender que los privilegios de MySQL controlan las operaciones permitidas, pero no resuelven todos los problemas de seguridad de una aplicación.

Por ejemplo, conceder a una cuenta únicamente `SELECT` no evita que una aplicación construya incorrectamente una consulta SQL mediante concatenación de cadenas.

Tampoco impide que una aplicación muestre a un usuario final información que no debería visualizar si la consulta se ejecuta con una cuenta que sí tiene permiso para acceder a ella.

Por tanto, debemos distinguir diferentes capas:

| Capa | Responsabilidad |
|---|---|
| Autenticación | Identificar al usuario que se conecta. |
| Autorización en MySQL | Controlar las operaciones SQL permitidas. |
| Autorización de la aplicación | Controlar qué información y funciones puede utilizar cada usuario final. |
| Seguridad de red | Controlar desde dónde se puede acceder al servidor. |
| Seguridad del transporte | Proteger la información durante la comunicación. |
| Gestión de secretos | Proteger contraseñas y credenciales. |

Una configuración segura requiere que todas estas capas funcionen correctamente.

## 14. Ejemplo de configuración segura para TechShop

Vamos a definir una configuración básica para una aplicación web y dos departamentos.

Primero creamos las cuentas:

```sql
CREATE USER 'app_techshop'@'localhost'
IDENTIFIED BY 'Aplicacion2026_Segura';

CREATE USER 'usuario_almacen'@'localhost'
IDENTIFIED BY 'Almacen2026_Segura';

CREATE USER 'usuario_finanzas'@'localhost'
IDENTIFIED BY 'Finanzas2026_Segura';
```

A continuación, creamos los roles:

```sql
CREATE ROLE
    'rol_app',
    'rol_almacen',
    'rol_finanzas';
```

Concedemos a la aplicación los permisos necesarios:

```sql
GRANT
    SELECT
ON techshop.productos
TO 'rol_app';

GRANT
    SELECT
ON techshop.clientes
TO 'rol_app';

GRANT
    SELECT,
    INSERT,
    UPDATE
ON techshop.pedidos
TO 'rol_app';
```

Configuramos los permisos del almacén:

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

Configuramos los permisos financieros:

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

Asignamos los roles:

```sql
GRANT
    'rol_app'
TO
    'app_techshop'@'localhost';

GRANT
    'rol_almacen'
TO
    'usuario_almacen'@'localhost';

GRANT
    'rol_finanzas'
TO
    'usuario_finanzas'@'localhost';
```

Configuramos los roles predeterminados:

```sql
SET DEFAULT ROLE
    'rol_app'
TO
    'app_techshop'@'localhost';

SET DEFAULT ROLE
    'rol_almacen'
TO
    'usuario_almacen'@'localhost';

SET DEFAULT ROLE
    'rol_finanzas'
TO
    'usuario_finanzas'@'localhost';
```

Finalmente, podemos comprobar las concesiones:

```sql
SHOW GRANTS FOR 'app_techshop'@'localhost';

SHOW GRANTS FOR 'usuario_almacen'@'localhost';

SHOW GRANTS FOR 'usuario_finanzas'@'localhost';
```

Este ejemplo utiliza roles para organizar los permisos y evita que las cuentas reciban privilegios administrativos que no necesitan.

Las contraseñas son ilustrativas y deben sustituirse por credenciales reales gestionadas de forma segura.

## 15. Lista de comprobación de seguridad

Antes de considerar terminada la configuración de una base de datos, podemos utilizar la siguiente lista:

- [ ] Cada aplicación utiliza una cuenta propia.
- [ ] Las cuentas de aplicación no utilizan usuarios administrativos.
- [ ] Los privilegios siguen el principio de mínimo privilegio.
- [ ] Los hosts de conexión están restringidos.
- [ ] Las contraseñas son robustas y están protegidas.
- [ ] Las credenciales no están publicadas en repositorios.
- [ ] Las conexiones remotas utilizan mecanismos de protección adecuados.
- [ ] Los roles están definidos según las responsabilidades.
- [ ] Los roles predeterminados están configurados explícitamente.
- [ ] No se conceden `GRANT OPTION` ni `ADMIN OPTION` sin justificación.
- [ ] Las cuentas antiguas se revisan periódicamente.
- [ ] Los permisos de las tablas sensibles están controlados.
- [ ] Las cuentas que no deben conectarse están bloqueadas o eliminadas.
- [ ] Los cambios de seguridad quedan documentados.

## 16. Buenas prácticas generales

Una administración segura de MySQL debe aplicar de forma continuada los siguientes criterios:

1. Utilizar el principio de mínimo privilegio.
2. Separar las cuentas administrativas de las cuentas de aplicación.
3. Restringir los orígenes de conexión.
4. Proteger las credenciales.
5. Utilizar conexiones cifradas cuando corresponda.
6. Organizar los permisos mediante roles.
7. Revisar periódicamente las concesiones.
8. Bloquear o eliminar las cuentas innecesarias.
9. Evitar privilegios administrativos en aplicaciones.
10. Documentar la configuración de seguridad.

## 17. Resumen

La seguridad de MySQL requiere mucho más que crear usuarios y conceder permisos.

Una configuración adecuada debe controlar quién puede conectarse, desde dónde puede hacerlo y qué operaciones tiene autorizadas.

Las prácticas fundamentales son:

- Aplicar el principio de mínimo privilegio.
- Separar cuentas administrativas, personales y de aplicación.
- Restringir los hosts de conexión.
- Proteger las contraseñas y credenciales.
- Utilizar conexiones cifradas.
- Organizar los privilegios mediante roles.
- Revisar periódicamente los accesos.
- Evitar permisos administrativos innecesarios.

El objetivo no es únicamente conseguir que los usuarios puedan trabajar con la base de datos, sino garantizar que cada uno pueda realizar exclusivamente las operaciones que necesita.

