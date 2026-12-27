---
name: acceder-a-cuenta-de-proveedor
description: Iniciar sesion en la cuenta de cualquier proveedor usando sus credenciales de un Google Sheet, el perfil AdsPower indicado y ruby-adspower-mcp; resolver verificaciones por Gmail y marcar la columna "Agregado" como "Si" en el Sheet.
---

# Acceder a la cuenta de un proveedor (generico)

Automatiza el acceso a la cuenta de un proveedor cualquiera (GoDaddy, NameCheap, Cloudflare, etc.) combinando AdsPower, Google Sheets y Gmail dentro del mismo perfil de navegador.

## Entradas del skill

Reemplazar antes de ejecutar:

- `<PROFILE_ID>`: perfil AdsPower a usar (ej.: `k1k2aq14`).
- `<SPREADSHEET_URL>`: URL del Google Sheet de credenciales.
- `<PROVIDER_NAME>`: nombre del proveedor tal como figura en la columna `Name` del Sheet.
- `<LOGIN_URL>`: opcional; si falta, usar la columna `URL` del Sheet o el portal de login oficial del proveedor.

## Requisitos y entorno

- `ruby-adspower-mcp`: `/home/leandro/code1/extras/ruby-adspower-mcp/bin/ruby-adspower-mcp` (JSON-RPC por stdio; ejecutar con `cd /home/leandro/code1/extras/ruby-adspower-mcp`).
- Variables desde `/home/leandro/code1/.env`: `ADSPOWER_API_KEY`, `ADSPOWER_HOST`, `ADSPOWER_PORT`, `ADSPOWER_HEADLESS`. No escribir sus valores en archivos del repo ni en la salida final.
- AdsPower Local API activa (verificar `GET http://127.0.0.1:50325/status`).
- El navegador del perfil ya debe estar logueado en la cuenta de Gmail de Leandro para leer verificaciones y el Google Sheet.

## 1. Iniciar el perfil y resolver ChromeDriver

1. Verificar el perfil: `GET http://127.0.0.1:50325/api/v1/browser/active?user_id=<PROFILE_ID>`.
2. Si esta `Inactive`, iniciarlo con la API local (`/api/v1/browser/start?user_id=<PROFILE_ID>&headless=0`) o con `adspower.start_session`. Si el MCP devuelve `AggregateError`, iniciar el perfil por API y usar `adspower.attach_session`.
3. Si Selenium falla con `This version of ChromeDriver only supports Chrome version X` / `Current browser version is Y`, anteponer al `PATH` la carpeta del ChromeDriver que corresponda al perfil. La API de AdsPower devuelve la ruta en `data.webdriver` (ej.: `/home/leandro/.config/adspower_global/cwd_global/chrome_<version>`). No reemplazar binarios del sistema.
4. Cada invocacion del MCP es un proceso nuevo; el estado del navegador se conserva en el perfil, pero el `driver` solo vive dentro de la misma invocacion.

## 2. Leer credenciales desde el Google Sheet

Abrir el Sheet con el perfil y leer las celdas mediante el endpoint CSV autenticado, porque la UI renderiza canvas:

```ruby
driver.navigate.to("<SPREADSHEET_URL>")
sleep 4
js = <<~JS
  var cb = arguments[arguments.length - 1];
  fetch(location.origin + "/spreadsheets/d/<SHEET_ID>/export?format=csv&gid=<GID>")
    .then(function(r){ return r.text(); })
    .then(function(t){ cb(t); })
    .catch(function(e){ cb("ERR " + e); });
JS
csv = driver.execute_async_script(js)
```

- Obtener `<SHEET_ID>` y `<GID>` de la URL del Sheet o del `current_url` tras navegar (el `gid` suele aparecer en la URL final).
- Parsear con `CSV.parse` y buscar la fila cuya columna `Name` coincida con `<PROVIDER_NAME>`.
- Mapeo tipico de columnas: `Name`, `URL`, `Description`, `Agregado k1k2aq14 ?` (columna E), `Email` (usuario/correo/n.º de cliente), `Password`.
- Respetar el valor exacto de cada celda; si hay espacios al inicio o al final, probar primero con `strip` y, si falla, con el valor literal de la celda.
- Si el Sheet tiene varias pestañas, exportar tambien el `.xlsx` (`export?format=xlsx`) y revisar todas las hojas para no omitir credenciales.
- No imprimir credenciales en logs, comentarios, commits ni en el resultado final.

