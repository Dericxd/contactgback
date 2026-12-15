# ContactBack - Contexto del proyecto

## Resumen

`contactgback` es un backend REST en Node.js para gestionar el directorio interno de empleados, departamentos, sedes y líneas corporativas. También administra autenticación JWT y permisos granulares por módulo, rol y usuario.

- Runtime: Node.js con CommonJS (`require` / `module.exports`)
- Framework: Express 5
- Base de datos: MariaDB/MySQL mediante `mysql2/promise`
- Seguridad: Helmet, CORS configurable, rate limit de login y bcrypt
- Frontend esperado: Angular, según las rutas guardadas en la migración de permisos
- Punto de entrada activo: `app.js`
- Puerto local predeterminado: `3000`

## Archivos principales

- `app.js`: creación del servidor Express y endpoints HTTP principales.
- `access.js`: pool MySQL, autenticación JWT, caché de permisos, jerarquía de roles y reglas de autorización.
- `permissions.routes.js`: endpoints para consultar permisos efectivos, menú dinámico y administrar permisos directos.
- `config.js`: carga `.env`, valida configuración crítica y crea el objeto compartido de configuración.
- `.env.example`: variables locales requeridas.
- `migrations/2026_10_30_menu_modules_user_permissions.sql`: migración idempotente/no destructiva para módulos, menú y permisos.
- `app_old.js` y scripts `*_endpoints.js`, `reconstruct.js`, `fix_joins.js`, `update_queries.js`: artefactos históricos/de mantenimiento; no forman parte de la ejecución normal.

No ejecutar scripts utilitarios contra producción ni modificar datos sin respaldos. Varias rutas de mantenimiento están escritas para una base específica y pueden contener credenciales obsoletas.

## Ejecutar localmente

1. Instalar dependencias: `npm install`
2. Crear `.env` a partir de `.env.example`.
3. Configurar MariaDB/MySQL y una base compatible, por ejemplo `newcontacts`.
4. Ejecutar la migración de permisos cuando corresponda.
5. Iniciar el servidor: `node app.js`

Variables:

- `PORT`: puerto HTTP; predeterminado `3000`.
- `CORS_ORIGIN`: orígenes separados por comas; predeterminado `http://localhost:4200`.
- `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`: conexión MySQL/MariaDB.
- `JWT_SECRET`: obligatorio y de al menos 32 caracteres.
- `JWT_EXPIRES_IN`: duración del JWT; predeterminado `8h`.

`config.js` falla al iniciar si faltan `DB_HOST`, `DB_USER`, `DB_NAME` o `JWT_SECRET`.

## Modelo de datos implicado

El código espera al menos estas entidades y relaciones:

- `users`: empleados/cuentas con documento, usuario, contraseña, estado y soft delete.
- `roles`: roles del sistema; los slugs conocidos incluyen `admin`, `supervisor`, `operator` y `viewer`.
- `user_roles`: relación usuario-rol.
- `departments`: departamentos asociados a una sede.
- `places`: sedes/lugares.
- `user_departments`: asignación actual de usuario, departamento y cargo.
- `phone_numbers`: teléfono local asociado a `user_departments`.
- `company_lines`: líneas corporativas, operador y estado.
- `user_assigned_lines`: asignación activa o histórica de una línea a un usuario.
- `modules`, `permissions`, `role_permissions`: catálogo de módulos/permisos.
- `user_permissions`: excepciones directas con efecto `grant` o `revoke`.

Convenciones importantes:

- Los registros eliminados usan `deleted_at`; no deben aparecer en consultas normales.
- Algunos registros activos usan `status = 1`.
- Los empleados usan soft delete: se marca `deleted_at` y `status = 0`, y se liberan sus líneas.
- Las líneas corporativas usan estados como `disponible`/`asignado` y `activa`.

## Arquitectura de autorización

El flujo es:

1. `POST /api/auth/login` valida credenciales bcrypt y firma un JWT.
2. `authenticate` verifica el JWT y recarga el usuario desde la base de datos.
3. `req.access` contiene usuario, rol principal, permisos efectivos y condición de administrador.
4. `requirePermission(...slugs)` exige al menos uno de los permisos indicados.
5. `requireAdmin` exige que el rol cargado desde la BD tenga slug `admin`.

Permisos efectivos:

- El rol `admin` obtiene todos los permisos activos.
- Los permisos con `admin_only = 1` son exclusivos de `admin`.
- Las excepciones directas pueden ser `grant` o `revoke`.
- Una revocación anula el permiso heredado del rol.
- Un grant directo concede permisos distintos de los que habilita el rol.
- Los permisos y módulos deben estar activos y sin soft delete.
- `accessCache` conserva el contexto 30 segundos; modificar roles/permisos debe llamar a `invalidate(userId)`.

