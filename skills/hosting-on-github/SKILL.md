---
name: hosting-on-github
description: Publicar un sitio estatico de un repositorio GitHub bajo un dominio propio con GitHub Pages y DNS en Cloudflare o GoDaddy; incluye CNAME, registros A/CNAME del apex y www, HTTPS, eliminacion de redirects conflictivos y verificacion de auto-deploy.
---

# Hosting de un sitio estatico en GitHub Pages con dominio propio

Objetivo: servir `<DOMAIN>` desde un repositorio `<ORG>/<REPO>` usando GitHub Pages, de modo que cada push a la rama publicada actualice el sitio automaticamente y con HTTPS valido.

## Entradas

- `<PROFILE_ID>`: perfil AdsPower ya logueado en Cloudflare/GoDaddy/GitHub (ej.: `k1k2aq14`).
- `<ORG>` y `<REPO>`: repositorio del sitio (ej.: `VyMECO/home`).
- `<BRANCH>`: rama publicada, normalmente `main`.
- `<DOMAIN>`: dominio propio (ej.: `vymeco.com`).
- `<DNS_PROVIDER>`: `cloudflare` o `godaddy`.
- `<CF_ACCOUNT_ID>`: cuenta Cloudflare donde esta la zona (opcional si se busca por API).
- `<GITHUB_TOKEN>`: PAT con scope `repo` (y `project` si se va a actualizar el issue). En este host se lee de `~/.config/kilo/kilo.jsonc` con `jq`, nunca se imprime ni se guarda.
- `<ISSUE_URL>`: URL del issue de `VyMECO/all-issues` que documenta la tarea; se usa como unico mensaje de commit.

## Entorno

- AdsPower Local API: `http://127.0.0.1:50325` y variables en `/home/leandro/code1/.env` (`ADSPOWER_API_KEY`, `ADSPOWER_HOST`, `ADSPOWER_PORT`, `ADSPOWER_HEADLESS`); no imprimir valores.
- `ruby-adspower-mcp`: `/home/leandro/code1/extras/ruby-adspower-mcp/bin/ruby-adspower-mcp` (JSON-RPC por stdio; ejecutar desde ese directorio).
- Anteponer al `PATH` la carpeta de `data.webdriver` que devuelve AdsPower (ej.: `/home/leandro/.config/adspower_global/cwd_global/chrome_157`).
- Herramientas: `git`, `curl`, `dig`, `jq`, `openssl`.
- Si la sesion de Cloudflare/GoDaddy expiro, leer credenciales del Google Sheet con el skill `acceder-a-cuenta-de-proveedor`; no volcar credenciales a logs ni archivos.

## 1. Relevar antes de cambiar nada

1. GitHub:
   - `GET https://api.github.com/repos/<ORG>/<REPO>` para confirmar `default_branch` y permisos.
   - `GET https://api.github.com/repos/<ORG>/<REPO>/contents` para ver los archivos (`index.html`, `README.md`).
   - `GET https://api.github.com/repos/<ORG>/<REPO>/pages`: si devuelve 404, Pages todavia no esta activo.
2. DNS publico (guardar salida como snapshot):
   ```bash
   dig +short NS <DOMAIN> @1.1.1.1
   dig +short A <DOMAIN> @1.1.1.1
   dig +short AAAA <DOMAIN> @1.1.1.1
   dig +short CNAME www.<DOMAIN> @1.1.1.1
   dig +short MX <DOMAIN> @1.1.1.1
   dig +short TXT <DOMAIN> @1.1.1.1
   ```
   - Si los NS ya apuntan a Cloudflare, no cambiar nameservers en el registrador (aunque el dominio este registrado en GoDaddy).
   - Revisar si hay CAA: `dig +short CAA <DOMAIN> @1.1.1.1`. Si existe CAA sin `letsencrypt.org`, agregar `0 issue "letsencrypt.org"`.
