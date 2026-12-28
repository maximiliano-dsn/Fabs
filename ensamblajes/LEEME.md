# Guía de ensamblajes

App web para comprender y elegir sistemas de ensamblaje: adhesivos, piezas, encajes, amarres y uniones por proceso.

- Web: https://maximiliano-dsn.github.io/Fabs/ensamblajes/
- Datos: [`datos/sistemas.csv`](datos/sistemas.csv), una fila por sistema
- App: [`index.html`](index.html), lee los datos cada vez que se abre

## Actualizar los datos

1. Abre `datos/sistemas.csv` en GitHub y presiona el lápiz.
2. Edita, agrega o borra una fila. Si un texto lleva comas, enciérralo entre comillas.
3. Guarda con *Commit changes*. La web se actualiza sola en unos minutos.

También puedes editarlo en Excel o Google Sheets y volver a subirlo como CSV UTF-8. La app acepta coma o punto y coma como separador.

Si una fila tiene un valor que no existe, la app no la muestra y avisa arriba cuál es y por qué.

## Columnas

Para poner varios valores en una celda, sepáralos con `|`, por ejemplo `metal|madera`.

| Columna | Valores |
| --- | --- |
| `id` | Texto único, sin espacios. No lo cambies después |
| `nombre` | Texto libre |
| `familia` | `A` adhesivos dosificados, `B` adhesivos con forma, `C` mecánicos por metro, `D` piezas discretas, `E` encajes integrados, `F` hilos y amarres, `G` unión por proceso |
| `principio` (varios) | `forma`, `fuerza`, `material`. El primero es el dominante |
| `desarme` | `libre`, `pocas`, `dano`, `permanente` |
| `equipo` | `ninguno`, `manual`, `maquina` |
| `materiales` (varios) | `madera`, `metal`, `plastico`, `pepp` (PE o PP), `textil`, `papel`, `vidrio`, `espuma` |
| `une_distintos` | `si`, `no`: si une materiales de distinta clase |
| `cargas` (varios) | `corte`, `traccion`, `pelado`: las que resiste bien. Puede quedar vacío |
| `sella` | `si`, `no` |
| `elegir`, `evitar` | Texto libre |
| `madurez` | `establecido`, `industrial`, `comercial`, `investigacion` |
| `fuente` | Enlace que empiece con `https://`, o vacío |

## Verla en tu computador

El navegador no deja leer el CSV si abres el archivo con doble clic. Desde esta carpeta:

```
python3 -m http.server 8000
```

Luego abre http://localhost:8000

## Alcance

Los valores describen el uso típico y son criterio técnico general, salvo las filas con fuente. El asistente filtra opciones, no calcula resistencia.