Jerarquía de gestión:

- `admin` puede gestionar todos los usuarios.
- Un usuario no administrador no puede gestionar objetivos con un rol superior.
- Solo `admin` puede asignar el rol `admin`.
- No puede asignar un rol superior al propio.
- El endpoint administrativo impide que un usuario cambie sus propios permisos directos.

## Endpoints

### Autenticación

- `POST /api/auth/login`: inicio de sesión y emisión de JWT.

### Agenda y empleados

- `GET /contacts/staff`
- `GET /contacts/staff/search/:query`
- `POST /contacts/create-full`
- `PUT /contacts/update-full/:id`
- `DELETE /contacts/delete/:id` (también acepta `/contacts/staff/:id` y `/contacts/:id`)
- `POST /contacts/restore/:id`

Las operaciones de empleados requieren permisos como `agenda.view`, `employees.create`, `employees.update`, `employees.delete`, `employees.restore` y `employees.assign-role`.

### Departamentos y sedes

- `GET /departments`: público, usado por el frontend.
- `GET /contacts/departments`: protegido y con paginación.
- `POST /contacts/departments`
- `PUT /contacts/departments/:id`
- `GET /places`: público.
- `GET /contacts/places/:name`: personal por sede/lugar.

### Líneas corporativas

- `GET /contacts/company-lines/available`
- `GET /company-lines`
- `POST /company-lines/create-line`
- `PUT /company-lines/:id`

### Permisos

- `GET /api/me/permissions`: permisos efectivos y menú dinámico del usuario.
- `GET /api/admin/users`: búsqueda de usuarios activos.
- `GET /api/admin/users/:id/permissions`: matriz de permisos.
- `PUT /api/admin/users/:id/permissions`: concede, revoca o restablece permisos directos.

Todos los endpoints protegidos esperan `Authorization: Bearer <jwt>`, salvo los endpoints públicos explícitamente definidos.

## Reglas al modificar el código

- Mantener CommonJS y el estilo de callbacks/async actualmente usado.
- Centralizar configuración en `config.js`; no introducir credenciales en el código.
- Usar consultas parametrizadas con `?`; no interpolar valores del cliente en SQL.
- Mantener soft delete con `deleted_at` y estado `status`.
- Usar transacciones cuando una operación actualiza varias tablas.
- Liberar siempre la conexión obtenida de `pool.getConnection()` en `finally`.
- Invalidar la caché después de cambiar roles, permisos o datos que afecten acceso.
- Aplicar `authenticate` y `requirePermission` en endpoints de administración.
- Verificar jerarquía con `getTargetUser` y `canManageTarget` antes de modificar/eliminar objetivos.
- Preservar los slugs existentes; la interfaz Angular y la base dependen de ellos.
- Usar el nombre real del permiso como `slug`, no el texto visible.

## Convenciones SQL

- Las consultas usan placeholders de `mysql2/promise`.
- Los JOIN de teléfonos se realizan desde `phone_numbers.user_department_id`, no directamente desde `users.id`.
- Las líneas activas usan `user_assigned_lines.return_date IS NULL`.
- Las consultas de catálogo deben filtrar `status = 1` y `deleted_at IS NULL` cuando corresponde.
- Para cambios masivos o relaciones sensibles, usar una transacción y confirmar solo después de todas las operaciones.

## Pruebas y validación

El proyecto no tiene suite de pruebas configurada: `npm test` falla deliberadamente con el mensaje predeterminado.

Antes de entregar cambios:

1. Revisar que el servidor arranca con variables válidas.
2. Verificar al menos login, usuario sin permisos y usuario admin.
3. Probar los endpoints modificados con datos de prueba.
4. Validar consultas por soft delete y estados activos.
5. Revisar SQL de migración con una copia/restaurable de la base.
6. Rotar cualquier secreto que haya estado incluido en código o archivos versionados.

No hay comandos de lint, build ni test automatizados configurados actualmente.

## Estado conocido y precauciones

- `app.js` es la implementación activa, no `app_old.js`.
- `package.json` declara `index.js` como `main`, pero el repositorio no contiene ese archivo; la ejecución real es `node app.js`.
- Existen scripts antiguos o generadores que pueden sobrescribir `app.js`.
- La configuración de la BD no debe asumir que la contraseña local esté disponible en el entorno.
- Se detectaron credenciales locales codificadas en scripts legacy. Tratar esas credenciales como comprometidas y no usarlas en nuevas consultas o documentación.
