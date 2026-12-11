# Notas para trabajar en este repo

Templates HTML de CasparCG para los sorteos de Lotería Real. El **[README](README.md)** explica cómo
funciona un template, el despacho del payload y qué hay en cada carpeta; el
**[README de recap-uni](recap-uni/README.md)** es el contrato del recap unificado. Esto de acá es sólo
lo operativo: cómo correr las cosas, cómo verificarlas y qué no romper.

## Cómo llega el material del diseñador

**Siempre entrega en crudo: el arte terminado y nada más.** Sin markers, con los campos de texto
numerados (`t0`, `t1`…) en vez de nombrados, sin las clases de color en los rellenos, con capas de
audio embebidas y, a veces, con track mattes sobre nulls. Es el formato normal de trabajo, no el
error de una entrega puntual.

**Adaptarlo es un paso propio del proceso y ya está automatizado** con MCP y skills del equipo. Antes
de escribir un script de normalización desde cero, preguntá cuál corresponde usar. No lo reportes
como si fuera una sorpresa ni le pidas al diseñador que cambie cómo entrega: no va a pasar, y no
hace falta.

La lista de qué se normaliza está en el [README](README.md#normalizar-una-entrega-del-diseñador).
`tools/build-recap-master.mjs` es la versión de ese proceso para el recap unificado.

El MCP `cue-lottie-editor` cubre renombres, clases de color, markers y audio. Lo que **no** cubre, y
hay que hacer a mano, es fusionar dos comps en un solo JSON: el diseñador entrega los bolos y el fondo
por separado y en `loto-pool/` y `loto-pool-5/` conviven los tres archivos (`data.json` = bolos, `loop.json` = fondo,
`data.all.json` = los dos juntos). Tampoco deja escribir el `cm` crudo de un marker, y el del loop
necesita el prefijo `name:` — ver abajo.

### Tres cosas que no se ven en un diff y rompen en silencio

1. **`tp` es el enlace real del track matte**, no el orden de las capas: es el `ind` de la capa que
   hace de matte. Si fusionás dos comps y corrés los `ind` para que no choquen, hay que correr `tp`
   igual que `parent`. Un grep por `parent` no lo encuentra. Cuando queda mal, la capa apunta a
   cualquier otra que haya caído en ese `ind` y **desaparece sin ningún error**: sigue en el DOM, con
   `opacity: 1` y su bounding box entero, sólo que recortada contra algo que no dibuja nada. Así se
   escapó la tarjeta entera de Loto Pool en el primer merge.
2. **El marker de loop necesita `name:` al principio del `cm`.** `parsePayloadLines` de `lottie.js`
   descarta las líneas sin `:`, así que un `cm` que arranca con `loop` y sigue con
   `loopDelay: 1` devuelve un payload sin `name`, y `index.js` lo indexa como
   `markers[undefined]`. La primera línea tiene que ser `name:loop`.
3. **`fFamily` es lo que termina en el `font-family` del SVG**, y es con lo que `index.js` registra la
   `@font-face`; `fName` es sólo la clave de búsqueda. Las entregas vienen con `fFamily: "Montserrat"`
   y en el repo va `"Montserrat-SemiBold"`, que no puede colisionar con una Montserrat del sistema.

Corolario al comparar una entrega nueva contra lo que está en producción: **lo de producción suele
estar mejor**, porque ya pasó por la normalización. Que el archivo nuevo esté "más crudo" no es razón
para no integrarlo, pero tampoco lo es para reemplazar sin más: hay que mirar qué cambió de verdad en
el arte y traer sólo eso.

## Radio de explosión

**`index.js` lo cargan 39 páginas.** Es el motor compartido de casi todo el aire. Cualquier cambio ahí
se verifica contra los demás templates antes de commitear, no sólo contra el que estás tocando.

`lottie.js` y `webcg-framework.umd.js` son librerías de terceros versionadas en el repo. No se tocan.

## Levantar y ver

No hay build de aplicación ni dev server: son archivos estáticos. Pero **no sirve abrirlos con
`file://`** (los `fetch` y los XHR de lottie mueren por CORS). Siempre por HTTP:

```powershell
python -m http.server 8099 --bind 127.0.0.1
```

Dejándolo corriendo, el template queda en `http://localhost:8099/recap-uni/index.html`. Acá el
ejecutable es **`python`** (3.13, en `C:\Python313`): `python3` no existe como comando — es el alias
de la Microsoft Store y lo único que hace es ofrecerte instalarlo.

## Verificar en navegador

Chrome está instalado en esta máquina, así que no hace falta bajar ningún navegador: Playwright lo
usa con `channel: 'chrome'`. Node es v22 y npm v11.

```powershell
cd <un scratchpad, no el repo>
npm init -y
$env:PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1; npm install playwright
```

```js
const browser = await chromium.launch({
  channel: 'chrome',
  // sin esto, el audio del template tira NotAllowedError en pageerror
  args: ['--autoplay-policy=no-user-gesture-required'],
});
const page = await browser.newPage({ viewport: { width: 1920, height: 1080 } });

// el payload va en el load, como lo manda CasparCG (ver trampa 1)
await page.addInitScript((d) => {
  window.addEventListener('load', () => { window.data(d); window.play(); });
}, payload);

await page.goto('http://127.0.0.1:8099/recap-uni/index.html');
```

Para congelar la imagen y comparar, parar **todas** las animaciones registradas, no sólo la principal
— el fondo corre como una animación aparte en `#loop`:

```js
await page.evaluate((f) => {
  window.lottie.getRegisteredAnimations().forEach((a) => a.goToAndStop(f, true));
}, 200);   // frame 200: el alfa ya abrió (barre entre el 24 y el 48) y todavía no entró al loop
```

Si no te interesa la transición, `await page.route('**/*.png', r => r.abort())` acelera bastante.

`channel: 'chrome'` esquiva el problema de versiones. Si en cambio querés el Chromium de Playwright,
el cache de esta máquina es `C:\Users\leone\AppData\Local\ms-playwright\` y hoy tiene
`chromium-1234` (Chromium 151). Dos cosas que hacen perder tiempo: la carpeta del binario es
**`chrome-win64`**, no `chrome-win`, y el `playwright` que instales tiene que ser el que pide **ese**
build — la última versión (1.65.2) pide el 1255 y el launch falla pidiendo bajar navegadores. Si no te
importa cuál, `npx playwright install chromium` baja el que corresponde.

```js
executablePath: 'C:/Users/leone/AppData/Local/ms-playwright/chromium-1234/chrome-win64/chrome.exe'
```

En el JS conviene escribir la ruta con `/`: con `\\` hay que duplicar cada separador.

Para comparar contra el estado anterior **no hace falta `git stash`**: serví la versión de `HEAD` con
un route, y el working tree queda como está.

```js
await page.route('**/data.json', (r) =>
  r.fulfill({ contentType: 'application/json', body: headJson }));
```

### Trampas al testear — todas costaron un bug que se escapó

1. **Mandá el payload en el evento `load`, no después.** CasparCG lo manda apenas carga la página. Un
   test que hace `goto()` y *después* `data()` le da al template cientos de milisegundos de ventaja y
   no ejercita la carrera real. Así se escapó que la lista de juegos se perdía en 4 de cada 5 cargas.
   En Playwright eso es un `addInitScript` que engancha `load`, no un `evaluate` después del `goto`.
2. **Pedí colores que NO existan en el diseño.** Si mandás el mismo color que ya tiene el bolo, la
   captura se ve perfecta aunque el mecanismo esté muerto. Usá magenta y compará el `fill` computado.
   Así se escapó que ninguno de los 13 bolos recoloreables respondía al payload.
3. **No leas `textContent` de un bolo.** Arrastra glifos viejos ocultos: si el valor era `"100"` y
   mandás `"25"`, devuelve `"250"` aunque en pantalla se lea `25`. Medí por bounding box.
4. **El bounding box es el del grupo, no el del `<text>`.** lottie renderiza **un `<text>` por
   glifo**: con `"25"` hay dos. `g.bola1 text` te devuelve sólo el `"2"` y parece que el template
   trunca el payload. Medí `g.bola1`. Corolario: un assert de "sigue centrado" se hace sobre el
   grupo — el centro de cada glifo suelto se corre, el del grupo no.
5. **La `@font-face` la registra `fFamily`, no `fName`.** Un assert tipo
   `[...document.fonts].some(f => f.family.includes("Montserrat-Medium"))` no matchea nunca: la
   familia es `"Montserrat"` a secas. Para afirmar que llegó la fuente que querías, compará el
   base64 que quedó inyectado en el `<style>` contra el del JSON, y usá `document.fonts.check()`
   para descartar que haya caído a una del sistema.
6. **Afirmá, no mires.** Una captura que "se ve bien" no prueba nada; comparala contra un archivo de
   referencia o contra un valor esperado.

## Reconstruir el recap unificado

```bash
node tools/build-recap-master.mjs
```

Pisa `recap-uni/recap-master.json`, `recap-manifest.json` y `loop.json` — **esos tres son generados,
no se editan a mano**. Lee de `tools/origen-recap-master.json` y `tools/origen-loop.json`.

`recap-uni/images/` **no** es la copia canónica de la secuencia de transición: esos 50 frames salen
de `sequence/full/images/`, y el build sólo verifica que estén ahí con las dimensiones que declara
el asset. En `recap-uni/images/` quedan los dos logos propios de la entrega.

El build es determinista: corrido dos veces sobre la misma entrada da archivos idénticos. Si después
de correrlo `git diff recap-uni/` muestra algo que no esperabas, hay un bug en el build o alguien
editó a mano un archivo generado.

Para retocar cómo se ve el gráfico **no hace falta reconstruir nada**: la tabla de layout vive en
`recap-uni/recap-layout.js`.

## Copiar a los servers

El artefacto es el **zip del Release** de GitHub, no un `rsync`. `.gitattributes` lo recorta con
`export-ignore`: de 312 MB quedan **257.6** (50.2 comprimido). Todo el porqué está en
**[DEPLOY.md](DEPLOY.md)** — la lista se verificó contra las **45 rutas** que el controlador invoca
con `CG.Add`, en `leonedo/LotoReal`, que está clonado en `../LotoReal`. Cuando se hizo, el
controlador tenía tres ramas vivas (`master`, `recap-uni-horarios` y `lr-2025`); en diciembre de
2026 las dos últimas ya estaban fusionadas en `master` y se borraron, así que hoy las 45 rutas
salen todas de `master`.

Antes de tocar `.gitattributes`, leé DEPLOY.md: hay cuatro formas de referencia que un grep ingenuo
no encuentra, y el patrón de `data.all.json` va anclado porque hay **11** archivos con ese nombre y
sólo sobra uno.

Dos trampas del propio mecanismo: `export-ignore` sólo aplica **al commit que se taggea** (hay que
commitear antes de taggear), y para probar sin commitear hace falta
`git archive --worktree-attributes`, porque si no git lee el `.gitattributes` del commit y parece
que la lista no hace nada.

## Convenciones a respetar

- **`index.js` está en CRLF.** Varios editores lo pasan a LF al guardar y eso convierte el diff en el
  archivo entero. Verificalo con `git ls-files --eol index.js` antes de commitear: la columna `w/`
  tiene que decir `w/crlf`. (`file` no existe en Windows, y `git ls-files` además te muestra cómo
  quedó el blob, que es lo que realmente importa.)
- Los mensajes de commit y los comentarios del código van **en español**, como el resto del repo.
- Los templates viejos (`recaps/`, `recap/`) se dejan en su lugar hasta que el unificado se estabilice:
  son el plan de rollback.
- **`loto-pool/` es el lower de 4 bolos y `loto-pool-5/` el de 5. Los dos están vivos.** Loto Pool
  pasó a 5 bolos en diciembre de 2026 con una entrega nueva del diseñador, pero el arte cambió: la
  tarjeta va de blanca a azul y el paso entre bolos baja de 213,7 a 197 px para que entren los cinco
  en el mismo ancho. O sea que **4 bolos en el arte de 5 quedan descentrados ~96 px a la izquierda**,
  y no alcanza con esconder el quinto. Por eso son dos carpetas: la app instalada (3.5.0) sigue
  pidiendo `loto-pool/` y tiene que ver exactamente lo que veía; sólo la 3.7.0 pide `loto-pool-5/`.
  `loto-pool/` **no es código muerto** y no se borra hasta que no quede ninguna instalación vieja,
  aunque `master` del controlador ya no lo invoque. El recap es el caso opuesto: es uno solo y
  decide por el payload — ver el [README de recap-uni](recap-uni/README.md).
- Las dos entradas del build del recap unificado viven en `tools/` (`origen-recap-master.json` y
  `origen-loop.json`). Son la entrega de agosto de 2026 ya deduplicada, no material crudo: sus
  imágenes no están porque las levanta de `recap-uni/images/` y `sequence/full/images/`. El resto de
  esa entrega (`New_aug_2026/`) se borró del árbol; queda en el tag **`entrega-agosto-2026`**
  (`git show entrega-agosto-2026 --stat`). Ese commit **no es ancestro de `main`**: el tag es lo
  único que lo sostiene, y por eso está pusheado. No lo borres del remoto.
- **`sequence/full/images/` la usa también `recap-uni/`**, no sólo los recaps viejos. Cuando se
  borren `recap/` y `recaps/`, esa carpeta se queda.

- **`sequence/lower/images/` la comparten diez templates** (autoridades, crawl, host, lotería real,
  loto pool, loto real…). Una entrega nueva de un lower third trae sus propios 51 PNG de la
  transición: antes de copiarlos, comparalos por hash. En diciembre de 2026, 49 eran idénticos y los
  otros dos —`img_48` e `img_49`— eran los originales del diseñador, que en el repo están pisados a
  propósito con una copia de `img_47` y guardados al lado como `img_48.bk.png` e `img_49.bk.png`.
  Copiarlos le habría cambiado la transición a los diez. Lo único que hay que tocar es el `u` de los
  assets, que viene en `images/` y va `../sequence/lower/images/`.

## Cosas rotas conocidas, preexistentes

No son regresiones; si las tocás, que sea a propósito.

- `host/index.html` pide `host.json` pero el archivo es `Host.json`. Anda en Windows, falla en
  cualquier sistema sensible a mayúsculas.
- El controlador invoca dos templates que no existen acá, desde código **activo** (visto en
  `LotoReal` v3.3.4): `autoridades/index_4` (sólo hay `index_1..3`) y `recaps/LP` (hay
  `LP-LotoR.html`, no `LP.html`). Si esas dos salidas fallan en aire, es esto y no el template.
- `crawl/cintillo.html` no usa `index.js` sino su propio motor (`cintillo.js`).
- El `data.all.json` de `loto-pool/` y el de `loto-pool-5/` traen el marker de loop como
  `cm: "loop"`, sin el prefijo `name:` que pide `parsePayloadLines` (es la trampa 2 de más
  arriba). Queda indexado como `markers[undefined]`, así que `resultado.html` no loopea ni
  anima el `stop`. Los dos archivos son idénticos en esto: la entrega nunca se normalizó en ese
  punto, y se dejó así a propósito para no cambiarle la salida a una instalación que ya la tiene
  de esa forma. Si alguna vez se arregla, va en los dos a la vez.
- Un `UPDATE` que llega después de que la animación principal terminó su tramo de entrada escribe el
  dato pero no se re-renderiza hasta el próximo movimiento. Pasa igual en los recaps viejos.
