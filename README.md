# ELMBOT Web v3

Versión web adaptable a Android y escritorio.

## Abrir y probar
- Descomprime el ZIP.
- Abre `index.html` en Chrome. Para una experiencia completa, publícala mediante GitHub Pages o un hosting HTTPS.
- La imagen principal está en `assets/elmbot-visual.png`.

## Mapa de Google
- Incluye un mapa incrustado de Google Maps con búsqueda, botón de ubicación y acceso a indicaciones.
- La ubicación requiere permiso del navegador y normalmente funciona mejor desde HTTPS.
- Esta integración usa el mapa incrustado público de Google. Para funciones avanzadas (marcadores personalizados, rutas calculadas dentro de la página, tráfico, etc.) se requiere configurar una API key de Google Maps Platform y habilitar facturación según las condiciones de Google.

## Plataformas
- Conectar activa un estado visual local y abre Google Play para buscar la aplicación de conductor correspondiente.
- Desconectar solo desactiva el estado dentro de ELMBOT; no cierra sesión ni desconecta la cuenta del proveedor.
- No se solicitan contraseñas ni se accede a cuentas de Uber, DiDi, inDrive, Yango o Picap.
- La vinculación real de cuentas y lectura de pedidos requiere APIs/integraciones oficiales y autorización de cada plataforma. No se debe automatizar el acceso a cuentas ni capturar credenciales.

## Contenido y transparencia
- Los valores y recorridos de oportunidades son datos ficticios de ejemplo.
- Las frases de la sección de opiniones son ejemplos ilustrativos, no testimonios reales. Sustituir por reseñas auténticas con autorización.
- ELMBOT no garantiza duplicar ganancias y no afirma afiliación oficial con las marcas mencionadas.

## Publicar en GitHub Pages desde Android
1. Crea o abre un repositorio de GitHub.
2. Sube `index.html`, `README.md` y la carpeta `assets` completa.
3. En Settings → Pages, selecciona Deploy from a branch.
4. Selecciona `main` y `/ (root)`, guarda y espera la publicación.
