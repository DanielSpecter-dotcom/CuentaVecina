# CuentaVecina

App web (PWA) para que bodegas y comercios de barrio lleven la cuenta corriente de lo que fían a sus vecinos:
ventas a crédito a fin de mes o en cuotas (método francés), con cuota inicial opcional, intereses, mora, cobranza
y un portal para que cada cliente vea su cuenta.

SI642 Finanzas e Ingeniería Económica — UPC — Grupo 03.

**Stack:** React 19 + TypeScript + Vite + Tailwind CSS 4 (PWA) · Supabase (PostgreSQL, Auth, RLS, Realtime,
Storage, Edge Functions en Deno) · Vercel.

---

## 1. Arquitectura

### Respuesta corta (para la exposición)

> CuentaVecina usa una **arquitectura cliente-servidor de 3 niveles** con un *Backend as a Service* (Supabase):
>
> 1. **Nivel de presentación (cliente):** la SPA/PWA en React que corre en el navegador o instalada en el celular.
> 2. **Nivel de servicios:** Supabase expone la API REST/RPC (PostgREST), la autenticación, Realtime, Storage y
>    tres Edge Functions (usuarios sin correo, notificaciones push y el asistente).
> 3. **Nivel de datos:** PostgreSQL, que además de guardar los datos **contiene la lógica oficial del negocio**:
>    funciones de las fórmulas financieras, validaciones, triggers, seguridad por filas (RLS) y auditoría.
>
> Dentro del frontend, el código está ordenado en **4 capas lógicas**: presentación (`pages`, `components`),
> aplicación (`app`, `context`), dominio (`domain`: el motor financiero) y acceso a datos (`services`).
> Cada capa solo usa a la de abajo: las pantallas nunca calculan intereses ni llaman a la base de datos directamente
> sin pasar por los servicios.

### Diagrama de niveles

```mermaid
flowchart TB
    subgraph N1["Nivel 1 · Cliente (navegador / PWA instalada)"]
        direction TB
        P["Presentación<br/>pages/ · components/"]
        A["Aplicación<br/>app/ (rutas por rol) · context/ (sesión)"]
        D["Dominio<br/>domain/ (motor financiero: simulación)"]
        S["Acceso a datos<br/>services/ (cliente Supabase, push)"]
        SW["Service worker<br/>sw/ (caché y push)"]
        P --> A --> S
        P --> D
    end

    subgraph N2["Nivel 2 · Servicios (Supabase)"]
        API["API REST / RPC<br/>(PostgREST)"]
        AUTH["Auth"]
        RT["Realtime"]
        ST["Storage<br/>(imágenes de productos)"]
        EF["Edge Functions (Deno)<br/>admin-usuarios · enviar-push · asistente"]
    end

    subgraph N3["Nivel 3 · Datos (PostgreSQL)"]
        T["Tablas<br/>clientes, productos, ventas, venta_items,<br/>cuotas, pagos, notificaciones, auditoria…"]
        F["Fórmulas (010)<br/>fn_tep, fn_interes, fn_cuota_francesa…"]
        U["Casos de uso (011–013)<br/>simular_venta, registrar_venta,<br/>estado_cuenta, registrar_pago"]
        SEG["Seguridad y automatización<br/>RLS · triggers · auditoría · pg_cron"]
    end

    S --> API & AUTH & RT & ST & EF
    API --> U --> F
    U --> T
    SEG --- T
    EF --> T
    EF -. modelo de IA .-> NV["NVIDIA API"]
    EF -. Web Push .-> WP["Servicio push del celular"]
```

### Capas del frontend (`src/`)

