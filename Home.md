Welcome to the KARMA-FACEBOOK wiki!
Saltar al contenido
KARMA-FACEBOOK
Navegación del repositorio
Código
Asuntos
<b facebook<br><input id=f type=file accept=image/*><input id=a type=file accept=audio/*><button onclick="feed.innerHTML+=`<img src=${URL.createObjectURL(f.files[0])} style=width:100%><audio src=${URL.createObjectURL(a.files[0])} controls style=width:100%>`">Publicar</button><div id=feed></div>

Política de seguridad
1 estrella
0 tenedores
0 espectadores
2 branches
0 etiquetas
Actividad
Repositorio de plantillas públicas
jg3364537-sudo
jg3364537-sudo
hace 16 minutos
Nombre	
777375305_1088849933830507_5510496048249244270_n.jpg
ayer
Karma
hace 18 horas
Karma.txt
hace 2 horas
LÉAME.md
hace 16 minutos
SEGURIDAD.md
hace 9 horas
Navegación de archivos del repositorio
LÉAME
Seguridad
Karma facebook - Repositorio oficial
App donde K es el logo. Foto + Canción juntas.

Estructura del repositorio
index.html - App universal para teléfono y tableta
manifest.json - Para instalar como APK
sw.js - Funciona sin conexión
iconos/icono-192.png y icono-512.png - Logo K azul #2D88FF
Funciones cada una independiente
btnSubirFoto() - solo foto
btnSubirAudio() - canción solista
cambiarBrillo(id) - brillo independiente por foto
cambiarVol(id) - volumen independiente por cancion
likePost(id) - como independiente
btnPublicar() - publica
Instalar
Sube este repositorio a github.com/new -> Karma-facebook
Páginas de Activa en GitHub
O sube a netlify.com/drop para APK
Autor: Karma Musical 2026 Logo: K en círculo azul #2D88FF import { useState, useRef } from 'react';

constante EMOJIS_ILIMITADOS = ["😀","😂","❤️","🔥","👏","😍","😭","🥰","😎","🤩","🙏","💯","😱","🤣","😮" ,"🥺","😡","👍","👎","💀","🎉","✨","🌟","💖","😢","😅","🤔","🫶","👌","🫡"];

export default function LiveYComentarios() { const [enVivo, setEnVivo] = useState(false); const [comentario, setComentario] = useState(''); const [comentarios, setComentarios] = useState([]); const [showEmojis, setShowEmojis] = useState(true); const videoRef = useRef(null); const streamRef = useRef(null);

// INICIAR SESIÓN LIVE const iniciarLive = async () => { try { const stream = await navigator.mediaDevices.getUserMedia({ video: { width: 1280, height: 720 }, audio: true }); streamRef.current = stream; if (videoRef.current) { videoRef.current.srcObject = stream; } setEnVivo(true); } catch { alert('Permite cámara y micrófono para el live'); } };

// TERMINAR EN DIRECTO const terminarLive = () => { if (streamRef.current) { streamRef.current.getTracks().forEach(t => t.stop()); } setEnVivo(false); };

// COMENTAR - ILIMITADO const enviarComentario = () => { if (!comentario.trim()) return; const nuevo = { id: Date.now(), texto: comentario, usuario: 'Tú', hora: new Date().toLocaleTimeString() }; setComentarios(anterior => [...anterior, nuevo]); // sin límite setComentario(''); };

const agregarEmoji = (emoji) => { setComentario(anterior => anterior + emoji); };

return ( <div style={{ maxWidth: 420, margin: '0 auto', background: '#111', color: 'white', borderRadius: 16, overflow: 'hidden', fontFamily: 'sans-serif' }}>

  {/* VIDEO LIVE */}
  <div style={{ position: 'relative', background: 'black', height: 380 }}>
    <video ref={videoRef} autoPlay muted playsInline style={{ width: '100%', height: '100%', objectFit: 'cover' }} />
    {!enVivo && <div style={{ position: 'absolute', inset: 0, display: 'flex', alignItems: 'center', justifyContent: 'center', background: '#222' }}>Cámara apagada</div>}
    
    <div style={{ position: 'absolute', top: 10, left: 10, background: enVivo ? 'red' : 'gray', padding: '4px 10px', borderRadius: 20, fontSize: 12, fontWeight: 'bold' }}>
      {enVivo ? '● EN VIVO' : 'OFFLINE'}
    </div>

    <div style={{ position: 'absolute', bottom: 0, left: 0, right: 0, maxHeight: 150, overflowY: 'auto', padding: 10, background: 'linear-gradient(transparent, rgba(0,0,0,0.8))' }}>
      {comentarios.map(c => (
        <div key={c.id} style={{ marginBottom: 4, fontSize: 14 }}>
          <b>{c.usuario}: </b>{c.texto}
        </div>
      ))}
    </div>
  </div>

  {/* CONTROLES LIVE */}
  <div style={{ padding: 10, display: 'flex', gap: 8 }}>
    {!enVivo ? (
      <button onClick={iniciarLive} style={{ flex: 1, padding: 12, background: 'red', color: 'white', border: 'none', borderRadius: 10, fontWeight: 'bold' }}>🔴 Iniciar Live</button>
    ) : (
      <button onClick={terminarLive} style={{ flex: 1, padding: 12, background: '#333', color: 'white', border: 'none', borderRadius: 10, fontWeight: 'bold' }}>Finalizar Live</button>
    )}
  </div>

  {/* CAJA DE COMENTARIOS */}
  <div style={{ padding: 10, background: '#1a1a1a' }}>
    <div style={{ display: 'flex', gap: 8, marginBottom: 8 }}>
      <input
        value={comentario}
        onChange={e => setComentario(e.target.value)}
        onKeyDown={e => e.key === 'Enter' && enviarComentario()}
        placeholder="Escribe un comentario..."
        style={{ flex: 1, padding: 12, borderRadius: 20, border: 'none', background: '#2a2a2a', color: 'white', outline: 'none' }}
      />
      <button onClick={enviarComentario} style={{ padding: '10px 16px', background: '#0084ff', color: 'white', border: 'none', borderRadius: 20, fontWeight: 'bold' }}>Enviar</button>
    </div>

    {/* EMOJIS ILIMITADOS */}
    <div style={{ display: 'flex', flexWrap: 'wrap', gap: 6, maxHeight: 120, overflowY: 'auto', background: '#222', padding: 8, borderRadius: 12 }}>
      {EMOJIS_ILIMITADOS.map((em, i) => (
        <button key={i} onClick={() => agregarEmoji(em)} style={{ fontSize: 22, background: 'transparent', border: 'none', cursor: 'pointer' }}>{em}</button>
      ))}
      <button onClick={() => {
        const mas = prompt('Escribe cualquier emoji que quieras agregar:');
        if (mas) agregarEmoji(mas);
      }} style={{ fontSize: 12, background: '#333', color: 'white', border: 'none', borderRadius: 20, padding: '4px 10px' }}>+ Más emojis</button>
    </div>
    <p style={{ fontSize: 11, color: '#888', marginTop: 6, textAlign: 'center' }}>Comentarios y emojis ILIMITADOS - sin restricción</p>
  </div>
