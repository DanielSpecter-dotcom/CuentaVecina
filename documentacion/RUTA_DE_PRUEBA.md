# Ruta de prueba en vivo — CuentaVecina

Todo se hace **desde la app**, sin entrar a Supabase. Duración aproximada: 10 minutos.

## 0. Antes de la demo (opcional: empezar desde cero)

Si quieren mostrar la creación del administrador del sistema, dejen la base en blanco con
`supabase/scripts/reiniciar_demo.sql` (Supabase → SQL Editor → pegar → Run). **Borra todos los datos.**
Al abrir la app aparecerá **"Primera vez aquí → Configurar CuentaVecina"**.

Si no quieren borrar nada, empiecen en el paso 2 con el administrador actual y muestren la creación de
administradores en **Administradores → + Nuevo administrador**.

> El plan gratuito de Supabase pausa el proyecto tras 7 días sin uso: abran la app el día anterior.

## 1. Configuración inicial (sin sesión)

| Pantalla | Acción | Resultado esperado |
|---|---|---|
| Inicio de sesión | **Configurar CuentaVecina** | Formulario "Configuración inicial" |
| Configuración inicial | Nombre, usuario `admin`, contraseña (2 veces) → **Crear administrador y entrar** | Entra directo a *Tiendas* como administrador del sistema. La pantalla de instalación ya no vuelve a aparecer. |

## 2. Administrador del sistema

| Pantalla | Acción | Resultado esperado |
|---|---|---|
| Tiendas | **+ Alta de tienda** (RUC de 11 dígitos, hora de corte) | La tienda aparece *Activa*; "Primeros pasos" marca el paso 2 |
| Tiendas | En la fila: **+ crear administrador** (usuario, nombre, contraseña) | Mensaje "Usuario creado"; no se envía ningún correo |
| Administradores *(opcional)* | **+ Nuevo administrador** | Otro administrador del sistema |
| Solicitudes *(opcional)* | En otra pestaña, sin sesión: **Registra tu negocio** → luego **Aprobar** | Crea tienda + administrador en un paso |
| — | **Cerrar sesión** | — |

## 3. Administrador del negocio (entrar con el usuario creado en el paso 2)

| Pantalla | Acción | Resultado esperado |
|---|---|---|
| Inicio | Ver "Primeros pasos" (0 de 5) | Guía con enlaces a cada paso |
| Productos | **+ Nuevo**: precio contado 900, crédito 1000, *Fin de mes o cuotas* | Producto activo |
| Clientes | **+ Nuevo cliente**: DNI, TEA 30 %, moratoria TNA 12 % cap. diaria, límite 2000, máx. 6 cuotas, corte 20, pago 26 | Muestra la TEA equivalente; valida el tope BCRP si está cargado |
| Clientes | **+ crear usuario** (contraseña) | Usuario = DNI del cliente |
| Nueva venta | Cliente + producto, **en cuotas**, 3 cuotas | Simulación con gracia, TEM, cuota y cronograma → **Registrar venta** |
| Nueva venta | Otra venta **a fin de mes** | Días de interés, TEP, total |
| Cobranza | Elegir cliente → período → **Registrar pago total** | Prelación mora → interés → capital; no acepta montos parciales |

## 4. Cliente (entrar con el DNI y la contraseña del paso 3)

| Pantalla | Qué mostrar |
|---|---|
| Mi cuenta | Deuda vigente, próximo pago (con mora si está vencido), cronograma de cuotas, compras y pagos |
| 🔔 Campana | Avisos "Nueva compra registrada" y "Pago recibido" generados automáticamente |
| 🔔 → *Recibir avisos en este dispositivo* | Con la app desplegada en HTTPS y las llaves VAPID configuradas, los avisos llegan como notificación del celular |

## 5. Puntos para comentar al profesor

- **Juegos de datos de prueba:** `npm test` (motor TypeScript) y la base de datos dan el mismo resultado al centavo.
- **Seguridad:** cada rol ve solo lo suyo (RLS); ventas y pagos solo se registran por funciones que recalculan todo.
- **Recordatorios automáticos:** `pg_cron` ejecuta `fn_generar_recordatorios()` todos los días a las 8:00 a. m. (Lima):
  3 días antes, 1 día antes, el mismo día y vencidos a 1, 3, 7, 15 y 30 días.
- **PWA:** se instala en el celular (Android: "Instalar app"; iPhone: Compartir → Agregar a pantalla de inicio).