| Capa | Carpeta | Responsabilidad | Puede usar |
|---|---|---|---|
| **Presentación** | `pages/`, `components/` | Pantallas por rol y componentes visuales. Solo muestran datos y capturan acciones. | aplicación, dominio, servicios, utils |
| **Aplicación** | `app/`, `context/` | Enrutamiento y protección por rol (`ProtectedRoute`), sesión, perfil y tienda (`AuthContext`). | servicios |
| **Dominio** | `domain/` | Motor financiero en TypeScript (TEP, ciclo de corte, fin de mes, cuota francesa, cronograma, mora) y catálogos de códigos. Funciones puras: no conocen React ni Supabase. | utils |
| **Acceso a datos** | `services/` | Cliente de Supabase, llamadas a Edge Functions, suscripción push. | — |
| Transversal | `types/`, `utils/` | Tipos de las tablas y utilidades puras (fechas en hora de Lima, formato de montos y tasas). | — |

### Dónde vive cada regla del negocio

- **El cálculo oficial está en PostgreSQL.** El navegador simula con `domain/motorFinanciero.ts` para mostrar el
  ticket al instante, pero al registrar, `registrar_venta` vuelve a calcular con las funciones SQL y guarda el
  resultado. Nadie puede manipular montos desde el navegador. Ambas implementaciones dan el mismo resultado al
  centavo en los juegos de datos de prueba (`npm test`).
- **Ventas, cuotas y pagos solo se escriben por funciones RPC** (`registrar_venta`, `registrar_pago`); no hay
  política RLS de escritura directa en esas tablas.
- **La seguridad está en la base de datos:** cada tabla tiene RLS que exige rol **y** tienda/cliente; aunque alguien
  use la API directamente con la llave pública, solo ve y cambia lo suyo.

### Ejemplo de flujo: registrar una venta

```mermaid
sequenceDiagram
    actor T as Administrador de la tienda
    participant UI as NuevaVenta (presentación)
    participant M as motorFinanciero (dominio)
    participant SV as services/supabase
    participant DB as PostgreSQL

    T->>UI: Elige cliente, productos, cuota inicial y forma de pago
    UI->>M: simularCuotas / simularFinDeMes
    M-->>UI: Ticket y cronograma (simulación)
    T->>UI: Registrar venta
    UI->>SV: rpc('registrar_venta', items, cuotas, pago inicial)
    SV->>DB: registrar_venta (verifica rol y tienda)
    DB->>DB: simular_venta → fn_ciclo_compra, fn_tep, fn_cuota_francesa…
    DB->>DB: inserta ventas, venta_items, cuotas · trigger valida límite · auditoría · notificación
    DB-->>UI: id de la venta
```

---

## 2. Estructura del proyecto

