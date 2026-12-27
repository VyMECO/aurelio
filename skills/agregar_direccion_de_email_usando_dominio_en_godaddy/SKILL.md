---
name: agregar_direccion_de_email_usando_dominio_en_godaddy
description: Agregar una direccion de email de un dominio registrado en GoDaddy usando Cloudflare Email Routing para el reenvio entrante y Gmail "Send mail as" con SMTP (Postmark) para el envio; incluye cambio de nameservers en GoDaddy, preservacion del reenvio web y verificacion de la direccion.
---

# Agregar direccion de email usando un dominio en GoDaddy (Cloudflare + Gmail)

Objetivo: crear `usuario@dominio` con reenvio entrante a una casilla Gmail y agregarla como identidad de envio en Gmail.

Un dominio GoDaddy no puede usar el producto "Email Forwarding" salvo que la cuenta tenga creditos existentes; para dominios nuevos el mecanismo que funciona es **Cloudflare Email Routing** (DNS en Cloudflare) + **Send mail as** en Gmail con SMTP de Postmark.

## Entradas

- `<PROFILE_ID>`: perfil AdsPower (ej.: `k1k2aq14`).
- `<DOMAIN>`: dominio registrado en GoDaddy (ej.: `vymeco.com`).
- `<LOCAL_PART>`: direccion a crear (ej.: `leandro`).
- `<DESTINATION_EMAIL>`: casilla Gmail destino (ej.: `sardi.leandro.daniel@gmail.com`).
- `<CF_ACCOUNT_ID>`: cuenta Cloudflare (ej.: `c49eb6d3622bb97e0160c7c62999b1f8`, cuenta `ConnectionSphere`).
- `<SMTP_TOKEN>`: token SMTP de Postmark (usuario y password del servidor `smtp.postmarkapp.com`, puerto 587 TLS). Si ya existe otra identidad Send mail as en Gmail con Postmark, reutilizar ese token (no guardarlo en repositorios).

## Entorno

- `ruby-adspower-mcp`: `/home/leandro/code1/extras/ruby-adspower-mcp/bin/ruby-adspower-mcp` (JSON-RPC por stdio; ejecutar desde ese directorio).
- Env desde `/home/leandro/code1/.env`: `ADSPOWER_API_KEY`, `ADSPOWER_HOST`, `ADSPOWER_PORT`, `ADSPOWER_HEADLESS`; nunca imprimir valores.
- ChromeDriver del perfil: anteponer al `PATH` la carpeta de `data.webdriver` de la API de AdsPower (ej.: `/home/leandro/.config/adspower_global/cwd_global/chrome_157`).
- Usar `driver.manage.timeouts.page_load = 25` y rescate de timeouts.
- Banner de cookies de GoDaddy en shadow root: `document.getElementById('gtm_privacy').shadowRoot.getElementById('pw_accept').click()`.
- Perfil ya logueado en Google/ChatGPT/Cloudflare/Gmail/GoDaddy.

## 1. Leer credenciales del Google Sheet y entrar a Cloudflare

Leer la fila `CloudFlare` del Sheet de credenciales con fetch autenticado dentro del perfil:

```ruby
driver.navigate.to("https://docs.google.com/spreadsheets/d/<SHEET_ID>/edit")
js = "var cb=arguments[arguments.length-1]; fetch('/spreadsheets/d/<SHEET_ID>/export?format=csv&gid=<GID>').then(r=>r.text()).then(t=>cb(t))"
csv = driver.execute_async_script(js)
```

- La columna Email puede tener espacios al inicio; hacer `strip`.
- Si el perfil ya tiene sesion Cloudflare valida, usarla; si no, loguear en `https://dash.cloudflare.com/login` con esas credenciales.
- Las llamadas internas de Cloudflare desde el navegador van a `https://dash.cloudflare.com/api/v4/...` con `credentials:"include"`; para POST/PATCH/PUT agregar header `X-Cross-Site-Security: dash`. Sin ese header Cloudflare responde 403.

## 2. Replicar el patron de un dominio de referencia

Antes de configurar, mirar un dominio que ya funcione (ej.: `connectionsphere.com`, zone id `416b9dbdc00689a3ff8e74d8b7741ef6`):

- `GET /api/v4/zones/<ZONE_ID>/email/routing`
- `GET /api/v4/zones/<ZONE_ID>/email/routing/rules`
- `GET /api/v4/zones/<ZONE_ID>/email/routing/rules/catch_all`
- `GET /api/v4/accounts/<CF_ACCOUNT_ID>/email/routing/addresses`

Patron observado: una regla literal `hello@connectionsphere.com -> sardi.leandro.daniel@gmail.com` y catch-all habilitado con la misma accion `forward` al Gmail destino; direccion destino verificada a nivel cuenta.

## 3. Crear la zona del dominio en Cloudflare

1. Crear la zona via API:

```json
POST /api/v4/zones
{"name":"<DOMAIN>","account":{"id":"<CF_ACCOUNT_ID>"},"type":"full","jump_start":false}
```

2. Guardar `<ZONE_ID>` y los `name_servers` asignados (suelen ser `donovan.ns.cloudflare.com` y `gene.ns.cloudflare.com`).

