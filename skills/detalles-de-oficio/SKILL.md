---
name: detalles-de-oficio
description: Veinte detalles de transiciones y UI/UX que hacen que una interfaz se sienta cuidada (cambio de tema como tinta, odómetro, visto que se dibuja, pila de avisos, deslizar para actuar, expandir el mismo elemento, goma en los bordes, leyes de Fitts, Hick y Doherty), cada uno con su receta, su límite y código probado. Úsala siempre que se diseñe, construya, pula o revise una interfaz web o móvil, también si solo piden que quede "más premium", "con más vida" o "menos hecha por IA". Use it whenever building, polishing or reviewing UI, micro-interactions, transitions, toasts, carousels, drag and drop, swipe actions or button feedback, even if the user does not name it.
---

# Detalles de oficio

Veinte detalles que casi nunca aparecen si no se piden. La gracia está en elegir: cinco bien puestos se notan más que veinte repartidos por cumplir.

## Cómo usarla

1. Mira la interfaz y apunta, para cada detalle: ya está, falta o no toca aquí.
2. Pon los que falten donde haya un motivo. Sin listas que borrar no hay nada que plegar.
3. Tradúcelos al lenguaje visual del proyecto y usa sus colores, curvas y componentes. Una web de puertas confirma como una puerta; un fanzine, como un sello.
4. Compruébalo en un navegador, en ordenador y en móvil. Mira fotogramas intermedios: los fallos de una transición no se ven en el principio ni en el final.
5. Al acabar, di cuáles has puesto y dónde, y cuáles has dejado fuera y por qué.

Si dos detalles chocan, ganan el 17 (lo que se usa mucho se anima poco) y el 20 (responder en menos de 400 ms).

## Código

`assets/demo.html` tiene los detalles 1 a 16 funcionando, sin dependencias. Cada uno va en su `<section id="dN">` con su HTML, su CSS y su JS juntos (el 11 está con el 8 y el 16 con el 12). Las pocas funciones comunes están en el `<head>`. Lee solo el que necesites, desde la carpeta de la skill:

```bash
sed -n '/id="d7"/,/<\/section>/p' assets/demo.html
```

Es un punto de partida: adáptalo a la tecnología del proyecto. Si ya hay una biblioteca de animación, úsala en vez de añadir otra forma de hacerlo.

## Transiciones

| # | Detalle | Cómo | Evita |
|---|---|---|---|
| 1 | **Cambio de tema como tinta.** El tema nuevo se extiende desde el interruptor | View Transitions + `clip-path: circle()` desde el centro del botón, 450-600 ms. Sin soporte, cambio directo | Inventar un modo oscuro que nadie ha pedido |
| 2 | **Odómetro.** Cada cifra rueda hasta su sitio | Columna 0-9 por cifra con `translateY`, `tabular-nums`, 400-700 ms, escalonado de 30-40 ms. El número real, como texto para el lector de pantalla | Usarlo mientras se arrastra un control: ahí, directo |
| 3 | **Texto que se descifra.** Letras revueltas que se resuelven en el titular | Una vez, menos de 700 ms, con el ancho reservado y el texto final accesible desde el principio | Texto informativo, o más de un titular por página |
| 4 | **Levantar al arrastrar.** La pieza sube, su sombra crece y las demás le hacen sitio | `scale(1.03)` + sombra en `::after` con opacidad; las vecinas se mueven con `transform`. También con las flechas del teclado | Animar `box-shadow` o `top` |
| 5 | **Abanico de caras.** Las caras apiladas se separan al acercarse | `translateX` por índice, con `(hover: hover)` y con foco | Que sea la única forma de saber quién hay |
| 6 | **Pila de avisos.** Se amontonan y se despliegan | Los de detrás, `translateY` + `scale(.95)`; se abre al pasar, tocar o enfocar, y el tiempo se para mientras | Avisar de lo que ya se ve en su sitio |
| 7 | **Deslizar para actuar.** La fila se desliza y los botones se despliegan detrás | Sigue al dedo, cuenta velocidad además de distancia, resistencia al final | Que sea la única vía: siempre hay también un botón |
| 8 | **El visto se dibuja.** Se cierra el círculo y el trazo se dibuja solo | `pathLength="1"` + `stroke-dashoffset`, 250 ms el círculo y 200 ms el trazo | Ponerlo en cada acción pequeña |
| 9 | **Carrusel con profundidad.** Los lados se encogen y se suavizan; el centro, nítido | `scale` y opacidad según la distancia; desenfoque de 2-4 px como mucho y solo en reposo | Desenfocar en cada fotograma del arrastre |
| 10 | **Borrar plegando.** La fila se pliega y la lista cierra el hueco | Salida de 150 ms y las demás suben con `transform` (FLIP). Con "Deshacer" y sin perder el foco | Que desaparezca de golpe |