```
CuentaVecina/
├── src/                          Frontend (Node + Vite)
│   ├── main.tsx                  Punto de entrada
│   ├── index.css                 Tema (Tailwind): colores, tipografías
│   ├── app/                      CAPA DE APLICACIÓN
│   │   ├── App.tsx               Rutas de la app (carga diferida por pantalla)
│   │   └── ProtectedRoute.tsx    Acceso por rol (sistema, tienda, cliente)
│   ├── context/
│   │   └── AuthContext.tsx       Sesión, perfil y tienda del usuario
│   ├── pages/                    CAPA DE PRESENTACIÓN: una carpeta por rol
│   │   ├── publico/              Login, Registra tu negocio, Configuración inicial
│   │   ├── sistema/              Admin del sistema: tiendas, solicitudes, tasas BCRP, administradores
│   │   ├── tienda/               Admin del negocio: inicio, nueva venta, cobranza, clientes, productos
│   │   ├── cliente/              Portal del cliente (Mi cuenta, solo lectura)
│   │   └── compartido/           Ayuda (todos los roles)
│   ├── components/
│   │   ├── ui/                   Componentes genéricos: botones, campos, modal, buscador, estilo cuaderno
│   │   ├── layout/               Estructura: menú y barra inferior, notificaciones, asistente, PWA
│   │   └── negocio/              Componentes del dominio: cronograma, estado de cuenta, campos de tasa, fórmulas
│   ├── domain/                   CAPA DE DOMINIO
│   │   ├── motorFinanciero.ts    Fórmulas (§1 TEP · §2 ciclo de corte · §3 fin de mes · §4 francés · §5 mora)
│   │   ├── motorFinanciero.test.ts  Juegos de datos de prueba (verificados con Python Decimal)
│   │   └── codigos.ts            Códigos de la BD (períodos 0–7, tipo de tasa) → texto y objetos Tasa
│   ├── services/                 CAPA DE ACCESO A DATOS
│   │   ├── supabase.ts           Cliente de Supabase, llamada a Edge Functions, mensajes de error
│   │   └── push.ts               Suscripción a notificaciones push
│   ├── types/index.ts            Tipos de las tablas
│   ├── utils/                    Fechas en hora de Lima, formato de montos y tasas
│   └── sw/sw.ts                  Service worker: caché de la app y notificaciones push
├── supabase/                     Backend (Supabase CLI)
│   ├── migrations/               Esquema y lógica de la BD, en orden (ver abajo)
│   ├── functions/                Edge Functions (Deno)
│   │   ├── _shared/              CORS, errores, claves
│   │   ├── admin-usuarios/       Crea usuarios sin correo, instala el primer admin, restablece claves
│   │   ├── enviar-push/          Envía notificaciones push (Web Push, llaves VAPID)
│   │   └── asistente/            Asistente con IA: filtra temas ajenos y responde con los datos del usuario
│   └── scripts/reiniciar_demo.sql  Deja la base en blanco para una demo (BORRA TODO)
├── public/                       Íconos de la PWA y logo
├── documentacion/                Fórmulas, ruta de prueba, manual, validación y pruebas, roadmap
├── config-npm/                   npm seguro: configurar-npm-seguro.ps1 y la plantilla .npmrc
├── vite.config.ts · vercel.json · tsconfig*.json · .oxlintrc.json
└── .env.example                  Plantilla de variables (la real es .env.local, no se versiona)
```

**Migraciones** (`supabase/migrations/`):

| Archivo | Contenido |
|---|---|
| `002` | Motor financiero en BD, RLS, auditoría, solicitudes de alta, Storage |
| `003`–`004` | Deuda vigente y límite de crédito; quita permisos al rol anónimo |
| `005` | Configuración inicial, notificaciones, recordatorios (`pg_cron`) y suscripciones push |
| `006`–`009` | Cuota francesa igual, pago en el mes siguiente al corte, solo soles, listado de pago en la fecha de corte |
| **`010`** | **Motor financiero: solo las fórmulas** (`fn_tep`, `fn_ciclo_compra`, `fn_interes`, `fn_capitalizar`, `fn_cuota_francesa`, `fn_cronograma_frances`) |
| **`011`** | **Venta y cobranza**: `simular_venta`, `registrar_venta`, `estado_cuenta` (mora), `registrar_pago` |
| `012` | Boleta con varios productos (`venta_items`); la forma de pago se elige al vender, no en el producto |
| `013` | Cuota inicial en efectivo (`ventas.pago_inicial`): solo el saldo va a crédito |

Hay dos entornos de TypeScript: **Node** para el frontend (`src/`) y **Deno** para las Edge Functions
(`supabase/functions/`). Cada uno tiene su configuración; ver [`documentacion/node-y-deno.md`](documentacion/node-y-deno.md).

---

## 3. Puesta en marcha (cada integrante)

1. Node 24 LTS y ejecutar **una vez** `config-npm/configurar-npm-seguro.ps1` (PowerShell normal, no administrador):

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\config-npm\configurar-npm-seguro.ps1
   ```

2. Solo la primera vez, en esta carpeta: `Copy-Item config-npm\.npmrc .npmrc` y `Copy-Item .env.example .env.local`.
   En `.env.local` pon la *publishable key*
   (Supabase → Project Settings → API Keys). Es pública; nunca pongas la *secret key*.
3. `npm ci` (instala exactamente lo del `package-lock.json`).
4. `npm run dev` → http://localhost:5173

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm test` | Pruebas del motor financiero (juegos de datos 1 y 2) |
| `npm run build` | Verifica tipos y compila a `dist/` |
| `npm run lint` | Revisión de código (oxlint) |

