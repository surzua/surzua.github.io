---
layout: article
title: "Radar de Shocks USD/CLP: Pronósticos Probabilísticos, LLMs, Escenarios 2D y MLOps a Costo Cero"
subtitle: "Cómo construí una plataforma abierta y auditable sobre el dólar en Chile que separa escenarios de pronósticos, demuestra cuándo el Machine Learning y los LLMs no vencen al Random Walk, y se actualiza sola cada día hábil con registro inmutable SHA-256."
category: "Finanzas Cuantitativas, ML & MLOps"
domain_class: "finance"
date: 2026-12-15
read_time: "17 min de lectura"
permalink: /articulos/radar-dolar-cl-shocks-pronosticos-escenarios/
---

<div class="article-action-banner">
  <div>
    <div style="font-weight: 700; color: var(--text-primary); font-size: 1.05rem; margin-bottom: 4px;">
      🛰️ Explora la plataforma en vivo (gratuita, abierta y sin registro)
    </div>
    <div style="font-size: 0.88rem; color: var(--text-secondary);">
      Simula montos en CLP, audita pronósticos congelados con SHA-256, explora escenarios condicionales de cobre y dólar global o reproduce el proyecto offline con 3 notebooks.
    </div>
  </div>
  <div class="article-action-buttons">
    <a href="https://radar-dolar.streamlit.app/" target="_blank" rel="noopener noreferrer" class="btn btn-primary btn-sm">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path><polyline points="15 3 21 3 21 9"></polyline><line x1="10" y1="14" x2="21" y2="3"></line></svg>
      Abrir App en Vivo ➔
    </a>
    <a href="https://github.com/surzua/radar_dolar" target="_blank" rel="noopener noreferrer" class="btn btn-secondary btn-sm">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"/></svg>
      GitHub: radar_dolar
    </a>
  </div>
</div>

<div class="article-callout tip">
  <div class="article-callout-title">
    <span>📌</span> Tesis Ejecutiva en 30 Segundos
  </div>
  <p>
    Cada vez que el dólar en Chile supera los &#36;1.000, el debate público se llena de certezas improvisadas: titulares que mezclan el cierre de la Bolsa Electrónica (BEC) con el dólar observado del Banco Central, "proyecciones" sin intervalos de incertidumbre y promesas de que la IA o las noticias predicen el tipo de cambio de mañana.
  </p>
  <p>
    Para responder con evidencia a una pregunta concreta —<strong>¿qué sabemos hoy sobre los posibles movimientos del USD/CLP, y cuánto mejora esa información frente a una referencia simple?</strong>— construí <strong><a href="https://radar-dolar.streamlit.app/" target="_blank" rel="noopener noreferrer">Radar de shocks USD/CLP</a></strong>, una plataforma abierta de 8 etapas (<code>v0.7.1</code>) con datos oficiales del Banco Central de Chile (BCCh), 103 pruebas automatizadas y actualización diaria autónoma a costo cero. Los resultados reales en periodo <em>holdout</em> (2025–2026, cero tuning) desafían el <em>hype</em>:
  </p>
  <ul style="margin-top: 10px; margin-bottom: 0;">
    <li><strong>Meese–Rogoff sigue vivo:</strong> en pronóstico <em>ex ante</em> a 1 y 5 días hábiles, <strong>LightGBM cuantílico no supera al Random Walk</strong> (-0,44% y -2,20% en pérdida pinball). En cambio, un modelo estadístico parsimonioso de volatilidad —<strong>GARCH(1,1)-t</strong>— sí logra vencerlo levemente (+0,78% y +0,53%), mantiene calibrada la banda del 80% y es el <strong>único modelo con Brier Skill Score positivo (+2,89%)</strong> para alertar shocks mayores a ±2%.</li>
    <li><strong>¿Aportan las noticias procesadas con LLMs?</strong> A pesar de lograr una concordancia perfecta en auditoría humana ($\kappa = 1{,}00$) con <code>gemini-3.5-flash-lite</code>, agregar texto estructurado <strong>no produce mejoras concluyentes</strong> a 1 ni 5 días y <strong>empeora significativamente a 20 días</strong> (IC 95% por <em>block bootstrap</em>). Además, un LLM puede tener memoria de eventos pasados: por eso congelamos un <strong>ledger prospectivo con SHA-256</strong> para evaluar solo el futuro.</li>
    <li><strong>La gran distinción (Pronóstico ≠ Escenario Condicional):</strong> el cobre refinado BML y un índice abierto de Dólar Global G6 (sin CLP) <em>rezagados</em> tampoco le ganan al Random Walk. Pero en modo <strong>escenario condicional</strong> (<em>"si el cobre cae X% y el dólar global sube Y%"</em>), reducen la pérdida pinball en <strong>+10,0% (h=1), +22,7% (h=5) y +27,4% (h=20)</strong>, protegidos por una frontera geométrica 2D que bloquea cualquier extrapolación fantasiosa.</li>
    <li><strong>MLOps auditable a costo cero:</strong> un disparo externo vía <code>cron-job.org</code> (19:00 Santiago, con respaldo nocturno a las 02:17 UTC) ejecuta modo <code>daily-light</code> lunes–jueves (corte vigente, ledger SHA-256 y extracción LLM incremental con caché) y backtest completo semanal los viernes, alerta por GitHub Issue y Telegram ante fallos, y <strong>desactiva automáticamente los pronósticos vigentes</strong> si los datos superan 5 días hábiles de antigüedad.</li>
  </ul>
