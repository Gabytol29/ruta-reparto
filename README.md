# Ruta de reparto

**Aplicación web para planificar entregas y visualizar recorridos.**

El objetivo es transformar pedidos con direcciones en una secuencia de paradas revisable, facilitando la organización logística y la preparación de reportes de reparto.

## Funcionalidades

- Importación de pedidos desde Excel o CSV y selección de las columnas de dirección, cliente y turno.
- Carga manual de pedidos y puntos de inicio y fin.
- Geocodificación, búsqueda de calles y corrección de direcciones sobre el mapa.
- Agrupación de pedidos por parada y separación por turno cuando corresponde.
- Cálculo de un recorrido sugerido, distancia y duración estimadas.
- Historial local de rutas y exportación a Excel o TXT.

## Tecnologías

HTML5 · CSS3 · JavaScript · Leaflet · SheetJS (XLSX) · OpenStreetMap/Nominatim · OSRM · localStorage

## Cómo probarla

1. Clonar o descargar el repositorio.
2. Abrir `index.html` en un navegador moderno, preferiblemente desde un servidor local (`python -m http.server 8000`).
3. Configurar puntos de salida y llegada de prueba; importar una planilla ficticia con columnas como `Dirección`, `Cliente` y `Turno`, o agregar paradas manualmente.
4. Revisar las direcciones geocodificadas, ajustar las paradas y generar el recorrido.
5. Exportar el resultado si se desea.

Se necesita conexión a internet para las bibliotecas externas, los mapas, la geocodificación y el cálculo de rutas. La disponibilidad y los resultados dependen de los servicios externos. El recorrido sugerido no garantiza un óptimo global.

## Privacidad y demostraciones

Las consultas de geocodificación envían direcciones a un servicio externo; el cálculo de ruta envía coordenadas. Utilizar ubicaciones públicas de prueba y datos sintéticos. No publicar pedidos reales, nombres de clientes, direcciones particulares ni planillas de uso interno.

## Competencias demostradas

Integración de datos tabulares y geográficos, validación de entradas, consumo de servicios web, visualización de mapas, organización logística y generación de reportes.

## Estado

Proyecto web existente. Próximas mejoras propuestas: preparar una versión de demostración sin referencias operativas específicas, documentar casos de prueba y revisar las dependencias de servicios externos.
