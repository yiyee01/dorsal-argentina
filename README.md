<div align="center">

  <h1>⚽ DORSAL ARGENTINA</h1>
  <p><strong>Indumentaria Oficial, Piezas Históricas y Coleccionismo de Fútbol Argentino</strong></p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
    <img src="https://img.shields.io/badge/Mobile_First-00A3FF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Mobile First" />
  </p>

  <p>
    <em>"La atmósfera eléctrica y visceral del fútbol sudamericano nocturno bajo los reflectores del estadio, llevada a una experiencia e-commerce de colección."</em>
  </p>

</div>

---

## 🏆 Sobre el Proyecto

**Dorsal Argentina** es un prototipo de aplicación web *Mobile-First* diseñado para coleccionistas, hinchas apasionados y amantes de las camisetas históricas y actuales del fútbol argentino. 

El sistema de diseño combina **Minimalismo Dark Mode** con **Energía Atlética Táctil**: fondos oscuros tipo noche de partido que hacen resaltar las texturas de las telas, acentos en celeste eléctrico (*Albiceleste Cyan*), dorado campeonato (*Championship Gold*) y verde césped (*Pitch Turf Emerald*).

---

## 📱 Vistas e Interfaces Incluidas

El repositorio cuenta con el flujo completo de experiencia de usuario, contemplando tanto el camino feliz como los estados límite (*edge cases*):

| Archivo | Vista | Descripción |
| :--- | :--- | :--- |
| `index.html` | **Catálogo Principal** | Oferta flash del día con contador en tiempo real, carrusel de *Más Vendidas*, filtro interactivo por clubes y grilla completa de camisetas. |
| `pantalla_secundaria.html` | **Perfil del Coleccionista** | Ficha de socio, talles y dorsal favorito (`#10`), métodos de pago vinculados, clubes en seguimiento con alertas e historial de pedidos. |
| `estadoVacio.html` | **Empty State (Búsqueda)** | Pantalla de búsqueda sin resultados con filtros activos, sugerencias rápidas (*Selección '22, Boca, River, México '86*) y solicitud a utilería. |
| `estadoError.html` | **Error State (Offline)** | Manejo de desconexión (*"Cancha Embarrada"*), diagnóstico técnico, botón de reintento animado y acceso a piezas guardadas en caché local. |
| `DESIGN.md` | **Design System** | Documentación completa de tokens de color, escala tipográfica, elevación, espaciados, formas y anatomía de componentes. |

---

## 🎨 Sistema de Diseño (Tokens)

### Paleta de Colores
* **Background / Base Canvas:** `#0D1321` *(Noche de Estadio)*
* **Surface Container:** `#191F2E` *(Tarjetas y paneles elevados)*
* **Primary (`Albiceleste Cyan`):** `#00A3FF` / `#98CBFF` *(CTAs principales, precios, estados activos)*
* **Secondary (`Championship Gold`):** `#FEB700` / `#FFDB9D` *(Estrellas de campeón, insignias de autenticidad, drops limitados)*
* **Tertiary (`Pitch Turf Emerald`):** `#00B27B` / `#4EDEA3` *(Stock disponible, verificación oficial)*

### Tipografía
* **Display & Números:** [`Space Grotesk`](https://fonts.google.com/specimen/Space+Grotesk) — Inspirada en dorsales de camisetas, relojes de estadio y programas de partido.
* **Cuerpo & Especificaciones:** [`Manrope`](https://fonts.google.com/specimen/Manrope) — Lectura limpia y moderna para detalles de confección, talles y checkout.

---

## 📂 Estructura del Repositorio

```text
dorsal-argentina/
├── 📄 index.html                # Pantalla principal (Home / Catálogo)
├── 📄 pantalla_secundaria.html  # Pantalla de Perfil e Historial
├── 📄 estadoVacio.html          # Vista de búsqueda sin coincidencias
├── 📄 estadoError.html          # Vista de error de red / modo offline
├── 📘 DESIGN.md                 # Guía oficial del Sistema de Diseño
└── 📝 README.md                 # Documentación del proyecto
```

---

## 🚀 Cómo Ejecutarlo Localmente

No requiere instalación de dependencias ni compiladores pesados, ya que utiliza **Tailwind CSS vía CDN** y **Google Fonts / Material Symbols**.

1. **Cloná el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/dorsal-argentina.git
   ```
2. **Entrá a la carpeta del proyecto:**
   ```bash
   cd dorsal-argentina
   ```
3. **Abrilo en tu navegador:**
   * Hacé doble clic en `index.html`, o
   * Levantalo con la extensión **Live Server** de VS Code para probarlo en vista *Mobile Device* (`390x844` recomendado).

---

## ✨ Micro-interacciones Implementadas

- ⏱️ **Contador regresivo en vivo** para la *Oferta del Día* en `index.html`.
- 🏟️ **Filtro dinámico por clubes** con cambio de estado activo en los *chips*.
- 🔍 **Búsqueda interactiva** con limpieza rápida y autocompletado desde búsquedas populares en `estadoVacio.html`.
- 🔄 **Simulación de reconexión** con feedback visual en el botón de reintento en `estadoError.html`.

---

<div align="center">
  <p>Hecho con pasión futbolera 🇦🇷 ★★★</p>
</div>