</div>

---

## 1. El Detonante: Por Qué Hablar del Dólar en Chile Suele Confundir

A fines de noviembre de 2026, el tipo de cambio en Chile volvió a rozar máximos históricos y tanto el Banco Central como el Ministerio de Hacienda debieron pronunciarse sobre la posibilidad de una eventual intervención cambiaria. En menos de 24 horas reaparecieron tres confusiones clásicas que dificultan cualquier conversación informada sobre el dólar:

1. **Mezclar referencias de precio distintas:** la prensa suele reportar el cierre intradía de la Bolsa Electrónica de Chile (BEC), mientras los contratos, impuestos y estadísticas oficiales usan el **Dólar Observado diario del Banco Central de Chile** (serie oficial `F073.TCO.PRE.Z.D`, promedio ponderado de operaciones bancarias del día hábil anterior). Compararlos como si fueran el mismo número distorsiona los retornos diarios.
2. **Confundir tres preguntas matemáticas diferentes:**
   - **Conversión determinista:** *"Si debo US&#36; 2.000 y el dólar llega a &#36;1.050, ¿cuántos pesos son?"* → aritmética exacta, sin modelo.
   - **Pronóstico probabilístico *ex ante*:** *"Con la información pública disponible hoy a las 18:00 en Santiago, ¿qué rango de precios es plausible en 1, 5 o 20 días hábiles?"* → estimación evaluable fuera de muestra.
   - **Escenario condicional:** *"Si el cobre cayera 3% y el dólar global subiera 1,5% la próxima semana, ¿cómo se desplazaría históricamente la distribución del USD/CLP?"* → ejercicio condicional, **no** una predicción de que ese shock vaya a ocurrir ni una relación causal garantizada.
3. **Ocultar los resultados negativos:** en ciencia de datos financiera existe un sesgo enorme hacia publicar solo backtests "ganadores" (muchas veces contaminados por fuga temporal o sobreajuste) y esconder los modelos que pierden contra una línea base trivial.

**Radar de shocks USD/CLP** nació para construir el antídoto completo: una sola aplicación pública que creció en **8 etapas acumulativas (Etapas 0 a 7)**, donde cada decisión metodológica, cada fecha de corte y cada fallo del modelo frente al benchmark queda a la vista del lector.

<div class="article-figure">
  <div class="article-figure-container">
    <img src="/assets/images/radar-dolar/fig1_historia_shocks_usdclp.png" alt="Serie histórica del Dólar Observado BCCh 2015-2026 con shocks y partición holdout" loading="lazy">
  </div>
  <div class="article-figcaption">
    <strong>Figura 1: Dólar Observado del Banco Central de Chile (2015–2026, 2.976 observaciones hábiles).</strong><br>
    <em>Panel Superior:</em> Evolución oficial de la serie <code>F073.TCO.PRE.Z.D</code>, hitos de intervención y shocks del corpus curado, y separación estricta entre el periodo de desarrollo (2015–2024) y el periodo <em>holdout</em> (2025–2026, congelado sin tuning). <em>Panel Inferior:</em> Retorno logarítmico a 5 observaciones hábiles con las bandas de alerta de shock (±2,0%).
  </div>
</div>

---

## 2. Arquitectura End-to-End: Rigor de Producción a Costo Cero

Un principio de diseño clave fue que la app **jamás debe reentrenar modelos pesados ni llamar a APIs de LLMs cuando un usuario abre una pestaña**. Todo el cómputo ocurre en pipelines reproducibles desacoplados (`src/radar_dolar/`), que escriben artefactos compactos y versionados en Parquet/JSON (`artifacts/`) servidos en milisegundos desde Streamlit Community Cloud.

```mermaid
flowchart LR
    subgraph Fuentes["1. Fuentes Oficiales y Abiertas"]
        BCCH["API REST BCCh<br/>F073 USD/CLP · F019 Cobre<br/>F072 Paridades G6"]
        FED["Feeds RSS Oficiales<br/>Federal Reserve Board"]
        CUR["Corpus Curado Git<br/>83 eventos con licencia"]
    end

    subgraph Core["2. Pipeline Idempotente (src/radar_dolar)"]
        VAL["Validación & Cuarentena<br/>Unicidad · Positividad · Corte 18:00 CL"]
        MOD["Modelos & Backtest con Embargo<br/>RW · GARCH-t · LightGBM · Condicional 2D"]
        LLM["Extractor LLM Opcional<br/>Pydantic · Auditoría κ · Block Bootstrap"]
    end

    subgraph Ops["3. Artefactos, Inmutabilidad y MLOps"]
        ART["Parquet / JSON Precalculados<br/>tournament · forecast · scenarios · ablation"]
        LED["Ledgers Append-Only (SHA-256)<br/>forecast_ledger · frozen_extractions"]
        GHA["cron-job.org 19:00 CL<br/>L–J daily-light · V full<br/>Respaldo 02:17 UTC + Telegram"]
    end

    subgraph UI["4. App Pública (Streamlit Cloud)"]
        APP["8 Páginas Interactivas<br/>Compuerta de Frescura (>5d hábiles)"]
    end

    BCCH --> VAL
    FED --> VAL
    CUR --> VAL
    VAL --> MOD
    VAL --> LLM
    MOD --> ART
    LLM --> ART
    MOD --> LED
    LLM --> LED
    GHA --> VAL
    GHA --> ART
    ART --> APP
    LED --> APP
```

