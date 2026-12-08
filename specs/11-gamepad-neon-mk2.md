# SPEC 11 — Gamepad neón MK-II en los juegos táctiles

> **Status:**  Implemented
> **Depends on:** SPEC 10 (controles-tactiles-moviles)
> **Date:** 2026-12-08
> **Objective:** Rediseñar el mando táctil de `/juegos/[id]/jugar` (carcasa, cruceta y botones A/B) para que se vea igual que `references/gamepad-assets/` en ASTEROIDES, TETRIS, ARKANOID y SNAKE, y quitar los iconos pixel-art que TETRIS estrenó el 2026-12-07.

## Por qué existe este spec

El mando del SPEC 10 son teclas planas con fondo blanco tenue y dos círculos A (magenta) y B (azul).
`references/gamepad-assets/` trae el diseño definitivo, "Gamepad MK-II": una carcasa oscura con
borde neón, teclas con relieve, un hub central con una gema cyan y botones A (magenta) y B (cyan)
con brillo y anillo. Es un cambio de apariencia: no toca la jugabilidad ni cómo se despachan las
teclas.

El commit `972e7e2` ("Actualizando botones de tetris") añadió a TETRIS iconos pixel-art
(`icon: "drop" | "rotate"`) en lugar de las letras y cambió el orden: A = CAÍDA, B = ROTAR. La
referencia no usa iconos, así que este spec los retira y TETRIS pasa a mostrar letras como los demás.
Conserva el orden de ese commit.

## Scope

**In:**

- **Componente `components/touch-controls.tsx`:** nuevo marcado con la estructura de la referencia
  (`gamepad.html`):
  - contenedor `.touch-pad` = la carcasa (`.gp` de la referencia), con `role="group"` y
    `aria-label="Mando táctil"`;
  - cruceta `.touch-dpad` de 156×156 px con las cuatro teclas posicionadas en cruz, el hub
    central (`.dp-hub` con la gema `.dp-hub-gem`) y flechas SVG triangulares (los `path` de la
    referencia) en lugar de los caracteres `↑ ↓ ← →`;
  - acciones `.touch-actions`: botón **B** (cyan) a la izquierda y **A** (magenta) a la derecha,
    cada uno con su `<span class="ab-ring">` y la letra en `var(--pixel)`;
  - **siempre se dibujan las cuatro flechas y los dos botones A/B**. Lo que el juego no asigna
    (dirección sin tecla, acción ausente) se dibuja atenuado y con el atributo `disabled`, sin
    despachar teclas;
  - se conserva toda la lógica actual: `pointerdown`/`pointerup`/`pointercancel`/
    `lostpointercapture`, captura de puntero por botón, multitáctil, repetición 170/50 ms,
    limpieza al desmontar, `tabIndex={-1}`, `preventDefault` y `contextmenu` cancelado;
  - la clase `is-down` sigue marcando el botón pulsado (equivale al `.on` de la referencia);
  - `aria-label` y `title` de las acciones no cambian (p. ej. "A: Caída").
- **Quitar el soporte de iconos:** borrar `icon?` de `TouchButton` (`lib/games/types.ts`),
  `ICONS` y `PixelIcon` de `touch-controls.tsx`, la regla `.touch-icon` de `globals.css` y los dos
  `icon:` de TETRIS en `lib/games/registry.ts`.
- **TETRIS en el registro:** acciones `[{ code: "Space", label: "CAÍDA" }, { code: "ArrowUp", label: "ROTAR" }]`
  (A = CAÍDA, B = ROTAR, como quedó el 2026-12-07), ahora mostradas como letras.
- **CSS (`app/globals.css`), bloque "Mando táctil":** portar el estilo de la referencia con
  `var(--cyan)`, `var(--magenta)`, `var(--ink-dim)`, `var(--line)` y `var(--pixel)`, que ya existen:
  - carcasa: degradado `#1c1c28 → #0c0c14`, borde `1px solid var(--line)`, `border-radius: 22px`,
    sombras, borde interior (`::before`) y textura de puntos (`::after`);
  - teclas de cruceta: 50×50 px, `border-radius: 10px`, relieve inferior, estado `is-down` con
    brillo cyan y `translateY(3px)`; flechas de 22 px;
  - hub con gema que pulsa (`pulse-led`, 2 s), desactivada con `prefers-reduced-motion: reduce`;
  - botones A/B de 74 px: borde de 2 px, degradados radiales y letra de 22 px con resplandor; el
    anillo `.ab-ring` aparece solo con `is-down` (en táctil no hay `hover`);
  - tamaños para pantallas estrechas como en la referencia (`max-width: 620px`: cruceta 144 px,
    teclas 46 px, botones 64 px, huecos 16 px) y un escalón extra para ≤ 380 px (cruceta 132 px,
    teclas 42 px, botones 58 px) si el 360 px de ancho no cabe;
  - elemento desactivado: `opacity: 0.3` y sin sombra de brillo;
  - se mantiene `touch-action: none`, `user-select: none`, `-webkit-touch-callout: none` y
    `-webkit-tap-highlight-color: transparent`;
  - el bloque queda dentro de la lógica actual: `.touch-pad` sigue oculto fuera de
    `@media (pointer: coarse)`.
