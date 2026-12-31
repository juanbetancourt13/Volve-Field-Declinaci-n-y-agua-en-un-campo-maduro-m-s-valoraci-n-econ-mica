# Volve Field: declinación y agua en un campo maduro

**Autor:** Juan José Betancourt Torres
**Curso:** Herramientas básicas para el Análisis de Datos
**Cohorte:** Octubre 2026

Trabajo Integrador Final.

## Objetivo

Analizar la producción del campo petrolero Volve Field (Mar del Norte, Noruega) entre 2008-2016 para describir cómo un campo maduro pierde producción de petróleo mientras aumenta la proporción de agua (*water cut*), y estimar su efecto económico.

## Contenido

- **Notebook de Google Colab:** Carga, limpieza, análisis exploratorio y gráficos con matplotlib y seaborn.
- **Datos limpios (CSV):** producción diaria y mensual, pozos, calendario y precio Brent(supuestos estimados).
- **Power BI:** resumen, agua e inyección, y economía.
- **Mapa interactivo:** `mapa_pozos_volve.html`.

## Cómo ejecutar

1. Abrir el notebook en Colab y cargar manualmente los archivos solicitados.
2. Ejecutar las celdas en orden.
3. Abrir `Volve.pbip` en Power BI Desktop y pulsar **Actualizar**.

## Resultados principales

- El *water cut* anual pasó de cerca de 1 % en 2008 a 83 % en 2016.
- El máximo anual de petróleo se registró en 2009.
- Los pozos F-12 y F-14 fueron los principales productores, cargaron el 85% de la producción.

## Limitaciones

El margen es una estimación basada en costos supuestos (USD 15 por barril de petróleo, 2 por barril de agua producida y 1 por barril inyectado). Además, la serie Brent del proyecto no coincide con la publicada por la EIA; su origen debe confirmarse antes de usar las cifras económicas.

## Asesoramiento y agradecimientos
Conté con el asesoramiento de una geóloga, en la interpretación geológica del campo Volve y del comportamiento de sus pozos, en particular el aumento del water cut, tambien me explicó los términos técnicos y el glosario de variables del conjunto de datos, lo que ayudó a comprender e interpretar la información del campo Volve Field. El análisis y las conclusiones son responsabilidad del autor.

## Fuentes bibliográficas

- Equinor. *Volve data sharing*. https://www.equinor.com/en/energy/volve-data-sharing (datos bajo Equinor Open Data Licence; no pueden revenderse y se debe atribuir a los propietarios).
- Equinor. *Volve field*. https://www.equinor.com/en/what-we-do/norwegian-continental-shelf-platforms/volve.html
- U.S. Energy Information Administration. *Europe Brent Spot Price FOB* (referencia de contraste). https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?f=M&n=PET&s=RBRTE

## Créditos de imágenes

- **Gráficos y capturas del dashboard:** elaboración propia a partir de datos de Equinor y de la serie Brent del proyecto.
- **Mapa, capa satelital:** *World Imagery*, © Esri y sus proveedores. https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer
- **Mapa, capa oceánica:** *World Ocean Base*, © Esri y sus proveedores. https://server.arcgisonline.com/ArcGIS/rest/services/Ocean/World_Ocean_Base/MapServer
