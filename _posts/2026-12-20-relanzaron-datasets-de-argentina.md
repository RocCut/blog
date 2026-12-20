---
layout: post
title: "Relanzaron datos.gob.ar, probé la API y me encontré con esto..."
date: 2026-12-20
categories: [datos, python, periodismo-de-datos]
---

Cuando vi en el Instagram de innovación el relanzamiento del sitio a CKAN 2.11, me dieron ganas de probar la API desde Google Colab.

Tomé el dataset `lineas_nacional.csv` (el registro histórico de líneas de colectivos de jurisdicción nacional) y me puse a investigar, limpiar, contar, etc. Desde un primer momento me topé con un montón de tropiezos técnicos; aparecieron marcas raras, saltos de línea y puntos y comas que me dificultaron rastrear los datos. Con esta línea de código logré destrabarlo:

```python
pd.read_csv(url, sep=";", encoding="utf-8-sig")
```
