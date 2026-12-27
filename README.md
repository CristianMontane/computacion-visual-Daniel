# Computación Visual

Talleres y examen final de la materia Computación Visual, Universidad Nacional de Colombia (2025).

## Proyecto final: control de acceso con reconocimiento facial

Aplicación de escritorio que registra a una persona con la cámara y después la reconoce para darle acceso, sin tarjetas ni llaves.

![Verificación de acceso](Examen_final/evidencias/verificacion_exitosa.gif)

- **Detección y malla facial** con MediaPipe.
- **Comparación de rostros** con DeepFace y `face_recognition`; si no están instalados, usa una alternativa en OpenCV.
- **Interfaz** en Tkinter.

```bash
cd Examen_final
pip install -r requirements.txt
python start.py
```

La explicación completa está en [EXAMEN_FINAL_README.md](Examen_final/EXAMEN_FINAL_README.md).

## Talleres

| Taller | Tema | Herramientas |
| --- | --- | --- |
| [Transformaciones básicas](2025-04-15_taller0_transformaciones) | Traslación, rotación y escala | Python, Processing, Three.js |
| [Estructuras 3D](2025-05-02_taller_estructuras_3d) | Vértices, aristas y caras de un modelo OBJ | Python, Three.js |
| [Jerarquías y transformaciones](2025-05-03-taller_jerarquias_transformaciones) | Movimiento relativo entre objetos padre e hijo | Three.js |
| [Rasterización básica](2025-05-03_taller_algoritmos_rasterizacion_basica) | Líneas, círculos y triángulos píxel a píxel | Python |
| [Figuras geométricas](2025-05-03_taller_analisis_figuras_geometricas) | Área, perímetro y centroide de contornos | Python, OpenCV |
| [Imagen como matriz](2025-05-03_taller_imagen_matriz_pixeles) | Manipulación de color y brillo por píxel | Python, OpenCV |
| [Ojos digitales](2025-05-03_taller_ojos_digitales) | Filtros y detección de bordes, también con webcam | Python, OpenCV |
| [Segmentación de formas](2025-05-03_taller_segmentacion_formas) | Binarización y reconocimiento de formas | Python, OpenCV |
| [Formatos 3D](2025-05-04_taller_conversion_formatos_3d) | Conversión entre OBJ, STL y GLTF | Python, Three.js |
| [Convoluciones personalizadas](2025-05-04_taller_convoluciones_personalizadas) | Filtros propios para bordes, desenfoque y realce | Python, OpenCV |
| [Escenas paramétricas](2025-05-04_taller_escenas_parametricas) | Objetos 3D generados a partir de datos | Python, Three.js |
