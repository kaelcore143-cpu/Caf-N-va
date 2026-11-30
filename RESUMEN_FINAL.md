# ☕ Café Nōva - Resumen Final

## ✅ Proyecto completado

La landing page está lista y funcional. Solo necesitas agregar **2 imágenes**.

---

## 📸 Imágenes necesarias

### 1. Hero Background
- **Archivo**: `cafe-nova/images/hero-bg.jpg`
- **Imagen**: La segunda imagen que proporcionaste (interior completo del café)
- **Uso**: Pantalla principal (hero)

### 2. Café Collage
- **Archivo**: `cafe-nova/images/cafe-collage.jpg`
- **Imagen**: La primera imagen que proporcionaste (collage con 7 fotos)
- **Uso**: Secciones de servicios, galería y nosotros

---

## 🎯 Cómo funciona el "corte" del collage

La imagen del collage se divide automáticamente con CSS usando `object-position`:

```
┌─────────────────────────────────┬──────────────────┐
│                                 │                  │
│         HERO (67%)              │  POUR OVER (33%) │
│                                 │                  │
├──────┬────────┬────────┬────────┤                  │
│      │        │        │        │                  │
│LATTE │POSTRE  │INTERIOR│HOJAS   │    BARISTA       │
│      │        │        │        │                  │
└──────┴────────┴────────┴────────┴──────────────────┘
```

| Sección | Parte mostrada |
|---------|---------------|
| **Hero** | Imagen completa (hero-bg.jpg) |
| **Servicios** | Superior derecha (pour over) |
| **Galería 1** | Inferior col 1 (latte art) |
| **Galería 2** | Inferior col 2 (postre) |
| **Galería 3** | Inferior col 3 (interior) |
| **Galería 4** | Inferior col 4 (hojas rojas) |
| **Nosotros** | Inferior col 5 (barista) |

---

## 🚀 Pasos para completar

1. **Guarda la imagen 2** (interior completo) como:
   ```
   cafe-nova/images/hero-bg.jpg
   ```

2. **Guarda la imagen 1** (collage) como:
   ```
   cafe-nova/images/cafe-collage.jpg
   ```

3. **Cambia las referencias** en `index.html`:
   - Busca: `cafe-collage-placeholder.svg`
   - Reemplaza con: `cafe-collage.jpg`

4. **Abre `index.html`** en tu navegador

---

## 🎨 Características implementadas

- ✅ **9 secciones**: Navbar, Hero, Características, Menú, Servicios, Galería, Nosotros, Contacto, Footer
- ✅ **Menú interactivo** con 4 pestañas y 32 productos
- ✅ **Diseño responsive** (mobile, tablet, desktop)
- ✅ **Animaciones** de scroll suaves
- ✅ **Paleta oscura** con acentos rojos
- ✅ **Tipografía elegante** (Playfair Display + Inter)
- ✅ **Corte de imágenes** con CSS (sin necesidad de editar fotos)

---

## 📁 Estructura final

```
cafe-nova/
├── index.html              ← Página principal
├── README.md               ← Documentación
├── PROJECT_SUMMARY.md      ← Resumen del proyecto
├── css/
│   └── styles.css          ← Estilos (incluye object-position)
├── js/
│   └── script.js           ← Interactividad (menú tabs)
└── images/
    ├── hero-bg.jpg         ← TU IMAGEN 2 (pendiente)
    ├── cafe-collage.jpg    ← TU IMAGEN 1 (pendiente)
    ├── cafe-collage-placeholder.svg  ← Placeholder temporal
    └── INSTRUCCIONES.md    ← Guía detallada
```

---

## 🔧 Ajustes de CSS

Si necesitas ajustar las posiciones de las imágenes, edita `css/styles.css`:

```css
/* Ejemplo: mover la posición del pour over */
.img-crop-pour {
    object-position: 85% 25%; /* X% Y% */
}

/* Ejemplo: mover la posición del latte art */
.img-crop-latte {
    object-position: 10% 75%; /* X% Y% */
}
```

**Valores de object-position:**
- X: 0% = izquierda, 100% = derecha
- Y: 0% = arriba, 100% = abajo

---

**KC-001 | CAFÉ NŌVA**  
*Digital experiences, crafted with purpose.*