- **Altura:** el mando nuevo es más alto que el actual (≈ 188 px frente a 174 px). Se reduce el
  `padding` vertical del cuerpo a `10px` y se recalcula `--touch-chrome` (hoy `380px`) para que la
  CRT, el mando y la fila PAUSA/TEMA/SALIR sigan cabiendo en `100svh`. Valor de partida: `394px`; el
  definitivo sale de la verificación.
- **Documentación:** `CLAUDE.md` (Games architecture, párrafo de `touch`): sustituir "round A/B
  buttons" por la descripción del gamepad MK-II y quitar la mención a iconos si existiera.

**Out of scope (for future specs):**

- Mostrar el mando en escritorio, o que reaccione al teclado y al ratón (la referencia sí lo hace).
  Se mantiene la decisión del SPEC 10: solo con `(pointer: coarse)`.
- Cambiar la fila `.touch-bar` (PAUSA/TEMA/SALIR), el aviso `touch-resume` o el modal de fin de partida.
- Skins del mando que sigan el tema del juego (`clasico`, `retro`, `neon`): el mando es siempre neón.
- Mapeo de teclas: ninguna asignación `code` de `GAME_REGISTRY` cambia, salvo quitar `icon`.
- Cambios en los motores, en `GamePlayer` o en el layout vertical (`setLayout`).
- Vibración, sonido o gestos.
- Editar `references/gamepad-assets/` (es la referencia y no se toca).

## Data model

Este spec no introduce estructuras nuevas; solo quita un campo de `TouchButton`.

```ts
// lib/games/types.ts
export interface TouchButton {
  code: string; // "ArrowLeft", "Space", …
  label: string; // cruceta: la flecha ("←", se mantiene por compatibilidad); acciones: el nombre ("CAÍDA"), solo en aria-label
  repeat?: boolean; // true: repite keydown a 170 ms y luego cada 50 ms
  // icon?: eliminado en este spec
}
```

Convenciones:

- `label` de la cruceta ya no se pinta (las flechas son SVG); queda en `aria-label` vía `DPAD`.
  No se renombra para no tocar el registro de los cuatro juegos.
- `actions[0]` = A (magenta, derecha) y `actions[1]` = B (cyan, izquierda). Sin cambios.
- Tecla sin asignar = `disabled` y atenuada, nunca ausente.

## Implementation plan

1. Quitar el soporte de iconos: campo `icon` en `types.ts`, `icon:` de TETRIS en `registry.ts`,
   `ICONS`/`PixelIcon` en `touch-controls.tsx` y `.touch-icon` en `globals.css`. Compila y TETRIS
   muestra A y B como letras con el estilo actual.
2. Reescribir el marcado de `touch-controls.tsx`: cruceta con hub y flechas SVG, acciones B y A
   con anillo, y teclas/botones `disabled` cuando no hay asignación. Sin estilo nuevo todavía.
3. Sustituir en `globals.css` los estilos de `.touch-dpad`, `.touch-btn`, `.touch-actions` y
   `.touch-btn.action*` por los del MK-II (carcasa, teclas, hub, A/B, `is-down`, desactivado,
   `prefers-reduced-motion`).
4. Añadir los tamaños para `max-width: 620px` y `max-width: 380px`.
5. Ajustar `padding` y `--touch-chrome` para que todo siga cabiendo en `100svh`.
6. Actualizar `CLAUDE.md`.
7. `npm run lint` y `npm run build` sin errores.

**Cómo verificar:**

- **Escritorio:** Playwright MCP a 1280×800. No se ve el mando; nada cambia.
- **Táctil emulado:** Playwright MCP con `browser_run_code_unsafe` y un contexto nuevo
  `browser().newContext({ viewport: { width: 360, height: 673 }, isMobile: true, hasTouch: true })`,
  también 384×700 y 390×844, en los cuatro juegos. Capturar y comparar con
  `references/gamepad-assets/gamepad-neon.png`. Los botones se pulsan despachando `PointerEvent`
  con `pointerType: "touch"`.
- **Móvil real:** `npm run dev` y abrir `http://<IP-LAN>:3000/juegos/<id>/jugar` desde el teléfono.

## Acceptance criteria

- [ ] En escritorio (1280×800) no se ven `.touch-pad` ni `.touch-bar` en los cuatro juegos.
- [ ] Con táctil emulado, el mando de los cuatro juegos tiene carcasa con borde neón, cruceta con
      hub y gema cyan, y botones B (cyan) a la izquierda y A (magenta) a la derecha, con aspecto igual
      a `gamepad-neon.png`.