Cada etapa vive separada con responsabilidades limpias:
- **`src/radar_dolar/`:** lógica pura y 100% testeable (ingesta, validación, features causales, modelos, backtests, eventos/LLM, escenarios y capa operativa `ops/`).
- **`configs/*.toml`:** hiperparámetros, cortes de fechas, umbrales de frescura y límites de presupuesto congelados antes de evaluar.
- **`tests/`:** 103 pruebas automatizadas (incluyendo *smoke tests* de todas las páginas Streamlit con `AppTest`), ejecutadas en cada push con `ruff` + `pytest`.

---

## 3. El Núcleo Matemático: Cero Fuga Temporal y Evaluación Honesta

Antes de comparar modelos, el proyecto fija reglas matemáticas estrictas que impiden engañarse a uno mismo en series de tiempo financieras.

### 3.1. Retornos logarítmicos y horizontes en días hábiles

Los horizontes $$h \in \{1, 5, 20\}$$ **no** se miden en días calendario (donde fines de semana y feriados bancarios distorsionan el paso), sino en **observaciones hábiles efectivas** de la serie del BCCh. El objetivo modelado es el retorno logarítmico acumulado:

$$r_{t,h} = \ln\!\left(\frac{P_{t+h}}{P_t}\right)$$

Cualquier cuantil estimado de retorno $$\hat{q}_\tau(t,h)$$ para $$\tau \in \{0{,}10,\, 0{,}50,\, 0{,}90\}$$ se traduce de vuelta a pesos chilenos de forma monótona y positiva mediante:

$$\hat{P}_{t+h}^{(\tau)} = P_t \cdot \exp\!\left(\hat{q}_\tau(t,h)\right)$$

### 3.2. Validación *walk-forward* con embargo estricto de $$h$$ observaciones

En finanzas, un error frecuente al evaluar horizontes multi-día ($$h = 5$$ o $$h = 20$$) es que las etiquetas de los últimos $$h$$ días de entrenamiento **ya contienen precios futuros** que se solapan con el inicio del bloque de validación. Para eliminar esa filtración temporal (*overlapping-label leakage*), imponemos una **hora de corte fija (`18:00 America/Santiago`)** y un **embargo explícito de $$h$$ observaciones** entre el periodo de desarrollo ($$\le \text{2024-12-31}$$) y el periodo final *holdout* ($$\text{2025+}$$):

```mermaid
flowchart LR
    DEV["Desarrollo (≤ 2024-12-31)<br/>Entrenamiento walk-forward<br/>Ajuste de hiperparámetros y umbrales"]
    EMB["EMBARGO EXCLUIDO<br/>h observaciones (1, 5 o 20)<br/>Cero solapamiento de etiquetas"]
    HOLD["Holdout Cronológico (2025–2026)<br/>Evaluación estricta fuera de muestra<br/>Cero tuning · Cero ajuste de umbrales"]
    PROSP["Ledger Prospectivo (SHA-256)<br/>Emisiones congeladas hoy<br/>Evaluadas solo cuando madura t+h"]

    DEV --> EMB --> HOLD --> PROSP
```

### 3.3. Pérdida Pinball, cruces cuantílicos y distribución explícita

Para evaluar distribuciones completas y no solo la mediana, usamos la **pérdida Pinball** (*quantile loss*) en cada cuantil $$\tau$$:

$$\mathcal{L}_\tau(y, \hat{q}_\tau) = \max\!\Big(\tau(y - \hat{q}_\tau),\; (\tau - 1)(y - \hat{q}_\tau)\Big)$$

Dos detalles técnicos que rara vez se cuidan en dashboards públicos, y que aquí se resuelven explícitamente:
1. **Cruces cuantílicos (*quantile crossing*):** cuando tres árboles independientes estiman $$q_{10}, q_{50}, q_{90}$$, ocasionalmente producen $$\hat{q}_{10} > \hat{q}_{50}$$. El sistema detecta, contabiliza en el manifiesto y corrige cada cruce mediante **reordenamiento monótono** (*quantile rearrangement*, Chernozhukov et al., 2010): $$\tilde{q}_{10} \le \tilde{q}_{50} \le \tilde{q}_{90}$$.
2. **Tres cuantiles NO definen una probabilidad arbitraria:** si un usuario pregunta *"¿cuál es la probabilidad de que el dólar supere &#36;1.050 en 5 días?"*, interpolar linealmente entre tres cuantiles es metodológicamente inválido. Para esa función implementamos un modelo **GARCH(1,1) con innovaciones Student-$$t$$** de colas pesadas:

$$\sigma_t^2 = \omega + \alpha \varepsilon_{t-1}^2 + \beta \sigma_{t-1}^2, \qquad \varepsilon_t = \sigma_t z_t, \quad z_t \sim t_\nu$$

Gracias a esa distribución paramétrica explícita, la probabilidad de superar cualquier umbral $$U$$ es una evaluación exacta de la función de distribución acumulada $$F_{t_\nu}$$, acompañada siempre de su **verificación de calibración PIT** (*Probability Integral Transform*) y **Brier Skill Score** ($$\text{BSS} = 1 - \text{BS}_{\text{modelo}}/\text{BS}_{\text{benchmark}}$$) para alertas de shocks $$\lvert r_{t,5} \rvert > 2{,}0\%$$.

