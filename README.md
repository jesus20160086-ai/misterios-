<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Misterios & Acertijos — Historias, Enigmas y UGC</title>
  <meta name="description" content="Lee y comparte historias de misterio, terror y mitología. Resuelve acertijos, publica los tuyos y gana recompensas. Sitio listo para anuncios." />
  <meta name="theme-color" content="#0b0b0f" />
  <meta property="og:title" content="Misterios & Acertijos" />
  <meta property="og:description" content="Historias inquietantes y acertijos retorcidos. ¡Publica los tuyos!" />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="https://picsum.photos/seed/misterios/1200/630" />
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ctext y='0.9em' font-size='90'%3F%3E%3F%3C/text%3E%3C/svg%3E" />
  <!-- Tailwind vía CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    html { scroll-behavior:smooth }
    .glass { background:rgba(255,255,255,.05); backdrop-filter: blur(8px); }
    .prose p { margin: .5rem 0; }
  </style>
  <!-- Google AdSense (reemplaza ca-pub-XXXXXXXXXXXX con tu ID) -->
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "WebSite",
    "name": "Misterios & Acertijos",
    "url": "https://tudominio.com",
    "potentialAction": {
      "@type": "SearchAction",
      "target": "https://tudominio.com/?q={search_term_string}",
      "query-input": "required name=search_term_string"
    }
  }
  </script>
