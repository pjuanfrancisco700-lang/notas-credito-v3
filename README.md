# Notas de Crédito — Móvil (v3)

**Archivo único instalable (PWA) sin dependencias externas.**

## Contenido
- `index.html`: app completa (mobile-first), búsqueda, canal, motivo 50%/100%, resumen y exportación.
  - PWA: incluye manifiesto en tiempo de ejecución. En este paquete NO se registra Service Worker para evitar errores en entornos sandbox.

## Uso local
- Abre `index.html` con doble clic (Chrome/Edge/Firefox/Safari móvil/desktop).
- En móvil, usa “Agregar a pantalla de inicio” para instalar.

## Despliegue en GitHub Pages
1. Crea un repo (ej. `notas-credito-v3`) y sube **`index.html`** a la raíz.
2. En GitHub: **Settings → Pages → Build and deployment**.
   - Source: **Deploy from a branch**.
   - Branch: `main` y carpeta **/** (root).
   - Guarda.
3. Abre la URL que te da GitHub Pages (algo como `https://<tu-usuario>.github.io/notas-credito-v3/`).
4. Desde el móvil:
   - Android/Chrome: Menú → **Agregar a pantalla de inicio**.
   - iOS/Safari: **Compartir → Añadir a inicio**.

### (Opcional) Offline completo en producción
- Si necesitas caché offline, añade un `sw.js` en la raíz y registra el Service Worker desde `index.html` (mismo origen, https). Ejemplo:

```html
<script>
if ('serviceWorker' in navigator && ['http:','https:'].includes(location.protocol)) {
  navigator.serviceWorker.register('./sw.js').catch(console.warn);
}
</script>
```

- `sw.js` mínimo (cache-first):

```js
const CACHE='nc-cache-v1';
self.addEventListener('install',e=>{
  e.waitUntil(caches.open(CACHE).then(c=>c.addAll(['./','./index.html'])));
  self.skipWaiting();
});
self.addEventListener('activate',e=>{e.waitUntil(self.clients.claim());});
self.addEventListener('fetch',e=>{
  const r=e.request;
  if(r.method!=='GET')return;
  e.respondWith(caches.match(r).then(x=>x||fetch(r).then(n=>{
    try{const cp=n.clone(); caches.open(CACHE).then(c=>c.put(r,cp));}catch(_){}
    return n;
  }).catch(()=>caches.match('./'))));
});
```
