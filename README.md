# Análisis y Predicción de Generación Eléctrica en Canarias

## El Problema
El sistema eléctrico de Canarias es un sistema aislado con alta dependencia de combustibles fósiles (ciclo combinado, motores diésel, turbinas de gas/vapor). La penetración de renovables en 2026 tuvo una **media de 2026 (1 de enero – 3 de noviembre) del 21,82 %**, con un mínimo diario del **4,16 %** y un máximo del **41,59 %**. Comprender los factores que impulsan la generación renovable y poder predecirla es clave para la planificación, operación y transición energética de las islas.

## Fuentes de Datos
| Fuente | Descripción | Enlace |
|--------|-------------|--------|
| **REE REData (API pública)** | Estructura de generación del sistema eléctrico de Canarias (identificador 8742), datos diarios por tecnología desde 2026-01-01 | https://apidatos.ree.es/es/datos/generacion/estructura-generacion |
| **Open-Meteo (API gratuita, sin clave)** | Datos meteorológicos históricos y de previsión: viento medio a 10 m, racha máxima, radiación solar. 4 puntos estratégicos con alta concentración de parques eólicos/fotovoltaicos: Arinaga (Gran Canaria), Granadilla (Tenerife), Fuerteventura centro, Lanzarote centro | https://open-meteo.com/ |

## Hallazgo Principal
El viento explica el **85 % de la variación del % renovable total (r = 0,92)**; con el % eólico, **r = 0,94**; la eólica representa el **73 % de la generación renovable**. La generación eólica está fuertemente acoplada al recurso eólico local.

## Modelo Predictivo
Regresión lineal múltiple (4 features: viento medio en Arinaga, Granadilla, Fuerteventura, Lanzarote) entrenada con datos de **enero–agosto 2026** (243 días) y validada en **septiembre–octubre 2026** (61 días):

| Métrica | Valor |
|---------|-------|
| **R² (validación)** | **0.90** |
| **MAE (validación)** | **2,19 p.p.** |
| **Mejora vs. persistencia** | **66 % menos error** (persistencia MAE = 6,33 p.p.) |

El modelo supera claramente a la predicción ingenua (persistencia: "mañana = hoy").

## Gráficas Incluidas
- `graficas/evolucion_renovable_90d.png` — Evolución diaria del % renovable (últimos 90 días) con media móvil 7 días.
  ![Evolución % Renovable 90 días](graficas/evolucion_renovable_90d.png)
- `graficas/mix_tecnologia_4sem.png` — Mix tecnológico por semanas naturales (lunes-domingo), renovables agrupadas arriba.
  ![Mix tecnológico 4 semanas](graficas/mix_tecnologia_4sem.png)
- `graficas/validacion_modelo_eolica.png` — Comparación predicción vs. real en validación (Sep-Oct 2026).
  ![Validación modelo eólica](graficas/validacion_modelo_eolica.png)

## Estructura del Proyecto
```
energia-canarias/
├── data/
│   ├── historico.csv      # Generación diaria por tecnología (REE)
│   ├── meteo.csv          # Viento y radiación diarios 4 puntos (Open-Meteo)
│   └── predicciones.csv   # Predicciones diarias % eólica + real + error
├── src/
│   ├── resumen_ree.py          # Resumen diario + actualiza historico + meteo
│   ├── analisis_semanal.py     # Análisis semanal + gráficas
│   ├── rellenar_historico.py   # Backfill histórico REE
│   ├── rellenar_meteo.py       # Backfill histórico Open-Meteo
│   ├── modelo_eolica.py        # Entrena y evalúa modelo regresión eólica
│   ├── predecir_eolica_diaria.py # Predicción diaria con forecast viento
│   ├── evaluar_baseline.py     # Comparativa vs. persistencia
│   ├── ree_utils.py            # Utilidades API REE
│   └── meteo_utils.py          # Utilidades API Open-Meteo
├── graficas/                # PNGs generados
├── models/                  # Modelo entrenado (.pkl)
├── app.py                   # Aplicación Streamlit
├── requirements.txt
└── README.md
```

## Cómo Ejecutar

1. **Instalar dependencias**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Generar datos históricos** (una vez):
   ```bash
   python src/rellenar_historico.py
   python src/rellenar_meteo.py
   python src/modelo_eolica.py
   ```

3. **Predicción diaria** (automatizada por cron a las 08:15):
   ```bash
   python src/predecir_eolica_diaria.py
   ```

4. **Análisis semanal** (automatizado por cron los lunes a las 08:30):
   ```bash
   python src/analisis_semanal.py
   ```

5. **Dashboard interactivo (Streamlit)**:
   ```bash
   streamlit run app.py
   ```

## Automatización
El sistema se ejecuta de forma autónoma mediante un **agente Hermes** con zona horaria **Atlantic/Canary**:
- **Actualización diaria de datos** (08:00): consulta REE, guarda en `data/historico.csv`, descarga meteorología en `data/meteo.csv`.
- **Predicción diaria** (08:15): usa forecast de viento (Open-Meteo, 4 puntos) + modelo lineal → `data/predicciones.csv`.
- **Análisis semanal** (lunes 08:30): % renovable medio, día más/menos renovable, mix 4 semanas, gráficas → `graficas/`.

## Resultados Clave
- Dataset histórico limpio: **307 días** (2026-01-01 a 2026-11-03), sin ceros, huecos ni duplicados.
- % renovable 2026: media **21,82 %**, mín **4,16 %**, máx **41,59 %**.
- Modelo eólico robusto: **R² = 0.90**, **MAE = 2,19 p.p.**, mejora **66 %** vs. persistencia.
- Dashboard Streamlit con visualizaciones interactivas.
## Modelo de predicción (actualizado el 04/12/2026)

Desde diciembre de 2026, la predicción diaria usa un **Random Forest** reentrenado cada día con los últimos 60 días.

| Modelo | Error medio (MAE) | Sesgo | Periodo |
|---|---|---|---|
| Regresión lineal (anterior) | 4,70 p.p. | +4,30 | 18/11–03/12/2026 (15 días) |
| Random Forest (actual) | 2,39 p.p. | −0,62 | Mismo periodo |

Cómo se llegó a este cambio:

1. El modelo lineal, entrenado con datos de verano, sobreestimó la eólica 14 de cada 15 días en otoño (deriva estacional).
2. Una primera comparación daba un error casi nulo por una fuga de datos (las fechas de prueba estaban dentro del entrenamiento). Se descartó.
3. Validación walk-forward: entrenar solo con los días anteriores y predecir el siguiente, usando las previsiones meteorológicas históricas de Open-Meteo.
4. Dos semanas en paralelo ("modo sombra") antes de sustituir al modelo lineal.

Limitación conocida: los días de mucho viento (eólica por encima del 15 %), el Random Forest se queda corto.

El modelo lineal se sigue calculando como referencia en `data/predicciones.csv`; el Random Forest guarda sus resultados en `data/predicciones_sombra.csv`.

![Real vs. dos modelos](graficas/linkedin/comparacion_modelos.png)