---

## 4. Resultados en Holdout (2025–2026): Honestidad Frente al Hype del ML

¿Qué pasó cuando congelamos todos los modelos y los sometimos al periodo *holdout* 2025–2026 (466 a 485 días hábiles reales, sin tocar ni un parámetro)?

<div class="article-figure">
  <div class="article-figure-container">
    <img src="/assets/images/radar-dolar/fig2_torneo_modelos_holdout.png" alt="Resultados del torneo retrospectivo en holdout 2025-2026" loading="lazy">
  </div>
  <div class="article-figcaption">
    <strong>Figura 2: Desempeño fuera de muestra en Holdout (2025–2026) frente al benchmark Random Walk.</strong><br>
    <em>Panel A:</em> Ganancia porcentual en pérdida Pinball promedio (positivo = mejor que RW). <em>Panel B:</em> Calibración de la banda del 80% [q10, q90] (la zona verde marca ±5 pp en torno al objetivo nominal). <em>Panel C:</em> Brier Skill Score y ROC-AUC en alertas de movimiento fuerte (|r₅| > 2%).
  </div>
</div>

### Tabla Comparativa en Holdout (2025–2026)

<div class="article-table-wrapper">
  <table>
    <thead>
      <tr>
        <th style="text-align: center;">Horizonte</th>
        <th style="text-align: left;">Modelo</th>
        <th style="text-align: center;">MAE (CLP)</th>
        <th style="text-align: center;">Pinball Prom.</th>
        <th style="text-align: center;">Δ Pinball vs. RW</th>
        <th style="text-align: center;">Cobertura 80%</th>
        <th style="text-align: center;">Ancho Banda (CLP)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="text-align: center;"><strong>h = 1</strong></td>
        <td><strong>GARCH(1,1)-t</strong></td>
        <td style="text-align: center;">&#36;4,93</td>
        <td style="text-align: center;">0,001658</td>
        <td style="text-align: center; color: var(--accent-green, #34d399); font-weight: 700;">+0,78%</td>
        <td style="text-align: center;">82,3%</td>
        <td style="text-align: center;">&#36;16,63</td>
      </tr>
      <tr>
        <td style="text-align: center;">h = 1</td>
        <td>Nivel sin cambio (RW)</td>
        <td style="text-align: center;">&#36;4,93</td>
        <td style="text-align: center;">0,001671</td>
        <td style="text-align: center;">0,00%</td>
        <td style="text-align: center;">79,8%</td>
        <td style="text-align: center;">&#36;15,28</td>
      </tr>
      <tr>
        <td style="text-align: center;">h = 1</td>
        <td>LightGBM Cuantílico</td>
        <td style="text-align: center;">&#36;4,97</td>
        <td style="text-align: center;">0,001678</td>
        <td style="text-align: center; color: var(--accent-red); font-weight: 700;">-0,44%</td>
        <td style="text-align: center;">76,3%</td>
        <td style="text-align: center;">&#36;14,31</td>
      </tr>
      <tr>
        <td style="text-align: center;"><strong>h = 5</strong></td>
        <td><strong>GARCH(1,1)-t</strong></td>
        <td style="text-align: center;">&#36;10,84</td>
        <td style="text-align: center;">0,003768</td>
        <td style="text-align: center; color: var(--accent-green, #34d399); font-weight: 700;">+0,53%</td>
        <td style="text-align: center;">82,5%</td>
        <td style="text-align: center;">&#36;37,47</td>
      </tr>
      <tr>
        <td style="text-align: center;">h = 5</td>
        <td>Nivel sin cambio (RW)</td>
        <td style="text-align: center;">&#36;10,84</td>
        <td style="text-align: center;">0,003788</td>
        <td style="text-align: center;">0,00%</td>
        <td style="text-align: center;">80,5%</td>
        <td style="text-align: center;">&#36;36,51</td>
      </tr>
      <tr>
        <td style="text-align: center;">h = 5</td>
        <td>LightGBM Cuantílico</td>
        <td style="text-align: center;">&#36;11,11</td>
        <td style="text-align: center;">0,003871</td>
        <td style="text-align: center; color: var(--accent-red); font-weight: 700;">-2,20%</td>
        <td style="text-align: center;">76,5%</td>
        <td style="text-align: center;">&#36;35,48</td>
      </tr>
      <tr>
        <td style="text-align: center;"><strong>h = 20</strong></td>
        <td>LightGBM Cuantílico</td>
        <td style="text-align: center;">&#36;21,85</td>
        <td style="text-align: center;">0,007325</td>
        <td style="text-align: center; color: var(--accent-green, #34d399); font-weight: 700;">+1,22%</td>
        <td style="text-align: center; color: var(--accent-red);">72,5%</td>
        <td style="text-align: center;">&#36;63,80</td>
      </tr>
      <tr>
        <td style="text-align: center;">h = 20</td>
        <td>Nivel sin cambio (RW)</td>
        <td style="text-align: center;">&#36;22,73</td>
        <td style="text-align: center;">0,007416</td>
        <td style="text-align: center;">0,00%</td>
        <td style="text-align: center;">77,9%</td>
        <td style="text-align: center;">&#36;70,48</td>
      </tr>
      <tr>
        <td style="text-align: center;">h = 20</td>
        <td>GARCH(1,1)-t</td>
        <td style="text-align: center;">&#36;22,73</td>
        <td style="text-align: center;">0,007622</td>
        <td style="text-align: center; color: var(--accent-red); font-weight: 700;">-2,78%</td>
        <td style="text-align: center;">78,8%</td>
        <td style="text-align: center;">&#36;76,72</td>
      </tr>
    </tbody>
  </table>
