# 📈 Predicciones de Venta

Proyecto para pronosticar ventas en días normales y festivos usando modelos de series temporales. Útil para análisis de comportamiento, planificación de inventario y campañas.

## 🔍 Resumen
- Entrada: dataset de ventas históricos (fechas, ventas, opcional: indicadores de promoción, tienda).
- Salida: pronóstico por fecha (valor esperado + intervalos de confianza) y marca de día festivo.
- API principal: `prediccion.generar_forecast`

## Requisitos
- Python 3.8+
- pandas, numpy, scikit-learn, statsmodels (o librería de modelado usada)
- Opcional: holidays (para identificar feriados locales)

## Instalación
Instala dependencias (ejemplo con pip):
```bash
pip install -r requirements.txt
```

## Uso (API)
Ejemplo mínimo:
```python
from prediccion import generar_forecast

# dataframe_ventas: columnas mínimas ['fecha', 'ventas']
forecast = generar_forecast(dataframe_ventas, fecha_objetivo='2025-12-31')
# forecast: DataFrame con columnas ['fecha', 'prediccion', 'conf_lower', 'conf_upper', 'es_festivo']
```

Parámetros principales de generar_forecast:
- dataframe_ventas: pandas.DataFrame con columna de fecha (datetime) y ventas (numérica).
- fecha_objetivo: str o datetime con la última fecha del horizonte de pronóstico.
- opciones (opcionales): horizonte, frecuencia, método/modelo, inclusión de feriados, nivel de confianza.

## Formato de entrada
- fecha: YYYY-MM-DD (o datetime)
- ventas: número (int/float)
- columnas opcionales: store_id, promotors, eventos

## Formato de salida
DataFrame con:
- fecha: fecha pronosticada
- prediccion: valor esperado de ventas
- conf_lower / conf_upper: intervalos de confianza
- es_festivo: booleano indicando festivo

## Notas
- Asegurar datos sin saltos grandes y con index temporal regular para mejores resultados.
- Ajustar y validar el modelo en un conjunto de validación temporal.
- Considerar variables exógenas (promociones, clima) para mejorar la precisión.

## Licencia
Incluye la licencia del repositorio (p. ej. MIT) en LICENSE.

<!-- Añade más detalles en otros archivos si es necesario (ej. CONTRIBUTING.md, modelos, notebooks) -->