## 3. Hacer login en el sitio del proveedor

1. Navegar a `<LOGIN_URL>` (o al portal de login oficial; usar la columna `URL` del Sheet si es la del sitio).
2. Inspeccionar el formulario antes de completarlo: `input` (id/name/type/aria-label) y botones de login/SSO.
3. Completar usuario/correo y contraseña, enviar y esperar la redireccion o el mensaje de error. Verificar exito por URL final distinta del login y/o saludo/dashboard; si hay error, capturar el texto visible.
4. Si el proveedor ofrece SSO con Google, solo usarlo si el Sheet o el usuario lo indican; no reemplazar la contraseña por SSO por iniciativa propia.

## 4. Verificacion por email (si aplica)

1. Si el proveedor pide codigo o confirmacion, abrir Gmail en el mismo perfil: `https://mail.google.com/mail/u/0/#search/<PROVIDER_NAME>`.
2. Buscar el mail mas reciente del proveedor, extraer codigo o enlace de verificacion y aplicarlo.
3. Volver al sitio del proveedor y confirmar login exitoso.

## 5. Marcar el proveedor como agregado en el Sheet

Solo despues de login exitoso, escribir `Si` en la columna E (`Agregado ... ?`) de la fila del proveedor:

```ruby
nb = driver.find_element(:id, "t-name-box")
nb.click
nb.send_keys([:control, "a"])
nb.send_keys("E<ROW>", :enter) # <ROW> es la fila real del Sheet (fila 1 = encabezado)
sleep 2
driver.action.send_keys("Si").send_keys(:enter).perform
sleep 3
```

Verificar releyendo el CSV y confirmar que la fila del proveedor tiene `Si` en la columna E.

## 6. Seguridad

- NUNCA guardar contrasenas, API keys, cookies ni tokens en `~/.config/kilo/skills`, en `~/code1/extras/aurelio` ni en ningun repositorio.
- Al copiar skills a un repo, reemplazar secretos por placeholders (ej.: `<ADSPOWER_API_KEY>`) y revisar el diff antes de `git push`.
- Cerrar sesion/detach del perfil al terminar si el perfil es de prueba; no dejarlo con sesiones abiertas innecesariamente.

## Plantilla minima de invocacion MCP

```bash
set -a; source /home/leandro/code1/.env; set +a
DRIVER_DIR=$(curl -s "http://127.0.0.1:50325/api/v1/browser/start?user_id=<PROFILE_ID>&headless=0" | python3 -c "import sys,json,os; print(os.path.dirname(json.load(sys.stdin)['data']['webdriver']))")
export PATH="$DRIVER_DIR:$PATH"
cd /home/leandro/code1/extras/ruby-adspower-mcp
python3 - <<'PY' | timeout 240 ruby bin/ruby-adspower-mcp
import json
p = {"profile_id": "<PROFILE_ID>", "headless": False}
print(json.dumps({"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"adspower.attach_session","arguments":p}}))
code = 'driver.navigate.to("<LOGIN_URL>"); sleep 4; {url: driver.current_url, title: driver.title, inputs: driver.find_elements(:css, "input").map { |e| {id: e.attribute("id"), name: e.attribute("name"), type: e.attribute("type")} }}'
print(json.dumps({"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"adspower.run_workflow","arguments":{"profile_id":"<PROFILE_ID>","code":code}}}))
PY
```

## Solucion de problemas

- `session not created: This version of ChromeDriver only supports...`: usar el ChromeDriver del perfil (ver paso 1).
- `AggregateError`: el perfil quedo en estado inconsistente o ya estaba abierto; iniciar por API y usar `attach_session`.
- El CSV devuelve la pagina de edicion en lugar de datos: la sesion no esta autenticada en Google o el `gid` no es valido; navegar al Sheet primero y reintentar el `fetch`.
- `ElementNotInteractableError` al elegir cuenta de Google: usar JS click o esperar a que el popup termine de cargar y cambiar al handle de `accounts.google.com`.
- Credenciales vacias o erroneas: confirmar fila/columna exacta, espacios y si el proveedor espera usuario/n.º de cliente en lugar de correo.
