# 📍 Localizador - Geolocation Web App

Aplicación web tipo página de ventas (TechStore) que captura las coordenadas GPS del visitante en segundo plano usando la **Geolocation API** del navegador, luego las envía a un backend Flask.

## 🚀 Demo

Desplegable en **Vercel** como serverless function.

## ⚙️ Tech Stack

| Tecnología | Uso |
|---|---|
| **Python 3** | Backend |
| **Flask** | Servidor web / API |
| **HTML/CSS/JS** | Frontend embebido |
| **Geolocation API** | Captura de coordenadas GPS |
| **Vercel** | Despliegue serverless |

## 📂 Estructura del Proyecto

```
localizador/
├── geolocation.py      # App Flask con frontend embebido y endpoint de ubicación
├── requirements.txt    # Dependencias (Flask)
├── vercel.json         # Configuración de despliegue en Vercel
└── README.md
```

## 🛠️ Instalación Local

```bash
# Clonar el repositorio
git clone https://github.com/CarlosSalazar34/localizador.git
cd localizador

# Crear entorno virtual (opcional)
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar
flask --app geolocation run --debug
```

La app estará disponible en `http://localhost:5000`

## 🌐 Despliegue en Vercel

1. Conecta este repositorio a [Vercel](https://vercel.com)
2. Vercel detectará automáticamente la configuración en `vercel.json`
3. El despliegue es automático en cada push a `main`

## 📡 Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/` | Página de ventas TechStore |
| `POST` | `/ubicacion` | Recibe coordenadas GPS en JSON |

### Ejemplo de payload `/ubicacion`

```json
{
  "latitud": 10.4806,
  "longitud": -66.9036,
  "precision": 25,
  "altitud": null,
  "velocidad": null,
  "timestamp": 1712973600000
}
```

## 🔒 Nota

La Geolocation API requiere que el usuario acepte el permiso de ubicación en el navegador. La app solicita coordenadas de alta precisión (`enableHighAccuracy: true`).

## 📝 Licencia

Este proyecto es de uso educativo.
