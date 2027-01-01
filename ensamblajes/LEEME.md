# Guía de ensamblajes

App web para comprender, elegir y combinar sistemas de ensamblaje: adhesivos, piezas, encajes, amarres y uniones por proceso.

- Web: https://maximiliano-dsn.github.io/Fabs/ensamblajes/
- Datos: [`datos/sistemas.csv`](datos/sistemas.csv), una fila por sistema
- Combinaciones: [`datos/combinaciones.csv`](datos/combinaciones.csv), una fila por ensamble mixto
- Productos: [`datos/productos.csv`](datos/productos.csv), una fila por producto a la venta en Chile
- App: [`index.html`](index.html), lee los datos cada vez que se abre

## Actualizar los datos

1. Abre el archivo de la carpeta `datos` que quieras cambiar en GitHub y presiona el lápiz.
2. Edita, agrega o borra una fila. Si un texto lleva comas, enciérralo entre comillas.
3. Guarda con *Commit changes*. La web se actualiza sola en unos minutos.

También puedes editarlo en Excel o Google Sheets y volver a subirlo como CSV UTF-8. La app acepta coma o punto y coma como separador.

Si una fila tiene un valor que no existe, la app no la muestra y avisa arriba cuál es y por qué.

## Columnas de sistemas

Para poner varios valores en una celda, sepáralos con `|`, por ejemplo `metal|madera`.

| Columna | Valores |
| --- | --- |
| `id` | Texto único, sin espacios. No lo cambies después |
| `nombre` | Texto libre |
| `familia` | `A` adhesivos dosificados, `B` adhesivos con forma, `C` mecánicos por metro, `D` piezas discretas, `E` encajes integrados, `F` hilos y amarres, `G` unión por proceso |
| `principio` (varios) | `forma`, `fuerza`, `material`. El primero es el dominante |
| `desarme` | `libre`, `pocas`, `dano`, `permanente` |
| `equipo` | `ninguno`, `manual`, `maquina` |
| `materiales` (varios) | `madera`, `metal`, `plastico`, `pepp` (PE o PP), `textil`, `papel`, `vidrio`, `espuma`, `bio` (biomaterial) |
| `une_distintos` | `si`, `no`: si une materiales de distinta clase |
| `cargas` (varios) | `corte`, `traccion`, `pelado`: las que resiste bien. Puede quedar vacío |
| `sella` | `si`, `no` |
| `elegir`, `evitar` | Texto libre |
| `madurez` | `establecido`, `industrial`, `comercial`, `investigacion` |
| `fuente` | Enlace que empiece con `https://`, o vacío |
| `prioritario` | `si`, `no`: si es común, probado y fácil de conseguir. Son los que *Elegir* muestra primero |
| `resistencia` | `1` baja, `2` media, `3` alta |
| `rapidez` | `1` lenta, `2` media, `3` rápida |
| `discreta` | `1` se nota, `2` se nota poco, `3` casi no se ve |
| `separacion` | Materiales al final: `1` quedan mezclados, `2` se separan con trabajo, `3` se separan limpios o se reciclan juntos |
| `origen` | Qué agrega la unión: `ninguno`, `renovable`, `metal`, `sintetico`, `mixto` |
| `cuidado` | Al fabricar: `1` exige ventilación y guantes, `2` conviene ventilar, `3` precaución habitual |

La prioridad *Que sea circular* promedia `desarme` y `separacion`. Si los materiales quedan mezclados, vale cero. Es una orientación, no un análisis de ciclo de vida.

## Columnas de productos

| Columna | Valores |
| --- | --- |
| `sistemas` (varios) | `id` de `sistemas.csv` |
| `producto`, `marca`, `tipo`, `sirve`, `evitar`, `tienda`, `nota` | Texto libre |
| `precio_clp` | Solo números, o vacío |
| `precio_fecha` | `AAAA-MM-DD`, día en que viste el precio |
| `enlace` | Debe empezar con `https://` |

## Columnas de combinaciones

| Columna | Valores |
| --- | --- |
| `nombre`, `por_que`, `cuidado` | Texto libre |
| `contextos` (varios) | `muebles`, `impresion3d`, `corte`, `electronica`, `metal`, `vehiculos`, `maquinas`, `letreros`, `vidrio`, `textil`, `bio` |
| `piezas` (varios) | `id:roles:texto`, por ejemplo `iman:aprieta:Mantiene cerrado`. Roles: `ubica`, `carga`, `aprieta`, `sella`, `asegura`. Para dos roles usa `+` |
| `fuente` | Enlace que empiece con `https://`, o vacío |

## Marca

Colores, tipografía (Open Sans) y logo siguen el manual de marca del FabLab de agosto de 2024. Los colores están juntos al inicio de `index.html`.

## Verla en tu computador

El navegador no deja leer el CSV si abres el archivo con doble clic. Desde esta carpeta:

```
python3 -m http.server 8000
```

Luego abre http://localhost:8000

## Alcance

Los valores describen el uso típico y son criterio técnico general, salvo las filas con fuente. El asistente filtra opciones, no calcula resistencia.