3. La zona queda `initializing` hasta completar el wizard en UI. Navegar a `https://dash.cloudflare.com/<CF_ACCOUNT_ID>/<DOMAIN>/select-plan`, seleccionar **Free** (`Select plan`), luego `Continue to activation` y `I'll do this later` si pregunta por proxy. En nombres de servidores, `I updated my nameservers` cuando ya esten cambiados.

## 4. Migrar DNS y preservar el reenvio web

1. Listar registros publicos actuales del dominio en GoDaddy (`dig` o pagina DNS) y crearlos en Cloudflare via `POST /api/v4/zones/<ZONE_ID>/dns_records`.
2. Preservar A, CNAME (ej.: `pm-bounces`, `www`, `_domainconnect`) y TXT de verificacion. No copiar los MX viejos de Google/otro proveedor.
3. Obtener los registros que exige Email Routing: `GET /api/v4/zones/<ZONE_ID>/email/routing/dns` y crearlos si faltan (MX `route1/2/3.mx.cloudflare.net`, TXT DKIM `cf2024-1._domainkey...`, TXT SPF `v=spf1 include:_spf.mx.cloudflare.net ~all`).
4. **Importante**: si GoDaddy tenia reenvio web del dominio (ej.: `vymeco.com -> massprospecting.com`), al cambiar los nameservers GoDaddy borra esa configuracion y devuelve 404. Recrear el reenvio en Cloudflare:
   - Poner los registros A del apex y el CNAME `www` en **proxied: true** (DNS only no pasa por Redirect Rules).
   - Crear un ruleset `http_request_dynamic_redirect` con regla `(http.host eq "<DOMAIN>") or (http.host eq "www.<DOMAIN>")`, accion `redirect`, status 301, target_url expresion `concat("https://<destino>", http.request.uri.path)`, `preserve_query_string: true`.
   - Probar con `curl --resolve <DOMAIN>:443:<IP_Cloudflare>` que devuelva `Location: https://<destino>/...`.

## 5. Cambiar nameservers en GoDaddy

1. Navegar a `https://dcc.godaddy.com/control/portfolio/<DOMAIN>/settings?tab=dns&domainName=<DOMAIN>&subtab=nameservers`.
2. Click en `Cambiar servidores de nombres`; en el modal marcar `#nameserversDnsGuidanceAcknowledgement` y click en `#Continue`.
3. En el formulario de edicion, seleccionar `#nameserver-type-CUSTOM`, completar `#nameserver1` y `#nameserver2` con los NS de Cloudflare, click en `#btnSaveNameservers` y confirmar con `#actionBtnPrimary` (`Continuar`).
4. Esperar propagacion (el estado de la zona en Cloudflare debe pasar a `active`; `dig @1.1.1.1 NS <DOMAIN>` debe devolver los NS de Cloudflare). Mientras la zona no esta activa, Cloudflare Email Routing responde "This zone must be active before you can enable Email Service".

## 6. Activar Cloudflare Email Routing y crear reglas

Con la zona activa:

1. `POST /api/v4/zones/<ZONE_ID>/email/routing/enable` (body `{}`) -> debe quedar `enabled: true`, `status: "ready"`.
2. Verificar que la direccion destino exista y este `verified` en `GET /api/v4/accounts/<CF_ACCOUNT_ID>/email/routing/addresses`. Si no existe, crearla con `POST` al mismo endpoint y verificar el email desde Gmail.
3. Crear regla personalizada:

```json
POST /api/v4/zones/<ZONE_ID>/email/routing/rules
{"name":"","enabled":true,"priority":0,
 "matchers":[{"type":"literal","field":"to","value":"<LOCAL_PART>@<DOMAIN>"}],
 "actions":[{"type":"forward","value":["<DESTINATION_EMAIL>"]}]}
```

4. Habilitar catch-all (si el patron del dominio de referencia lo tiene):

```json
PUT /api/v4/zones/<ZONE_ID>/email/routing/rules/catch_all
{"name":"","enabled":true,"matchers":[{"type":"all"}],
 "actions":[{"type":"forward","value":["<DESTINATION_EMAIL>"]}]}
```

5. Si en Settings > DNS records aparecen registros como `Missing`, clickear `Add missing records` o crearlos via API; verificar MX publicos con `dig MX <DOMAIN> @1.1.1.1`.
6. Probar reenvio entrante enviando un email a `<LOCAL_PART>@<DOMAIN>` (desde Gmail u otro) y confirmar que llega a Gmail. Si un remitente tiene cacheado el MX viejo, puede demorar el TTL anterior.

## 7. Verificar el dominio remitente en Postmark (obligatorio para envio)

Si Gmail muestra `Send mail as` verificado pero los emails no llegan, revisar Postmark: el token SMTP acepta el mensaje, pero Postmark lo descarta si el dominio/remitente no esta verificado. El API devuelve `ErrorCode 400: The 'From' address you supplied (...) is not a Sender Signature on your account`.

