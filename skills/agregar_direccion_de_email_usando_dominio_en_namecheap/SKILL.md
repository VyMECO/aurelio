---
name: agregar_direccion_de_email_usando_dominio_en_namecheap
description: Agregar una direccion de email de un dominio registrado en NameCheap con reenvio entrante via Cloudflare Email Routing, verificacion del dominio en Postmark y envio desde Gmail ("Send mail as" con SMTP Postmark); incluye cambio de nameservers en NameCheap, preservacion de reenvio web y pruebas de ida y vuelta.
---

# Agregar direccion de email usando un dominio en NameCheap (Cloudflare + Postmark + Gmail)

Objetivo: crear `usuario@dominio` con reenvio entrante a una casilla Gmail y agregarla como identidad de envio en Gmail, para dominios cuyo registrador es NameCheap.

## Entradas

- `<PROFILE_ID>`: perfil AdsPower (ej.: `k1k2aq14`).
- `<DOMAIN>`: dominio en NameCheap (ej.: `tribeboosters.com`).
- `<LOCAL_PART>`: direccion a crear (ej.: `leandro`).
- `<DESTINATION_EMAIL>`: casilla Gmail destino (ej.: `sardi.leandro.daniel@gmail.com`).
- `<CF_ACCOUNT_ID>`: cuenta Cloudflare (ej.: `c49eb6d3622bb97e0160c7c62999b1f8`, cuenta `ConnectionSphere`).
- `<SMTP_TOKEN>`: token SMTP de Postmark (usuario y password de `smtp.postmarkapp.com`, puerto 587 TLS). Reutilizar el token del servidor ConnectionSphere; nunca guardarlo en repositorios.

## Entorno

- `ruby-adspower-mcp`: `/home/leandro/code1/extras/ruby-adspower-mcp/bin/ruby-adspower-mcp` (JSON-RPC por stdio; ejecutar desde ese directorio).
- Env desde `/home/leandro/code1/.env`: `ADSPOWER_API_KEY`, `ADSPOWER_HOST`, `ADSPOWER_PORT`, `ADSPOWER_HEADLESS`; nunca imprimir valores.
- ChromeDriver del perfil: anteponer al `PATH` la carpeta de `data.webdriver` de la API de AdsPower (ej.: `/home/leandro/.config/adspower_global/cwd_global/chrome_157`).
- Usar `driver.manage.timeouts.page_load = 25` y rescatar timeouts.
- Perfil logueado en Gmail, Cloudflare (cuenta ConnectionSphere) y Postmark; si un perfil queda `Active` pero `cannot connect to chrome`, hacer `stop` via API, esperar 4s y `start` nuevamente.
- Antes de cada workflow, si hay varias ventanas, buscar el handle por URL (`driver.window_handles.find { |h| driver.switch_to.window(h); driver.current_url.include?("...") }`). Si `attach_session` dice "Profile is not running", iniciar el perfil via API.

## 1. Acceder a NameCheap y relevar el dominio

1. Loguearse en `https://www.namecheap.com/myaccount/login/?ReturnUrl=%2fDomains%2fDomainControlPanel%2f<DOMAIN>`.
2. Credenciales: fila `NameCheap` del Google Sheet de credenciales. El campo usuario del Sheet puede traer el email, pero el login de NameCheap usa el **username** de la cuenta (ej.: `LeandroSardi`), no necesariamente el email.
3. En esta pagina los `send_keys` de Selenium pueden no persistir valores (especialmente en ASP.NET/JS); usar JS para setear los inputs visibles `.nc_username` / `.nc_password` (o `input[name=LoginUserName]` / `input[name=LoginPassword]` visibles), disparar eventos `input/change/keyup/blur` y hacer click por JS en el boton visible `input[type=submit]` (boton `...LoginButton`). Evitar `input.nc_username` si hay inputs ocultos duplicados: filtrar `offsetParent !== null`.
4. Ir a `https://ap.www.namecheap.com/Domains/DomainControlPanel/<DOMAIN>` (el panel muestra NAMESERVERS, REDIRECT DOMAIN, REDIRECT EMAIL, Parking Page).
5. Relevar DNS actual antes de tocar nada con `dig` (o desde la pagina):
   - Tipico de NameCheap BasicDNS: `A @ 192.64.119.188`, `CNAME www parkingpage.namecheap.com`, `MX eforward1..5.registrar-servers.com`, `TXT v=spf1 include:spf.efwd.registrar-servers.com ~all`, `NS dns1/dns2.registrar-servers.com`.
   - Revisar si hay `REDIRECT DOMAIN` configurado (ej.: `dominio -> http://www.dominio/`) y `Parking Page ON`. Guardar el destino exacto para recrearlo en Cloudflare.
   - No copiar los MX viejos de NameCheap (Email Forwarding) a Cloudflare.