</head>
<body class="min-h-screen bg-gradient-to-b from-[#0b0b0f] via-[#111317] to-[#151821] text-gray-100">
  <!-- NAV -->
  <header class="sticky top-0 z-50 glass/60 border-b border-white/10">
    <div class="max-w-6xl mx-auto px-4 py-3 flex items-center gap-3">
      <div class="font-extrabold tracking-tight text-lg">🕵️ Misterios & Acertijos</div>
      <nav class="ml-auto flex items-center gap-2">
        <a href="#acertijos" class="px-3 py-1 rounded-xl hover:bg-white/10">Acertijos</a>
        <a href="#historias" class="px-3 py-1 rounded-xl hover:bg-white/10">Historias</a>
        <a href="#comunidad" class="px-3 py-1 rounded-xl hover:bg-white/10">Comunidad</a>
        <a href="#publica" class="px-3 py-1 rounded-xl bg-indigo-600 hover:bg-indigo-500">Publica</a>
      </nav>
    </div>
  </header>

  <!-- HERO -->
  <section class="relative overflow-hidden">
    <div class="max-w-6xl mx-auto px-4 py-12 grid md:grid-cols-2 gap-8 items-center">
      <div>
        <h1 class="text-3xl md:text-5xl font-extrabold leading-tight">Historias inquietantes y acertijos retorcidos</h1>
        <p class="mt-3 text-gray-300">Resuelve enigmas diarios, lee relatos breves de <span class="font-semibold">asesinatos, terror y mitología</span> y comparte tus propias historias. Moderación básica incluida.</p>
        <div class="mt-5 flex gap-3">
          <a href="#acertijos" class="px-4 py-2 rounded-2xl bg-indigo-600 hover:bg-indigo-500">Empezar a jugar</a>
          <a href="#publica" class="px-4 py-2 rounded-2xl border border-white/20 hover:bg-white/10">Publicar mi historia</a>
        </div>
      </div>
      <div class="glass rounded-3xl p-6 border border-white/10">
        <h3 class="font-bold mb-2">🎯 Monetización lista</h3>
        <ul class="space-y-1 text-sm text-gray-300 list-disc list-inside">
          <li>Espacios para <b>AdSense</b> (banner y contenido)</li>
          <li>Soporte para anuncios intermedios simulados</li>
          <li>CTA para donaciones/afiliados opcionales</li>
        </ul>
        <div class="mt-4">
          <!-- Banner superior -->
          <ins class="adsbygoogle"
               style="display:block"
               data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
               data-ad-slot="1111111111"
               data-ad-format="auto"
               data-full-width-responsive="true"></ins>
        </div>
      </div>
    </div>
  </section>

  <!-- BUSCADOR -->
  <section class="py-4 border-t border-white/10">
    <div class="max-w-6xl mx-auto px-4 flex gap-2">
      <input id="q" type="search" placeholder="Buscar enigmas, historias, autores…" class="flex-1 rounded-2xl px-4 py-2 bg-white/5 border border-white/10 focus:outline-none focus:ring focus:ring-indigo-600">
      <select id="filtro" class="rounded-2xl px-3 py-2 bg-white/5 border border-white/10">
        <option value="todos">Todos</option>
        <option value="acertijo">Acertijos</option>
        <option value="historia">Historias</option>
      </select>
      <button id="btnBuscar" class="rounded-2xl px-4 py-2 bg-indigo-600 hover:bg-indigo-500">Buscar</button>
    </div>
  </section>

  <!-- GRID PRINCIPAL -->
  <main class="max-w-6xl mx-auto px-4 py-8 space-y-10">
    <!-- Sección Acertijos -->
    <section id="acertijos">
      <div class="flex items-center justify-between mb-3">
        <h2 class="text-2xl font-bold">🧩 Acertijos (10)</h2>
        <!-- Ad in-feed -->
        <ins class="adsbygoogle" style="display:block; min-height: 60px" data-ad-client="ca-pub-XXXXXXXXXXXXXXXX" data-ad-slot="2222222222" data-ad-format="fluid" data-ad-layout-key="-fg+5n+6t-e7+1z"></ins>
      </div>
      <div id="lista-acertijos" class="grid md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
    </section>

    <!-- Sección Historias -->
    <section id="historias">
      <div class="flex items-center justify-between mb-3">
        <h2 class="text-2xl font-bold">📚 Historias de misterio (10)</h2>
        <ins class="adsbygoogle" style="display:block; min-height: 60px" data-ad-client="ca-pub-XXXXXXXXXXXXXXXX" data-ad-slot="3333333333" data-ad-format="fluid"></ins>
      </div>
      <div id="lista-historias" class="grid md:grid-cols-2 gap-4"></div>
    </section>

    <!-- Comunidad / UGC -->
    <section id="comunidad">
      <h2 class="text-2xl font-bold mb-2">👥 Comunidad</h2>
      <div class="grid md:grid-cols-2 gap-4">
        <div class="glass rounded-2xl p-4 border border-white/10">
          <h3 class="font-semibold">Últimos aportes</h3>
          <div id="feed" class="mt-3 space-y-3 text-sm"></div>
        </div>
        <div class="glass rounded-2xl p-4 border border-white/10">
          <h3 class="font-semibold">Estadísticas</h3>
          <div class="grid grid-cols-3 gap-3 text-center mt-3">
            <div class="glass rounded-xl p-3">
              <div class="text-2xl font-extrabold" id="statItems">0</div>
              <div class="text-xs text-gray-400">Publicaciones</div>
            </div>
            <div class="glass rounded-xl p-3">
              <div class="text-2xl font-extrabold" id="statAcertijos">0</div>
              <div class="text-xs text-gray-400">Acertijos</div>
            </div>
            <div class="glass rounded-xl p-3">
              <div class="text-2xl font-extrabold" id="statHistorias">0</div>
              <div class="text-xs text-gray-400">Historias</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Publicar -->
    <section id="publica" class="">
      <h2 class="text-2xl font-bold mb-3">✍️ Publica tu misterio o acertijo</h2>
      <form id="formUGC" class="glass rounded-2xl p-4 border border-white/10 space-y-3">
        <div class="grid md:grid-cols-2 gap-3">
          <div>
            <label class="text-sm text-gray-400">Tu nombre (alias)</label>
            <input id="autor" class="w-full rounded-xl px-3 py-2 bg-white/5 border border-white/10" placeholder="Detective Fantasma" required>
          </div>
          <div>
            <label class="text-sm text-gray-400">Tipo</label>
            <select id="tipo" class="w-full rounded-xl px-3 py-2 bg-white/5 border border-white/10">
              <option value="acertijo">Acertijo</option>
              <option value="historia">Historia</option>
            </select>
          </div>
        </div>
        <div>
          <label class="text-sm text-gray-400">Título</label>
          <input id="titulo" class="w-full rounded-xl px-3 py-2 bg-white/5 border border-white/10" placeholder="La habitación cerrada" required>
        </div>
        <div>
          <label class="text-sm text-gray-400">Contenido</label>
          <textarea id="contenido" rows="6" class="w-full rounded-xl px-3 py-2 bg-white/5 border border-white/10" placeholder="Cuenta el misterio o plantea el acertijo…" required></textarea>
        </div>
        <div class="flex items-center gap-2">
          <input type="checkbox" id="confirm" class="accent-indigo-600" required>
          <label for="confirm" class="text-sm">Confirmo que el contenido es propio y cumple las reglas.</label>
        </div>
        <div class="flex items-center gap-3">
          <button class="px-4 py-2 rounded-2xl bg-indigo-600 hover:bg-indigo-500" type="submit">Publicar</button>
          <button class="px-4 py-2 rounded-2xl border border-white/20 hover:bg-white/10" type="button" id="btnLimpiar">Limpiar</button>
        </div>
        <p class="text-xs text-gray-400">Nota: Sin backend, los aportes se guardan en <b>este navegador</b> (localStorage). Puedes conectar Firebase para persistir globalmente.</p>
      </form>
    </section>

    <!-- CTA inferior + Anuncio -->
    <section class="pt-2">
      <div class="glass rounded-2xl p-4 border border-white/10 flex items-center justify-between">
        <div>
          <div class="font-semibold">¿Te gusta el sitio?</div>
          <div class="text-sm text-gray-300">Apóyanos desactivando el bloqueador o compartiendo tus historias.</div>
        </div>
        <div>
          <ins class="adsbygoogle" style="display:inline-block;width:320px;height:100px" data-ad-client="ca-pub-XXXXXXXXXXXXXXXX" data-ad-slot="4444444444"></ins>
        </div>
      </div>
    </section>
  </main>

  <!-- FOOTER -->
  <footer class="mt-10 border-t border-white/10">
    <div class="max-w-6xl mx-auto px-4 py-8 text-sm text-gray-400 flex flex-col md:flex-row gap-2 md:items-center md:justify-between">
      <div>© <span id="year"></span> Misterios & Acertijos — Hecho con ❤</div>
      <div class="flex gap-3">
        <a href="#" class="hover:text-white">Términos</a>
        <a href="#" class="hover:text-white">Privacidad</a>
        <a href="#publica" class="hover:text-white">Contactar</a>
      </div>
    </div>
  </footer>

  <script>
    // ---- Datos base: 10 acertijos + 10 historias ----
    const acertijos = [
      { id: 'a1', titulo: 'La puerta que no abre', autor: 'Vigía Nocturno', contenido: 'Una habitación sin ventanas ni cerrojos. Dentro hay una mesa y un espejo. Entras y sales sin abrir la puerta. ¿Cómo?', respuesta: 'Era una habitación de espejos en una feria. La «puerta» era un reflejo.' },
      { id: 'a2', titulo: 'El reloj sin manecillas', autor: 'Relojero', contenido: 'Marca horas exactas, pero no tiene manecillas ni números. Habla y canta, pero no es ser vivo. ¿Qué es?', respuesta: 'Un reloj cucú' },
      { id: 'a3', titulo: 'Sangre fría', autor: 'Críptico', contenido: 'Me hierves y muero, me congelas y muero, me tocas y muero. ¿Qué soy?', respuesta: 'Una burbuja' },
      { id: 'a4', titulo: 'La carta sellada', autor: 'Mensajero', contenido: 'Una carta se envía sin sello y llega igual. ¿Cómo?', respuesta: 'Se entregó en mano.' },
      { id: 'a5', titulo: 'El asesino educado', autor: 'Dama de Negro', contenido: 'Un asesino entra a un bar y pide agua. El camarero saca un arma. El asesino da las gracias y se va. ¿Qué pasó?', respuesta: 'Tenía hipo. El susto lo curó.' },
      { id: 'a6', titulo: 'Sombras gemelas', autor: 'Luna Nueva', contenido: 'Dos gemelos nacen a la misma hora el mismo día, pero de madres distintas. ¿Cómo es posible?', respuesta: 'Fueron adoptados y nacieron por cesárea sincronizada en otro lugar. (Truco de lenguaje)' },
      { id: 'a7', titulo: 'Puente peligroso', autor: 'Farero', contenido: 'Cuatro personas deben cruzar un puente de noche con una linterna y solo pueden cruzar de dos en dos. Los tiempos son 1, 2, 7 y 10 min. ¿Tiempo mínimo?', respuesta: '17 minutos (estrategia clásica: 1-2 cruzan, 1 regresa, 7-10 cruzan, 2 regresa, 1-2 cruzan)' },
      { id: 'a8', titulo: 'Caja muda', autor: 'Sello Oscuro', contenido: 'Sin bisagras ni llave ni tapa, dentro guardo oro y plata. ¿Qué soy?', respuesta: 'Un huevo' },
      { id: 'a9', titulo: 'La escalera', autor: 'Cripta', contenido: 'Una escalera de 10 peldaños. Subes 3 y bajas 2, repites hasta llegar arriba. ¿Cuántos pasos?', respuesta: '16 pasos (neto +1 por ciclo de 2 pasos, más ajustes finales)' },
      { id: 'a10', titulo: 'Voces en el lago', autor: 'Eco', contenido: 'Me oyes sin boca y me ves sin ojos. Llego sin venir y voy sin ir. ¿Quién soy?', respuesta: 'El eco/reflejo' },
    ];

    const historias = [
      { id:'h1', genero:'asesinato', titulo:'La coartada de las agujas', autor:'Rastro Gris', resumen:'Un reloj parado a las 2:17 delata una coartada perfecta… demasiado perfecta.', texto:'El inspector notó que el reloj estaba quebrado por dentro, no por fuera. Al romperse, las agujas siguieron moviéndose. ¿Quién lo detuvo a propósito? El único con acceso: el mayordomo.' },
      { id:'h2', genero:'terror', titulo:'Habitación 404', autor:'Velas Negras', resumen:'La puerta que los huéspedes evitan… y que a veces aparece donde no debería.', texto:'Cada noche, el pasillo se acorta y la 404 cambia de lugar. Al abrir, solo hay un espejo empañado que te llama por tu nombre.' },
      { id:'h3', genero:'mitologia', titulo:'Hija del río', autor:'Orfeo Tardío', resumen:'Una náyade salva a un niño… con un precio.', texto:'El pueblo floreció mientras el río corría limpio. Pero cada luna nueva, debían dejar una ofrenda. Un día nadie acudió; el río se llevó el puente y el niño, ya hombre, escuchó su nombre en la corriente.' },
      { id:'h4', genero:'asesinato', titulo:'Ceniza en la taza', autor:'Círculo de Tiza', resumen:'El té humeante y un anillo de ceniza en el platillo.', texto:'El veneno no estaba en el té, sino en el borde ennegrecido por fósforos manipulados. Al humedecer los labios, la víctima lo ingirió.' },
      { id:'h5', genero:'terror', titulo:'La radio de las 3:33', autor:'Onda Muerta', resumen:'Un programa que nadie admite conducir.', texto:'A las 3:33 la radio anuncia tu nombre y tus miedos. Si respondes, el locutor repite tu voz al día siguiente, pero más hueca.' },
      { id:'h6', genero:'mitologia', titulo:'El hilo del olvido', autor:'Tejedor', resumen:'Una arácnida divina teje recuerdos nuevos.', texto:'Quien viste su manto recuerda una vida mejor, pero olvida su nombre verdadero. Al final, no queda nadie para llamarte de vuelta.' },
      { id:'h7', genero:'asesinato', titulo:'La llave transparente', autor:'Jade', resumen:'No abre puertas, pero reveló al culpable.', texto:'Una llave USB con registros de la alarma muestra que alguien la desactivó a las 01:02. La única coartada digital falsa era la del cuñado.' },
      { id:'h8', genero:'terror', titulo:'Bajo la cama', autor:'Niebla', resumen:'Dos respiraciones en una habitación vacía.', texto:'El niño contaba: «yo respiro, la cama respira». La madre se asomó: debajo, otra madre con los ojos abiertos.' },
      { id:'h9', genero:'mitologia', titulo:'El huésped de piedra', autor:'Arcilla', resumen:'Una gárgola desciende cada equinoccio.', texto:'Protege la ciudad, pero reclama una promesa: tres verdades antes del alba. Nadie las dijo nunca; por eso vuelve.' },
      { id:'h10', genero:'asesinato', titulo:'Último movimiento', autor:'Tablero Rojo', resumen:'Una partida de ajedrez que incrimina.', texto:'Las piezas estaban pegadas salvo el alfil blanco. El asesino era zurdo: solo pudo mover esa pieza al colocar el cuerpo.' },
    ];

    // --- Render helpers ---
    const $ = (s, root=document) => root.querySelector(s);
    const $$ = (s, root=document) => Array.from(root.querySelectorAll(s));

    function cardAcertijo(a){
      return `<article class="glass rounded-2xl p-4 border border-white/10">
        <div class="text-sm text-indigo-300 font-semibold">Acertijo</div>
        <h3 class="font-bold text-lg">${a.titulo}</h3>
        <div class="text-xs text-gray-400">por ${a.autor}</div>
        <p class="mt-2 text-gray-200">${a.contenido}</p>
        <details class="mt-2">
          <summary class="cursor-pointer text-indigo-300 hover:text-indigo-200">Ver respuesta</summary>
          <p class="mt-2 text-gray-300">${a.respuesta}</p>
        </details>
      </article>`
    }

    function cardHistoria(h){
      const chip = h.genero === 'asesinato' ? 'bg-red-600' : h.genero==='terror' ? 'bg-purple-600' : 'bg-emerald-600';
      return `<article class="glass rounded-2xl p-4 border border-white/10">
        <div class="inline-block text-xs px-2 py-0.5 rounded ${chip}">${h.genero}</div>
        <h3 class="font-bold text-lg mt-1">${h.titulo}</h3>
        <div class="text-xs text-gray-400">por ${h.autor}</div>
        <p class="mt-2 text-gray-200">${h.resumen}</p>
        <details class="mt-2">
          <summary class="cursor-pointer text-indigo-300 hover:text-indigo-200">Leer historia</summary>
          <p class="mt-2 text-gray-300">${h.texto}</p>
        </details>
      </article>`
    }

    function render(){
      const q = $('#q').value.trim().toLowerCase();
      const filtro = $('#filtro').value;

      const aFil = acertijos.filter(a => {
        const t = (a.titulo + a.contenido + a.autor).toLowerCase();
        return (!q || t.includes(q)) && (filtro==='todos' || filtro==='acertijo');
      });
      const hFil = historias.filter(h => {
        const t = (h.titulo + h.resumen + h.texto + h.autor + h.genero).toLowerCase();
        return (!q || t.includes(q)) && (filtro==='todos' || filtro==='historia');
      });

      $('#lista-acertijos').innerHTML = aFil.map(cardAcertijo).join('');
      $('#lista-historias').innerHTML = hFil.map(cardHistoria).join('');

      // stats
      $('#statAcertijos').textContent = acertijos.length;
      $('#statHistorias').textContent = historias.length;
      $('#statItems').textContent = (acertijos.length + historias.length) + (leerUGC().length);

      // anuncios
      try { (adsbygoogle = window.adsbygoogle || []).push({}); } catch (e) {}
    }

    // --- UGC en localStorage ---
    const KEY = 'ugc_items_v1';
    function leerUGC(){ try { return JSON.parse(localStorage.getItem(KEY)) || []; } catch(e){ return []; } }
    function guardarUGC(items){ localStorage.setItem(KEY, JSON.stringify(items)); }

    function agregarUGC(item){
      const items = leerUGC();
      items.unshift({ id: Date.now()+'' , ...item});
      guardarUGC(items);
      pintarFeed();
      render();
    }

    function pintarFeed(){
      const feed = $('#feed');
      const items = leerUGC();
      feed.innerHTML = items.slice(0,20).map(x => `
        <div class="glass rounded-xl p-3 border border-white/10">
          <div class="text-xs text-gray-400">${x.tipo.toUpperCase()} • por ${x.autor} • ${new Date(x.ts).toLocaleString()}</div>
          <div class="font-semibold">${x.titulo}</div>
          <p class="text-sm text-gray-200">${x.contenido}</p>
        </div>
      `).join('');
    }

    // --- Eventos ---
    window.addEventListener('DOMContentLoaded', () => {
      // Año footer
      $('#year').textContent = new Date().getFullYear();

      // Inicializar feed
      if(!localStorage.getItem(KEY)) guardarUGC([]);
      pintarFeed();

      // Buscar
      $('#btnBuscar').addEventListener('click', render);
      $('#q').addEventListener('input', render);
      $('#filtro').addEventListener('change', render);

      // Formulario UGC
      $('#formUGC').addEventListener('submit', (e) => {
        e.preventDefault();
        const autor = $('#autor').value.trim();
        const tipo = $('#tipo').value;
        const titulo = $('#titulo').value.trim();
        const contenido = $('#contenido').value.trim();
        if(!autor || !titulo || !contenido) return alert('Completa todos los campos');
        agregarUGC({ ts: Date.now(), autor, tipo, titulo, contenido });
        e.target.reset();
        alert('¡Gracias! Tu aporte se guardó en este navegador.');
      });

      $('#btnLimpiar').addEventListener('click', () => {
        $('#formUGC').reset();
      });

      render();
    });
  </script>
</body>
</html>
