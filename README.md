# Taller IA

**Fundado por Tomás Opazo y Felipe Navarro**, este taller nace con el objetivo de **explorar y dar a conocer el mundo del Machine Learning**.  
Buscamos acercar a los estudiantes a conceptos prácticos de inteligencia artificial, como:

- Modelos de **clasificación de imágenes** (ej. reconocer si una foto es pizza, zapato o perro).  
- **Detección de objetos en movimiento**, aplicable en cámaras de seguridad, deportes o robótica.  
- Comprender cómo funcionan los modelos pre-entrenados y cómo entrenar modelos propios.  

Nuestro propósito es **enseñar de manera práctica y accesible**, mostrando que la IA no es un tema lejano, sino una herramienta que cualquiera puede aprender a usar.

---

# 🚀 Configuración de Entorno YOLO + Jupyter

Este tutorial explica cómo crear un entorno virtual e instalar las dependencias necesarias para trabajar con YOLO y Jupyter Notebook.

---

## 📦 1. Crear entorno virtual

```bash
python3 -m venv yolon
```

---

## ▶️ 2. Activar el entorno virtual

### 🐧 Linux / 🍎 MacOS
```bash
source yolon/bin/activate
```

### 🪟 Windows
```bash
yolon\Scripts\activate
```

---

## 📚 3. Instalar dependencias

Instala las librerías necesarias para trabajar con YOLO y Jupyter:

```bash
pip install ultralytics jupyter ipykernel
```

---

## 🧠 4. Registrar kernel en Jupyter

Esto permitirá usar el entorno virtual dentro de Jupyter Notebook:

```bash
python -m ipykernel install --user --name=yolon --display-name "Python (yolon)"
```

---

## ✅ Listo

Ahora puedes abrir Jupyter Notebook o Jupyter Lab y seleccionar el kernel **Python (yolon)** para comenzar a trabajar 🚀

```bash
jupyter notebook
```

o

```bash
jupyter lab
```

---

## 💡 Notas

- Asegúrate de tener `python3` y `pip` correctamente instalados.
- Siempre activa el entorno virtual antes de trabajar en tu proyecto.