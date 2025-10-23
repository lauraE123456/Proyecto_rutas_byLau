# 🗺️ Proyecto de Visualización de Rutas con Folium

Este proyecto permite **visualizar rutas geográficas** sobre un mapa interactivo utilizando la librería [Folium](https://python-visualization.github.io/folium/).  
A partir de un conjunto de coordenadas (latitud y longitud), el script genera un mapa con marcadores y una línea que representa la **mejor ruta** entre los puntos.

---

## 🚀 Características

- Muestra un mapa centrado automáticamente en el promedio de las coordenadas.  
- Agrega marcadores con información de cada punto (por ejemplo, el nombre del municipio).  
- Dibuja la mejor ruta en el mapa con una línea azul.  
- Permite exportar o visualizar el mapa en un entorno Jupyter o en HTML.

---

## 🧠 Estructura del Código

```python
import folium

# Crear el mapa centrado en el promedio de coordenadas
m = folium.Map(location=[df.Latitud.mean(), df.Longitud.mean()], zoom_start=8)

# Añadir marcadores con el nombre del municipio
for i, row in df.iterrows():
    folium.Marker([row.Latitud, row.Longitud], popup=row.Municipio).add_to(m)

# Dibujar la mejor ruta en color azul
ruta_coords = [(df.Latitud[i], df.Longitud[i]) for i in mejor_ruta]
folium.PolyLine(ruta_coords, color='blue', weight=4, opacity=0.7).add_to(m)

m
