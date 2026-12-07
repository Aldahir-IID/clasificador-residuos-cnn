# Clasificador de residuos con visión artificial

Este proyecto presenta un prototipo académico que utiliza una red neuronal convolucional (CNN) para clasificar imágenes de residuos en cinco materiales: cartón, vidrio, metal, papel y plástico. Recibe una imagen o un fotograma de la cámara y muestra la categoría que predice.

## Equipo

- Mario Aldahir Almazo Hernández
- Moises Alejandro Barreto Vidal

## Datos académicos

- Universidad Politécnica del Estado de Morelos
- Ingeniería en Tecnologías de la Información e Innovación Digital
- Grupo: 7.º A IID
- Asignatura: Fundamentos de Inteligencia Artificial

## Objetivo

Apoyar el aprendizaje sobre la separación de residuos mediante un prototipo que reconoce cinco categorías de materiales. El proyecto se relaciona con los ámbitos académico y ambiental.

## Datos y entrenamiento

Usamos 2,500 imágenes, 500 por clase. Las separamos de la siguiente manera:

- Entrenamiento: 2,000 imágenes, 400 por clase.
- Validación: 250 imágenes, 50 por clase.
- Prueba: 250 imágenes, 50 por clase.

Entrenamos la CNN durante 50 épocas, con imágenes de 64 × 64 píxeles y lotes de 16. También aplicamos pequeños desplazamientos y zoom durante el entrenamiento.

## Resultados

En el conjunto de prueba, el modelo clasificó correctamente 163 de 250 imágenes, lo que corresponde a una exactitud de **65.2 %**.

- Cartón: 36 de 50.
- Vidrio: 29 de 50.
- Metal: 38 de 50.
- Papel: 26 de 50.
- Plástico: 34 de 50.

## Alcance y limitaciones

El prototipo puede servir como apoyo didáctico, pero sus predicciones pueden variar según el enfoque, la distancia, la iluminación y el fondo de la imagen. El modelo siempre asigna una de sus cinco categorías, incluso si el objeto no pertenece a ellas.

## Archivos del proyecto

El notebook con el código está en este repositorio. Los datos, la presentación y los demás materiales de la evidencia se encuentran en Drive:

[Carpeta de evidencia en Google Drive](https://drive.google.com/drive/folders/1ffH5Hh7HeNL_eIA-9igFvYy7Nmj-b4GX?usp=sharing)
