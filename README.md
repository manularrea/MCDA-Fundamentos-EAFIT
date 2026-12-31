<div align="center">

# Fundamentos de Ciencia de Datos

Maestría en Ciencia de Datos y Analítica (MCDA) · Universidad EAFIT

Seis sesiones para pasar de una pregunta a una decisión, con datos reales.

![Universidad EAFIT](https://img.shields.io/badge/Universidad-EAFIT-1f4e79?style=flat-square)
![Enero 2027](https://img.shields.io/badge/Enero-2027-1f4e79?style=flat-square)
![Python](https://img.shields.io/badge/Python-en%20Colab-1f4e79?style=flat-square&logo=python&logoColor=white)

**[Cómo usar](#cómo-usar-este-repositorio) · [El mapa](#el-mapa-del-curso) · [Sesiones](#sesiones) · [Evaluación](#evaluación) · [Proyecto](proyecto/) · [Inspiración](recursos/inspiracion.md)**

</div>

---

> **Antes del modelo, los datos. Antes de los datos, la pregunta.**

Todo el mundo quiere hablar de inteligencia artificial. Este curso habla de lo
que la hace funcionar o fracasar: preguntar bien, conseguir los datos,
desconfiar de ellos, prepararlos sin hacer trampa y mirarlos hasta que digan
algo útil.

**No necesitas venir de sistemas.** Si vienes de salud, finanzas, derecho,
diseño o ciencias sociales, tu conocimiento del problema vale tanto como el
código. Un buen equipo necesita las dos cosas.

## Cómo usar este repositorio

1. Entra a la carpeta de la sesión en [`sesiones/`](sesiones/) y lee su página.
2. Abre el notebook con el botón **Abrir en Colab**. No tienes que instalar nada.
3. Si es tu primera vez, empieza por [primeros pasos](recursos/primeros-pasos.md).

El material se publica sesión a sesión.

En los notebooks vas a encontrar tres tipos de celda:

| Marca | Qué haces |
|:--:|---|
| ▶️ | Ejecutarla y leer el resultado |
| ✏️ TODO | Completarla. Esto lo hacemos en clase |
| 🔬 | Un reto opcional, para quien quiera ir más lejos |

## El mapa del curso

```mermaid
flowchart LR
    S1["S1<br/>Preguntar"] --> S2["S2<br/>Hablar con<br/>los datos"]
    S2 --> S3["S3<br/>Conseguir"]
    S3 --> S4["S4<br/>Limpiar"]
    S4 --> S5["S5<br/>Preparar"]
    S5 --> S6["S6<br/>Ver y decidir"]
    S6 -. nuevas preguntas .-> S1
```

No son seis temas sueltos. Son las etapas de un mismo proyecto: **el tuyo**.

## Sesiones

| # | Fecha | Sesión | La pregunta del día |
|:--:|:--:|---|---|
| 1 | Vie 15 ene | [Antes del modelo, la pregunta](sesiones/s01/) | ¿Por qué fracasa un proyecto con un modelo que funciona? |
| 2 | Sáb 16 ene | [Aprender a hablarle a los datos](sesiones/s02/) | ¿Cómo le hago una pregunta a una tabla de miles de filas? |
| 3 | Vie 22 ene | [Los datos no llegan. Se consiguen](sesiones/s03/) | ¿De dónde salen los datos y quién decidió recogerlos? |
| 4 | Sáb 23 ene | [Todo dato llega sucio](sesiones/s04/) | ¿Qué me está ocultando este dataset? |
| 5 | Vie 29 ene | [Preparar sin hacer trampa](sesiones/s05/) | ¿Mi resultado es bueno o me estoy engañando? |
| 6 | Sáb 30 ene | [Ver para decidir](sesiones/s06/) | ¿Qué decisión cambia con lo que encontré? |

Viernes de 5:00 a 9:00 p. m. y sábados de 8:00 a. m. a 12:00 m.

## Evaluación

Cuatro bloques con el mismo peso. Cada uno es una etapa del proyecto.

| Bloque | Peso | Qué entrega el equipo |
|---|:--:|---|
| 1. Fundamentos y ciclo de vida | 25 % | **La pregunta:** problema, usuario, decisión y datos |
| 2. Adquisición, limpieza y gestión de datos | 25 % | **Los datos:** dataset limpio y bitácora de decisiones |
| 3. Análisis exploratorio y visualización | 25 % | **La exploración:** gráficos y hallazgos |
| 4. Proyecto integrador aplicado | 25 % | **La historia:** sustentación e informe |

- Equipos de hasta tres personas, con seguimiento del aporte individual.
- Se aprueba con 3.5.
- Las entregas se hacen por **EAFIT Interactiva**, en la fecha publicada allí. No se reciben por correo ni tarde.

El detalle está en [`proyecto/`](proyecto/).

## Uso de inteligencia artificial

Úsala. Declara en cada entrega qué herramienta usaste y para qué. La condición
es una sola: tienes que poder explicar y defender todo lo que entregas. Si una
respuesta está mal, la responsabilidad es de quien la incorporó sin revisarla.

## Contacto

**Docente:** Manuela Larrea Gómez · [mlarreag@eafit.edu.co](mailto:mlarreag@eafit.edu.co)

## Créditos y licencia

Temario basado en el curso Fundamentos de Ciencia de Datos del profesor Germán
A. Montoya O. (Universidad EAFIT). Código bajo [MIT](LICENSE); material docente
bajo [CC BY-NC-SA 4.0](LICENSE-CONTENIDO.md).