</div>

### Tres lecciones cuantitativas reales

1. **Predecir la dirección diaria del tipo de cambio sigue siendo casi imposible:** en `h = 1` y `h = 5`, la mediana óptima sigue prácticamente pegada al precio actual (clásico resultado de *Meese y Rogoff, 1983*). Agregar árboles de decisión sobre rezagos de precios solo agrega varianza y empeora el MAE.
2. **Donde SÍ hay señal real es en la volatilidad agrupada (*volatility clustering*):** `GARCH(1,1)-t` adapta el ancho de las bandas al régimen reciente de turbulencia. Eso explica por qué vence al Random Walk en pérdida pinball en corto plazo (`h = 1` y `h = 5`) y por qué es el **único modelo con Brier Skill Score positivo (`+2,89%`, ROC-AUC `0,572`)** al anticipar semanas de shock (`|r₅| > 2%`), mientras tanto LightGBM (`-2,43%`) como regresión logística (`-1,62%`) pierden contra la tasa histórica móvil.
3. **La cobertura importa tanto como el error puntual:** en `h = 20`, LightGBM logra una leve ganancia en Pinball (`+1,22%`), pero estrechando demasiado sus intervalos (cobertura real de **72,5%** frente al **80%** nominal), mientras RW (`77,9%`) y GARCH (`78,8%`) permanecen bien calibrados.

---

## 5. ¿Aportan las Noticias Procesadas con LLMs? (Experimento Ablation)

Una de las preguntas más atractivas de la ciencia de datos aplicada hoy es si un modelo de lenguaje moderno puede leer comunicados del Banco Central, de la Reserva Federal o noticias de cobre/Hacienda y extraer señal predictiva útil para el tipo de cambio.

En las **Etapas 4 y 5** diseñamos el experimento con tres resguardos poco comunes:
- **Licencias y disponibilidad real (`available_at`):** solo usamos comunicados institucionales verificados (83 eventos curados + feeds RSS de la Fed en dominio público). Jamás enviamos textos protegidos a terceros, y cuando una fuente solo entrega fecha sin hora exacta, se asigna al **corte conservador del día hábil siguiente**.
- **Extracción estructurada + auditoría humana:** usamos `gemini-3.5-flash-lite` bajo un contrato estricto **Pydantic** (`topic`, `entities`, `direction_hypothesis`, `horizon`, `evidence_span`, `confidence`, `prompt_sha256`). Logró una tasa de extracción válida del **97,92%** (94 de 96 intentos) y una concordancia en la muestra auditada manualmente de **$$\kappa = 1{,}00$$** en tema y dirección.
- **Evaluación pareada con *block bootstrap*:** comparamos exactamente los mismos cortes en tres brazos —`Baseline RW`, `Financieras` y `Financieras + Texto`— estimando intervalos de confianza al 95% mediante **block bootstrap (400 réplicas)** para no asumir independencia entre horizontes solapados.

<div class="article-figure">
  <div class="article-figure-container">
    <img src="/assets/images/radar-dolar/fig3_ablation_llm_bootstrap.png" alt="Experimento Ablation LLM con intervalos de confianza block bootstrap" loading="lazy">
  </div>
  <div class="article-figcaption">
    <strong>Figura 3: Experimento Ablation (Financieras + Texto LLM vs. Solo Financieras).</strong><br>
    Diferencia de pérdida Pinball en puntos base ($10^{-4}$; valores a la derecha de cero indican mejora al incorporar variables textuales). En <em>holdout</em> (2025–2026), los intervalos de confianza al 95% no muestran mejora concluyente en h=1 ni h=5 y confirman degradación significativa en h=20.
  </div>
</div>

<div class="article-callout warning">
  <div class="article-callout-title">
    <span>⚠️</span> El Elefante en la Habitación: Conocimiento Posterior en LLMs
  </div>
  <p style="margin-bottom: 0;">
    Incluso si un LLM mostrara una mejora espectacular en un backtest histórico de 2019–2024, <strong>eso no probaría capacidad predictiva real</strong>: un modelo preentrenado pudo haber memorizado qué ocurrió con el dólar tras un comunicado del BCCh en 2022. Por eso, la única prueba definitiva es <strong>prospectiva</strong>: hoy el proyecto ya mantiene congeladas <strong>208 extracciones selladas con SHA-256</strong> en <code>artifacts/prospective_ledger/frozen_extractions.jsonl</code> antes de que maduren los precios futuros, y abrió una convocatoria pública para que la comunidad ponga a prueba mejores fuentes y representaciones.
  </p>
</div>

---

## 6. El Gran Hallazgo: Pronóstico Ex Ante vs. Escenario Condicional 2D

Si el ML sobre precios pasados y el texto no rompen el Random Walk a corto plazo, ¿qué mueve realmente al peso chileno? Históricamente, dos fuerzas globales dominan la conversación cambiaria en Chile: el **precio del cobre** y la **fortaleza global del dólar**.

