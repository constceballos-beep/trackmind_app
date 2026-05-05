# TrackMind PWA — Deployment Guide

## Cómo desplegar (3 minutos)

### Opción 1: Netlify Drop (más fácil)
1. Ve a https://app.netlify.com/drop
2. Arrastra ESTA CARPETA COMPLETA (no archivos sueltos) al área de drop
3. Espera el link generado (ej: brilliant-cat-12345.netlify.app)

### Opción 2: Netlify (con cuenta)
1. Crea cuenta gratis en netlify.com
2. New site → Deploy manually → Drag this folder
3. Settings → Domain management → Edit name → cambialo a "trackmind-conny" o similar

## En tu celular (Android)
1. Abre el link en CHROME (no Firefox)
2. Espera 5 segundos en la página
3. En Chrome, busca el banner "Instalar app" o ve al menú ⋮ → "Instalar app"
4. (NO uses "Agregar a pantalla de inicio" — eso crea acceso directo)
5. Aparecerá tu logo del cerebro como app real

## En iPhone (Safari)
1. Abre el link en Safari
2. Botón compartir 📤
3. "Agregar a pantalla de inicio"
4. Ya queda como app

## Verificar que funcionó
- El ícono NO debe tener flechita ↗ encima
- Al abrir, NO debe mostrar la barra de Chrome
- En ajustes de apps de Android, debe aparecer "TrackMind" como app instalada

## Estructura
```
trackmind_pwa/
├── index.html        ← La app
├── manifest.json     ← Configuración PWA
├── sw.js             ← Service Worker (offline)
├── netlify.toml      ← Headers de seguridad
└── icons/            ← Logos en todos los tamaños
```