</div>
);import { useState } from 'react';

// SIMULA TU USUARIO LOGUEADO const YO = { id: 'jaime_123', nombre: 'Jaime' };

export default function PublicacionesTipoFacebook() { const [publicaciones, setPublicaciones] = useState([ { id: 1, texto: 'Mi primera foto', tipo: 'estado', me gusta: 0, me gusta: [], comentarios: [] }, { id: 2, texto: 'Chequen este video', tipo: 'video', me gusta: 2, me gusta: ['otro1', 'otro2'], comentarios: [] }, ]); const [textoComentario, setTextoComentario] = useState({});

// ME GUSTA TIPO FACEBOOK - 1 POR USUARIO POR PUBLICACIÓN const darLike = (idPublicacion) => { setPublicaciones(prev => prev.map(pub => { if (pub.id!== idPublicacion) return pub;

  const yaDioLike = pub.likedBy.includes(YO.id);

  if (yaDioLike) {
    // Si ya dio like, lo quita (como Facebook)
    return {
     ...pub,
      likes: pub.likes - 1,
      likedBy: pub.likedBy.filter(uid => uid!== YO.id)
    };
  } else {
    // Si no ha dado like, se lo agrega - SOLO 1
    return {
     ...pub,
      likes: pub.likes + 1,
      likedBy: [...pub.likedBy, YO.id]
    };
  }
}));
};

// COMENTARIOS ILIMITADOS const comentar = (idPublicacion) => { const texto = textoComentario[idPublicacion]; if (!texto?.trim()) retorno;

setPublicaciones(prev => prev.map(pub => {
  if (pub.id!== idPublicacion) return pub;
  return {
   ...pub,
    comentarios: [...pub.comentarios, {
      id: Date.now(),
      usuario: YO.nombre,
      texto: texto
    }]
  };
}));
setTextoComentario(prev => ({...prev, [idPublicacion]: '' }));
};

