# StochRSI MTF Confluence

![CI](https://github.com/<your-user>/stochrsi-mtf-confluence/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

Escáner de **confluencias multi-temporalidad con el RSI estocástico** para **criptomonedas** (Binance) y, opcionalmente, **forex** (Yahoo Finance). Detecta cuándo varias temporalidades (por defecto 5m, 15m, 30m, 1h y 4h) coinciden en sobreventa o sobrecompra, **sin sesgo de anticipación (look-ahead bias)**.

> ⚠️ Proyecto educativo y de portafolio. No constituye asesoría financiera.

## Características

- RSI de Wilder y RSI estocástico (%K / %D) con parámetros configurables (por defecto 14, 14, 3, 3 como en TradingView).
- Los precios se descargan de fuentes reales; el indicador se calcula localmente, porque ni Binance ni Yahoo publican el RSI estocástico ya calculado.
- Alineación multi-temporalidad correcta: una vela de temporalidad superior solo se usa **cuando ya ha cerrado**.
- Reglas de confluencia configurables: umbrales, número mínimo de temporalidades y cruce %K/%D opcional en la temporalidad base.
- Fuentes de datos intercambiables mediante un `Protocol` (`ccxt` para cripto, `yfinance` para forex).
- CLI y API de Python, tests sin acceso a red y CI en GitHub Actions.

## Instalación

Requiere Python 3.10 o superior.

```bash
git clone https://github.com/<your-user>/stochrsi-mtf-confluence.git
cd stochrsi-mtf-confluence
python -m venv .venv
```

Activa el entorno virtual según tu sistema:

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# Windows (CMD)
.venv\Scripts\activate.bat
# Mac / Linux
source .venv/bin/activate
```

Instala el proyecto con sus dependencias y herramientas de desarrollo:

```bash
pip install -e ".[dev]"
```

## Uso

### CLI

```bash
# BTC/USDT en Binance con las 5 temporalidades; basta con que coincidan 3
stochrsi-mtf scan --market crypto --symbols BTC/USDT --min-confluence 3

# Lo mismo, indicando las temporalidades de forma explícita
stochrsi-mtf scan --market crypto --symbols BTC/USDT \
    --timeframes 5m 15m 30m 1h 4h --min-confluence 3

# Exigir además un cruce %K/%D en la temporalidad más corta (5m)
stochrsi-mtf scan --market crypto --symbols BTC/USDT --min-confluence 3 --require-cross

# Guardar resultados en un CSV
stochrsi-mtf scan --market crypto --symbols BTC/USDT --min-confluence 3 --csv resultados.csv

# Opcional: forex con Yahoo Finance
stochrsi-mtf scan --market forex --symbols EURUSD \
    --timeframes 5m 15m 30m 1h 4h --min-confluence 3
```

Notas importantes:

- Sin `--min-confluence`, **deben coincidir todas las temporalidades a la vez** (las cinco por defecto), algo que ocurre muy pocas veces. Con 3 o 4 se obtienen señales con una frecuencia razonable.
- Con `-v` se muestran mensajes de depuración y, si algo falla, el motivo completo: `stochrsi-mtf -v scan ...`.
- `--limit` indica cuántas velas se descargan por temporalidad (máximo 1000 en Binance; por defecto 500).
- Si Binance no está disponible en tu región o red, prueba otro exchange de ccxt, por ejemplo `--exchange kraken`.

Forma de la salida (los valores de este ejemplo son inventados; la tabla real muestra un `%K` por cada temporalidad):

```
  symbol                     time    close signal  oversold_count  overbought_count  5m_k  15m_k  30m_k  1h_k  4h_k
 BTC/USDT 2026-01-15 10:15:00+00:00 98000.1   LONG               4                 0  11.2   12.4    9.8   8.7  35.0
```

### API de Python

```python
from stochrsi_mtf import SignalConfig, StochRSIParams, scan
from stochrsi_mtf.data import CcxtProvider

result = scan(
    CcxtProvider("binance"),
    symbols=["BTC/USDT"],
    timeframes=["5m", "15m", "30m", "1h", "4h"],
    params=StochRSIParams(),
    config=SignalConfig(oversold=20, overbought=80, min_confluence=3),
)
print(result)
```

## Ejecución paso a paso en VS Code

1. Instala Python 3.10+ y VS Code con la extensión **Python** de Microsoft.
2. `File → Open Folder` y abre la carpeta del proyecto (la que contiene `pyproject.toml`).
3. Abre la terminal integrada (`Terminal → New Terminal`).
4. Crea y activa el entorno virtual (ver *Instalación*). Verás `(.venv)` al inicio de la línea.
5. `Ctrl+Shift+P` → **Python: Select Interpreter** → elige el que está dentro de `.venv`.
6. `pip install -e ".[dev]"`
7. `pytest -q` debe terminar con todos los tests en verde.
8. Ejecuta el escáner con los comandos de la sección *CLI*.

## Cómo funciona

```mermaid
flowchart LR
    A[DataProvider<br/>ccxt / yfinance] --> B[drop_unclosed<br/>solo velas cerradas]
    B --> C[StochRSI por<br/>temporalidad]
    C --> D[align_to_base<br/>merge_asof backward]
    D --> E[detect_confluence]
    E --> F[Tabla / CSV]
```

**Sin look-ahead.** Cada vela tiene un instante de *disponibilidad* = apertura + duración. Cada vela de la temporalidad base se une con la última vela superior cuya disponibilidad es menor o igual a la suya (`pd.merge_asof(direction="backward")`). Así, a las 07:00 la vela de 4h de las 04:00 aún se está formando y se usa el valor de la vela anterior. Está cubierto por `tests/test_mtf.py`.

**Regla de confluencia.**

| Condición | Resultado |
|---|---|
| %K < `oversold` en ≥ `min_confluence` temporalidades | `LONG` |
| %K > `overbought` en ≥ `min_confluence` temporalidades | `SHORT` |
| Ambas condiciones a la vez, o ninguna | `NEUTRAL` |
| `--require-cross` | además, cruce %K/%D en la temporalidad base en la misma vela |

Los valores NaN (periodo de calentamiento del indicador) nunca cuentan para una confluencia.

## Estructura

```
src/stochrsi_mtf/
├── indicators.py   # RSI de Wilder y StochRSI
├── timeframes.py   # parseo de temporalidades y filtrado de velas cerradas
├── data.py         # proveedores de datos (ccxt, yfinance)
├── mtf.py          # alineación multi-temporalidad
├── signals.py      # reglas de confluencia
├── scanner.py      # orquestación
└── cli.py          # interfaz de línea de comandos
tests/              # pytest, sin acceso a red
```

## Pruebas y validación

```bash
ruff check .
pytest
```

Los tests cubren el cálculo de los indicadores, la alineación sin look-ahead, las reglas de confluencia, la conversión de las respuestas de ccxt y yfinance (con respuestas simuladas) y la CLI. **No acceden a internet**, por lo que no prueban que Binance o Yahoo estén disponibles.

Para validar el cálculo con datos reales, ejecuta el escáner y compara el `%K` de cada temporalidad con el indicador *Stochastic RSI* (14, 14, 3, 3) de TradingView en el mismo par y temporalidad. La última vela de TradingView aún se está formando: compara con la **última vela cerrada**. Pueden existir diferencias pequeñas en las primeras velas por el calentamiento del indicador.

## Limitaciones conocidas

- Yahoo Finance limita el histórico intradía (~60 días en 5m, 15m y 30m; ~2 años en 1h) y no ofrece 4h nativo: se construye desde 1h con anclaje en 00:00 UTC, que puede diferir de las velas de 4h de tu bróker. El volumen en forex no es significativo.
- `yfinance` es una librería no oficial y puede cambiar o fallar sin aviso.
- El RSI usa suavizado de Wilder sembrado con `ewm`; converge con TradingView tras el calentamiento pero los primeros valores pueden diferir ligeramente.
- Es un escáner de la última vela cerrada, no un backtester.

## Hoja de ruta

- [ ] Backtesting con comisiones y deslizamiento
- [ ] Gráficos de las confluencias (matplotlib / plotly)
- [ ] Alertas por Telegram / webhook
- [ ] Modo *watch* con ejecución periódica
- [ ] Archivo de configuración YAML

## Licencia

MIT. Ver [LICENSE](LICENSE).