1. Verificar en Postmark `https://account.postmarkapp.com/signature_domains` si `<DOMAIN>` aparece como dominio verificado (`DKIM Verified` y `Return-Path Verified`); si no aparece, crearlo con `Add Domain or Signature` -> `Add Domain`.
2. En la pagina del dominio (DNS Settings) copiar el registro **DKIM**:
   - Hostname tipo `YYYYMMDDHHMMSSpm._domainkey`; Type `TXT`; Value `k=rsa;p=...`.
   - Crear el TXT en Cloudflare: `POST /api/v4/zones/<ZONE_ID>/dns_records` con `name: "<hostname>.<DOMAIN>"`, `type: "TXT"`, `content: "<value>"`, `proxied: false`.
3. Verificar **Return-Path**: CNAME `pm-bounces` -> `pm.mtasv.net` (DNS only). Si ya existia, Postmark lo marca `Verified`; si no, crearlo.
4. Hacer click en los links `a.js-dns-verify` de Postmark (usar JS click porque el modal de Pendo intercepta el click normal). Reintentar tras unos segundos si DKIM tarda en propagar; confirmar `DKIM Verified` y `Return-Path Verified`. (Postmark ya no exige SPF propio; el SPF de Cloudflare puede quedar, aunque si se quiere incluir Postmark: `v=spf1 include:_spf.mx.cloudflare.net include:spf.mtasv.net ~all`.)
5. Verificar con un envio de prueba directo por Postmark API (`POST https://api.postmarkapp.com/email` con `X-Postmark-Server-Token`) o revisando `GET /messages/outbound?fromemail=<LOCAL_PART>@<DOMAIN>` que el mensaje aparezca `Sent` y con el `From` correcto.

### Acceso a la cuenta Postmark

- Si se requiere login: usuario en la fila `PostMark` del Google Sheet de credenciales; el email de recuperacion llega a `hello@connectionsphere.com` (redirigido a Gmail). El formulario de recuperacion tiene reCAPTCHA con desafio de imagenes: seleccionar los cuadros de la categoria indicada, click en `Verificar` y continuar con el link de reset.

## 8. Agregar Send mail as en Gmail

1. Navegar a `https://mail.google.com/mail/u/0/#settings/accounts`.
2. Click en `Add another email address` (si Chrome bloquea el popup, habilitar popups para `mail.google.com` en Preferences del perfil y reiniciar).
3. En el popup (`view=cf`): `#cfn` nombre (ej.: `Leandro Sardi`), `#focus` email `<LOCAL_PART>@<DOMAIN>`, click `#bttn_sub` (`Next Step`).
4. En el formulario SMTP completar: `input[name=cfss]` = `smtp.postmarkapp.com`, puerto `587`, `input[name=cfsl]` = `<SMTP_TOKEN>`, `input[name=cfsw]` = `<SMTP_TOKEN>`, TLS seleccionado, click en `#focus` (`Add Account »`).
5. Gmail envia una confirmacion a `<LOCAL_PART>@<DOMAIN>` (llega via Cloudflare Email Routing a Gmail). Abrir el correo `Gmail Confirmation - Send Mail as ...`, extraer el link `https://mail.google.com/mail/f-...` del cuerpo, navegarlo, click en input `value="Confirm"` y verificar `Confirmation Success!`.
6. Confirmar en Ajustes > Cuentas que la direccion aparezca en `Send mail as` con `Mail is sent through: smtp.postmarkapp.com` y sin `Pending`.
7. Para enviar desde esa identidad en una ventana nueva de Gmail: en `Redactar`, click en el boton `From` (ej.: `Leandro Sardi <hello@connectionsphere.com>`) y elegir el `menuitem` de `<LOCAL_PART>@<DOMAIN>` antes de completar destinatario/asunto/cuerpo.

## 9. Pruebas de envio en ambos sentidos

- Probar `<LOCAL_PART>@<DOMAIN>` -> destinatario externo: enviar desde Gmail usando el From correcto; confirmar en Postmark que aparece `Sent` y en la casilla destino. Si el destinatario es una cuenta Gmail con filtros de archivado automatico (ej.: la cuenta `@bue.edu.ar` archiva todo lo que no sea de su dominio), buscar con `from:<LOCAL_PART>@<DOMAIN>` o `in:anywhere` en lugar de mirar solo Recibidos.
- Probar destinatario externo -> `<LOCAL_PART>@<DOMAIN>`: enviar desde la otra cuenta y confirmar en el Gmail destino (via Cloudflare Email Routing). Si el dominio destino tuvo MX anteriores, puede demorar el TTL.
- No dar por bueno solo `Send mail as` verificado: siempre verificar que el mensaje de prueba aparezca como `Sent` en Postmark y que llegue a la casilla destino.

## 10. Seguridad y cierre

- NUNCA guardar contrasenas, tokens SMTP, API keys ni cookies en skills ni repositorios.
- Al copiar skills a `~/code1/extras/aurelio/skills`, reemplazar secretos por placeholders (ej.: `<ADSPOWER_API_KEY>`) y revisar el diff antes del push.
- Hacer commit con el link del issue y pushear; cerrar el issue solo si reenvio entrante y Send mail as quedaron verificados.
