---
name: agregar_direccion_de_email_usando_dominio_en_godaddy
description: Agregar una direccion de email de un dominio administrado en GoDaddy (reenvio entrante via Email Forwarding de GoDaddy) y configurarla como identidad "Send mail as" en Gmail usando el perfil AdsPower indicado y ruby-adspower-mcp.
---

# Agregar direccion de email usando un dominio en GoDaddy

Objetivo: crear una direccion `usuario@dominio` con reenvio entrante a una casilla de Gmail y luego agregarla como identidad de envio ("Send mail as") en Gmail.

## Entradas

- `<PROFILE_ID>`: perfil AdsPower (ej.: `k1k2aq14`).
- `<DOMAIN>`: dominio en GoDaddy (ej.: `vymeco.com`).
- `<LOCAL_PART>`: parte local a crear (ej.: `leandro`).
- `<DESTINATION_EMAIL>`: casilla de Gmail destino (ej.: `sardi.leandro.daniel@gmail.com`).

## Requisitos y entorno

- `ruby-adspower-mcp`: `/home/leandro/code1/extras/ruby-adspower-mcp/bin/ruby-adspower-mcp` (JSON-RPC por stdio; ejecutar con `cd /home/leandro/code1/extras/ruby-adspower-mcp`).
- Variables desde `/home/leandro/code1/.env`: `ADSPOWER_API_KEY`, `ADSPOWER_HOST`, `ADSPOWER_PORT`, `ADSPOWER_HEADLESS`. No copiar secretos a skills, repos ni salida final.
- Perfil AdsPower logueado en GoDaddy y en Gmail.
- PATH con el ChromeDriver del perfil: la API de AdsPower devuelve la ruta en `data.webdriver` (ej.: `/home/leandro/.config/adspower_global/cwd_global/chrome_157`).

## Paso 0 - Verificar el producto Email Forwarding de GoDaddy

GoDaddy ya no ofrece reenvio gratuito para dominios nuevos; solo funciona si la cuenta tiene un "pack" de Email Forwarding con creditos existentes. Verificar primero con fetch autenticado desde el perfil:

```ruby
# en productivity.godaddy.com (logueado)
js = <<~JS
  var cb = arguments[arguments.length - 1];
  fetch("https://productivity.api.godaddy.com/api/shopper/emailForwardsPacks", {credentials: "include"})
    .then(function(r){ return r.text(); })
    .then(function(t){ cb(t); });
JS
driver.execute_async_script(js)
```

- Si el pack corresponde a otro dominio (el formulario de alta muestra fijo `@<dominio-del-pack>`), NO se puede usarlo para `<DOMAIN>`. Reportar el bloqueo (ver seccion Limitacion conocida).
- Tambien se puede consultar `https://productivity.godaddy.com/#/forwards` (hash route real).

## Paso 1 - Crear el reenvio en GoDaddy

1. Navegar a `https://productivity.godaddy.com/#/forwards`.
2. Hacer click en `Agregar Reenviar` (puede estar tapado por el banner de cookies; usar click por JS).
3. La ruta queda en `#/forwards/add`:
   - Input 1: parte local de la direccion.
   - Dominio fijo: el del pack de Email Forwarding (ej.: `connectionsphere.com`).
   - Input `#id-forwardInfo` (`name="forwardInfo"`): direcciones destino, separadas por coma (hasta 10).
4. Hacer click en `Guardar` (boton `data-eid="productivity.office365.panel.addforwards.save"`).
5. Verificar que la direccion aparezca listada en `#/forwards`.

## Paso 2 - Agregar la identidad "Send mail as" en Gmail

1. Navegar a `https://mail.google.com/mail/u/0/#settings/accounts`.
2. Hacer click en `Add another email address`. Esto abre un popup; si Chrome lo bloquea, habilitar popups para `mail.google.com` en el perfil (Preferences: `profile.default_content_settings.popups = 0` y excepcion `https://mail.google.com:443,*` con setting 1) y reiniciar el perfil.
3. En el popup (`view=cf`):
   - `#cfn`: nombre visible (ej.: `Leandro Sardi`).
   - `#focus`: email `<LOCAL_PART>@<DOMAIN>`.
   - Dejar `Treat as an alias` (`#cfia`) como esta por defecto.
   - Click en `#bttn_sub` (`Next Step`).
4. Gmail pide SMTP: `cfss` (server, sugerido `smtp.<DOMAIN>`), `cfsl` (usuario), `cfsw` (password), radio `sm587` (TLS) y boton `Add Account`. Definir el SMTP real antes de continuar (no inventar credenciales).
5. Gmail envia un email de verificacion a `<LOCAL_PART>@<DOMAIN>`. Como el reenvio entrante debe estar activo antes, el mail llega a `<DESTINATION_EMAIL>`; abrir Gmail y hacer click en el enlace/codigo de verificacion del correo de Google.
6. Verificar en Ajustes > Cuentas que la direccion quede en la lista de `Send mail as` sin "Pending".

## Limitacion conocida (importante)

- La pestana `Reenvío` dentro de `dcc.godaddy.com/...settings?tab=dns` es reenvio de dominio (web), NO reenvio de correo.
- El producto `Email Forwarding` de GoDaddy solo aparece si la cuenta tiene un pack de creditos; los dominios nuevos (ej.: `vymeco.com`) no tienen pack y el formulario de alta de reenvios queda fijo al dominio del pack existente (ej.: `connectionsphere.com`).
- En ese caso no se puede crear `usuario@dominio` desde GoDaddy; documentar el bloqueo en el issue y no marcar la tarea como completada sin resolver el reenvio entrante.

## Seguridad

- No guardar credenciales, API keys, cookies ni tokens en el repo `aurelio` ni en skills.
- Al copiar skills al repo, reemplazar secretos por placeholders antes del commit.