## UI/UX

| # | Detalle | Cómo | Evita |
|---|---|---|---|
| 11 | **Pulso al confirmar.** Que "Guardado" se note, no solo que se lea | El propio botón pasa a hecho + un pulso de `scale` 1 → 1.04 → 1, 300 ms, una vez | Pulsos en bucle |
| 12 | **Expandir el mismo elemento.** Crece en vez de cambiarse por otro: el ojo no lo pierde | View Transitions con el mismo `view-transition-name`, o FLIP / `layoutId`. Al cerrar, vuelve a su sitio | Abrir desde el centro algo sin relación con lo pulsado |
| 13 | **Iconos fundidos con desenfoque.** El cambio seco parece un fallo; fundido, una transformación | Los dos en la misma casilla: opacidad, `scale(.6 → 1)`, `blur(3px → 0)`, 180-220 ms | Dejar los dos visibles si algo falla |
| 14 | **Goma en los bordes.** Un tope seco parece roto; con resistencia, real | Pasado el límite: `d * 0.55 * L / (L + 0.55 * d)`, con `L` el ancho; al soltar, vuelve sin rebote | Bloquear el desplazamiento de la página |
| 15 | **Descubrir con máscara.** Un barrido es una entrada de verdad; un fundido, no | `clip-path: inset()`, 500-800 ms, una vez, con la forma del proyecto | Que todas las secciones entren igual |
| 16 | **Dirigir la mirada.** Si todo grita, no se oye nada | Al abrir o elegir, lo demás recibe un velo o baja de opacidad; una sola acción principal por pantalla | Quitar contraste a texto que aún hay que leer |
| 17 | **Frecuencia de uso.** Cuanto más se usa, menos se anima | Teclado y navegación repetida: 0-120 ms. A diario: 150-200 ms. Lo raro puede lucirse | La misma animación larga en todo |
| 18 | **Ley de Fitts.** Grande y cerca gana a pequeño y lejos | Zona de toque de 44 px como mínimo, junto a lo que afecta y al alcance del pulgar | La X diminuta como única salida |
| 19 | **Ley de Hick.** Cada opción de más frena | Lo frecuente a la vista, el resto agrupado, y un valor de partida ya elegido | Esconder lo que la gente busca |
| 20 | **Umbral de Doherty.** Menos de 400 ms o parece roto | Respuesta visual en menos de 100 ms, cambio al momento con vuelta atrás si falla, aviso de espera desde 400 ms | Decir "enviado" antes de saberlo en pagos o pedidos |

## Siempre

- Anima `transform`, `opacity`, `clip-path` y desenfoques pequeños y breves; lo demás obliga a recalcular la página y se nota en móviles.
- Todo se puede interrumpir, y la salida es más rápida que la entrada: quien cierra algo ya ha terminado con ello.
- Con `prefers-reduced-motion`, los cambios son directos y no se pierde ninguna información.
- El teclado y el lector de pantalla reciben lo mismo que el ratón: foco visible, estados anunciados, y el foco no se pierde al borrar o cerrar.

## De dónde sale

Las ideas 1 a 10 y 11 a 20 vienen de dos vídeos de @theecommguy en Instagram. Las medidas, los límites y el código son un añadido de esta skill.