## 2. Crear la zona en Cloudflare

1. Navegar a `https://dash.cloudflare.com/<CF_ACCOUNT_ID>/domains/overview` (asegura sesion y origen para fetch).
2. Crear la zona via API interna de dashboard usando `credentials:"include"` y header `X-Cross-Site-Security: dash`:

```json
POST https://dash.cloudflare.com/api/v4/zones
{"name":"<DOMAIN>","account":{"id":"<CF_ACCOUNT_ID>"},"type":"full","jump_start":false}
```

   Guardar `<ZONE_ID>`. Los nameservers asignados suelen ser `donovan.ns.cloudflare.com` y `gene.ns.cloudflare.com`. Si no se parsea la respuesta completa, leer el `id` y `name_servers` del texto/ respuesta; guardarlos.
3. Navegar a `https://dash.cloudflare.com/<CF_ACCOUNT_ID>/<DOMAIN>/select-plan`; click en `Select plan` del plan **Free** (si el click normal no toma, usar `Array.from(document.querySelectorAll('button')).find(...).click()`).
4. En `manual-entry`, click en `Continue to activation` (puede requerir JS click); en el modal de proxy elegir `I'll do this later`; luego en `nameserver-directions` esperar a cambiar los NS en NameCheap.
5. Crear los registros DNS iniciales via `POST /api/v4/zones/<ZONE_ID>/dns_records`:
   - `A @` al IP del parking/forwarding de NameCheap (ej.: `192.64.119.188`) con `proxied: true` SOLO si se va a recrear el Redirect Rule del apex (necesario para que las reglas corran en el edge). Si no se requiere redirect, respetar el comportamiento original.
   - `CNAME www -> parkingpage.namecheap.com` con `proxied: false` para preservar la parking page.
   - No copiar MX viejos; si se quiere preservar SPF se puede editar luego, pero Cloudflare Email Routing agregara su propio TXT SPF.

## 3. Recrear el reenvio web (si existia) en Cloudflare

Si el panel de NameCheap tenia `REDIRECT DOMAIN` para el apex (ej.: `dominio -> http://www.dominio/`):

1. Asegurar `A @` proxied true.
2. Crear ruleset `http_request_dynamic_redirect` via API (`POST /api/v4/zones/<ZONE_ID>/rulesets`):

```json
{
  "name":"default","kind":"zone","phase":"http_request_dynamic_redirect",
  "rules":[{
    "action":"redirect",
    "action_parameters":{"from_value":{"status_code":301,
      "target_url":{"expression":"concat(\"http://www.<DOMAIN>\", http.request.uri.path)"},
      "preserve_query_string":true}},
    "expression":"(http.host eq \"<DOMAIN>\")",
    "description":"Redirect apex <DOMAIN> to www.<DOMAIN>",
    "enabled":true
  }]
}
```

3. Probar con `curl -s -o /dev/null -D - http://<DOMAIN>/foo` que devuelva `301` con `Location: http://www.<DOMAIN>/foo`.

## 4. Cambiar nameservers en NameCheap

1. En `https://ap.www.namecheap.com/Domains/DomainControlPanel/<DOMAIN>` buscar el `<select>` de nameservers (opciones: `0 Namecheap BasicDNS`, `1 BackupDNS`, `2 Web Hosting DNS`, `3 Custom DNS`) y seleccionar Custom DNS: setear `value='3'` y disparar `change`.
2. Apareceran inputs `#record0` (`Nameserver 1`) y `#record1` (`Nameserver 2`) y anchor `a.save`. En NameCheap los `send_keys` pueden no actualizar Angular; setear `value` via JS y disparar `input/change/keyup/blur` para que las clases pasen a `ng-valid` (verificar `className`).
3. Hacer click en `a.save` con JS (`el.click()`); el click con ActionChains puede no dispararlo. Verificar que el texto del panel cambie a `ADD NAMESERVER` y que los warnings de REDIRECT indiquen "You can create redirects via your DNS provider...".
4. Verificar propagacion: `dig +short @8.8.8.8 NS <DOMAIN>` debe devolver los dos NS de Cloudflare (1.1.1.1 puede tener cache). Poll hasta que `GET /api/v4/zones/<ZONE_ID>` devuelva `status: "active"`; si hace falta, navegar a `https://dash.cloudflare.com/<CF_ACCOUNT_ID>/<DOMAIN>/nameserver-directions` y click en `I updated my nameservers`.
5. Verificar que el redirect web recreado siga respondiendo; si el A quedo proxied, esperar/forzar Universal SSL y probar con `curl --resolve`.

