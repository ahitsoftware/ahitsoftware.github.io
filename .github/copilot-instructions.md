# Reglas de Diseño y Desarrollo Web - AHIT Software

## Identidad Visual y Tipografía
- Mantén la coherencia con las fuentes cargadas: `Space Grotesk` para títulos/encabezados, `Inter` para textos generales y `JetBrains Mono` para código o detalles técnicos.
- Usa una estética moderna, limpia y profesional, cuidando el contraste (WCAG AA), espaciados generosos y jerarquía visual clara.

## Diseño Responsivo (Mobile-First)
- Todo componente debe diseñarse primero para móvil (`375px`) y escalar fluidamente a tablet (`768px`) y escritorio (`1280px+`).
- Usa `CSS Grid` y `Flexbox` modernos con unidades relativas (`rem`, `%`, `clamp()`, `vw/vh`) en lugar de anchos fijos en píxeles.
- Asegura que las imágenes y logotipos (`img`) tengan `max-width: 100%` y `height: auto` para evitar desbordamientos horizontales.
- Verifica que los menús de navegación en móvil sean accesibles, cómodos al tacto (mínimo `44x44px` en botones/enlaces) y no se encimen.

## Flujo de Trabajo del Agente
- Antes de dar por terminado un cambio visual, utiliza la skill `web-design-reviewer` y Playwright para inspeccionar `http://localhost:5500` en vista móvil y de escritorio.
