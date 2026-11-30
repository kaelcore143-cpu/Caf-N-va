# ☕ Café Nōva — Proyecto Completado

## ✅ Estado: Listo para usar

La landing page de **Café Nōva** ha sido creada exitosamente siguiendo la referencia visual y las especificaciones de diseño.

## 📋 Secciones implementadas

1. **Navbar** — Logo + navegación con estado activo en scroll (incluye "Menú")
2. **Hero** — Imagen panorámica con esquinas rojas decorativas + 2 CTA
3. **Franja de características** — 4 íconos con separadores
4. **Menú** — Carta con 4 pestañas (Cafés, Postres, Bebidas, Brunch) + 32 productos
5. **Servicios** — Layout de 3 columnas (imagen + texto + tarjetas)
6. **Galería** — Grid de 4 imágenes con hover
7. **Nosotros** — Historia + estadísticas + imagen
8. **Contacto** — Info + formulario + redes sociales
9. **Footer** — 4 columnas + disclaimer de demo

## 🍽️ Sección de Menú

La sección de menú incluye:

- **4 pestañas interactivas**: Cafés, Postres, Bebidas, Brunch
- **32 productos** en total (8 por categoría)
- **Transiciones suaves** al cambiar entre categorías
- **Precios en rojo** para destacar
- **Diseño de tarjetas** con bordes finos y hover sutil
- **Totalmente responsive** (2 columnas → 1 columna en mobile)

### Categorías del menú

| Categoría | Productos | Rango de precios |
|-----------|-----------|------------------|
| Cafés | 8 | €2.50 - €4.80 |
| Postres | 8 | €3.20 - €5.80 |
| Bebidas | 8 | €2.00 - €5.00 |
| Brunch | 8 | €7.20 - €9.50 |

## 🎨 Dirección artística aplicada

- ✅ Negro carbón (`#0a0a0a`) y rojo profundo (`#c41e2a`)
- ✅ Tipografía serif elegante (Playfair Display) para títulos
- ✅ Sans-serif limpia (Inter) para textos
- ✅ Bordes finos y detalles rojos
- ✅ Animaciones discretas de scroll
- ✅ Diseño cinematográfico oscuro

## 🖼️ Imágenes

### Estado actual
- Se utilizan **placeholders SVG** que muestran las dimensiones necesarias
- Los SVGs tienen etiquetas indicando qué imagen real debe reemplazarlos

### Para usar imágenes reales

1. **Prepara las fotografías** siguiendo estas especificaciones:

| Archivo | Dimensiones | Descripción |
|---------|-------------|-------------|
| `hero-bg.jpg` | 1920×1080px | Interior del café, ambiente oscuro |
| `services-pour.jpg` | 800×1000px | Barista vertiendo café |
| `gallery-latte.jpg` | 600×450px | Latte art |
| `gallery-dessert.jpg` | 600×450px | Postre artesanal |
| `gallery-interior.jpg` | 600×450px | Interior del café |
| `gallery-atmosphere.jpg` | 600×450px | Ambiente del café |
| `about-barista.jpg` | 800×1000px | Barista preparando café |

2. **Coloca las imágenes** en la carpeta `cafe-nova/images/`

3. **Actualiza el HTML** — Reemplaza las referencias `.svg` por `.jpg`:
   ```html
   <!-- Cambiar esto: -->
   <img src="images/hero-bg.svg" alt="...">
   
   <!-- Por esto: -->
   <img src="images/hero-bg.jpg" alt="...">
   ```

### Fuentes recomendadas para imágenes libres
- [Unsplash](https://unsplash.com/s/photos/coffee-shop-dark)
- [Pexels](https://www.pexels.com/search/dark%20cafe/)
- [Pixabay](https://pixabay.com/images/search/coffee%20shop/)

## 🚀 Cómo visualizar

### Opción 1: Abrir directamente
```bash
# Windows
start cafe-nova/index.html

# macOS
open cafe-nova/index.html

# Linux
xdg-open cafe-nova/index.html
```

### Opción 2: Servidor local
```bash
cd cafe-nova
python -m http.server 8000
# Luego abrir: http://localhost:8000
```

## 📱 Responsive

- **Desktop** (>1024px): Layout completo de 3 columnas
- **Tablet** (768-1024px): Layout adaptado
- **Mobile** (<768px): Layout de una columna con menú hamburguesa

## ✨ Características técnicas

- ✅ HTML5 semántico
- ✅ CSS Grid y Flexbox
- ✅ Intersection Observer para animaciones
- ✅ Parallax sutil en hero
- ✅ Menú móvil funcional
- ✅ Formulario con feedback visual
- ✅ SVGs inline (sin dependencias de iconos)
- ✅ Google Fonts (Playfair Display + Inter)
- ✅ Scroll suave
- ✅ Navegación con estado activo

## 📁 Estructura final

```
cafe-nova/
├── index.html              # Página principal (20.8 KB)
├── README.md               # Documentación del proyecto
├── css/
│   └── styles.css          # Estilos (19.4 KB)
├── js/
│   └── script.js           # Interactividad (4.8 KB)
└── images/
    ├── hero-bg.svg         # Placeholder hero
    ├── services-pour.svg   # Placeholder servicios
    ├── gallery-latte.svg   # Placeholder galería 1
    ├── gallery-dessert.svg # Placeholder galería 2
    ├── gallery-interior.svg# Placeholder galería 3
    ├── gallery-atmosphere.svg # Placeholder galería 4
    ├── about-barista.svg   # Placeholder nosotros
    ├── generate-placeholders.ps1 # Script regenerador
    └── README.md           # Guía de imágenes
```

## 🔧 Personalización rápida

### Cambiar colores
Edita las variables CSS en `css/styles.css`:
```css
:root {
    --color-primary: #c41e2a;      /* Rojo actual */
    --color-bg-dark: #0a0a0a;      /* Fondo principal */
    --color-bg-section: #111111;   /* Fondo secciones */
}
```

### Cambiar tipografías
Edita las variables en `css/styles.css`:
```css
:root {
    --font-serif: 'Playfair Display', ...;
    --font-sans: 'Inter', ...;
}
```

### Actualizar contenido
Edita directamente el `index.html` — todos los textos están en español y son fácilmente identificables.

## 📄 Licencia

Proyecto de demostración para Landing Express. Uso libre para portafolio o referencia de diseño.

---

**KC-001 | CAFÉ NŌVA**  
*Digital experiences, crafted with purpose.*
