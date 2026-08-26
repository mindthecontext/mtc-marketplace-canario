# Catálogo canario

Un catálogo que **no contiene ningún plugin**. Los referencia en
[`plugin-canario`](https://github.com/mindthecontext/plugin-canario) con `git-subdir`, que es la forma
en la que va a funcionar el catálogo de MindTheContext cuando cada saber viva en su repositorio.

Existe para comprobar tres cosas que la documentación afirma y que nadie ha visto funcionar aquí:

| Qué | Por qué importa |
|---|---|
| Que un catálogo resuelva un plugin alojado en **otro repositorio** | Es lo que permite un repo por saber, con su skill y su servicio MCP versionados juntos |
| Que lo haga **en las dos plataformas** desde un solo repo | Claude lee `.claude-plugin/`, Codex lee `.agents/plugins/`. Si hiciera falta un repo por plataforma, el catálogo se duplica y diverge |
| Que el **`ref` fije la versión** de verdad | Es el mecanismo con el que se promueve un saber a producción |

## Los dos manifiestos

```
.claude-plugin/marketplace.json    → mtc-canario · dist/claude · ref v0.2.0
.agents/plugins/marketplace.json   → mtc-canario · dist/codex  · ref v0.2.0
```

Apuntan al **mismo repositorio y la misma etiqueta**, a subdirectorios distintos. Que la ruta
difiera y la versión no es exactamente lo que se quiere: una plataforma no puede quedarse atrás
respecto de la otra sin que alguien lo haya decidido.

## Cómo se comprueba

Instalar el plugin en cada plataforma y pedir *«prueba el canario»*. Debe responder con la marca
de la versión que **este catálogo** pide — hoy `v0.2.0`, o sea:

```
CANARIO-V2 · vivo
```

**El criterio es que la skill se active, no que el plugin aparezca en la lista.** Un plugin puede
listarse y no cargar: pasó en agosto de 2026, con un manifiesto válido que llevaba campos de la
otra plataforma. La validación pasó y no cargó nunca.

## Lo que se comprobó, el 25-08-2026

Con el catálogo fijado en `v0.1.0` y `main` ya en `V2`, las dos plataformas respondieron
`CANARIO-V1 · vivo`. Eso confirmó de una vez que el plugin se resuelve desde otro repositorio, que
las skills se descubren desde la raíz del subdirectorio, que llegan al modelo y que el `ref`
sujeta aunque exista algo más nuevo.

Después se movió el pin a `v0.2.0` para comprobar la otra mitad: que mover la etiqueta **sí**
cambia lo que se sirve. Las dos juntas son el mecanismo completo de promoción.

> **Una limitación observada y no diagnosticada del todo:** en la **app de ChatGPT** el plugin se
> instala, aparece listado con su skill y la versión correcta, pero el cuerpo de la skill no llega
> al modelo. En la pestaña de **Codex** funciona. No afecta a la arquitectura del catálogo, pero
> sí a qué superficies pueden usar un saber, que es una pregunta de producto.

## Por qué apunta al paquete y no a la fábrica

Apuntaba a `mtc-canario`, que es donde se escribe el saber. Ya no: apunta a `plugin-canario`, que
es lo que la fábrica **publica** al etiquetar una versión.

La diferencia no es de gusto. La fábrica tiene que ser **privada** —lleva el servidor MCP dentro y
sólo un repositorio privado puede usar el utillaje compartido de la organización— y un catálogo
público que apunte a un repositorio privado no lo puede instalar nadie de fuera. El paquete es
público precisamente para eso.

Es la topología del ADR 0005 aplicada al canario, y de paso lo convierte en la prueba de que esa
topología funciona.
