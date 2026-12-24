# aliexpress-sync

Integración **directa** de Moreka con **AliExpress** (sin intermediarios),
desplegada en el droplet de DigitalOcean (`/opt/aliexpress-sync`, proceso PM2
`aliexpress-sync`, escucha interna `127.0.0.1:3150`).

Decisión de Eduardo (24 dic 2026): conexión directa por la API oficial
(AliExpress Open Platform / IOP), no el puente de T1 Comercios. **Bsale
manda**: Bsale es el maestro de catálogo, precios y stock.

## Estado: ETAPA 1 — esqueleto

- `GET /health` responde el estado y si ya hay credenciales cargadas.
- `GET /oauth/callback` y `POST /webhooks` existen como *stubs* (responden 501).
- **Sin credenciales todavía.** ⚠️ Esta es la plataforma con el trámite de
  desarrollador **más lento** (revisión manual): conviene **arrancar el
  checklist de registro primero**, aunque la construcción fuerte vaya al
  final (orden de Eduardo: TikTok → Shein → AliExpress).

## Ruta exacta de registro y autorización (documentación oficial de AliExpress Open Platform)

Portales: **AliExpress Open Platform** — `https://openservice.aliexpress.com`
(consola: `https://console.aliexpress.com`). Se entra con la **cuenta de
vendedor de AliExpress**.

### Checklist — arrancar cuanto antes (es el trámite lento)

1. **Crear/activar la cuenta de desarrollador** *(requiere a Eduardo)*:
   en openservice.aliexpress.com, **Create Account** (o iniciar sesión con la
   cuenta de vendedor) y aceptar el acuerdo de la plataforma abierta.
2. **Completar el perfil de desarrollador**: bajo el ID de usuario →
   **Profile**: elegir el tipo de desarrollador, llenar los datos y **subir
   los documentos que pida** (para empresa: licencia/acta del negocio; el
   desarrollador «Self developer» debe ser empresa y vendedor de AliExpress).
   **AliExpress revisa el perfil manualmente.** Su FAQ (en chino) habla de
   **2 a 5 días hábiles** para la revisión del perfil; **no publica plazo para
   la categoría** (paso 3). La decisión llega por correo.
3. **Solicitar la categoría «Seller-inhouse Developer»**: App Console →
   **Create** → en la lista de categorías, **Apply** en **Seller-inhouse
   Developer** (vendedor que construye una app para su propio uso) → escribir
   el **motivo** (Reason) y **OK**. La categoría queda **Pending** hasta que
   AliExpress la aprueba (**Active**); **puede rechazarla** y nadie puede
   acelerar el trámite. Solo se puede crear **una app por categoría**.
   - Texto de motivo sugerido (para el campo Reason): *"Seller integrating its
     own AliExpress store with our internal ERP (Bsale) to sync products,
     prices, inventory and to download orders automatically."*
4. **Crear la app** (categoría ya Active): **Create App** → nombre de la app y
   **callback URL** = la URL pública que se defina para este servicio
   (`/oauth/callback`) → Submit. (La URL pública se fija en la etapa 2; hoy el
   servicio solo escucha en 127.0.0.1.)
5. **Copiar credenciales**: APP Overview → **Manage** → **App Key**; en
   **Basic Information** → **View** → **App Secret**. Ambos al `.env` del
   servidor (captura segura, nunca al repo).
6. **Grupos de permisos API**: en la misma página, revisar **API Permission
   Group**; cada grupo **Inactive** que se necesite (productos, pedidos,
   logística…) se pide con **Apply** + motivo, y no responde hasta aprobarse.
7. **Whitelist de autorización del vendedor**: App Console → App Management →
   **Auth Management**: agregar la **cuenta de vendedor de la tienda** a la
   lista de autorización y enviar. (Una app puede enlazar hasta 50 tiendas,
   solo tiendas legalmente relacionadas con el desarrollador.)
8. **Autorización del vendedor** *(requiere a Eduardo)*: con la cuenta de
   vendedor, autorizar la app (flujo OAuth de IOP); el `code` llega al
   callback URL y el servicio lo intercambia por `access_token` /
   `refresh_token`, que se guardan en el `.env`.

Gateway de llamadas (IOP): `https://api-sg.aliexpress.com/sync`, firma
HMAC-SHA256 con App Key + App Secret. Los métodos de vendedor viven bajo
`aliexpress.solution.*` (crear productos, actualizar precio/stock por SKU,
bajar pedidos, confirmar envíos).

## Flujo común (diseño — etapa 2, espejo del programa de Walmart)

**Pedidos AliExpress → Bsale**
1. Polling de pedidos nuevos (`aliexpress.solution.order.get` / lista de
   pedidos) y/o mensajes push cuando estén habilitados.
2. Por cada pedido: crear **un documento en Bsale** con el detalle por SKU
   (SKU del marketplace = SKU de Bsale; SKU inexistente → excepción registrada,
   sin crear documentos a medias).
3. Idempotencia: marca de agua + registro de pedidos ya creados.
4. **Oficina destino: DECISIÓN PENDIENTE de Eduardo.** Los demás marketplaces
   (Walmart, Amazon) usan la **oficina 2 (Madero)**; se propone oficina 2, a
   confirmar.

**Bsale → AliExpress (precios y stock)**
1. Bsale manda: precios de la lista definida y stock de la oficina asignada,
   por SKU.
2. Actualización por la API de solución de vendedor. Reportar solo
   cambios/errores.

## Credenciales (solo en `/opt/aliexpress-sync/.env`, permisos 600)

| Variable | Qué es | Estado |
|---|---|---|
| `ALIEXPRESS_APP_KEY` | App Key de la app | ⏳ falta (paso 5) |
| `ALIEXPRESS_APP_SECRET` | App Secret de la app | ⏳ falta (paso 5) |
| `ALIEXPRESS_ACCESS_TOKEN` | Token del vendedor (OAuth) | ⏳ falta (paso 8) |
| `ALIEXPRESS_REFRESH_TOKEN` | Refresh token del vendedor | ⏳ falta (paso 8) |
| `BSALE_API_TOKEN` | Token API de Bsale | ⏳ etapa 2 |
| `BSALE_OFFICE_ID` | Oficina destino en Bsale | ⏳ decisión de Eduardo |

## Operación

```bash
sudo pm2 status aliexpress-sync
sudo pm2 logs aliexpress-sync
curl http://127.0.0.1:3150/health
```
