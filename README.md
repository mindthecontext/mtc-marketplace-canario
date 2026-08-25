# Catálogo canario

Un catálogo que **no contiene ningún plugin**. Los referencia en
[`mtc-canario`](https://github.com/mindthecontext/mtc-canario) con `git-subdir`, que es la forma
en la que va a funcionar el catálogo de MindTheContext cuando cada saber viva en su repositorio.

Existe para comprobar tres cosas que la documentación afirma y que nadie ha visto funcionar aquí:

| Qué | Por qué importa |
|---|---|
| Que un catálogo resuelva un plugin alojado en **otro repositorio** | Es lo que permite un repo por saber, con su skill y su servicio MCP versionados juntos |
| Que lo haga **en las dos plataformas** desde un solo repo | Claude lee `.claude-plugin/`, Codex lee `.agents/plugins/`. Si hiciera falta un repo por plataforma, el catálogo se duplica y diverge |
| Que el **`ref` fije la versión** de verdad | Es el mecanismo con el que se promueve un saber a producción |

## Los dos manifiestos

```
.claude-plugin/marketplace.json    → mtc-canario · dist/claude · ref v0.1.0
.agents/plugins/marketplace.json   → mtc-canario · dist/codex  · ref v0.1.0
```

Apuntan al **mismo repositorio y la misma etiqueta**, a subdirectorios distintos. Que la ruta
difiera y la versión no es exactamente lo que se quiere: una plataforma no puede quedarse atrás
respecto de la otra sin que alguien lo haya decidido.

## Cómo se comprueba

Instalar el plugin en cada plataforma y pedir *«prueba el canario»*. Debe responder, literal:

```
CANARIO-V1 · vivo
```

**El criterio es que la skill se active, no que el plugin aparezca en la lista.** Un plugin puede
listarse y no cargar: pasó en agosto de 2026, con un manifiesto válido que llevaba campos de la
otra plataforma. La validación pasó y no cargó nunca.

Para comprobar el pin, `mtc-canario` avanza en `main` a `CANARIO-V2` sin mover la etiqueta. Aquí
debe seguir apareciendo `V1`. Si aparece `V2`, el pin no sujeta y promover a producción no puede
ser un solo gesto.