- [ ] Las flechas de la cruceta son triángulos SVG, no caracteres de texto.
- [ ] Los botones A y B muestran las letras "A" y "B" en los cuatro juegos. No hay iconos en
      ningún juego (`grep -rn "touch-icon\|icon:" components lib app` sin resultados).
- [ ] TETRIS mantiene A = CAÍDA (`Space`) y B = ROTAR (`ArrowUp`); sus `aria-label` son
      "A: Caída" y "B: Rotar".
- [ ] En los cuatro juegos se ven las cuatro flechas y los dos botones A/B. Lo que el juego no usa
      está atenuado, tiene `disabled` y no despacha ningún `keydown`:
      ASTEROIDES (↓, B), ARKANOID (↑, ↓, A, B), SNAKE (A, B), TETRIS (B sí; todo usado).
- [ ] Pulsar una tecla o botón activo lo muestra hundido y con brillo (`is-down`); el anillo punteado
      de A/B aparece solo mientras está pulsado.
- [ ] Todo el comportamiento del SPEC 10 se mantiene: ← → ↓ de TETRIS repiten, ASTEROIDES permite girar
      y disparar con dos dedos, `keyup` al soltar o perder el puntero, sin teclas pegadas al salir.
- [ ] Con táctil emulado a 360×673, 384×700 y 390×844, la CRT, el mando y la fila PAUSA/TEMA/SALIR
      caben enteros en el alto visible (`scrollHeight === innerHeight`) y no hay scroll horizontal.
- [ ] La gema central no se anima con `prefers-reduced-motion: reduce`.
- [ ] `/biblioteca` y los juegos mock no renderizan `.touch-pad`.
- [ ] `npm run lint` y `npm run build` terminan sin errores.

## Decisions

- **Sí:** replicar la carcasa completa de la referencia y no solo las teclas. Es lo que enseña
  `gamepad-neon.png` y da identidad al mando.
- **Sí:** la fila PAUSA/TEMA/SALIR queda fuera de la carcasa. La referencia no la incluye y meterla
  añadiría altura que ya escasea en un teléfono.
- **Sí:** letras A/B también en TETRIS, y se retira el soporte de iconos. La referencia usa letras y
  mantener dos formas de dibujar los botones complicaría el componente por un solo juego.
- **Sí:** TETRIS conserva el orden del 2026-12-07 (A = CAÍDA, B = ROTAR). El pedido era alinear la
  apariencia, no revertir el mapeo.
- **Sí:** cruceta y A/B siempre completos, con lo no usado atenuado y `disabled`. El mando se ve
  igual en los cuatro juegos y el jugador ve qué juego no usa cada control.
- **No:** ocultar lo no usado (como hoy). Deja huecos en la cruceta y dos pantallas con formas
  distintas.
- **No:** mostrar el mando en escritorio. Es una decisión del SPEC 10 que no se reabre; este spec
  es solo de apariencia.
- **Sí:** el mando es siempre neón, sin seguir el skin del juego. Es la referencia y los tres skins
  afectan al canvas, no al marco de la plataforma.
- **Sí:** `is-down` se queda como clase de pulsado en lugar de renombrarla a `on`. Evita tocar la
  lógica de estado de React.
- **Sí:** no renombrar `label` de la cruceta. No se pinta, pero se evita tocar el registro de los
  cuatro juegos por un campo informativo.
- **Sí:** `--touch-chrome` se recalcula según la altura medida del mando, no se fija a ojo.

## Risks

| Risk                                                                                    | Mitigation                                                                                                                              |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| El mando nuevo (≈ 188 px) resta alto a la pantalla de juego y la CRT queda más pequeña  | Se reduce el `padding` vertical del cuerpo y se mide el alto real; el valor de `--touch-chrome` se ajusta en la verificación a 360×673. |
| A 360 px de ancho, cruceta (144) + acciones (144) + carcasa (≈ 40) no caben en una fila | Escalón extra a ≤ 380 px (cruceta 132, botones 58, huecos menores) y comprobación de `scrollWidth` en 360, 384 y 390 px.                |
| Un botón `disabled` no recibe eventos de puntero; si el juego lo usaba, ya no responde  | Solo se desactiva lo que `GAME_REGISTRY` no asigna. Los criterios de aceptación recorren los cuatro juegos.                             |
| Quitar `icon` rompe una referencia olvidada                                             | El criterio de aceptación incluye un `grep`; `npm run build` falla si queda un uso tipado.                                              |
| La textura de puntos (`::after`) cubre los botones y les quita toques                   | `pointer-events: none` en `::before` y `::after`, y contenido con `position: relative; z-index: 1`, como en la referencia.              |

## What is **not** in this spec

- Mando en escritorio o con respuesta a teclado y ratón.
- Cambios en PAUSA/TEMA/SALIR, el aviso de pausa táctil o el modal.
- Mando que cambie con el skin del juego.
- Cambios en motores, `GamePlayer`, `setLayout` o en el mapeo de teclas.
- Vibración, sonido o gestos.

Cada uno de esos, si llega, va en su propio spec.