## 5. Activar Cloudflare Email Routing

Con la zona activa:

1. Obtener los registros DNS requeridos: `GET /api/v4/zones/<ZONE_ID>/email/routing/dns`.
2. Crear los faltantes via `POST /api/v4/zones/<ZONE_ID>/dns_records` (MX `route1/2/3.mx.cloudflare.net`, TXT DKIM `cf2024-1._domainkey.<DOMAIN>`, TXT SPF `v=spf1 include:_spf.mx.cloudflare.net ~all`). Comparar por `type`+`name` para no duplicar.
3. Activar: `POST /api/v4/zones/<ZONE_ID>/email/routing/enable` (body `{}`) -> debe devolver `enabled: true`.
4. Verificar que `<DESTINATION_EMAIL>` exista `verified` en `GET /api/v4/accounts/<CF_ACCOUNT_ID>/email/routing/addresses` (es account-wide; normalmente ya esta verificado).
5. Crear la regla personalizada:

```json
POST /api/v4/zones/<ZONE_ID>/email/routing/rules
{"name":"","enabled":true,"priority":0,
 "matchers":[{"type":"literal","field":"to","value":"<LOCAL_PART>@<DOMAIN>"}],
 "actions":[{"type":"forward","value":["<DESTINATION_EMAIL>"]}]}
```

6. Habilitar catch-all (patron de connectionsphere.com):

```json
PUT /api/v4/zones/<ZONE_ID>/email/routing/rules/catch_all
{"name":"","enabled":true,"matchers":[{"type":"all"}],
 "actions":[{"type":"forward","value":["<DESTINATION_EMAIL>"]}]}
```

7. Verificar MX/SPF publicos: `dig MX <DOMAIN> @8.8.8.8` y `dig TXT <DOMAIN> @8.8.8.8`.

## 6. Verificar el dominio en Postmark

Sin dominio verificado en Postmark, Gmail puede mostrar `Send mail as` verificado pero Postmark descarta los envios (el SMTP acepta y luego no aparece en outbound; el API devuelve ErrorCode 400 "not a Sender Signature").

1. Entrar a Postmark (`https://account.postmarkapp.com/signature_domains`); el usuario esta en la fila `PostMark` del Google Sheet. Si no hay sesion, el login se hace con usuario/password del Sheet (el email de recuperacion llega a `hello@connectionsphere.com`, redirigido a Gmail; el formulario de reset usa reCAPTCHA de imagenes).
2. Limite de Postmark: 5 dominios por cuenta. Si ya hay 5 (ej.: connectionsphere.com, leadshype.com, massprospecting-info.com, massprospecting.com, vymeco.com), eliminar un dominio viejo sin uso (verificar antes con `GET https://api.postmarkapp.com/messages/outbound?count=500` y agregar por dominio de `From`: massprospecting-info.com tenia 0 mensajes). La eliminacion se hace en `signature_domains` -> link Delete del dominio -> `confirm_delete` -> input `value="Delete domain"`.
3. Agregar dominio: `https://account.postmarkapp.com/signature_domains/initialize_verification`; setear `#name` via JS (`input/change`) y click JS en `input[type=submit]` (Selenium send_keys puede no funcionar).
4. En la pagina del nuevo dominio (`/signature_domains/<id>`) extraer del texto:
   - Hostname DKIM `<timestamp>pm._domainkey`
   - Value `k=rsa;p=...`
5. Crear en Cloudflare:
   - TXT `<hostname>.<DOMAIN>` con el valor DKIM (`proxied:false`).
   - CNAME `pm-bounces.<DOMAIN> -> pm.mtasv.net` (`proxied:false`).
