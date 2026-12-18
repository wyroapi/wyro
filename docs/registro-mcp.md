# Publicar wyro en el registro oficial de MCP

El registro (registry.modelcontextprotocol.io) tiene **dos fichas de wyro**, y cada una se publica de una
manera distinta porque se verifica de una manera distinta.

| Ficha | Cómo se verifica el nombre | Cómo se publica |
| - | - | - |
| `io.github.wyroapi/wyro` | Por la organización de GitHub `wyroapi`, dueña de este repo | **Workflow `publish-mcp-registry`** (automático, sin secretos) |
| `com.wyroapi/wyro` | Por el dominio `wyroapi.com`, con un registro DNS TXT | A mano, con `mcp-publisher login dns` |

Las dos apuntan al mismo servidor. No es un duplicado por error: tener el nombre de dominio además del de
GitHub hace que la ficha se encuentre por las dos vías.

> **Ojo:** en el registro hay un tercer servidor que se llama «Wyro», `io.github.WyroBase/wyro-check`.
> **No es nuestro.** Es de otra persona (vive en `wyro.in` y audita rutas de backends). Por eso en el
> campo `title` usamos siempre **«wyro API»** y no «wyro» a secas.

## 1. `io.github.wyroapi/wyro` — con el workflow (no hace falta terminal)

Este repo tiene `.github/workflows/publish-mcp-registry.yml`, que se autentica con **GitHub OIDC**: como el
repo vive en la organización `wyroapi`, el registro le permite publicar `io.github.wyroapi/*` sin ningún
token ni secreto cargado.

1. Subí la `version` de `server.json` (y la de `packages[].version` si cambió el paquete npm).
2. Mergeá eso a `main`.
3. Corré el workflow **publish-mcp-registry** desde la pestaña Actions (botón «Run workflow»). Arranca solo
   a mano, con `workflow_dispatch`.
4. El último paso del workflow imprime la ficha publicada en el resumen de la corrida.

Para verificarlo desde afuera:

```
curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=wyro" | grep -o '"version":"0\.1\.[0-9]*"' | sort -u
```

`mcp-publisher login github` en una terminal también funciona, pero no hace falta: el workflow hace lo mismo
sin pedir nada.

## 2. `com.wyroapi/wyro` — a mano, con verificación por DNS

El namespace `com.wyroapi` se verifica contra el dominio, así que el OIDC del workflow no alcanza. El
manifiesto de esta ficha es **`server.com.wyroapi.json`**.

```
mcp-publisher login dns --domain wyroapi.com --private-key <clave privada Ed25519 en hex>
mcp-publisher publish --file server.com.wyroapi.json
```

La clave pública va en un registro TXT de `wyroapi.com` con el formato que pide el registro
(`v=MCPv1; k=ed25519; p=<clave pública>`). **La clave privada no va nunca en este repo**: va en el gestor de
contraseñas o, si algún día se automatiza, en un secreto de GitHub Actions.

Para verificar que salió:

```
curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=wyro" | grep -o '"version":"1\.0\.[0-9]*"' | sort -u
```

## Antes de publicar cualquiera de las dos

```
mcp-publisher validate                             # valida server.json
mcp-publisher validate --file server.com.wyroapi.json
```

Y acordate de que `server.json` tiene que quedar igual que la función `serverJson()` de
`apps/web/src/content/agent-files.ts` en el repo de la web, que es la que genera el mismo manifiesto para
`/.well-known`.