En la **Etapa 6** incorporamos directamente desde la API oficial del BCCh:
1. **Cobre refinado BML** (`F019.PPB.PRE.100.D`, USD/libra).
2. **Índice Dólar Global G6 sin CLP (`USDG_BCCH_G6`):** construido abiertamente como media geométrica ponderada (`EUR 57,6%`, `JPY 13,6%`, `GBP 11,9%`, `CAD 9,1%`, `SEK 4,2%`, `CHF 3,6%`) sobre las 6 paridades oficiales diarias `F072` del BCCh — **0% de peso en el peso chileno** (para evitar contaminación circular) y alineado al 100% con el calendario hábil chileno.

El experimento reveló una lección didáctica notable que separa a los buenos modelos de los malos titulares:
- **En modo pronóstico *ex ante*** (usando variaciones *pasadas* de cobre y dólar global conocidas al corte $$t$$): la ganancia frente al Random Walk es **estadísticamente indistinguible de cero** (`+0,2%` en `h=1`, `-3,0%` en `h=5`, `-0,8%` en `h=20`). Los mercados ya descuentan la información pasada casi de inmediato.
- **En modo escenario condicional** (preguntando *"dado un movimiento simultáneo $$(\Delta \text{Cobre},\, \Delta \text{USDG})$$ en $$[t, t+h]$$, ¿cómo se desplaza la distribución condicional del USD/CLP?"*): la reducción de pérdida Pinball salta a **`+10,0%` (`h=1`), `+22,7%` (`h=5`) y `+27,4%` (`h=20`)** de forma altamente significativa (IC 95%), con un modelo **lineal cuantílico regularizado** rindiendo igual de bien que LightGBM y siendo mucho más interpretable.

### Bloqueo geométrico anti-extrapolación (Soporte 2D)

Un peligro clásico de los simuladores de escenarios es permitir que el usuario mueva un slider hasta *"Cobre +15% y Dólar Global +6% en una semana"* —una combinación que jamás ocurrió en la historia— y devolverle un número con falsa precisión.

Para impedirlo, cada consulta en el laboratorio atraviesa una **triple compuerta geométrica 2D** sobre los 2.909 episodios históricos reales:
1. Pertenencia a la envolvente convexa (**Convex Hull**) de las observaciones históricas.
2. **Distancia de Mahalanobis** respecto a la covarianza conjunta $$(\Delta \text{Cobre},\, \Delta \text{USDG})$$ (identificando el núcleo denso al 95% y el límite extremo al 99,5%).
3. **Conteo de vecinos comparables** dentro de un radio estandarizado de $$0{,}75\sigma$$.

Si el escenario cae fuera de soporte (< 5 vecinos o fuera del límite conjunto), **la app bloquea explícitamente la extrapolación** y sugiere el punto soportado más cercano.

<div class="article-figure">
  <div class="article-figure-container">
    <img src="/assets/images/radar-dolar/fig4_escenarios_soporte_2d.png" alt="Mapa de soporte estadístico 2D y comparación ex ante vs condicional" loading="lazy">
  </div>
  <div class="article-figcaption">
    <strong>Figura 4: Soporte Estadístico 2D y Contraste entre Pronóstico Ex Ante y Escenario Condicional.</strong><br>
    <em>Panel A:</em> Nube real de 2.909 episodios a 5 días hábiles coloreados por el retorno observado del USD/CLP, envolvente convexa (verde), elipse de Mahalanobis al 95% (celeste), un escenario válido (estrella) y un escenario bloqueado por extrapolación (cruz roja). <em>Panel B:</em> Por qué las mismas variables exógenas rezagadas no vencen al RW ex ante, pero sí explican hasta un 27–29% de la pérdida Pinball en modo escenario condicional.
  </div>
</div>

---

## 7. MLOps de Bolsillo: Ledger SHA-256, Degradación Controlada y Telegram

Construir modelos es solo la mitad del trabajo; la otra mitad es que **sigan siendo confiables seis meses después sin intervención manual**. En la **Etapa 7** implementamos una capa operativa completa corriendo sobre GitHub Actions gratuito:

```mermaid
flowchart TD
    CRON["Trigger cron-job.org 19:00 CL<br/>(Respaldo nocturno 02:17 UTC)"] --> ING["Ingesta BCCh + Feeds RSS Fed"]
    ING -->|"Éxito"| MOD["L–J daily-light (corte + LLM incremental)<br/>V full (Torneo, Pronósticos y Escenarios)"]
    ING -->|"Error API"| KEEP["Preserva últimos artefactos válidos<br/>(Cero sobrescritura parcial)"]
    MOD --> LED["Congela nuevas emisiones en<br/>forecast_ledger.jsonl (SHA-256)<br/>y evalúa horizontes madurados"]
    LED --> TEST["Pytest operativo + Integridad SHA-256"]
    TEST -->|"Verde"| PUSH["Commit automático a main<br/>Streamlit Cloud se refresca solo"]
    TEST -->|"Fallo"| ALERT["Abre/Comenta Issue ops-alert<br/>+ Notificación instantánea Telegram"]
    KEEP --> ALERT
    PUSH --> GATE{"Compuerta de Frescura<br/>en 3_Pronostico.py"}
    GATE -->|"≤ 5 días hábiles"| LIVE["Pronósticos vigentes ACTIVOS"]
    GATE -->|"> 5 días hábiles"| STALE["Pronósticos vigentes DESACTIVADOS<br/>(Backtest histórico sigue visible)"]
```

