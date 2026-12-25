---
name: connectionsphere-login-attempt
description: Intentar login en ConnectionSphere.com con credenciales dadas usando el perfil AdsPower kp1xccc via ruby-adspower-mcp y reportar si fue exitoso o el mensaje de error.
---

# ConnectionSphere login attempt (AdsPower)

## Datos fijos
- Sitio: `https://ConnectionSphere.com` redirige a `https://connectionsphere.com/agency`. Login: `https://connectionsphere.com/login`.
- AdsPower local API: `http://127.0.0.1:50325` (verificar que escuche).
- Env (de `/home/leandro/code1/.env`): `ADSPOWER_API_KEY=54a64a70f64692c131f8bec19e8ec908`, `ADSPOWER_HOST=http://127.0.0.1`, `ADSPOWER_PORT=50325`, `ADSPOWER_HEADLESS=false`.
- MCP server (JSON-RPC por stdio): `/home/leandro/code1/extras/ruby-adspower-mcp/bin/ruby-adspower-mcp` (ejecutar con `cd /home/leandro/code1/extras/ruby-adspower-mcp`). El entry `mcp` de `~/.config/kilo/kilo.jsonc` apunta a una ruta inexistente y no expone tools; invocar el bin por stdio.
- Perfil de prueba usado: `k1k2aq14`.

## Selectores
- Form: `form[action="/login"]` method post.
- Email: `#id_email` (name `email`). Password: `#id_password`. Submit: `form[action="/login"] button[type=submit]`.

## Procedimiento exacto (un solo proceso = una sesión; al salir se cierra el browser)
Reemplazar `<EMAIL>` y `<PASSWORD>`, y ejecutar:
```bash
cd /home/leandro/code1/extras/ruby-adspower-mcp
export ADSPOWER_API_KEY=54a64a70f64692c131f8bec19e8ec908 ADSPOWER_HOST=http://127.0.0.1 ADSPOWER_PORT=50325 ADSPOWER_HEADLESS=false
printf '%s\n' \
'{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"adspower.start_session","arguments":{"profile_id":"kp1xccc","headless":false}}}' \
'{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"adspower.run_workflow","arguments":{"profile_id":"kp1xccc","code":"driver.navigate.to(\"https://connectionsphere.com/login\"); sleep 1; driver.find_element(:id, \"id_email\").clear; driver.find_element(:id, \"id_email\").send_keys(\"<EMAIL>\"); driver.find_element(:id, \"id_password\").clear; driver.find_element(:id, \"id_password\").send_keys(\"<PASSWORD>\"); driver.find_element(:css, \"form[action=\\\"/login\\\"] button[type=submit]\").click; sleep 3; {url: driver.current_url, title: driver.title, text: driver.find_element(:tag_name, \"body\").text[0..2000], alerts: driver.find_elements(:css, \".alert, .flash, .error, .notice, #error, .error-message\").map { |e| e.text }}"} }}' \
| timeout 240 ruby bin/ruby-adspower-mcp
```

## Verificación
- Leer `result.result` del workflow: `:url`, `:text`, `:alerts`.
- Fallo: URL `.../login?err=...` y alert tipo `Email not found.` -> reportar URL + mensaje.
- Éxito: URL distinta de `/login` sin `err=`.

## Limpieza opcional / otros tools
- Tool names: `adspower.start_session`, `adspower.attach_session`, `adspower.stop_session`, `adspower.navigate`, `adspower.dom_snapshot`, `adspower.execute_script`, `adspower.run_workflow`.
- `profile_id` requerido en cada tool. Para inspeccionar la página: `adspower.execute_script` o `adspower.dom_snapshot`.