3. Redirects existentes:
   - En Cloudflare, revisar `GET /api/v4/zones/<ZONE_ID>/rulesets` y la fase `http_request_dynamic_redirect`, y `GET /api/v4/zones/<ZONE_ID>/pagerules`.
   - Un redirect del apex/`www` hacia otro dominio (ej.: redirect de GoDaddy recreado en Cloudflare) tapa el sitio nuevo; identificar la regla exacta y preservar el resto.
4. Email Routing (si existe): `GET /api/v4/zones/<ZONE_ID>/email/routing`, `/email/routing/rules` y `/email/routing/dns`. Los MX/DKIM/SPF y `pm-bounces` deben quedar intactos.

## 2. Preparar el repositorio con `CNAME`

```bash
git clone https://github.com/<ORG>/<REPO>.git /home/leandro/code1/<REPO>
cd /home/leandro/code1/<REPO>
printf '%s\n' '<DOMAIN>' > CNAME
git add CNAME
git commit -m "<ISSUE_URL>"
git push origin <BRANCH>
```

- `CNAME` lleva solo el dominio, sin `https://` ni barra final.
- No modificar `index.html` en este paso.

## 3. Configurar GitHub Pages por API

Con el token leido sin exponerlo (ej.: `TOKEN=$(jq -r '.mcp.github.environment.GITHUB_PERSONAL_ACCESS_TOKEN' ~/.config/kilo/kilo.jsonc)`):

```bash
curl -s -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -H "X-GitHub-Api-Version: 2022-11-28" \
  https://api.github.com/repos/<ORG>/<REPO>/pages \
  -d '{"source":{"branch":"<BRANCH>","path":"/"},"build_type":"legacy","cname":"<DOMAIN>"}'
```

- Si Pages ya existe, usar `PUT` al mismo endpoint con `cname`, `source` y `https_enforced`.
- Si devuelve 422 por verificacion de dominio, leer el nombre y valor del TXT `_github-pages-challenge-...` que indica la respuesta, crearlo en el proveedor DNS y reintentar.
- Fallback por UI (perfil AdsPower): `https://github.com/<ORG>/<REPO>/settings/pages` -> `Deploy from a branch` -> rama `<BRANCH>` y carpeta `/` -> `Save` -> `Custom domain` = `<DOMAIN>` -> `Save` -> `Enforce HTTPS` cuando el certificado este listo.
- Verificar build: `GET /repos/<ORG>/<REPO>/pages/builds/latest` hasta que `status` sea `built`; `GET /repos/<ORG>/<REPO>/pages` debe mostrar `cname: <DOMAIN>`.

## 4. Cloudflare: snapshot y cambios de DNS/redirects

### Acceso via navegador AdsPower

1. Iniciar/adjuntar el perfil `<PROFILE_ID>` con `ruby-adspower-mcp` (`adspower.attach_session` o `adspower.run_workflow`) y navegar a `https://dash.cloudflare.com/<CF_ACCOUNT_ID>/home`. El fetch debe ejecutarse en una pestana de `dash.cloudflare.com` (mismo origen).
2. Obtener el zone id: `GET /api/v4/zones?name=<DOMAIN>`.
3. **Importante:** la app del dashboard parchea `window.fetch` y agrega sola `X-Cross-Site-Security: dash`. No incluir ese header manualmente en `fetch` desde la pagina: un header duplicado hace que Cloudflare WAF responda 403 HTML `Sorry, you have been blocked`. Si se llama a la API desde fuera del navegador (curl/otro origen), ahi si agregar `X-Cross-Site-Security: dash`.
4. Guardar snapshot local en `/tmp` de `dns_records`, `rulesets`, `pagerules`, `email/routing` y reglas de email antes de mutar.

Patron verificado de llamada (sin header manual y con body como argumento):

