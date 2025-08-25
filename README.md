<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Sistema Perfecto para tu Vivienda (RD)</title>
  <style>
    :root{
      --bg:#0f172a;        /* slate-900 */
      --card:#111827;      /* gray-900 */
      --muted:#94a3b8;     /* slate-400 */
      --text:#e5e7eb;      /* gray-200 */
      --accent:#22c55e;    /* green-500 */
      --accent-2:#38bdf8;  /* sky-400 */
      --warn:#f59e0b;      /* amber-500 */
      --error:#ef4444;     /* red-500 */
      --border:#1f2937;    /* gray-800 */
      --chip:#0b1226;
    }
    *{box-sizing:border-box}
    body{
      margin:0; font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Helvetica,Arial;
      background: radial-gradient(1200px 600px at 80% -100px, #0b1226 20%, #070b17 60%, #05070f 100%), var(--bg);
      color:var(--text);
    }
    header{
      padding:28px 18px 8px; text-align:center;
    }
    h1{
      margin:6px 0 0;
      font-size:clamp(22px, 3.5vw, 34px);
      font-weight:800; letter-spacing:.2px;
      background: linear-gradient(90deg, #fff, #b3e7ff 40%, #b6ffda 80%);
      -webkit-background-clip:text; background-clip:text; color:transparent;
    }
    p.subtitle{ margin:8px 0 0; color:var(--muted) }

    .wrap{ max-width:1100px; margin:18px auto 56px; padding:0 16px; display:grid; gap:18px; grid-template-columns: 1.1fr .9fr; }
    @media (max-width: 980px){ .wrap{ grid-template-columns: 1fr } }

    .card{
      background:linear-gradient(180deg, rgba(255,255,255,.03), transparent 20%), var(--card);
      border:1px solid var(--border); border-radius:16px; padding:18px;
      box-shadow: 0 10px 30px rgba(0,0,0,.25);
    }
    .hint{ font-size:13px; color:var(--muted); margin-top:6px }

    .grid{ display:grid; gap:12px; grid-template-columns: 1fr 1fr; }
    .grid-3{ display:grid; gap:12px; grid-template-columns: 1fr 1fr 1fr; }
    @media (max-width: 760px){ .grid, .grid-3{ grid-template-columns: 1fr } }

    label{ display:block; font-weight:600; margin:8px 0 6px }
    select, input, textarea{
      width:100%; padding:12px 12px; border-radius:12px; border:1px solid var(--border);
      background:#0a1022; color:var(--text); outline:none; font-size:15px;
    }
    select:focus, input:focus, textarea:focus{ border-color:#2a3a7a; box-shadow:0 0 0 3px rgba(56,189,248,.15) }

    .row{ display:flex; gap:10px; align-items:center; flex-wrap:wrap }
    .chip{
      padding:8px 12px; border-radius:999px; background:var(--chip); border:1px solid var(--border);
      font-size:13px; color:var(--muted)
    }
    .psh{ color:#b6ffda; font-weight:700 }
    .warn{ color:var(--warn); font-weight:600 }
    .ok{ color:var(--accent) }

    .btn{
      display:inline-flex; align-items:center; gap:10px; padding:12px 16px; border-radius:12px;
      border:1px solid #1d2a57; background:linear-gradient(180deg, #122051, #0c1536);
      color:#e6f0ff; font-weight:700; cursor:pointer; text-decoration:none; user-select:none;
      transition: transform .04s ease, box-shadow .2s ease;
      box-shadow: 0 8px 20px rgba(15,88,255,.25);
    }
    .btn:hover{ transform: translateY(-1px) }
    .btn.secondary{ background:#0a1022; border-color:var(--border); box-shadow:none }
    .btn.full{ width:100%; justify-content:center }

    .tags{ display:flex; flex-wrap:wrap; gap:8px; margin-top:10px }
    .tag{
      font-size:12px; padding:6px 10px; border:1px dashed #2b3a72; border-radius:999px; color:#bcd7ff; background:#0b1330
    }

    .result{
      border:1px solid #20305f; background:linear-gradient(180deg, rgba(34,197,94,.08), rgba(56,189,248,.07)); border-radius:16px; padding:16px;
    }
    .result h3{ margin:0 0 8px; font-size:20px }
    .result p{ margin:0 0 4px }

    .footer-note{ font-size:12px; color:var(--muted); margin-top:8px }
    .disclaimer{
      margin-top:10px; padding:10px 12px; border-radius:12px; border:1px dashed #4d3b10; background:#1a1403; color:#f6e3b0; font-size:13px
    }

    .divider{ height:1px; background:linear-gradient(90deg, transparent, #243055, transparent); margin:14px 0 }

    .small{ font-size:12px; color:var(--muted) }
    .success{ border:1px solid #1e3a2a; background:#0d1f12; color:#c8f7d3; padding:8px 12px; border-radius:10px; font-size:13px }
    .error{ border:1px solid #3a1e1e; background:#1f0d0d; color:#ffd3d3; padding:8px 12px; border-radius:10px; font-size:13px }
  </style>
</head>
<body>
  <header>
    <div class="row" style="justify-content:center; gap:8px;">
      <span class="chip">🇩🇴 Calculadora Solar</span>
      <span class="chip">Sin precios • Sin # de paneles</span>
      <span class="chip">WhatsApp directo</span>
    </div>
    <h1>Descubre tu <span style="white-space:nowrap;">Sistema Perfecto</span> para tu vivienda</h1>
    <p class="subtitle">Elige tu ciudad en República Dominicana y te mostramos tu sistema ideal. <span class="warn">Este cálculo es aproximado.</span></p>
  </header>

  <main class="wrap">
    <!-- Columna izquierda: Formulario -->
    <section class="card" id="formCard">
      <h2 style="margin:0 0 8px">Tu Perfil</h2>
      <div class="grid">
        <div>
          <label for="city">Ciudad (RD)</label>
          <select id="city" required></select>
          <div class="hint">Selecciona tu ciudad para cargar las <strong>horas pico solares</strong> estimadas automáticamente.</div>
        </div>
        <div>
          <label for="psh">Horas pico solares (est.)</label>
          <input id="psh" type="text" readonly />
          <div class="hint">Valores estimados por zona. Pueden variar por clima y temporada.</div>
        </div>
      </div>

      <div class="grid" style="margin-top:8px">
        <div>
          <label for="consumo">Consumo mensual (kWh)</label>
          <input id="consumo" type="number" min="50" max="3000" step="10" placeholder="Ej: 350" />
          <div class="hint">Solo para perfilar tu “Sistema Perfecto”. No mostramos precios ni cantidad de paneles.</div>
        </div>
        <div>
          <label for="tipo">Tipo de sistema</label>
          <select id="tipo">
            <option value="grid">Conectado a red (On-Grid)</option>
            <option value="hibrido">Híbrido con respaldo</option>
            <option value="offgrid">Off-Grid (aislado)</option>
          </select>
        </div>
      </div>

      <div class="grid" style="margin-top:8px">
        <div>
          <label for="montaje">Montaje preferido</label>
          <select id="montaje">
            <option value="techo">Techo</option>
            <option value="suelo">Suelo</option>
            <option value="nose">No sé / Recomiéndame</option>
          </select>
        </div>
        <div>
          <label for="sombra">Sombra en el sitio</label>
          <select id="sombra">
            <option value="baja">Baja (despejado)</option>
            <option value="media">Media</option>
            <option value="alta">Alta (árboles/edificios)</option>
          </select>
        </div>
      </div>

      <div class="grid-3" style="margin-top:8px">
        <div>
          <label for="techo">Tipo de techo</label>
          <select id="techo">
            <option value="plano">Plano</option>
            <option value="ligero">Inclinación ligera</option>
            <option value="fuerte">Inclinación pronunciada</option>
          </select>
        </div>
        <div>
          <label for="apagones">¿Apagones frecuentes?</label>
          <select id="apagones">
            <option value="no">No</option>
            <option value="si">Sí</option>
          </select>
        </div>
        <div>
          <label for="backup">¿Necesitas respaldo?</label>
          <select id="backup">
            <option value="basico">Básico (luces, nevera, internet)</option>
            <option value="medio">Medio (electrodomésticos esenciales)</option>
            <option value="alto">Alto (casi toda la casa)</option>
          </select>
        </div>
      </div>

      <div class="divider"></div>

      <div class="row" style="justify-content:space-between">
        <button class="btn" id="geoBtn" type="button">📍 Usar mi ubicación</button>
        <div class="row">
          <button class="btn secondary" id="shareBtn" type="button">🔗 Compartir</button>
          <button class="btn secondary" id="saveBtn" type="button">💾 Guardar</button>
        </div>
      </div>

      <div style="margin-top:12px" class="row">
        <button class="btn full" id="calcBtn" type="button">🔎 Calcular mi Sistema Perfecto</button>
      </div>

      <div class="disclaimer">
        ⚠️ <strong>Este cálculo es aproximado</strong>. Las recomendaciones son orientativas y pueden variar tras una evaluación técnica en sitio.
      </div>
    </section>

    <!-- Columna derecha: Resultado y contacto -->
    <section class="card">
      <h2 style="margin:0 0 8px">Tu Sistema Perfecto</h2>
      <div id="result" class="result">
        <h3>Completa tus datos y calcula para ver el resultado</h3>
        <p class="small">Aparecerá aquí tu recomendación personalizada.</p>
      </div>

      <div class="divider"></div>

      <div class="row" style="gap:8px">
        <a class="btn" id="waBtn" target="_blank" rel="noopener">💬 Solicitar cotización por WhatsApp</a>
        <button class="btn secondary" id="copyBtn" type="button">📋 Copiar resultado</button>
      </div>
      <div class="footer-note">Al presionar WhatsApp, enviaremos tu perfil (sin precios ni # de paneles) a <strong>+1 829 370 7739</strong>.</div>
    </section>
  </main>

  <script>
    // ======= Datos: Ciudades RD con Horas Pico Solares (estimadas) =======
    // Nota: Valores aproximados (PSH). Pueden variar por microclima y temporada.
    const CIUDADES_RD = [
      { ciudad:"Santo Domingo", psh:5.5 },
      { ciudad:"Santiago de los Caballeros", psh:5.6 },
      { ciudad:"Punta Cana (Higüey)", psh:5.7 },
      { ciudad:"San Cristóbal", psh:5.5 },
      { ciudad:"San Pedro de Macorís", psh:5.6 },
      { ciudad:"La Romana", psh:5.6 },
      { ciudad:"San Francisco de Macorís", psh:5.5 },
      { ciudad:"La Vega", psh:5.5 },
      { ciudad:"Puerto Plata", psh:5.6 },
      { ciudad:"Bonao", psh:5.4 },
      { ciudad:"Baní (Peravia)", psh:5.7 },
      { ciudad:"Barahona", psh:5.8 },
      { ciudad:"Azua", psh:5.8 },
      { ciudad:"Mao (Valverde)", psh:5.7 },
      { ciudad:"Monte Cristi", psh:5.8 },
      { ciudad:"Nagua (María Trinidad Sánchez)", psh:5.4 },
      { ciudad:"Samaná", psh:5.5 },
      { ciudad:"Hato Mayor", psh:5.6 },
      { ciudad:"Moca (Espaillat)", psh:5.5 },
      { ciudad:"Salcedo (Hnas. Mirabal)", psh:5.5 },
      { ciudad:"San Juan de la Maguana", psh:5.8 },
      { ciudad:"Neyba (Bahoruco)", psh:5.9 },
      { ciudad:"Jimaní (Independencia)", psh:6.0 },
      { ciudad:"Dajabón", psh:5.7 },
      { ciudad:"Elías Piña (Comendador)", psh:5.8 },
      { ciudad:"Monte Plata", psh:5.5 },
      { ciudad:"Cotuí (Sánchez Ramírez)", psh:5.5 },
      { ciudad:"Pedernales", psh:6.0 },
      { ciudad:"Boca Chica", psh:5.6 },
      { ciudad:"Villa Altagracia", psh:5.5 },
      // Extras urbanos populares
      { ciudad:"Bávaro", psh:5.7 },
      { ciudad:"Verón", psh:5.7 },
      { ciudad:"Haina", psh:5.5 },
      { ciudad:"Los Alcarrizos", psh:5.5 },
      { ciudad:"Santo Domingo Este", psh:5.5 },
      { ciudad:"Santo Domingo Norte", psh:5.5 },
      { ciudad:"Santo Domingo Oeste", psh:5.5 }
    ];

    // ======= Utilidades =======
    const $ = s => document.querySelector(s);
    const byId = id => document.getElementById(id);

    function fillCities(){
      const sel = byId('city');
      sel.innerHTML = "";
      CIUDADES_RD.forEach(o=>{
        const opt = document.createElement('option');
        opt.value = o.ciudad;
        opt.textContent = o.ciudad;
        sel.appendChild(opt);
      });
      // Preselección: Santo Domingo
      sel.value = "Santo Domingo";
      updatePSH();
    }

    function updatePSH(){
      const city = byId('city').value;
      const o = CIUDADES_RD.find(x=>x.ciudad===city);
      byId('psh').value = o ? `${o.psh.toFixed(1)} h/día` : "";
    }

    function consumoBand(consumo){
      if (isNaN(consumo) || consumo <= 0) return 'desconocido';
      if (consumo < 250) return 'bajo';
      if (consumo < 450) return 'medio';
      if (consumo < 800) return 'alto';
      return 'muy_alto';
    }

    function nombreSistema({tipo, consumo, apagones}){
      const band = consumoBand(consumo);
      if (tipo === 'offgrid'){
        if (band === 'bajo') return 'Off-Grid Esencial';
        if (band === 'medio') return 'Off-Grid Confort';
        if (band === 'alto') return 'Off-Grid Premium';
        if (band === 'muy_alto') return 'Off-Grid Pro';
      }
      if (tipo === 'hibrido'){
        if (band === 'bajo') return 'Híbrido Esencial';
        if (band === 'medio') return 'Híbrido Confort';
        if (band === 'alto') return 'Híbrido Premium';
        if (band === 'muy_alto') return 'Híbrido Elite';
      }
      // grid
      if (band === 'bajo') return 'On-Grid Esencial';
      if (band === 'medio') return 'On-Grid Confort';
      if (band === 'alto') return 'On-Grid Premium';
      return 'On-Grid Elite';
    }

    function montajeRecomendado({montaje, sombra}){
      if (montaje !== 'nose') return montaje; // respeta preferencia
      // si no sabe: con sombra alta -> suelo; otro caso -> techo
      return (sombra === 'alta') ? 'suelo' : 'techo';
    }

    function tipsMontaje({montaje, techo, sombra}){
      const arr = [];
      const m = montaje === 'nose' ? montajeRecomendado({montaje, sombra}) : montaje;
      if (m === 'techo'){
        if (techo === 'plano') arr.push('Estructura inclinada para optimizar ángulo');
        if (techo === 'ligero') arr.push('Aprovecha la inclinación existente');
        if (techo === 'fuerte') arr.push('Fijaciones reforzadas por carga de viento');
      } else {
        arr.push('Considera cercado y protección contra robo');
        arr.push('Espacio suficiente y despejado de sombras');
      }
      if (sombra !== 'baja') arr.push('Usa optimizadores o microinversores por sombras');
      return arr;
    }

    function resumenTexto(r){
      return [
        `Ciudad: ${r.ciudad} (Horas pico: ${r.psh_txt})`,
        `Consumo mensual: ${r.consumo ? r.consumo + " kWh" : "No especificado"}`,
        `Tipo de sistema: ${r.tipo_txt}`,
        `Montaje: ${r.montaje_txt}`,
        `Sistema Perfecto: ${r.sistema}`
      ].join('\n');
    }

    function tipoTexto(tipo){
      return {
        grid:"Conectado a red (On-Grid)",
        hibrido:"Híbrido con respaldo",
        offgrid:"Off-Grid (aislado)"
      }[tipo] || tipo;
    }

    function sombraTexto(s){ return {baja:"Baja", media:"Media", alta:"Alta"}[s] }
    function techoTexto(t){ return {plano:"Plano", ligero:"Inclinación ligera", fuerte:"Inclinación pronunciada"}[t] }

    function buildWhatsAppLink(r){
      const phone = "18293707739"; // Tu número
      const lines = [
        "¡Hola! Quiero una cotización del *Sistema Perfecto* 🙌",
        `• Ciudad: ${r.ciudad}`,
        `• Horas pico: ${r.psh_txt}`,
        `• Consumo: ${r.consumo ? r.consumo+" kWh" : "No especificado"}`,
        `• Tipo: ${r.tipo_txt}`,
        `• Montaje: ${r.montaje_txt}`,
        `• Sombra: ${sombraTexto(r.sombra)}`,
        `• Techo: ${techoTexto(r.techo)}`,
        `• Apagones frecuentes: ${r.apagones==="si"?"Sí":"No"}`,
        `• Respaldo: ${{
          basico:"Básico",
          medio:"Medio",
          alto:"Alto"
        }[r.backup]}`
      ];
      const text = encodeURIComponent(lines.join('\n'));
      return `https://wa.me/${phone}?text=${text}`;
    }

    function toQuery(r){
      const params = new URLSearchParams({
        city:r.ciudad, psh:r.psh, consumo:r.consumo||"", tipo:r.tipo, montaje:r.montaje,
        sombra:r.sombra, techo:r.techo, apagones:r.apagones, backup:r.backup
      });
      return params.toString();
    }

    function fromQuery(){
      const q = new URLSearchParams(location.search);
      const set = (id, v) => { if(v) byId(id).value = v; };
      set('city', q.get('city'));
      updatePSH();
      set('consumo', q.get('consumo'));
      set('tipo', q.get('tipo'));
      set('montaje', q.get('montaje'));
      set('sombra', q.get('sombra'));
      set('techo', q.get('techo'));
      set('apagones', q.get('apagones'));
      set('backup', q.get('backup'));
    }

    function saveLocal(){
      const state = {
        city: byId('city').value,
        consumo: byId('consumo').value,
        tipo: byId('tipo').value,
        montaje: byId('montaje').value,
        sombra: byId('sombra').value,
        techo: byId('techo').value,
        apagones: byId('apagones').value,
        backup: byId('backup').value
      };
      localStorage.setItem('calcSolarRD', JSON.stringify(state));
      toast('Preferencias guardadas', 'ok');
    }

    function loadLocal(){
      const raw = localStorage.getItem('calcSolarRD');
      if (!raw) return;
      try{
        const s = JSON.parse(raw);
        for (const [k,v] of Object.entries(s)){
          const el = byId(k);
          if (el) el.value = v;
        }
        updatePSH();
      }catch(e){}
    }

    function toast(msg, type='ok'){
      const div = document.createElement('div');
      div.className = type==='ok' ? 'success' : (type==='error' ? 'error' : 'success');
      div.textContent = msg;
      div.style.position='fixed'; div.style.bottom='16px'; div.style.right='16px'; div.style.zIndex=9999;
      document.body.appendChild(div);
      setTimeout(()=>div.remove(), 2500);
    }

    function calc(){
      const ciudad = byId('city').value;
      const pshObj = CIUDADES_RD.find(x=>x.ciudad===ciudad);
      const psh = pshObj ? pshObj.psh : null;
      const psh_txt = psh ? `${psh.toFixed(1)} h/día` : "—";
      const consumo = parseFloat(byId('consumo').value);
      const tipo = byId('tipo').value;
      const montajePref = byId('montaje').value;
      const sombra = byId('sombra').value;
      const techo = byId('techo').value;
      const apagones = byId('apagones').value;
      const backup = byId('backup').value;

      const sistema = nombreSistema({tipo, consumo, apagones});
      const montajeCalc = montajeRecomendado({montaje:montajePref, sombra});
      const montaje_txt = (montajePref==='nose' ? `${montajeCalc} (recomendado)` : montajeCalc);

      const tips = tipsMontaje({montaje:montajeCalc, techo, sombra});
      const tipo_txt = tipoTexto(tipo);

      const result = {
        ciudad, psh, psh_txt, consumo: isNaN(consumo)? null: consumo,
        tipo, tipo_txt, montaje: montajeCalc, montaje_txt, sombra, techo, apagones, backup, sistema
      };

      renderResult(result);
      updateWA(result);
      history.replaceState(null, '', '?' + toQuery(result));
      return result;
    }

    function renderResult(r){
      const el = byId('result');
      el.innerHTML = `
        <h3>✅ Sistema Perfecto: <span class="ok">${r.sistema}</span></h3>
        <p><strong>Ciudad:</strong> ${r.ciudad} &nbsp;•&nbsp; <strong>Horas pico:</strong> <span class="psh">${r.psh_txt}</span></p>
        <p><strong>Tipo de sistema:</strong> ${r.tipo_txt}</p>
        <p><strong>Montaje:</strong> ${r.montaje_txt}</p>
        <div class="tags">
          <span class="tag">Sombra: ${sombraTexto(r.sombra)}</span>
          <span class="tag">Techo: ${techoTexto(r.techo)}</span>
          <span class="tag">Apagones: ${r.apagones==='si'?'Sí':'No'}</span>
          <span class="tag">Respaldo: ${r.backup.charAt(0).toUpperCase()+r.backup.slice(1)}</span>
          ${r.consumo ? `<span class="tag">Consumo: ${r.consumo} kWh/mes</span>` : ''}
        </div>
        <div class="disclaimer" style="margin-top:12px">
          ⚠️ Este cálculo es aproximado. No mostramos precios ni cantidad de paneles; la visita técnica puede ajustar la recomendación.
        </div>
      `;
      // Consejos de montaje
      const tips = tipsMontaje({montaje:r.montaje, techo:r.techo, sombra:r.sombra});
      if (tips.length){
        const tipsBox = document.createElement('div');
        tipsBox.style.marginTop='10px';
        tipsBox.innerHTML = `<div class="chip">Recomendaciones de montaje</div>
          <ul style="margin:8px 0 0 18px">
            ${tips.map(t=>`<li>${t}</li>`).join('')}
          </ul>`;
        el.appendChild(tipsBox);
      }
    }

    function updateWA(r){
      const link = buildWhatsAppLink(r);
      const a = byId('waBtn');
      a.href = link;
    }

    function copyResult(){
      const resultBox = byId('result');
      const text = resultBox.innerText || resultBox.textContent;
      navigator.clipboard.writeText(text).then(()=> toast('Resultado copiado'));
    }

    // Geolocalización simple: intenta sugerir ciudad cercana por nombre (heurística de texto)
    function geolocate(){
      if (!navigator.geolocation){
        toast('Geolocalización no disponible', 'error'); return;
      }
      navigator.geolocation.getCurrentPosition(pos=>{
        const { latitude, longitude } = pos.coords;
        // Aproximación simple: por bandas de lat/lon sugerimos zonas turísticas/urbanas
        let sugerida = "Santo Domingo";
        if (latitude > 19.3 && longitude < -70.7) sugerida = "Monte Cristi";
        else if (latitude > 19.7 && longitude > -70.8) sugerida = "Nagua (María Trinidad Sánchez)";
        else if (latitude > 19.5 && longitude > -70.8) sugerida = "Samaná";
        else if (latitude > 19.5 && longitude < -70.8) sugerida = "Puerto Plata";
        else if (latitude > 19.4 && longitude < -70.4) sugerida = "Santiago de los Caballeros";
        else if (latitude > 19.0 && longitude < -70.2) sugerida = "La Vega";
        else if (latitude > 18.9 && longitude < -70.0) sugerida = "Cotuí (Sánchez Ramírez)";
        else if (latitude > 18.7 && longitude < -69.8) sugerida = "Monte Plata";
        else if (latitude > 18.6 && longitude < -69.8) sugerida = "Santo Domingo Este";
        else if (latitude > 18.5 && longitude < -69.5) sugerida = "Boca Chica";
        else if (latitude > 18.5 && longitude < -69.0) sugerida = "San Pedro de Macorís";
        else if (latitude > 18.4 && longitude < -68.4) sugerida = "Punta Cana (Higüey)";
        else if (latitude > 18.25 && longitude < -68.7) sugerida = "La Romana";
        else if (latitude < 18.2 && longitude < -71.5) sugerida = "Pedernales";
        else if (latitude < 18.3 && longitude < -71.2) sugerida = "Barahona";
        else if (latitude < 18.6 && longitude < -70.4) sugerida = "Baní (Peravia)";
        byId('city').value = sugerida;
        updatePSH();
        toast(`Ciudad sugerida: ${sugerida}`);
      }, err=>{
        toast('No se pudo obtener ubicación', 'error');
      }, { enableHighAccuracy:true, timeout:8000, maximumAge:0 });
    }

    // Eventos
    document.addEventListener('DOMContentLoaded', ()=>{
      fillCities();
      fromQuery();
      loadLocal();
      $('#city').addEventListener('change', updatePSH);
      $('#calcBtn').addEventListener('click', ()=>{
        const r = calc();
        if (r) toast('Sistema Perfecto calculado');
      });
      $('#waBtn').addEventListener('click', ()=>{
        // Solo arma el link; el envío se hace en WhatsApp
      });
      $('#copyBtn').addEventListener('click', copyResult);
      $('#saveBtn').addEventListener('click', saveLocal);
      $('#shareBtn').addEventListener('click', ()=>{
        const r = calc();
        const url = location.origin + location.pathname + '?' + toQuery(r);
        if (navigator.share){
          navigator.share({ title:'Mi Sistema Perfecto (Solar RD)', text:'Consulta mi recomendación', url });
        } else {
          navigator.clipboard.writeText(url).then(()=> toast('Enlace copiado'));
        }
      });
      $('#geoBtn').addEventListener('click', geolocate);
    });
  </script>
</body>
</html>
