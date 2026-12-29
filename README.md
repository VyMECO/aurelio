# aurelio

Configuración versionada de Kilo para el ecosistema Aurelio
(Autonomous Company Operating System).

Este repositorio se instala en `~/.config/kilo` mediante el op `kilo.install`
de BlackOps, ejecutado junto con `mysaas.install.ubuntu_22_04.base.op` y
`mysaas.install.ubuntu_22_04.adspower.op` desde la lista `install_ops` del nodo.

## Contenido

| Archivo | Descripción |
|---|---|
| `kilo.jsonc` | Configuración principal de Kilo: modelo, agentes, MCPs y permisos. |
| `INSTRUCTIONS.md` | Personalidad y comportamiento del agente (Aurelio). |
| `skills/` | Skills personalizadas disponibles para el agente. |
| `.gitignore` | Excluye node_modules, lockfiles, `agent-manager.json`, etc. |
| `.bash-permission-migrated` | Marcador interno de migración de permisos. |

## Instalación con `saas`

La instalación se declara en la lista `install_ops` del nodo de
[BlackOps](https://github.com/VyMECO/blackops) y se ejecuta con `saas install`:

1. `mysaas.install.ubuntu_22_04.base.op` (Ubuntu 20.04: `mysaas.install.ubuntu_20_04.base.op`):
   paquetes base, RVM, Ruby 3.1.2 y Bundler.
2. `mysaas.install.ubuntu_22_04.adspower.op` (Ubuntu 20.04: `mysaas.install.ubuntu_20_04.adspower.op`):
   AdsPower Local API y `chromedriver` (necesarios para el MCP `ruby-adspower-mcp`).
3. `kilo.install`: Kilo CLI, Node.js 20.x, configuración `~/.config/kilo`,
   credenciales, `ruby-adspower-mcp` y, en `kilo_mode=vps`, el servicio `kilo-serve.service`.

`kilo.install` no instala Ruby ni AdsPower: reutiliza lo instalado por los dos ops previos.

`kilo.install`:

- Instala Kilo CLI en `~/.kilo/bin/kilo` y lo expone en `/usr/local/bin/kilo`.
- Clona o actualiza `VyMECO/aurelio` en `~/.config/kilo`.
- Reemplaza el mergetag `!!github_personal_access_token` en `kilo.jsonc` por el PAT
  indicado y falla si queda algún `!!` sin resolver.
- Guarda la API key de DeepSeek en `~/.local/share/kilo/auth.json` (modo 600).
- Instala Node.js 20.x (requerido por el MCP de GitHub vía `npx`).
- Verifica Ruby 3.1.2 (instalado por `base.op`), instala Bundler 2.3.7, clona
  `ruby-adspower-mcp` y escribe `~/code1/.env` y `~/code1/ruby-adspower-mcp/.env`
  con la API key de AdsPower (modo 600).
- `kilo_mode=vps`: crea y habilita `kilo-serve.service` con
  `KILO_SERVER_PASSWORD` en `~/.kilo/server-password` (modo 600).
- `kilo_mode=workstation`: detiene y elimina `kilo-serve.service` si existe.

Crea el usuario `ssh_username` si no existe.

### Parámetros

| Parámetro | Descripción |
|---|---|
| `ssh_username` | Usuario Linux dueño de la instalación. |
| `github_personal_access_token` | PAT de GitHub para el MCP de GitHub. |
| `adspower_api_key` | API key de AdsPower Local API. |
| `deepseek_api_key` | API key de DeepSeek. |
| `kilo_mode` | `workstation` (máquina local) o `vps` (servidor headless). |
| `kilo_serve_port` | Puerto TCP local para `kilo serve` en modo `vps` (ej. `4096`). |

Los ops se ejecutan como root: con `sudo` en local o con `--root` por SSH en una VPS.

### Nodo local (workstation)

El nodo local usa `LOCAL_IP`, `kilo_mode => 'workstation'` y no crea
`kilo-serve.service`:

```ruby
LOCAL_IP = '127.0.0.1'

BlackOps.add_node({
  :name => 'localkilo',
  :ip => LOCAL_IP,
  :ssh_username => 'leandro',
  :ssh_port => 22,
  :ssh_password => '<ssh_password>',
  :ssh_root_password => '<root_password>',
  :github_personal_access_token => '<github_pat>',
  :adspower_api_key => '<adspower_api_key>',
  :deepseek_api_key => '<deepseek_api_key>',
  :kilo_mode => 'workstation',
  :kilo_serve_port => '4096',
  :install_ops => [
    'mysaas.install.ubuntu_22_04.base.op',
    'mysaas.install.ubuntu_22_04.adspower.op',
    'kilo.install',
  ],
  :start_ops => [
    'kilo.start.op',
  ],
  :stop_ops => [
    'kilo.stop.op',
  ],
})
```

> En Ubuntu 20.04 usar `mysaas.install.ubuntu_20_04.base.op` y
> `mysaas.install.ubuntu_20_04.adspower.op`.

```bash
saas install --config=./BlackOpsFile --node=localkilo --root
```

### Nodo VPS (servicio headless)

Para una VPS con `kilo-serve.service`:

```ruby
BlackOps.add_node({
  :name => 'prod1',
  :ip => '<vps-ip>',
  :ssh_username => 'leandro',
  :ssh_port => 22,
  :ssh_password => '<ssh_password>',
  :ssh_root_password => '<root_password>',
  :github_personal_access_token => '<github_pat>',
  :adspower_api_key => '<adspower_api_key>',
  :deepseek_api_key => '<deepseek_api_key>',
  :kilo_mode => 'vps',
  :kilo_serve_port => '4096',
  :install_ops => [
    'mysaas.install.ubuntu_22_04.base.op',
    'mysaas.install.ubuntu_22_04.adspower.op',
    'kilo.install',
  ],
  :start_ops => [
    'kilo.start.op',
  ],
  :stop_ops => [
    'kilo.stop.op',
  ],
})
```

```bash
saas install --config=./BlackOpsFile --node=prod1 --root
```

`saas install` ejecuta todas las `install_ops` en orden. `--root` conecta como
`root` con `ssh_root_password`; los artefactos quedan a nombre de `ssh_username`.
Re-ejecutar es idempotente: actualiza Kilo CLI, los repositorios y la unit
systemd; `~/.kilo/server-password` solo se genera si no existe.

### Inicio rápido: workstation local sin BlackOpsFile

```bash
sudo saas install --local \
  --install_ops=mysaas.install.ubuntu_22_04.base.op,mysaas.install.ubuntu_22_04.adspower.op,kilo.install \
  --ssh_username=leandro \
  --github_personal_access_token=<github_pat> \
  --adspower_api_key=<adspower_api_key> \
  --deepseek_api_key=<deepseek_api_key> \
  --kilo_mode=workstation \
  --kilo_serve_port=4096
```

Al terminar:

```bash
kilo --version
ls ~/.config/kilo/skills
```

### Operar el servicio en la VPS

```bash
saas stop  --config=./BlackOpsFile --node=prod1 --root
saas start --config=./BlackOpsFile --node=prod1 --root
```

`kilo.stop.op` detiene `kilo-serve.service`. `kilo.start.op` lo inicia y verifica
que quede activo. Ambos son idempotentes y aplican a nodos con `kilo_mode=vps`.

Para pasar una VPS a modo workstation (sin servidor headless), usar un nodo sin
`:kilo_mode` ni `:kilo_serve_port` en el BlackOpsFile y pasarlos por CLI (BlackOps
rechaza parámetros repetidos entre nodo y CLI):

```bash
saas source kilo.install --config=./BlackOpsFile --node=prod1-ws --root \
  --github_personal_access_token=<github_pat> \
  --adspower_api_key=<adspower_api_key> \
  --deepseek_api_key=<deepseek_api_key> \
  --kilo_mode=workstation \
  --kilo_serve_port=4096
```

También se puede ejecutar un op puntual con `saas source kilo.install ...` si los
prerequisites (`base.op` y `adspower.op`) ya se ejecutaron.

> Si los ops no están en el repositorio por defecto de BlackOps, ejecutar con ruta
> (`./kilo.install.op`) o agregar `BlackOps.set(repositories: ['/ruta/a/ops'])` al BlackOpsFile.

### Instalación manual

```bash
git clone https://github.com/VyMECO/aurelio.git ~/.config/kilo
```

> Si ya existe `~/.config/kilo`, respaldarlo o eliminarlo antes de clonar.
> El clone manual no instala Kilo CLI, credenciales ni el servicio.

## Operación remota de Kilo CLI (VPS)

En modo `vps` el op crea y habilita `kilo-serve.service` (y lo deja activo):

- Ejecuta `~/.kilo/bin/kilo serve --hostname 127.0.0.1 --port <kilo_serve_port>`
  como `ssh_username`.
- Toma `KILO_SERVER_PASSWORD` de `~/.kilo/server-password` vía `EnvironmentFile`.
- Escucha solo en `127.0.0.1`; no expone el puerto a internet.

### 1. Abrir el túnel SSH

En la máquina local (misma porta que `kilo_serve_port`):

```bash
ssh -N -L 4096:127.0.0.1:4096 leandro@<vps-ip>
```

Dejar ese comando corriendo en una terminal. Para administrar la VPS:
`saas ssh prod1` (o `saas ssh prod1 --root`).

### 2. Obtener el password

```bash
ssh leandro@<vps-ip> cat '~/.kilo/server-password'
# KILO_SERVER_PASSWORD=...
```

Exportarlo en la máquina local:

```bash
export KILO_SERVER_PASSWORD="$(ssh leandro@<vps-ip> "cut -d= -f2- ~/.kilo/server-password")"
```

### 3. Conectarse

TUI interactiva:

```bash
kilo attach http://127.0.0.1:4096
```

`kilo attach` usa `KILO_SERVER_PASSWORD` y el usuario `kilo` por defecto.
También se puede pasar explícito:

```bash
kilo attach http://127.0.0.1:4096 --username kilo --password <password>
```

Ejecución no interactiva (el `--dir` es una ruta dentro de la VPS):

```bash
kilo run --attach http://127.0.0.1:4096 --dir /home/leandro/proyecto "revisar el estado del repo"
```

Verificar el túnel y la autenticación:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:4096/
# 401 (sin credenciales)
curl -s -o /dev/null -w '%{http_code}\n' -u kilo:<password> http://127.0.0.1:4096/
```

### 4. Operar el servicio en la VPS

```bash
saas stop  --config=./BlackOpsFile --node=prod1 --root
saas start --config=./BlackOpsFile --node=prod1 --root
saas ssh prod1
systemctl status kilo-serve
journalctl -u kilo-serve -n 50 --no-pager
```

Para exponerlo sin túnel, usar los ops de `cloudflared` o `ngrok` de BlackOps
(manteniendo `KILO_SERVER_PASSWORD`).

## Uso y versionado

Desde `~/.config/kilo`:

```bash
git add -A
git commit -m "descripción del cambio"
git push
```

## Seguridad

- No commitear credenciales: en `kilo.jsonc` el PAT va como placeholder
  `!!github_personal_access_token` y el op lo inyecta al instalar.
- `kilo.jsonc`, `auth.json`, los `.env` y `server-password` quedan en modo 600.
- El servidor headless escucha en `127.0.0.1` y usa Basic Auth; acceder por túnel SSH.
- Revisar `git diff` antes de cada push.