### Primer administrador del sistema

Con la base de datos vacía, la pantalla de inicio de sesión muestra **"Primera vez aquí → Configurar CuentaVecina"**:
ahí se crea el administrador del sistema. Esa pantalla se cierra para siempre en cuanto existe un administrador
(lo valida la Edge Function `admin-usuarios`, acción `instalar`). Para exigir un código, definir el secret
`CODIGO_INSTALACION` en Supabase.

Desde ahí todo se crea desde la app, sin correos: el admin del sistema da de alta tiendas (o aprueba solicitudes de
"Registra tu negocio") y sus administradores; cada tienda crea a sus clientes y les genera usuario (su DNI).

---

## 4. Funcionalidades por rol

| Rol | Pantallas |
|---|---|
| **Administrador del sistema** | Tiendas, Solicitudes de alta, Tasas máximas BCRP, Administradores |
| **Administrador de la tienda** | Inicio (listado de pagos por cliente o por fecha, con buscador), Nueva venta (boleta con varios productos, cuota inicial, fin de mes o cuotas), Cobranza (listado de pago, mora, historial), Clientes, Productos |
| **Cliente** | Mi cuenta: próximo pago, cronograma de cuotas, compras y pagos |
| Todos | Ayuda (fórmulas del sistema), Asistente (solo temas de CuentaVecina), notificaciones |

---

## 5. Documentación

| Documento | Para qué |
|---|---|
| [`documentacion/FORMULAS.md`](documentacion/FORMULAS.md) | Cada fórmula, su lógica, dónde está en el código (TypeScript y SQL), dónde se ve en la app y un ejemplo numérico |
| [`documentacion/RUTA_DE_PRUEBA.md`](documentacion/RUTA_DE_PRUEBA.md) | Recorrido de prueba en vivo (también en la pantalla *Ayuda*) |
| `documentacion/Validacion_Pruebas_actualizado.docx` | Validación y pruebas paso a paso con capturas |
| `documentacion/Manual_de_uso_CuentaVecina.pdf` | Manual de uso |
| [`documentacion/Roadmap_Desarrollo.md`](documentacion/Roadmap_Desarrollo.md) | Plan de desarrollo inicial |

---

## 6. PWA y notificaciones

- **Instalable:** `vite-plugin-pwa` con service worker propio (`src/sw/sw.ts`): guarda la app en caché (abre sin
  internet) pero **nunca** guarda datos de Supabase. Al publicar una versión nueva, la app muestra "Actualizar".
  La PWA solo se activa en el build (`npm run build && npm run preview`, o en Vercel), no en `npm run dev`.
- **Avisos dentro de la app (🔔):** tabla `notificaciones`, creada solo por triggers de la BD:
  - Cliente: *Nueva compra registrada*, *Pago recibido*, *Listado de pago del corte*, recordatorios (3 días antes,
    1 día antes, el mismo día) y *Pago vencido* (1, 3, 7, 15 y 30 días).
  - Administrador del negocio: *Corte cerrado* y *Cobranza del día*.
  - `pg_cron` genera los recordatorios a las 8:00 a. m. de Lima y revisa cada 15 minutos si se cerró un corte.
  - La campana se actualiza al instante con Supabase Realtime (respeta RLS).