6. En la pagina del dominio en Postmark hacer click en los anchors `a.js-dns-verify` via JS (el modal de Pendo bloquea el click normal). Si DKIM tarda en propagar, reintentar tras unos segundos; confirmar `DKIM Verified` y `Return-Path Verified`.
7. Postmark indica que ya no exige SPF DNS propio; el SPF de Cloudflare puede quedar. Si se quiere incluir Postmark: `v=spf1 include:_spf.mx.cloudflare.net include:spf.mtasv.net ~all`.
8. Verificar despues que `GET https://api.postmarkapp.com/messages/outbound` muestre los envios con `From: <LOCAL_PART>@<DOMAIN>` y `Status: Sent`.

## 7. Agregar Send mail as en Gmail

1. En el perfil `<PROFILE_ID>` navegar a `https://mail.google.com/mail/u/0/#settings/accounts` y click en `Add another email address` (habilitar popups para mail.google.com si hace falta).
2. En el popup (`view=cf`): `#cfn` = `Leandro Sardi`; `#focus` = `<LOCAL_PART>@<DOMAIN>`; click `#bttn_sub` (`Next Step`).
3. Formulario SMTP: `input[name=cfss]` = `smtp.postmarkapp.com`, puerto `587`, `input[name=cfsl]` = `<SMTP_TOKEN>`, `input[name=cfsw]` = `<SMTP_TOKEN>`, TLS seleccionado, click `#focus` (`Add Account »`).
4. Esperar el correo `Gmail Confirmation - Send Mail as <LOCAL_PART>@<DOMAIN>` en Gmail (llega via Cloudflare Email Routing). Abrirlo, extraer del cuerpo el link `https://mail.google.com/mail/f-...`, navegarlo, click en input `value="Confirm"` y confirmar `Confirmation Success!`.
5. Verificar en Ajustes > Cuentas que aparezca en `Send mail as` con `smtp.postmarkapp.com` y sin `Pending`.

## 8. Pruebas de envio y recepcion (ida y vuelta)

1. **Salida:** en Gmail, `Redactar` -> click en el boton `From` (se abre un menu `div[role=menuitem]` con todas las identidades) -> elegir `Leandro Sardi <LOCAL_PART@DOMAIN>`; completar destinatario `<EXTERNAL_EMAIL>` (ej.: `leandro.sardi9@bue.edu.ar`), asunto y cuerpo; enviar. Confirmar en Postmark `GET /messages/outbound?fromemail=<LOCAL_PART>%40<DOMAIN>` que figura `Sent`.
2. Confirmar recepcion en la cuenta `<EXTERNAL_EMAIL>` (ej.: perfil `k1b5vy9c` para `@bue.edu.ar`). Ojo: esa cuenta tiene filtro que **archiva automaticamente** los correos que no vienen de `@bue.edu.ar`; buscar con `from:<LOCAL_PART>@<DOMAIN>` o `in:anywhere` (no mirar solo Recibidos).
3. **Entrada:** desde la cuenta externa (perfil `k1b5vy9c`) enviar un correo a `<LOCAL_PART>@<DOMAIN>`. En el perfil de Gmail destino verificar que llego a Recibidos (via Cloudflare Email Routing). En Gmail de la cuenta escolar, los campos del dialogo de redaccion pueden estar presentes pero no reportarse `displayed?` en Selenium: buscar el `div[role=dialog]` y usar `driver.find_element(:css, "div[role=dialog] input[aria-label='Destinatarios']")`, `input[name=subjectbox]`, `div[aria-label='Cuerpo del mensaje']`, y click JS en el boton con `aria-label`/`data-tooltip` que contenga `Enviar` o `Send`.
4. Iterar hasta que ambos sentidos lleguen y Postmark marque `Sent`.

## 9. Seguridad y cierre

- NUNCA guardar contrasenas, tokens SMTP, API keys ni cookies en skills ni repositorios.
- Al copiar skills a `~/code1/extras/aurelio/skills`, reemplazar secretos por placeholders (`<ADSPOWER_API_KEY>`, etc.) y revisar el diff antes del push.
- Hacer commit con el link del issue y pushear; cerrar el issue solo si ambos sentidos y la configuracion de Cloudflare/Postmark quedaron verificados.