```ruby
driver.navigate.to("https://dash.cloudflare.com/<CF_ACCOUNT_ID>/home")
sleep 4
def cf_req(driver, method, path, body_str = nil)
  js = <<~JS
    var cb = arguments[arguments.length - 1];
    fetch(#{path.inspect}, {
      credentials: 'include',
      method: '#{method}',
      headers: (arguments.length > 1 ? {'Content-Type':'application/json'} : undefined),
      body: (arguments.length > 1 ? arguments[0] : undefined)
    }).then(function(r){ return r.text().then(function(t){ return {status:r.status, body:t}; }); })
      .then(function(x){ cb(x); }).catch(function(e){ cb({err:String(e)}); });
  JS
  driver.execute_async_script(js, body_str)
end
base = "/api/v4/zones/<ZONE_ID>"
cf_req(driver, 'GET', base + "/dns_records?per_page=200")
cf_req(driver, 'POST', base + "/dns_records", {type:'A', name:'<DOMAIN>', content:'185.199.108.153', ttl:1, proxied:false}.to_json)
```

- En Selenium `execute_async_script`, el callback es el ultimo argumento; el body va como argumento `arguments[0]`, no como `arguments[1]`.
- Si el `fetch` se ejecuta en otra pestana (ej.: Postmark), una ruta relativa devuelve 404 de ese sitio; volver a navegar a `dash.cloudflare.com` antes de cada lote.

### Cambios DNS

1. Reemplazar los registros `A` del apex por los cuatro de GitHub Pages, todos `proxied: false`:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
2. Crear/actualizar `CNAME www` -> `<ORG>.github.io` (minusculas), `proxied: false`.
3. No tocar MX, TXT (SPF, DKIM, `google-site-verification`), `pm-bounces`, `_domainconnect`, ni subdominios ajenos.
4. Verificar que Email Routing sigue `enabled: true`, `status: "ready"`.

### Quitar redirect conflictivo

- Si el ruleset `http_request_dynamic_redirect` contiene solo la regla que redirige `<DOMAIN>`/`www.<DOMAIN>` a otro destino, eliminarlo con `DELETE /api/v4/zones/<ZONE_ID>/rulesets/<RULESET_ID>` (o actualizar sus reglas dejando las ajenas). Verificar luego que `GET .../rulesets/phases/http_request_dynamic_redirect/entrypoint` devuelva 404 (sin entrypoint) o que no quede ninguna regla que matchee el dominio.
- Si queda un redirect cacheado, purgar cache: `POST /api/v4/zones/<ZONE_ID>/purge_cache` con `{"purge_everything":true}`.

### GoDaddy

- Si el dominio esta registrado en GoDaddy pero sus NS ya son `*.ns.cloudflare.com` (verificado con `dig NS`), **no** cambiar nameservers ni cargar registros en GoDaddy. El reenvio web viejo de GoDaddy deja de aplicar al migrar los NS; el redirect activo vive en Cloudflare y se quita alli.
- Si los NS siguen siendo de GoDaddy, crear alli los 4 registros `A` y el `CNAME www` hacia `<ORG>.github.io`, o migrar la zona a Cloudflare siguiendo `agregar_direccion_de_email_usando_dominio_en_godaddy`.

## 5. Verificar DNS, contenido y HTTPS

```bash
curl -s 'https://dns.google/resolve?name=<DOMAIN>&type=A' | jq -c '.Answer'
curl -s 'https://dns.google/resolve?name=www.<DOMAIN>&type=CNAME' | jq -c '.Answer'
curl -sI http://<DOMAIN>/
curl -s http://<DOMAIN>/ | diff - <(git show origin/<BRANCH>:index.html)
```

- `http://<DOMAIN>/` debe responder 200 con el contenido de `index.html` (no un redirect a otro dominio).
- HTTPS: inicialmente GitHub puede presentar el certificado comodin `*.github.io` (`subject=CN = *.github.io`) hasta emitir el certificado Let's Encrypt del dominio. Comprobar con:
  ```bash
  echo | openssl s_client -servername <DOMAIN> -connect <DOMAIN>:443 2>/dev/null | openssl x509 -noout -subject -issuer -dates
  ```
