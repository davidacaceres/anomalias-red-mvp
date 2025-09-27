# Detección de Anomalías en Tráfico de Red (MVP)

Proyecto base para un pipeline **no supervisado** con Isolation Forest, k-Means, DBSCAN/HDBSCAN y Autoencoder,
con visualización UMAP y mapeo a **MITRE ATT&CK**.

## Estructura
- `configs/` : configuración (rutas, umbrales, ATT&CK mapping).
- `data/`    : datos (no versionados). `raw/`, `interim/`, `processed/`.
- `docs/`    : documentación y mapping ATT&CK.
- `notebooks/` : cuadernos por etapa (ETL/EDA, modelos, dashboard).
- `src/`     : código Python en módulos (etl, features, modeling, scoring, viz).
- `models/`  : artefactos serializados (modelos, reducers, escaladores).
- `features/`: artefactos de transformers.
- `dash/`    : recursos para el dashboard (si eliges Dash/Streamlit en lugar de notebook).
- `reports/` : resultados y métricas.

## Requisitos rápidos
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Flujo sugerido
1. `notebooks/01_etl_eda.ipynb`: cargar PCAP/Zeek/NetFlow o dataset público y generar `data/processed/flows.parquet`.
2. `notebooks/02_if_kmeans.ipynb`: entrenar Isolation Forest y k-Means; guardar artefactos en `models/`.
3. `notebooks/03_dbscan_hdbscan.ipynb`: comparar DBSCAN/HDBSCAN.
4. `notebooks/04_autoencoder.ipynb`: entrenar AE y exportar.
5. `notebooks/05_dashboard_umap_alerts.ipynb`: visualizar clústeres, anomalías y mapping ATT&CK.
6. `src/scoring/batch_score.py`: ejemplo de scoring por lotes.
7. `src/scoring/stream_score_demo.py`: demo de streaming sintético.

## Métricas
- `precision@k`, `FP/day`, `alert_budget`, cobertura ATT&CK (técnicas clave).

> **Nota**: Los datos no se incluyen. Usa tus capturas (Zeek/Suricata) o datasets públicos (UNSW-NB15, CIC-IDS2017, etc.).
