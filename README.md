# Cuenta Regresiva Año Nuevo 2027 🎆

Aplicación web interactiva de cuenta regresiva hacia el **1 de enero de 2027 (00:00:00)**, construida en un único archivo `index.html` con **HTML5, CSS3 y JavaScript puro**, sin dependencias externas ni backend.

## Características principales
- **Cuenta regresiva en tiempo real:** Cálculo de días, horas, minutos y segundos en formato de dos dígitos (`00`), con animación al cambiar el segundo.
- **Celebración automática y modo prueba:** Cambio de título a *"¡Feliz Año Nuevo 2027!"*, aumento de intensidad en los fuegos artificiales y botón **"Simular Año Nuevo"** para probar el cierre en cualquier momento.
- **Motor de fuegos artificiales en Canvas:** Cohetes, estelas, gravedad y lanzamiento manual al hacer clic o tocar la pantalla.
- **Optimización de rendimiento:** Renderizado ligero a 60 FPS (sin `shadowBlur` ni `save()/restore()` por partícula, con límite controlado de partículas y `devicePixelRatio` acotado).
- **Audio sintetizado (Web Audio API):** Sonidos generados en el navegador (tic-tac opcional y explosiones sincronizadas) sin archivos `.mp3`, con botón de activar/silenciar.
- **UI Glassmorphism:** Estética nocturna con tarjetas de cristal esmerilado, acentos dorados/neón y diseño adaptable (Mobile-First).

## Uso
1. Descarga o clona el repositorio.
2. Abre `index.html` directamente en tu navegador (no requiere servidor).

## Estructura del proyecto
- `index.html` — Estructura, estilos CSS (`<style>`) y lógica/Canvas/Audio (`<script>`).
