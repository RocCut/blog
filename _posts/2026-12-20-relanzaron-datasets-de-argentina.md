---
layout: post
title: "Relanzaron datos.gob.ar, probé la API y me encontré con esto..."
date: 2026-12-20
categories: [datos, python, periodismo-de-datos]
---

Cuando vi en el Instagram de @innovacionar el relanzamiento del sitio a CKAN 2.11, me dieron ganas de probar la API desde Google Colab.

Tomé el dataset lineas_nacional.csv (el registro histórico de líneas de colectivos de jurisdicción nacional) y me puse a investigar, limpiar, contar, etc. Desde un primer momento me topé con un montón de tropiezos técnicos. Aparecieron marcas raras, saltos de línea y puntos y comas que me dificultaron rastrear los datos. Con esta línea de código logré destrabarlo:

```python
pd.read_csv(url, sep=";", encoding="utf-8-sig")
```
Cuando finalmente pude pedirle a Python que me traiga un gráfico, noté algo. Me mostraba un bache, y la pregunta natural era: ¿qué pasó en el primer cuatrimestre de 2019 que desaparecieron aproximadamente 50 líneas?

![Cantidad de líneas únicas registradas por mes (2016–2019)]({{ '/assets/img/lineas-2016-2019.png' | relative_url }})

La respuesta fue tomando forma después de observar lo que me apareció en las filas crudas de febrero, marzo y abril de 2019. No había desaparecido ningún colectivo, lo que ocurrió fue que las filas se duplicaron en la tabla. En marzo, las empresas sí estaban cargadas, pero la columna linea estaba completamente vacía.

Me quedo con esta reflexión al final de este experimento. Auditar los datos antes de graficar o desconfiar de un gráfico muy llamativo puede salvarnos de publicar una noticia falsa o llegar a una conclusión equivocada.
