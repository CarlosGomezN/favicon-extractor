# Herramienta de Extracción de Favicons

Herramienta diseñada para extraer y visualizar fácilmente los **favicons** de cualquier sitio web introduciendo su URL. Los favicons son pequeños íconos que aparecen en la pestaña del navegador junto al título de la página, y son representaciones visuales del sitio web. Con esta herramienta, puedes identificar y guardar favicons para inspiración de diseño, análisis de marca o cualquier otro propósito útil.

---

## Características

- **Extracción automatizada**: Obtén todos los favicons de una URL y visualízalos en una interfaz gráfica limpia.
- **Opciones de visualización**:
  - **Tamaño original**: Muestra los favicons en sus dimensiones originales.
  - **Tamaño fijo (32x32)**: Reduce los favicons a un tamaño más compacto adaptado para listas visuales ordenadas.
- **Ordenación automática**: Los favicons se ordenan por su tamaño (de menor a mayor área).
- **Copiar URL**: Cada favicon incluye un botón para copiar la dirección al portapapeles.
- **Compatibilidad**: Detecta favicons configurados en HTML mediante las etiquetas `<link rel="icon">`, `<link rel="shortcut icon">`, y similares.

---

## Instalación

### Clonar el repositorio

```bash
git clone https://github.com/CarlosGomezN/favicon-extractor.git
cd favicon-extractor
Instalar dependencias
Asegúrate de tener Python 3.7 o superior instalado junto con las siguientes bibliotecas. Puedes instalarlas ejecutando el comando:

pip install requests Pillow beautifulsoup4 pyperclip
Uso
Ejecución
Ejecuta el script utilizando el siguiente comando:

python nombre_del_script.py
Introduce la URL completa del sitio web del que deseas extraer los favicons (por ejemplo: https://www.ejemplo.com).

Haz clic en el botón "Extraer favicons" para iniciar el proceso.

Visualiza:

Todos los favicons encontrados, ordenados por tamaño.
El tamaño de cada favicon (por ejemplo, 128x128).
Cada favicon con su botón para copiar la URL al portapapeles.
¿Cómo funciona?
Entrada de Datos
Campo URL: Introduce la URL del sitio web (completo con el protocolo http o https).
Proceso de Extracción
Identificación de favicons:
La herramienta analiza el código HTML del sitio web.
Localiza etiquetas como <link rel="icon"> o <link rel="shortcut icon">.
Descarga y Ordenación:
La herramienta descarga los favicons encontrados.
Los ordena automáticamente según su tamaño (ancho x alto).
Opciones de visualización:
Muestra los favicons en tamaño original o ajustados a dimensiones de 32x32.
Salida de Datos
Lista de favicons con:
Tamaño: Las dimensiones del favicon, como 128x128.
Botón de acción: Copia la URL del favicon al portapapeles.
Vista compacta: Visualización de los favicons ordenados por tamaño.
Ejemplo de Interfaz
Visualización
URL Introducida	Favicons Extraídos
https://www.ejemplo.com	Icono Copiar URL
Requisitos del Sistema
Python 3.7 o superior.
Bibliotecas necesarias:
requests
Pillow
beautifulsoup4
pyperclip
Limitaciones
Etiquetas faltantes en HTML:
Si un sitio web no contiene etiquetas como <link rel="icon">, <link rel="shortcut icon">, o similares, no se podrán extraer los favicons.
Conexión a Internet:
Necesitas una conexión activa para descargar y procesar favicons desde sitios web en línea.
Favicons poco comunes:
Algunas páginas pueden usar favicons dinámicos o almacenarlos en rutas inusuales, lo cual podría impedir su obtención.
Contribuciones
¡Las contribuciones son bienvenidas! Si deseas mejorar esta herramienta, abre un Issue o realiza un Pull Request en este repositorio. Por favor, revisa las pautas de contribución antes de enviar tus propuestas.

Licencia
Este proyecto está distribuido bajo la Licencia MIT. Puedes usar, modificar y distribuir este proyecto libremente bajo los términos estipulados.

Autor
Desarrollado por Carlos Gómez N., un apasionado por la tecnología que crea herramientas útiles para facilitar tareas diarias.
