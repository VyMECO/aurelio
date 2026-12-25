# aurelio

Configuración versionada de Kilo para el ecosistema Aurelio
(Autonomous Company Operating System).

Este repositorio se clona directamente en `~/.config/kilo` para mantener
la configuración bajo control de versiones y sincronizada entre equipos.

## Contenido

| Archivo | Descripción |
|---|---|
| `kilo.jsonc` | Configuración principal de Kilo: modelo, agentes, MCPs y permisos. |
| `INSTRUCTIONS.md` | Personalidad y comportamiento del agente (Aurelio). |
| `skills/` | Skills personalizadas disponibles para el agente. |
| `.gitignore` | Excluye node_modules, lockfiles, `agent-manager.json`, etc. |
| `.bash-permission-migrated` | Marcador interno de migración de permisos. |

## Instalación

```bash
git clone https://github.com/VyMECO/aurelio.git ~/.config/kilo
```

> Si ya existe `~/.config/kilo`, respaldarlo o eliminarlo antes de clonar.

## Uso y versionado

Desde `~/.config/kilo`:

```bash
git add -A
git commit -m "descripción del cambio"
git push
```

## Seguridad

- No commitear credenciales: los tokens (p. ej. `GITHUB_PERSONAL_ACCESS_TOKEN`)
  deben inyectarse por variables de entorno o secretos locales, nunca en `kilo.jsonc`.
- Revisar `git diff` antes de cada push.
