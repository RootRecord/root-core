# Commands and permissions

## Commands

| Command | Description | Permission | Usage |
|---------|-------------|------------|-------|
| `/rootcore` | Root-Core status, network connect check, and reload | `rootcore.admin` | `/rootcore <status/connect/reload/license/update>` |
| `/goto` | Transfer to another RootMC mesh server | `rootcore.goto` | `/goto <server>` |

## Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `rootcore.admin` | Administer Root-Core | `op` |
| `rootcore.goto` | Use /goto transfer mesh | `true` |