- **Push al celular (opcional):** cuando hay una notificación nueva y el usuario activó "Recibir avisos en este
  dispositivo", la BD llama (pg_net) a la Edge Function `enviar-push`. Para activarlo:
  1. `npx web-push generate-vapid-keys` (una sola vez).
  2. Supabase → Edge Functions → **Secrets**: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` y `VAPID_SUBJECT`.
  3. `VITE_VAPID_PUBLIC_KEY` = la llave **pública** en `.env.local` y en Vercel; volver a desplegar.
  4. Necesita HTTPS (Vercel) o `localhost`. En iPhone solo funciona con la app instalada (iOS 16.4+).

---

## 7. Despliegue en Vercel

1. Vercel → **Add New → Project** → importar el repo de GitHub (la configuración está en `vercel.json`).
2. **Environment Variables**: `VITE_SUPABASE_URL` y `VITE_SUPABASE_PUBLISHABLE_KEY`. Si faltan, el build falla a
   propósito con un mensaje claro.
3. Restringir CORS de las Edge Functions al dominio final:
   `supabase secrets set ORIGEN_PERMITIDO=https://<tu-app>.vercel.app`
4. El plan gratuito de Supabase pausa el proyecto por inactividad: abrir la app un día antes de la revisión.

---

## 8. Seguridad

| Valor | Dónde vive | ¿Es secreto? |
|---|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` | `.env.local` → se incrustan en el JS del navegador | **No.** Son públicas por diseño; lo que protege los datos es RLS. |
| Secret key / `service_role` | Solo en las Edge Functions (Supabase la inyecta) | **Sí.** Nunca en el frontend ni en git. |
| `NVIDIA_API_KEY` | Secret de Supabase | **Sí.** |
| `ORIGEN_PERMITIDO` | Secret de Supabase | No; restringe CORS al dominio desplegado. |
| `VITE_VAPID_PUBLIC_KEY` / `VAPID_PUBLIC_KEY` | `.env.local` + Vercel / secret de Supabase | **No** (es pública). |
| `VAPID_PRIVATE_KEY` | Secret de Supabase | **Sí.** |
| `CODIGO_INSTALACION` (opcional) | Secret de Supabase | Sí; protege la configuración inicial. |

- Todas las tablas tienen RLS y cada política exige rol **y** tienda/cliente.
- Las funciones `security definer` (`fn_rol_actual`, `fn_deuda_vigente`, `registrar_*`…) validan `auth.uid()` por
  dentro y solo devuelven datos del propio usuario o de su tienda.
- Las Edge Functions no devuelven detalles de errores internos (solo los registran en los logs).
- El asistente lee la cuenta del cliente **con su propio token** (mismo RLS que el frontend) y un filtro previo
  descarta los temas ajenos a CuentaVecina antes de responder.
- Solo `.env.example` se versiona (`.gitignore` excluye `.env` y `.env.*`).

---

## 9. Decisiones de diseño

- **Convenciones (Anexo A):** año de 360 días, mes de 30, montos a 2 decimales, tasas con precisión completa
  (se muestran con 7 decimales), prelación del pago mora → interés compensatorio → capital.
- **Boleta:** una venta puede tener varios productos; el capital es la suma de las líneas a precio de lista.
  La forma de pago (fin de mes o cuotas) se elige al vender, no en el producto.
- **Cuota inicial:** el cliente puede pagar una parte en efectivo; solo el saldo genera intereses y cuenta para el
  límite de crédito. Debe ser menor que el total de la boleta.
- **Validaciones en la BD:** límite de crédito, plazo máximo, tasas ≤ tope BCRP vigente, sin pagos parciales,
  períodos en orden, fechas no futuras.
- **Fecha y hora de corte en hora de Lima** (`tiendas.hora_corte`), aunque Supabase guarde en UTC.
- **Auditoría:** cada INSERT/UPDATE/DELETE de las tablas de negocio queda en `auditoria` (quién, cuándo, antes/después).
- **Interés moratorio:** tasa moratoria pactada, convertida a tasa efectiva para los días de atraso, sobre el total
  del período.

## 10. Pendiente

- Generar los tipos de la BD (`supabase gen types`) para tipar el cliente de Supabase.
- Versionar el esquema base: la migración `001` (tablas) se aplicó desde el panel y no está en el repo.
  Recuperarla con `supabase db pull` para que el proyecto se pueda reconstruir desde cero.
- Configurar las llaves VAPID para activar los avisos push en el celular (sección 6).
