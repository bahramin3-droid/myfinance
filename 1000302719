/* Service worker — offline cache. Bump VERSION to force an update. */
const VERSION='fin-mgr-2';
const FILES=['./','./index.html','./manifest.webmanifest','./icons/icon-192.png','./icons/icon-512.png','./icons/maskable-192.png','./icons/maskable-512.png','./icons/apple-touch-icon.png','./icons/favicon-32.png'];
self.addEventListener('install',e=>{e.waitUntil(caches.open(VERSION).then(c=>c.addAll(FILES)).then(()=>self.skipWaiting()));});
self.addEventListener('activate',e=>{e.waitUntil(caches.keys().then(ks=>Promise.all(ks.filter(k=>k!==VERSION).map(k=>caches.delete(k)))).then(()=>self.clients.claim()));});
self.addEventListener('fetch',e=>{
  const req=e.request;if(req.method!=='GET'||new URL(req.url).origin!==location.origin)return;
  /* pages: network first, but only good (2xx) responses replace the cache; errors fall back to the cached app */
  if(req.mode==='navigate'){
    e.respondWith(fetch(req).then(r=>{
      if(r.ok){const c=r.clone();caches.open(VERSION).then(x=>x.put('./index.html',c));return r;}
      return caches.match('./index.html').then(h=>h||r);
    }).catch(()=>caches.match('./index.html')));
    return;
  }
  e.respondWith(caches.match(req).then(h=>h||fetch(req).then(r=>{if(r.ok){const c=r.clone();caches.open(VERSION).then(x=>x.put(req,c));}return r;})));
});
