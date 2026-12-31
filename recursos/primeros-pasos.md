# Primeros pasos

Para quien nunca ha programado, o hace mucho que no lo hace. Toma unos 20 minutos.

## 1. Abre Google Colab

Entra a [colab.research.google.com](https://colab.research.google.com/) con una
cuenta de Google y crea un **Cuaderno nuevo**. Es un documento en el que el texto
y el código conviven. No se instala nada.

## 2. Ejecuta tu primera celda

Escribe esto y presiona **Ctrl + Enter** (en Mac, **Cmd + Enter**):

```python
print("Hola, datos")
```

## 3. Guarda algo en una variable

```python
edades = [23, 35, 41, 29]
promedio = sum(edades) / len(edades)
print(promedio)
```

Cambia un número y vuelve a ejecutar. Eso es programar: cambiar algo y mirar qué pasa.

## 4. Trabaja sobre tu propia copia

Cuando abras un notebook del curso: **Archivo → Guardar una copia en Drive**. Así
tus cambios quedan guardados.

## Cuando salga un error

Va a salir, a todos nos sale. Haz esto:

1. Lee la **última línea**. Ahí está la causa.
2. Revisa que ejecutaste las celdas anteriores, en orden.
3. Si nada funciona: **Entorno de ejecución → Reiniciar y ejecutar todo**.
4. Pregunta. Copia el mensaje completo.

| Mensaje | Casi siempre es |
|---|---|
| `NameError` | Falta ejecutar una celda anterior, o hay un nombre mal escrito |
| `KeyError` | Esa columna no existe o se escribe distinto |
| `FileNotFoundError` | El archivo no está donde el código lo busca |
| `SyntaxError` | Falta un paréntesis, una comilla o dos puntos |
