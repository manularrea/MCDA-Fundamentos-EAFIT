# Datos

## El dataset del curso: Saber 11

En clase trabajamos con los [resultados de las pruebas Saber 11](https://www.datos.gov.co/resource/kgxf-xxbe.json?$limit=5),
publicados en datos.gov.co. Muchos de ustedes podrían estar en esa tabla.

```python
import pandas as pd

url = "https://www.datos.gov.co/resource/kgxf-xxbe.json?$limit=1000"
saber = pd.read_json(url)
saber.head()
```

Lo elegimos porque es real, y por eso trae problemas reales: celdas vacías,
registros repetidos, categorías con orden y variables que se calculan a partir
de otras.

**Una regla:** detrás de cada fila hay una persona, casi siempre menor de edad
cuando presentó el examen. No intentamos identificar a nadie.

## Dónde buscar los suyos

| Fuente | Qué tiene |
|---|---|
| [Datos Abiertos Colombia](https://www.datos.gov.co/) | Educación, salud, contratación, ambiente |
| [MEData](https://www.medellin.gov.co/es/transparencia/medata/) | Datos públicos de Medellín: seguridad, movilidad, salud |
| [SIATA](https://geoportal.siata.gov.co/) | Clima y calidad del aire en el Valle de Aburrá |
| [Gapminder](https://www.gapminder.org/data/) | Indicadores de todos los países en el tiempo |
| [Kaggle](https://www.kaggle.com/datasets) | De todo, con discusión y ejemplos |
| [IEEE DataPort](https://ieee-dataport.org/datasets) | Datos de investigación e ingeniería |

## ¿Sirve para el proyecto?

- [ ] Sabemos quién lo publicó y cuándo.
- [ ] Entendemos qué representa cada fila.
- [ ] Tiene al menos 500 filas, y mezcla números y categorías.
- [ ] Tiene algo por limpiar.
- [ ] Podemos usarlo legalmente y no expone a nadie.

No suban datasets grandes ni datos personales a GitHub. Basta con el enlace.
