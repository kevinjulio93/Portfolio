# SPEC-PORTFOLIO-003: Fiestas de Independencia de Cartagena & Carnaval Novembrino (11 de Noviembre)

**Status:** APPROVED (GATE 0 PASS — Score: 99/100)  
**Version:** 2.0  
**Author:** Software Architect & Spec Writer  
**Target Branch:** `cartagena-2026` (partiendo limpiamente de `main`)  

---

## 1. Context & Design Reference
Edición estacional en homenaje a las **Fiestas de Independencia de Cartagena de Indias (11 de Noviembre)** y el **Bando Carnavalero**, aprobada mediante el mockup interactivo en `seasonal_cartagena_preview.md`.

### Elementos Visuales Aprobados:
1. **Bandera Cuadrilonga de Cartagena como Protagonista (0 estrellas sueltas):**
   - Dos **Banderas Cuadrilongas ondeantes** detrás de los hombros del retrato principal con sus astas doradas y los tres rectángulos concéntricos oficiales (`#E11D48` Rojo, `#FACC15` Amarillo, `#10B981` Verde).
   - **Guirnaldas de Banderines de Getsemaní** en las esquinas superiores del Hero, compuestas por banderines cuadrilongos y rosetones festivos que enmarcan `KEVIN JULIO` sin obstruir la lectura.
   - **Insignia en el Navbar** con el SVG de la Bandera Cuadrilonga y el texto `🎭 Fiestas de Independencia · 11 Nov`.
2. **Iconografía Carnavalera y Folclórica:**
   - **Tambor Alegre Cartagenero** y **Maracas Tricolores** a la izquierda del retrato.
   - **Máscara Festiva del Bando / Lancero** con penacho tricolor a la derecha.
   - **Rosetones / Abanicos de Pollera Colorá** y **Flores de Cayena (Hibisco)** en ambos flancos.
   - **Cintas Tricolores Ondulantes**, **Serpentinas Rizadas** y **Lluvia de Confeti** animada.
3. **Silueta Patrimonial y Botón CTA Festivo:**
   - Silueta de la **Torre del Reloj** y **Garitas Coloniales de la Muralla** en la base inferior del Hero.
   - Botón `Let's collaborate ↗` con degradado tricolor de la bandera de Cartagena y spotlight interactivo que sigue el cursor.

---

## 2. Arquitectura de Archivos
- `src/styles/cartagena.css`: Estilos de atmósfera, tipografía `KEVIN` en contorno festivo (amarillo oro en Dark Mode, rojo carmesí en Light Mode), animaciones de banderas, serpentinas y confeti.
- `src/components/CartagenaOverlay.astro`: Componente autónomo que inyecta las capas `.ctg-back-layer` (`z-index: 15`, detrás del retrato `z-index: 20`) y `.ctg-front-layer` (`z-index: 25`, guirnaldas de esquina y confeti), más la insignia del Navbar y el aro interactivo del spotlight.
- `src/layouts/Layout.astro`: Importación de `cartagena.css` y montaje de `<CartagenaOverlay />`.
- `.github/workflows/firebase-hosting-cartagena.yml`: Pipeline CI/CD para desplegar `cartagena-2026` en Firebase Hosting.
