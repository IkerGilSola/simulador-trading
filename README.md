# Simulador de trading

👉 **Úsalo aquí: [ikergilsola.github.io/simulador-trading](https://ikergilsola.github.io/simulador-trading/)**

Practica trading con **datos reales de Binance** y **dinero ficticio**. El mercado avanza vela a vela, como si fuera en directo, y tú decides cuándo comprar, vender o cerrar.

## Cómo se juega

1. Elige moneda (BTC, ETH, SOL, BNB, XRP o DOGE) y temporalidad (1 hora, 4 horas o 1 día).
2. Con **Fecha a ciegas** se carga un trozo aleatorio del historial y no sabes qué fecha es, así no puedes hacer trampa recordando lo que pasó. La fecha se revela al final.
3. Pulsa **Play** o avanza vela a vela, y abre operaciones:
   - **Comprar (long):** ganas si el precio sube.
   - **Vender (short):** ganas si el precio baja.
   - Elige qué parte del capital arriesgas (10-100 %) y pon un **stop loss** y un **take profit** automáticos.
4. Al terminar ves tu resultado comparado con **comprar al principio y no tocar nada**: el reto es ganarle.

## Qué incluye

- Gráfico de velas con volumen, marcas de entradas y salidas, y líneas de stop loss y take profit.
- Capital inicial de 10.000 $ y comisión del 0,1 % al abrir y al cerrar.
- Curva de capital, historial de operaciones y resumen final: rentabilidad, acierto, caída máxima, y mejor y peor operación.
- Historial de tus últimas partidas, guardado en el navegador.
- Atajos de teclado: `Espacio` play/pausa · `→` +1 vela · `B` comprar · `S` vender · `X` cerrar.

Si no se puede conectar con Binance, usa datos de ejemplo y lo indica en la página.

## Cómo usarlo

Es un único archivo `index.html`. Ábrelo en el navegador o publícalo con GitHub Pages (**Settings → Pages → Deploy from a branch → main**).

Gráficos hechos con [Lightweight Charts™](https://github.com/tradingview/lightweight-charts) de TradingView. Datos de mercado de la API pública de Binance.

*Es una herramienta de práctica. No es asesoramiento financiero.*
