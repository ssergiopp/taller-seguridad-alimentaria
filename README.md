# Análisis de Seguridad Alimentaria en Colombia 2024
**Autor:** Sergio Andrés Prieto Orjuela  
**Curso:** Machine Learning con PySpark y Docker — Estadística  
**Universidad Santo Tomás · Marzo 2026**

---

## Descripción del proyecto

Este proyecto analiza la seguridad alimentaria en Colombia integrando dos fuentes de datos heterogéneas: el informe PDF del Programa Mundial de Alimentos (WFP) sobre seguridad alimentaria 2024 y los microdatos de la Encuesta de Calidad de Vida (ECV) 2024 del DANE, que contiene 85.106 registros de viviendas a nivel nacional.

El objetivo es identificar patrones de vulnerabilidad habitacional por departamento usando estadística descriptiva, análisis de correlaciones y visualizaciones, todo dentro de un ambiente reproducible basado en Docker y Apache Spark 3.5.

## Instrucciones para ejecutar con Docker
```bash
git clone https://github.com/ssergiopp/taller-seguridad-alimentaria.git
cd taller-seguridad-alimentaria
docker-compose up
# Abrir http://localhost:8888
docker-compose down
```

## Fuentes de datos

| Fuente | Enlace |
|--------|--------|
| WFP Colombia 2024 (PDF) | https://es.wfp.org/publicaciones/evaluacion-de-la-seguridad-alimentaria-para-la-poblacion-colombiana-2024 |
| DANE ECV 2024 (CSV) | https://microdatos.dane.gov.co/index.php/catalog/861/get-microdata |

## Principales hallazgos

- 85.106 viviendas analizadas a nivel nacional
- Departamentos Pacífica, Caribe y Amazonía con mayor vulnerabilidad habitacional
- Correlación positiva entre material de piso y paredes como indicador de pobreza estructural
- Viviendas rurales con peores condiciones que las urbanas
- Docker resolvió el error de Java (jpype) que bloqueó el análisis manual