Cuatro garantías concretas ya operando hoy en producción:
1. **Registro prospectivo inmutable (`forecast_ledger.jsonl`):** cada día hábil se sellan las emisiones vigentes con su `record_sha256` en formato *append-only*. Hoy ya acumula **48 emisiones congeladas** (12 ya maduradas en `h=1` contra el BCCh real y 36 en curso esperando maduración en `h=1, 5 y 20`), descargables en CSV y JSONL para auditoría independiente.
2. **Compuerta de frescura automática:** si el BCCh o el pipeline fallaran durante más de **5 días hábiles**, la página de pronósticos **apaga automáticamente** las tarjetas vigentes, el abanico operativo y la calculadora de probabilidad, exhibiendo la última fecha válida y evitando mostrar estimaciones vencidas como si fueran de hoy.
3. **Refresco `daily-light` y protección de cuota LLM:** lunes a jueves el cron opera en modo `--mode daily-light` (recalcula el corte vigente sin reescribir Parquets históricos pesados en Git y ejecuta extracción LLM incremental solo para noticias nuevas con caché y pausa de 4 s); los viernes corre el backtest completo (`--mode full`), mientras el experimento *ablation* completo (`--include-ablation`) queda bajo demanda.
4. **Alertas reales sin pagar monitoreo:** cualquier fallo del workflow abre o actualiza un Issue etiquetado `ops-alert` y dispara un mensaje directo a **Telegram**.

---

## 8. Guía Visual: Cómo Navegar por las 8 Páginas de la Aplicación