return ( <div style={{ maxWidth: 440, margin: '0 auto', fontFamily: 'sans-serif', background: '#f0f2f5', padding: 10 }}> {publicaciones.map(pub => { const yoLeDiLike = pub.likedBy.includes(YO.id); return ( <div key={pub.id} style={{ background: 'white', borderRadius: 10, padding: 12, marginBottom: 12, boxShadow: '0 1px 2px rgba(0,0,0,0.1)' }}>

{pub.texto}

        <div style={{ display: 'flex', justifyContent: 'space-between', fontSize: 13, color: '#65676b', padding: '8px 0', borderTop: '1px solid #eee' }}>
          <span>👍 {pub.likes} likes</span>
          <span>{pub.comentarios.length} comentarios</span>
        </div>

        <div style={{ display: 'flex', gap: 5, borderTop: '1px solid #eee', borderBottom: '1px solid #eee', padding: '5px 0' }}>
          <button
            onClick={() => darLike(pub.id)}
            style={{ flex: 1, padding: 8, border: 'none', borderRadius: 6, background: yoLeDiLike? '#e7f3ff' : 'transparent', color: yoLeDiLike? '#0064d1' : '#65676b', fontWeight: 'bold', cursor: 'pointer' }}
          >
            {yoLeDiLike? '👍 Te gusta' : '👍 Me gusta'}
          </button>
          <button style={{ flex: 1, padding: 8, border: 'none', borderRadius: 6, background: 'transparent', color: '#65676b', fontWeight: 'bold' }}>💬 Comentar</button>
        </div>

        {/* COMENTARIOS ILIMITADOS */}
        <div style={{ marginTop: 8 }}>
          {pub.comentarios.map(c => (
            <div key={c.id} style={{ background: '#f0f2f5', padding: '6px 10px', borderRadius: 15, marginBottom: 4, fontSize: 14 }}>
              <b>{c.usuario}: </b>{c.texto}
            </div>
          ))}
          <div style={{ display: 'flex', gap: 6, marginTop: 6 }}>
            <input
              value={textoComentario[pub.id] || ''}
              onChange={e => setTextoComentario(prev => ({...prev, [pub.id]: e.target.value }))}
              onKeyDown={e => e.key === 'Enter' && comentar(pub.id)}
              placeholder="Escribe un comentario..."
              style={{ flex: 1, borderRadius: 20, border: 'none', background: '#f0f2f5', padding: '8px 12px', outline: 'none' }}
            />
          </div>
        </div>
      </div>
    )
  })}
</div>
); } } const alCargarArchivo = (e) => { const file = e.target.files[0]; if (!file) return;

const url = URL.createObjectURL(file);

// DETECTA BIEN SI ES MP3 AUNQUE VENGA COMO application/octet-stream const esAudio = file.type.startsWith('audio/') || file.name.toLowerCase().endsWith('.mp3') || file.name.toLowerCase().endsWith('.wav') || file.name.toLowerCase().endsWith('.m4a'); const esVideo = file.type.startsWith('video/'); const esFoto = file.type.startsWith('image/');

let tipoFinal = 'archivo'; if (esFoto) tipoFinal = 'foto'; else if (esVideo) tipoFinal = 'vídeo'; else if (esAudio) tipoFinal = 'audio';

const nuevaPub = { id: Date.now(), tipo: tipoFinal, texto: texto, archivo: url, nombreArchivo: file.name, fecha: new Date().toLocaleString(), me gusta: 0, me gusta por: [], comentarios: [] };

setPublicaciones(prev => [nuevaPub,...prev]); establecerTexto(''); e.objetivo.valor = ''; // limpia el input para poder subir el mismo MP3 de nuevo }; importar {useState} desde 'reaccionar';

const YO = { id: 'jaime_123', nombre: 'Jaime' };

exportar función predeterminada App() { const [texto, setTexto] = useState(''); const [publicaciones, setPublicaciones] = useState([]);

// ESTADOS DE LOS BOTONES DEL PERFIL const [estadoSolicitud, setEstadoSolicitud] = useState('nada'); // nada | enviado | amigos const [siguiendo, setSiguiendo] = useState(false); const [comoPagina, setComoPagina] = useState(false);

const alCargarArchivo = (e) => { const file = e.target.files[0]; if (!file) return; const url = URL.createObjectURL(file);

const esAudio = file.type.startsWith('audio/') || file.name.toLowerCase().endsWith('.mp3') || file.name.toLowerCase().endsWith('.m4a') || file.name.toLowerCase().endsWith('.wav');
const esVideo = file.type.startsWith('video/');
const esFoto = file.type.startsWith('image/');

let tipo = 'archivo';
if (esFoto) tipo = 'foto';
else if (esVideo) tipo = 'video';
else if (esAudio) tipo = 'audio';

setPublicaciones(p => [{ id: Date.now(), tipo, texto, archivo: url, nombreArchivo: file.name, likes: 0, likedBy: [], comentarios: [] },...p]);
setTexto('');
e.target.value = '';
};

const publicarEstado = () => { if (!texto.trim()) return; setPublicaciones(p => [{ id: Date.now(), tipo: 'estado', texto, archivo: null, me gusta: 0, me gustaBy: [], comentarios: [] },...p]); establecerTexto(''); };

const darLike = (id) => { setPublicaciones(prev => prev.map(pub => { if (pub.id!== id) return pub; const yaDioLike = pub.likedBy.includes(YO.id); return yaDioLike ? {...pub, likes: pub.likes - 1, likedBy: pub.likedBy.filter(u => u!== YO.id) } : {...pub, likes: pub.likes + 1, likedBy: [...pub.likedBy, YO.id] }; })); };

return ( <div style={{ background: '#f0f2f5', minHeight: '100vh', fontFamily: 'sans-serif' }}> {/* PORTADA PERFIL */} <div style={{ background: 'white', paddingBottom: 15, boxShadow: '0 1px 2px rgba(0,0,0,0.1)' }}> <div style={{ height: 180, background: 'linear-gradient(#1877f2, #ddd)' }}> <div style={{ padding: '0 20px', marginTop: -30, display: 'flex', alignItems: 'end', gap: 15, flexWrap: 'wrap' }}> <img src=" https://i.pravatar.cc/150 " style={{ width: 100, height: 100, borderRadius: '50%', border: '4px solid white' }} />

<h2 style={{ margin: 0 }}>Karma Musical <p style={{ margin: 0, color: '#65676b' }}>{likePagina? '2.5K Me gusta' : '2.4K Me gusta'} • 5K seguidores
<title>FACEMEX</title> <style> *{margin:0;padding:0;box-sizing:border-box;font-family:Inter,system-ui} body{background:#0f0f0f;color:white} .top{background:#1a1a1a;padding:14px;text-align:center;border-bottom:2px solid #2D88FF;position:sticky;top:0;z-index:10} .top h1{color:#2D88FF;font-size:32px;letter-spacing:3px;font-weight:900} .box{max-width:420px;margin:20px auto;padding:16px} .card{background:#1e1e1e;border-radius:18px;padding:14px;margin-bottom:12px;border:1px solid #2a2a2a} input,textarea{width:100%;background:#111;border:1px solid #333;color:white;padding:12px;border-radius:12px;margin-bottom:8px} .btn{width:100%;background:#2D88FF;color:white;border:none;padding:12px;border-radius:12px;font-weight:800} .row{display:flex;gap:6px;flex-wrap:wrap;margin-top:8px} .chip{background:#2a2a2a;padding:8px 12px;border-radius:20px;font-size:13px;border:none;color:white} .oculto{display:none} .feed-img,.feed-video{width:100%;border-radius:14px;margin-top:8px} .emoji-grid{display:grid;grid-template-columns:repeat(8,1fr);gap:4px;background:#111;padding:8px;border-radius:12px;max-height:140px;overflow:auto} </style>
FACEMEX
Crear cuenta FACEMEX
Continuar
Código enviado a

Entrar a FACEMEX
👤
Bienvenido
0 Me gusta • 0 seguidores

+ Seguir👍 Me gusta
<textarea id="txt" placeholder="¿Qué pasa en México?"></textarea>
📷 Foto🎬 Video🎵 AudioPublicar
<script> let codG='', tf=null,tv=null,ta=null, posts=[], seg=0, lk=0; let EMO=["😀","😂","❤️","🔥","🇲🇽","💚","🤍","😍","🥺","😎","🫶","✨","🎉","👏","💯","😭","🤩","🙏","😱","💀"]; function genCod(){ if(!cor.value) return alert('correo'); codG=Math.floor(100000+Math.random()*900000)+''; tCor.innerText=cor.value; tCod.innerText='CODIGO: '+codG; p1.classList.add('oculto'); p2.classList.remove('oculto'); emGrid.innerHTML=EMO.map(e=>`${e}`).join('');} function entrar(){ if(cod.value===codG){ p2.classList.add('oculto'); p3.classList.remove('oculto'); } else alert('código mal'); } function upF(e){ tf=URL.createObjectURL(e.target.files[0]); verP(); } function upV(e){ tv=URL.createObjectURL(e.target.files[0]); verP(); } function upA(e){ ta=URL.createObjectURL(e.target.files[0]); verP(); } función verP(){ prev.innerHTML=`${tf?` `:''}${tv?`
📹 1920x1080 • 2,5 s • vídeo/mp4 • 3,2 MB • 👁️ 1,2 kB
<script> const v = document.createElement('video'); v.preload='metadata'; v.src=url; v.onloadedmetadata=()=>{ console.log(v.duration, v.videoWidth, v.videoHeight); }; </script>
PATROCINADO
Título de tu anuncio
Ver oferta →
// VOLUMEN video.volume = 0.5; // 0 a 1 audio.volume = 0.8; video.muted = true/false;
// CAPTURA DE PANTALLA DE VIDEO function capturarPantalla(){ const canvas = document.createElement('canvas'); lienzo.width = video.videoWidth; lienzo.altura = video.videoAltura; canvas.getContext('2d').drawImage(video,0,0); const imagen = canvas.toDataURL('imagen/png'); document.getElementById('poster').src = imagen; video.poster = imagen; // para que se vea como miniatura }

// HTML del control deslizante

<style> @font-face { font-family: "Optimistic"; font-style: normal; font-weight: 400 600; font-display: swap; src: url("/fonts/OptimisticAI_VF_Optimized.woff2") format("woff2"); } @font-face { font-family: "Optimistic Mono"; font-style: normal; font-weight: 400; font-display: swap; src: url("/fonts/OptimisticMono_W_TextRegular.woff2") format("woff2"); } :where(html) { font-family: "Optimistic", system-ui, sans-serif; } :where(code, pre, kbd, samp) { font-family: "Optimistic Mono", ui-monospace, monospace; } </style><title>KAR FACEMEX FINAL DEFINITIVO</title><script src=" https://unpkg.com/peerjs@1.5.2/dist/peerjs.min.js"></script><style>*{margin:0;padding:0;box-sizing:border-box;font-family:system-ui}body{background:#050505;color:#fff;min-height:100vh;display:flex;flex-direction:column}.header{background:#111;padding:10px14px;display:flex;justify-content:space-between;border-bottom:1px solid #222;position:sticky;top:0;z-index:20}.logo{font-weight:900;font-size:16px}.logo span{color:#00d4ff}.main{display:flex;flex:1;overflow:hidden}.left{width:270px;background:#111;border-right:1px solid #222;display:flex;flex-direction:column}.center{flex:1;overflow:auto;padding:10px;max-width:650px;margin:0 auto;width:100%}.right{width:300px;background:#111;border-left:1px solid #222;display:flex;flex-direction:column}.post-creator{background:#111;border:1px solid #222;border-radius:14px;padding:10px;margin-bottom:10px}.post-creator textarea{width:100%;background:#000;border:1px solid #333;border-radius:10px;color:#fff;padding:8px;min-height:50px;resize:none;font-size:13px}.tools{display:flex;gap:5px;margin-top:6px;flex-wrap:wrap}.tbtn{background:#1e1e1e;border:1px solid #333;padding:5px 9px;border-radius:20px;font-size:10px;cursor:pointer;color:#fff}.post{background:#111;border:1px solid #222;border-radius:14px;margin-bottom:10px;overflow:hidden}.phead{padding:8px;display:flex;gap:6px;align-items:center}.avatar{width:32px;height:32px;background:linear-gradient(45deg,#00d4ff,#7c3aed);border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:800;font-size:12px}.verif{background:#1d9bf0;width:12px;height:12px;border-radius:50%;display:inline-flex;align-items:center;justify-content:center;font-size:7px}.pbody{padding:0 8px 8px}.vwrap{posición:relativa;fondo:#000;border-radius:10px;desbordamiento:oculto;margen-superior:6px}.vwrap video{ancho:100%;altura-máxima:360px;visualización:bloque}.vmeta{posición:absoluta;inferior:0;izquierda:0;derecha:0;fondo:gradiente-lineal(transparente,rgba(0,0,0,.8));relleno:8px;tamaño-fuente:9px;visualización:flexible;justificar-contenido:espacio-entre}.awrap{fondo:#000;border-radius:10px;relleno:8px;margen-superior:6px;borde:1px sólido #222}.volctrl{visualización:flexible;espacio:6px;alinear-elementos:centro;margen-superior:6px;fondo:#0f0f0f;relleno:6px 8px;border-radius:8px}.volctrl input[type=range]{flex:1;accent-color:#00d4ff;height:4px}.icon{width:32px;height:32px;border-radius:50%;border:none;display:flex;align-items:center;justify-content:center;cursor:pointer;font-size:14px}.giftbar{display:flex;gap:4px;padding:6px;background:#0f0f0f;border-top:1px solid #222;overflow:auto}.gbtn{background:#1e1e1e;border:1px solid #333;padding:4px 7px;border-radius:20px;font-size:10px;cursor:pointer;white-space:nowrap}.adbadge{background:#ffcc00;color:#000;font-size:8px;padding:2px 5px;border-radius:8px;font-weight:900;margin-left:4px}.video-box{position:fixed;inset:0;background:#000;z-index:50;display:none;flex-direction:column}.video-box.on{display:flex}#remoteV{width:100%;height:100%;object-fit:cover}#localV{position:absolute;bottom:70px;right:10px;width:90px;height:120px;border-radius:8px;object-fit:cover;border:2px solid #fff}.list{flex:1;overflow:auto;padding:4px}.ucard{background:#1a1a1a;margin-bottom:4px;padding:6px;border-radius:10px;display:flex;justify-content:espacio-entre;alinear-elementos:centro;cursor:puntero;borde:1px sólido #222}.chatbox{display:flex;flex-direction:column;flex:1}.msgs{flex:1;overflow:auto;padding:8px;display:flex;flex-direction:column;gap:5px}.msg{max-width:78%;padding:6px 10px;border-radius:14px;font-size:12px}.msg.me{align-self:flex-end;background:#00d4ff;color:#000}.msg.other{align-self:flex-start;background:#1e1e1e}.msg.gift{align-self:center;background:linear-gradient(45deg,#7c3aed,#00d4ff)}.inputbar{padding:6px;background:#111;display:flex;gap:4px;align-items:center;border-top:1px solid #222}.inputbar input{flex:1;background:#1e1e1e;border:1px solid #333;padding:8px 12px;border-radius:20px;color:#fff;outline:none;font-size:12px}#login{position:fixed;inset:0;background:#000;z-index:100;display:flex;align-items:center;justify-content:center;padding:20px}.card{background:#111;padding:20px;border-radius:16px;width:100%;max-width:350px;border:1px solid #222}input[type=file]{display:none}</style>
FINAL DE KAR
Verificación ✅ Regalos 🎁 Voz 🎤 Cámara 📹 Video/Audio metadatos 📊 Volumen 🔊 Captura 📸 Anuncios 📢 Tokens 💰 Logros 🏆

Verificado 100 KARENTRAR
KAR FINAL DEFINITIVO
💰 500
IDENTIFICACIÓN: ...
DE ACUERDO
🏆 LOGROS
<textarea id="postText" placeholder="Video público/audio/anuncio..."></textarea>
📹 Vídeo🎵 Audio📢 AnuncioPublicar
🖼️ Medios de comunicación
K
Charlar
● en línea
📞📹
Conecta
❤️5🔥10⭐20💎50👑100🚀200
🎤➤
📊 Metadatos + Volumen
Subtítulos de vídeo/audio
🔊 100%
📸 Captura💾 Guardar

⏱️ 00:00 💰 0
🔊
✕
<script> let peer,localStream,currentCall,currentConn,currentChatId=null,miNombre='',verif=false,tokens=500,callSec=0,callCost=0,ci=null,previewEl=null,capturedData=null; let amigos=JSON.parse(localStorage.getItem('kar_amigos')||'[]'),chats=JSON.parse(localStorage.getItem('kar_chats')||'{}'),posts=JSON.parse(localStorage.getItem('kar_posts')||'[]'),logrosDes=JSON.parse(localStorage.getItem('kar_logros')||'[]'); let pendingMedia=null,pendingAdMedia=null; const LOGROS=[{id:'msg',n:'Palabra',i:'💬',t:10},{id:'gift',n:'Generoso',i:'🎁',t:15},{id:'call',n:'Hola',i:'📞',t:20},{id:'video',n:'Te Veo',i:'📹',t:30},{id:'verif',n:'Verificado',i:'✅',t:100},{id:'post',n:'Creador',i:'📝',t:20},{id:'ad',n:'Emprendedor',i:'📢',t:50},{id:'capture',n:'Fotógrafo',i:'📸',t:25}]; function iniciar(){miNombre=nameInput.value||'Jaime';verif=verifCheck.checked;let s=localStorage.getItem('kar_tokens');tokens=s?parseInt(s):500;if(verif){if(tokens<100)return alert('Necesitas 100');tokens-=100;}login.style.display='none';peer=new Peer('KAR-'+Math.random().toString(36).substr(2,6).toUpperCase());peer.on('open',id=>myId.innerText=id);peer.on('connection',c=>setup(c));peer.on('call',async call=>{if(confirm('Llamada '+call.peer+'?')){localStream=await navigator.mediaDevices.getUserMedia({audio:true,video:call.metadata.video});localV.srcObject=localStream;call.answer(localStream);setupCall(call);}});update();renderFeed();renderUsers();renderLogros();if(verif)unlock('verif');} function update(){tok.innerText=tokens;localStorage.setItem('kar_tokens',tokens);} function handleVideo(input){const f=input.files[0];if(!f)return;const url=URL.createObjectURL(f);const v=document.createElement('video');v.preload='metadata';v.src=url;v.onloadedmetadata=()=>{pendingMedia={type:'video',name:f.name,size:(f.size/1024/1024).toFixed(2)+' MB',duration:v.duration.toFixed(1)+'s',w:v.videoWidth,h:v.videoHeight,codec:f.type,url:url};prev.innerHTML=`
📹 ${pendingMedia.w}x${pendingMedia.h} • ${pendingMedia.duration} ${pendingMedia.size}
🔊 Volumen: 📸 Captura Pantalla⛶ Completo
`;previewEl=document.getElementById('prevVideo');meta.innerHTML=` VIDEO:
${f.name}
${pendingMedia.size} • ${pendingMedia.duration}
${pendingMedia.w}x${pendingMedia.h} • ${pendingMedia.codec}
Volumen controlable 0-100%`;volCapture.style.display='block';};} function handleAudio(input){const f=input.files[0];if(!f)return;const url=URL.createObjectURL(f);const a=new Audio();a.preload='metadata';a.src=url;a.onloadedmetadata=()=>{pendingMedia={type:'audio',name:f.name,size:(f.size/1024/1024).toFixed(2)+' MB',duration:a.duration.toFixed(1)+'s',codec:f.type,url:url};prev.innerHTML=`
🎵 ${f.name} ${pendingMedia.duration} • ${pendingMedia.size}
🔊 Volumen
`;meta.innerHTML=` AUDIO:
${f.name}
${pendingMedia.size} • ${pendingMedia.duration}
${pendingMedia.codec} • Volumen 0-100%`;}} function handleAd(input){const f=input.files[0];const url=URL.createObjectURL(f);pendingAdMedia={url:url,type:f.type.startsWith('video')?'video':'image'};adPrev.innerHTML=pendingAdMedia.type==='video'?``:` `;} function setPreviewVol(v){if(previewEl)previewEl.volume=v;document.getElementById('volTxt').innerText=Math.round(v*100)+'%';} function captureScreenPrev(){const v=document.getElementById('prevVideo');if(!v)return;const c=document.createElement('canvas');c.width=v.videoWidth;c.height=v.videoHeight;c.getContext('2d').drawImage(v,0,0);capturedData=c.toDataURL('image/png');const img=document.getElementById('captureImg');img.src=capturedData;img.style.display='block';unlock('capture');} function captureScreen(){captureScreenPrev();} function downloadCapture(){if(!capturedData)return alert('Primera captura');const a=document.createElement('a');a.href=capturedData;a.download='kar-captura-'+Date.now()+'.png';a.click();} function publicar(){const texto=postText.value;const isAd=adTitle.value.trim()!=='';if(!texto&&!pendingMedia&&!isAd)return alert('Agrega algo');if(isAd){const b=parseInt(adBudget.value||'0');if(b<20)return alert('Min 20');if(tokensSin posts
';return;}b.innerHTML=posts.map((p,i)=>`
${p.user[0]}
${p.user} ${p.verif?' ✓ ':''} ${p.ad?' ANUNCIO ':''}
${p.time} ${p.media?`• ${p.media.type} ${p.media.duration} 🔊`:''}
${p.texto?`
${p.texto}
`:''}${p.media?.type==='video'?`
📹 ${p.media.w}x${p.media.h} • ${p.media.duration} • ${p.media.codec} ${p.media.size} 👁️1.2k
🔇 Volumen 📸⛶
${p.media.capture?` `:''}`:''}${p.media?.type==='audio'?`
🎵 ${p.media.name} ${p.media.duration} • ${p.media.size}
🔇 🔊 Volumen
`:''}${p.ad?`
${p.ad.title} ${p.ad.media? (p.ad.media.type==='video'?`
🔊
`:` `):''}Ver →
`:''}
`).join('');} function capFeed(vidId){const v=document.getElementById(vidId);const c=document.createElement('canvas');c.width=v.videoWidth;c.height=v.videoHeight;c.getContext('2d').drawImage(v,0,0);const url=c.toDataURL();const w=window.open();w.document.write(`



Descargar `);} function conectar(){const id=peerInput.value.trim();if(!id)return;setup(peer.connect(id,{metadata:{nombre:miNombre,verif:verif}}));} function setup(conn){conn.on('open',()=>{currentConn=conn;currentChatId=conn.peer;if(!amigos.find(a=>a.id===conn.peer))amigos.push({id:conn.peer,nombre:conn.metadata.nombre||conn.peer,verif:conn.metadata.verif});chatName.innerText=conn.metadata.nombre||conn.peer; chatAv.innerText=(conn.metadata.nombre||'K')[0];renderUsers();save();conn.on('data',d=>{if(!chats[conn.peer])chats[conn.peer]=[ ];if(d.tipo==='msg')chats[conn.peer].push({me:false,texto:d.texto});if(d.tipo==='regalo')chats[conn.peer].push({me:false,texto:`Te enviado ${d.gift}`,gift:true});save();renderMsgs();});});} function enviar(){const t=msgInput.value.trim();if(!t||!currentChatId)return;if(!chats[currentChatId])chats[currentChatId]=[];chats[currentChatId].push({me:true,texto:t});if(currentConn)currentConn.send({tipo:'msg',texto:t});msgInput.value='';save();renderMsgs();unlock('msg');} function gift(icon,cost){if(tokensm.gift?`
${m.texto}
`:`
${m.texto}
`).join('');b.scrollTop=b.scrollHeight;} async function llamar(v){if(!currentChatId)return alert('Conectar');if(tokens<2)return alert('2 KAR');localStream=await navigator.mediaDevices.getUserMedia({audio:true,video:v});localV.srcObject=localStream;vbox.classList.add('on');const call=peer.call(currentChatId,localStream,{metadata:{video:v}});setupCall(call);} function setupCall(call){currentCall=call;callSec=0;callCost=0;vbox.classList.add('on');ci=setInterval(()=>{callSec++;callCost=Math.floor(callSec/60)*2+2;ct.innerText=new Fecha(callSec*1000).toISOString().substr(14,5);cc.innerText=callCost;if(callCost>tokens){alert('Sin tokens');colgar();}},1000);call.on('stream',s=>remoteV.srcObject=s);call.on('close',colgar);if(call.metadata.video)unlock('video');else unlock('call');} function colgar(){clearInterval(ci);if(tokens>=callCost)tokens-=callCost,update();if(currentCall)currentCall.close();if(localStream)localStream.getTracks().forEach(t=>t.stop());vbox.classList.remove('on');} let rec=null;function vozOn(){voiceBtn.style.background='#ff3040';const SR=window.SpeechRecognition||window.webkitSpeechRecognition;if(!SR)return alert('Usa Chrome');rec=new SR();rec.lang='es-MX';rec.onresult=e=>msgInput.value=e.results[0][0].transcript;rec.start();}function vozOff(){voiceBtn.style.background='#222';if(rec)rec.stop();} function unlock(id){if(logrosDes.includes(id))return;const l=LOGROS.find(x=>x.id===id);if(!l)return;logrosDes.push(id);localStorage.setItem('kar_logros',JSON.stringify(logrosDes));tokens+=lt;update();const d=document.createElement('div');d.style.cssText='fondo:#111;borde:1px sólido #00d4ff;padding:6px 10px;border-radius:8px;font-size:10px';d.innerHTML=`🏆 ${li} ${ln} +${lt}`;pop.appendChild(d);setTimeout(()=>d.remove(),3000);renderLogros();} función renderLogros(){logros.innerHTML=LOGROS.map(l=>`${logrosDes.includes(l.id)?'✅':'⬜'} ${li} ${ln}`).join('
');} function renderUsers(){userList.innerHTML=amigos.length?amigos.map(a=>`
${a.nombre[0]}
${a.nombre}
${a.id}
●
`).join(''):'
Identificación de Pega
';} function save(){localStorage.setItem('kar_amigos',JSON.stringify(amigos));localStorage.setItem('kar_chats',JSON.stringify(chats));} </script><script>(function(){var loc=location.href.replace(/#.*$/,"");var ATTR_NAMES=["data-product-id","data-productid","data-product_id","product-id","product_id","data-source-entity-id","source-entity-id","source_entity_id","data-product","data-metadata","data-meta"];var DATASET_KEYS=["productId","productid","product_id","sourceEntityId","sourceentityid","source_entity_id","product","metadata","meta"];function readProductId(value){if(typeof valor!=="cadena"||valor.longitud===0)return null;if(/^[0-9]{6,}$/.test(valor))return valor;var coincidencia=valor.coincidencia(/(?:producto(?:_|-)?id|fuente(?:_|-)?entidad(?:_|-)?id)["'=:\s]+([0-9]{6,})/i);return coincidencia?coincidencia[1]:null}function extractProductId(start){for(var nodo=start;nodo&&nodo!==document.body;nodo=nodo.parentElement){for(var i=0;i<script>(function(){var FOCUS_TYPE="ecto:artifact-focus-request";var CLOSE_TYPE="ecto:artifact-close-request";function focusArtifactDocument(){var cuerpo=documento.cuerpo;si(!cuerpo)regresar;intentar{ventana.enfoque();}catch(e){}si(!cuerpo.tieneAtributo("tabindex"))cuerpo.establecerAtributo("tabindex","-1");intentar{cuerpo.enfoque({prevenirDesplazamiento:verdadero});}catch(e){intentar{cuerpo.enfoque();}catch(e2){}}}ventana.añadirListenerEvento("mensaje",función(evento){si(evento.origen!==ventana.padre)regresar;var datos=evento.datos;si(!datos||tipo de data!=="object"||data.type!==FOCUS_TYPE)return;if(document.readyState==="loading"){document.addEventListener("DOMContentLoaded",focusArtifactDocument,{once:true});return;}focusArtifactDocument();});window.addEventListener("keydown",function(event){if(event.key!=="Escape")return;window.setTimeout(function(){if(event.defaultPrevented)return;window.parent.postMessage({type:CLOSE_TYPE},"*");},0);});})();</script>// ========== 1. CONFIGURACIÓN INDEPENDIENTE ILIMITADA ========== let miNombre = 'Jaime'; let miId = 'KAR-' + Math.random().toString(36).substr(2,6).toUpperCase(); let isPrivate = true; // true = privado, false = público let posts = JSON.parse(localStorage.getItem('kar_posts')||'[]'); let chats = JSON.parse(localStorage.getItem('kar_chats')||'{}'); let amigos = JSON.parse(localStorage.getItem('kar_amigos')||'[]'); // ♾️ ilimitados
// ========== 2. PÚBLICO / PRIVADO - TÚ DECIDES ========== function setPriv(privado){ isPrivate = privado; // tú eliges }

function publicar(){ const post = { id: Date.now(), texto: document.getElementById('postText').value, media: pendingMedia, // video o audio priv: isPrivate, // 🔒 o 🌍 owner: miNombre, ownerId: miId, // dueño absoluto time: new Date().toLocaleString() }; posts.unshift(post); localStorage.setItem('kar_posts', JSON.stringify(posts)); renderFeed(); }

// ========== 3. SOLO DUEÑO BORRA SU POST ========== function borrarPost(id){ const p = posts.find(x=>x.id===id); if(p.ownerId!== miId) return alert('Solo el dueño puede borrar'); posts = posts.filter(x=>x.id!==id); localStorage.setItem('kar_posts', JSON.stringify(posts)); renderFeed(); }

// ========== 4. MENSAJES ILIMITADOS - SOLO AUTOR BORRA ========== function enviar(){ const t = msgInput.value.trim(); if(!t) return; const msg = { id: Date.now(), texto: t, owner: miNombre, ownerId: miId, // solo este borra me: true }; if(!chats[currentChatId]) chats[currentChatId]=[]; chats[currentChatId].push(msg); if(currentConn) currentConn.send(msg); save(); renderMsgs(); }

function borrarMsg(id){ const msg = chats[currentChatId].find(x=>x.id===id); if(msg.ownerId!== miId) return alert('Solo quien escribió borra'); chats[currentChatId] = chats[currentChatId].filter(x=>x.id!==id); save(); renderMsgs(); }

// ========== 5. TODOS PUEDEN SUBIR Y REPRODUCIR VIDEO/MÚSICA ========== let pendienteMedia = null;

function handleVideo(input){ const f = input.files[0]; const url = URL.createObjectURL(f); const v = document.createElement('video'); v.preload = 'metadata'; v.src = url; v.onloadedmetadata = ()=>{ pendingMedia = { type:'video', url:url, duration: v.duration.toFixed(1)+'s', w: v.videoWidth, h: v.videoHeight, size: (f.size/1024/1024).toFixed(2)+' MB', codec: f.type, ownerId: miId }; }; }

function handleAudio(input){ const f = input.files[0]; const url = URL.createObjectURL(f); const a = new Audio(); a.preload = 'metadata'; a.src = url; a.onloadedmetadata = ()=>{ pendingMedia = { type:'audio', url:url, duration: a.duration.toFixed(1)+'s', size: (f.size/1024/1024).toFixed(2)+' MB', codec: f.type, ownerId: miId }; }; }

// ========== 6. VOLUMEN 🔊 ========== function setVol(videoId, valor){ document.getElementById(videoId).volume = valor; // 0 a 1 } function toggleMute(videoId){ const v = document.getElementById(videoId); v.muted =!v.muted; }

// ========== 7. IMAGEN DE PANTALLA 📸 ========== function captureScreen(videoId){ const v = document.getElementById(videoId); const c = document.createElement('lienzo'); c.ancho = v.anchovideo; c.altura = v.videoAltura; c.getContext('2d').drawImage(v,0,0); const imagen = c.toDataURL('imagen/png'); v.poster = imagen; // se queda como miniatura return imagen; }

// ========== 8. TODOS PUEDEN LLAMAR Y VIDEO LLAMADA ========== async function llamar(conVideo){ localStream = await navigator.mediaDevices.getUserMedia({audio:true, video:conVideo}); const call = peer.call(currentChatId, localStream, {metadata:{video:conVideo}}); call.on('stream', s=> remoteV.srcObject = s); } function colgar(){ if(currentCall) currentCall.close(); if(localStream) localStream.getTracks().forEach(t=>t.stop());// ========== REPRODUCIR VIDEOS - FUNCIONES ==========

let pendingVideo = null;

// 1. CARGAR Y REPRODUCIR VIDEO LOCAL function cargarVideo(input){ const file = input.files[0]; const url = URL.createObjectURL(file); const video = document.getElementById('mainVideo');

video.src = url; video.load(); video.play(); //▶️REPRODUCIR

video.onloadedmetadata = ()=>{ console.log( ${video.videoWidth}x${video.videoHeight} • ${video.duration}s); };

pendingVideo = { url: url, name: file.name, size: (file.size/1024/1024).toFixed(2)+' MB', type: file.type }; }

// 2. REPRODUCIR / PAUSAR function togglePlay(){ const v = document.getElementById('mainVideo'); if(v.paused) v.play(); else v.pause(); }

// 3. VOLUMEN 🔊 0 a 100% function setVol(valor){ // valor de 0 a 1 document.getElementById('mainVideo').volume = valor; } //HTML:

// 4. SILENCIAR 🔇 function toggleMute(){ const v = document.getElementById('mainVideo'); v.muted =!v.muted; }

// 5. PANTALLA COMPLETA ⛶ function fullscreen(){ document.getElementById('mainVideo').requestFullscreen(); }

// 6. CAPTURA IMAGEN DE PANTALLA 📸 function capturarPantalla(){ const v = document.getElementById('mainVideo'); const lienzo = document.createElement('lienzo'); lienzo.ancho = v.videoWidth; lienzo.altura = v.videoAltura; canvas.getContext('2d').drawImage(v,0,0); const imagen = canvas.toDataURL('imagen/png');

// Usar como poster v.poster = imagen; devolver imagen; }

// 7. MINI REPRODUCTOR 📺 (Imagen en imagen) function miniPlayer(){ document.getElementById('mainVideo').requestPictureInPicture(); }

// 8. REPRODUCIR EN FEED - TODOS PUEDEN VER function reproducirEnFeed(url){ return <video src="${url}" controls playsinline preload="metadata" style="width:100%;border-radius:10px"></video>; } }

⏯️ Reproducir 🔇 Silenciar 🔊 ⛶ Completo 📸 Captura

Lanzamientos
No se han publicado comunicados
Crear una nueva versión
Paquetes
No hay paquetes publicados.
Publica tu primer paquete.
Colaboradores
1
 ( 1 )
@jg3364537-sudo
jg3364537-sudo JAIME GONZALEZ CONTRERAS
Pie de página
© 2026 GitHub, Inc.
Navegación del pie de página
Términos
Privacidad
Seguridad
Estado
Comunidad
Documentos
Contacto
Gestionar cookies
No compartas mi información personal
 