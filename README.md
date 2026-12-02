# LATAM Flight Intelligence

Aplicación académica de inteligencia operacional para explorar las alertas de
demora producidas por el modelo definitivo del proyecto
[Latam-Airlines-BigData](https://github.com/CarlosDzU/Latam-Airlines-BigData).

## Funcionalidades

- Consulta histórica de predicciones reales del Random Forest definitivo.
- Probabilidades de demora de 15 y 60 minutos y niveles verde, ámbar y rojo.
- Dashboard ejecutivo, alertas, analítica de riesgo y monitoreo del modelo.
- Simulador de valor de negocio y exportación CSV.
- Consulta de METAR vigente para Guarulhos y Congonhas.
- Modo histórico reproducible si AWS no está disponible.
- Diseño responsive y accesible.

## Arquitectura

```text
Amplify Hosting
       │
       ├── Snapshot reproducible de evidencias
       │
       └── Lambda Function URL
                  ├── Athena / Glue / S3
                  └── Iowa Environmental Mesonet
```

La aplicación no incluye credenciales. El navegador solo llama rutas GET
predeterminadas y no puede enviar consultas SQL.

## Modelo operativo

El modelo publicado es el Random Forest entrenado en
`12_Modelo-Final.ipynb`, versión `20261128T223645`:

| Alerta | Umbral | AUC-ROC | AUC-PR |
|---|---:|---:|---:|
| Ámbar, demora ≥15 min | 0.515 | 0.706 | 0.374 |
| Roja, demora ≥60 min | 0.530 | 0.685 | 0.065 |

El modelo experimental se presenta únicamente como candidato y nunca como
desplegado.

## Ejecutar localmente

```sh
python3 scripts/build_app_data.py
python3 -m http.server 4173 --directory app
```

Abrir <http://localhost:4173>.

## Pruebas

```sh
python3 -m unittest tests/test_app_data.py
```

## Despliegue

La guía paso a paso para AWS Console se encuentra en
[`DEPLOYMENT.md`](DEPLOYMENT.md).

1. Empaquetar la API con `python3 scripts/package_app_api.py`.
2. Subir el ZIP a S3.
3. Crear el backend con `infra/cloudformation.yaml`.
4. Conectar este repositorio a AWS Amplify.
5. Configurar `APP_API_BASE` con la URL producida por CloudFormation.

## Procedencia

Las evidencias mínimas incluidas en `docs/evidencias/` son copias versionadas
de los resultados reproducibles del repositorio Big Data. Los datos completos,
notebooks, procesamiento Spark y modelos almacenados permanecen en el
repositorio principal y en el data lake.

Proyecto académico UPAO 2026-20. Aplicación no oficial de LATAM Airlines.