La aplicación en [radar-dolar.streamlit.app](https://radar-dolar.streamlit.app/) está diseñada para que no necesites leer código ni ser estadístico para sacarle provecho. Según lo que busques, elige tu ruta:

### Rutas rápidas según tu perfil

- **Si tienes 1 minuto y quieres saber qué implica el dólar para tu bolsillo:** entra directo a **Home** (ingresa tu monto en USD y edita 3 tasas de cambio) y luego mira **6. Escenarios** activando el puente opcional de conversión USD → CLP.
- **Si trabajas en Data Science o finanzas cuantitativas:** recorre **2. Torneo → 3. Pronóstico → 5. Noticias LLM → 7. Estado y Comunidad** (donde puedes bajar el CSV/JSONL del ledger y auditar las métricas fuera de muestra).
- **Si haces periodismo de datos o investigación económica:** explora **1. Historia** (episodios de mayor salto y días sin dato) y **4. Eventos** (línea de tiempo con enlaces directos a comunicados oficiales del BCCh, Fed y Hacienda).

### Mapa completo de las 8 páginas

<div class="article-table-wrapper">
  <table>
    <thead>
      <tr>
        <th style="text-align: left;">Página en el menú lateral</th>
        <th style="text-align: left;">Pregunta que responde</th>
        <th style="text-align: left;">Qué puedes tocar y descargar</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Home (Simulador)</strong></td>
        <td>¿Cuánto vale mi deuda o ahorro en USD bajo distintos escenarios?</td>
        <td>Monto en USD, tabla editable de tasas CLP/USD, estado en vivo BCCh (con respaldo a snapshot y modo manual).</td>
      </tr>
      <tr>
        <td><strong>1. Historia</strong></td>
        <td>¿Cómo se ha movido el dólar y cuáles fueron los mayores shocks?</td>
        <td>Ventanas rápidas (1M a Todo), consulta por fecha exacta, conteo de días hábiles sin dato y descarga CSV.</td>
      </tr>
      <tr>
        <td><strong>2. Torneo</strong></td>
        <td>¿Qué tan difícil es vencer a un pronóstico simple?</td>
        <td>Benchmarks <code>RW</code> y mediana móvil por horizonte (1, 5, 20 obs.), métricas por año y división desarrollo vs. holdout.</td>
      </tr>
      <tr>
        <td><strong>3. Pronóstico</strong></td>
        <td>¿Qué rango probabilístico es plausible hoy y cuál es la probabilidad de superar un umbral?</td>
        <td>Abanico <code>q10/q50/q90</code>, calculadora de umbral $P(\text{USD/CLP} > U)$ vía <code>GARCH(1,1)-t</code>, alertas de shocks y semáforo de frescura.</td>
      </tr>
      <tr>
        <td><strong>4. Eventos</strong></td>
        <td>¿Qué comunicados acompañaron los grandes movimientos?</td>
        <td>Línea de tiempo navegable (BCCh, Fed, Hacienda, cobre), enlaces a fuentes oficiales, ventanas descriptivas (-5 a +20 obs.) y alerta de concurrencia.</td>
      </tr>
      <tr>
        <td><strong>5. Noticias LLM</strong></td>
        <td>¿Aportan realmente las noticias estructuradas con IA?</td>
        <td>Fichas Pydantic, matriz de auditoría humana ($\kappa$), comparación <em>ablation</em> con IC 95% y ledger prospectivo de extracciones.</td>
      </tr>
      <tr>
        <td><strong>6. Escenarios</strong></td>
        <td>¿Qué pasa condicionalmente si cambia el cobre o el dólar global?</td>
        <td>Sliders 2D (cobre BML y USDG G6), mapa de soporte <em>Convex Hull</em> con bloqueo anti-extrapolación, puente USD→CLP y ficha compartible con <code>scenario_hash</code>.</td>
      </tr>
      <tr>
        <td><strong>7. Estado y Comunidad</strong></td>
        <td>¿Están vigentes los datos y cómo puedo auditar o contribuir?</td>
        <td>Semáforo por componente, historial de corridas del cron, explorador auditable del <em>Forecast Ledger</em> (SHA-256), changelog y convocatoria abierta.</td>
      </tr>
    </tbody>
  </table>
</div>

### Cómo leer el abanico probabilístico en 10 segundos (Página 3)

Cuando abras **3. Pronóstico**, verás una gráfica como la siguiente (generada con el corte vigente del `2026-12-14` en `&#36;1.031,20 CLP/USD`):

<div class="article-figure">
  <div class="article-figure-container">
    <img src="/assets/images/radar-dolar/fig5_abanico_probabilistico_vigente.png" alt="Anatomía del abanico probabilístico vigente corte 2026-12-14" loading="lazy">
  </div>
  <div class="article-figcaption">
    <strong>Figura 5: Lectura rápida del abanico multi-horizonte vigente (corte 2026-12-14, referencia &#36;1.031,20 CLP/USD).</strong><br>
    La línea central (<code>q50</code>) es la mediana, mientras la banda sombreada <code>[q10, q90]</code> cubre el 80% central de la distribución esperada (10% de probabilidad por debajo de <code>q10</code> y 10% por encima de <code>q90</code>). Nota cómo la incertidumbre se expande aproximadamente proporcional a $\sqrt{h}$: pasa de ±&#36;9 en 1 día hábil a más de ±&#36;42 en 20 días hábiles.
  </div>
</div>

Tres reglas rápidas para interpretarlo sin caer en trampas:
1. **No leas solo la línea del medio (`q50`):** el valor real está en el **ancho del abanico** (`[q10, q90]`), que te dice cuánta incertidumbre existe hoy según la volatilidad reciente.
2. **Compara siempre la banda celeste (`GARCH`) con la punteada amarilla (`RW`):** cuando el mercado está tranquilo, `GARCH` ofrece bandas más estrechas; cuando estalla un shock, las ensancha más rápido que la ventana histórica móvil.
3. **Revisa el banner superior de frescura:** si está verde o amarillo, los pronósticos vigentes están activos; si ves el aviso rojo de degradación, significa que los datos llevan más de 5 días hábiles sin actualizarse y el bloque operativo se bloqueó deliberadamente para protegerte.

---

## 9. Convocatoria Abierta y Cómo Reproducir Todo en Tu Computador

Todo el código (licencia MIT), los manifiestos, las configuraciones congeladas y **3 notebooks reproducibles offline** —que funcionan sin necesidad de credenciales del BCCh ni API keys de Gemini— viven en el repositorio público:

```bash
git clone https://github.com/surzua/radar_dolar.git
cd radar_dolar
uv sync
uv run pytest
uv run streamlit run app/Home.py
```

### Invitación abierta a la comunidad

Dejamos abierta una convocatoria pública con una pregunta concreta: **«¿Mejoran las noticias la predicción del USD/CLP frente a datos de mercado?»**. Si quieres proponer una nueva fuente abierta con marca horaria verificable, un modelo con *Conformal Prediction*, una mejora en calibración o reportar un resultado negativo bien hecho, puedes abrir un Issue usando las plantillas estructuradas en [github.com/surzua/radar_dolar/issues](https://github.com/surzua/radar_dolar/issues/new/choose).

En ciencia de datos aplicada, el verdadero rigor no consiste en mostrar el gráfico que mejor se ve en un PPT, sino en construir sistemas transparentes que sigan diciendo la verdad **cuando el futuro ocurre en tiempo real**.

<div class="article-callout tip">
  <div class="article-callout-title">
    <span>🔗</span> Enlaces de Referencia y Reproducibilidad
  </div>
  <ul style="margin-bottom: 0;">
    <li><strong>Aplicación interactiva:</strong> <a href="https://radar-dolar.streamlit.app/" target="_blank" rel="noopener noreferrer">https://radar-dolar.streamlit.app/</a></li>
    <li><strong>Repositorio y código fuente:</strong> <a href="https://github.com/surzua/radar_dolar" target="_blank" rel="noopener noreferrer">https://github.com/surzua/radar_dolar</a></li>
    <li><strong>Notebooks reproducibles offline:</strong> <a href="https://github.com/surzua/radar_dolar/tree/main/notebooks" target="_blank" rel="noopener noreferrer">notebooks/ (Etapas 1–7)</a></li>
    <li><strong>Convocatoria abierta y reglas anti-leakage:</strong> <a href="https://github.com/surzua/radar_dolar/blob/main/docs/convocatoria_comunidad.md" target="_blank" rel="noopener noreferrer">docs/convocatoria_comunidad.md</a></li>
    <li><strong>Operación, gobernanza y política de correcciones:</strong> <a href="https://github.com/surzua/radar_dolar/blob/main/docs/operacion_y_gobernanza.md" target="_blank" rel="noopener noreferrer">docs/operacion_y_gobernanza.md</a></li>
  </ul>
</div>