- Cuando el certificado ya cubra `<DOMAIN>`, activar HTTPS forzado:
  ```bash
  curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H "Accept: application/vnd.github+json" \
    https://api.github.com/repos/<ORG>/<REPO>/pages -d '{"https_enforced":true}'
  ```
  Si responde 404 `The certificate does not exist yet`, esperar y reintentar (la emision puede demorar varios minutos). Luego confirmar `http://<DOMAIN>` y `http://www.<DOMAIN>` redirigen a `https://<DOMAIN>` y `https://<DOMAIN>/` sirve el HTML con cadena de certificado valida.

## 6. Probar auto-deploy (push -> sitio actualizado)

1. Agregar un marcador temporal a `index.html` (ej.: `<!-- pages-test -->`), commit con mensaje `<ISSUE_URL>` y push a `<BRANCH>`.
2. Esperar el build: `GET /repos/<ORG>/<REPO>/pages/builds/latest` hasta `status: built`.
3. Verificar en `https://<DOMAIN>/` que aparezca el marcador. GitHub Pages envia `Cache-Control: max-age=600` (~10 min): si el CDN sigue sirviendo la version previa, reintentar con query distinta o esperar a que expire/refresque; no hay purge manual del CDN de Pages.
4. Revertir el marcador con otro commit/push con el mismo mensaje `<ISSUE_URL>` y confirmar que el contenido vuelve a ser identico al original (`diff`/hash) y no queda rastro.

Respuesta a "se actualiza inmediatamente": si hay deploy automatico en cada push a la rama publicada, pero la latencia tipica es ~30 s–2 min de build y el CDN de Pages puede cachear hasta ~10 min (`max-age=600`). Para cambios verdaderamente instantaneos haria falta otro hosting/CDN o invalidacion controlada; en GitHub Pages no se puede purgar el cache a demanda.

## 7. Seguridad y cierre

- Nunca guardar tokens, cookies, contrasenas ni API keys en skills, repositorios, issues ni logs.
- Todos los commits llevan como unico mensaje `<ISSUE_URL>`.
- Actualizar el issue con commits, validaciones, latencia/cache y nombre del skill; cerrar solo si HTTPS, contenido y auto-deploy quedaron verificados.

## Solucion de problemas

- **403 HTML `Sorry, you have been blocked` al mutar DNS en Cloudflare**: header `X-Cross-Site-Security` duplicado al definirlo manualmente en `fetch` dentro de `dash.cloudflare.com`; omitirlo y dejar que el interceptor del dashboard lo agregue.
- **400 `Request body is invalid` (code 9207)**: el body no se paso como argumento en `execute_async_script`; usar `arguments[0]` y callback como ultimo argumento.
- **404 desde `fetch` (pagina de otro sitio)**: la pestana actual no es `dash.cloudflare.com`; navegar de nuevo antes de hacer fetch relativo.
- **422 / domain challenge al configurar Pages**: crear el TXT `_github-pages-challenge-...` indicado por la respuesta de GitHub y esperar propagacion.
- **404 `The certificate does not exist yet`**: el certificado Let's Encrypt aun no fue emitido; verificar DNS apex/www apuntando a GitHub Pages (DNS only), ausencia de CAA que bloquee `letsencrypt.org`, ausencia de redirect y reintentar.
- **Redirect residual a otro dominio**: revisar rulesets de fase `http_request_dynamic_redirect`, legacy page rules, registros proxied y purgar cache de Cloudflare.
- **CDN de Pages muestra version previa**: `Cache-Control: max-age=600`; esperar o pedir con query distinta en pruebas; para clientes finales puede demorar hasta ~10 min sin recarga forzada.
