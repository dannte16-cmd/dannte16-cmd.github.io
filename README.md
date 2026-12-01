

<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CASTEK ARQUITECTOS S.A. de C.V.</title>
<style>
  /* =========================================
     1. VARIABLES DE DISEÑO — EDITA AQUÍ LOS COLORES
     ========================================= */
  :root{
    --cantera: #D8C7A1;       /* tono piedra cantera */
    --cantera-oscura: #B8A47C;
    --negro-acero: #1A1A1A;
    --gris-industrial: #2E2E2E;
    --talavera-azul: #1E5C8C;
    --oxido: #A84A32;
    --blanco-hueso: #F5F1E8;
    --azul-rey: #4169E1;
    --azul-claro: #617a94;
    --azul-obscuro: #080075;
    --azul-otro: #698A8f;
    --azul-presen: #9bacba;
    --azul-blanco: #c5d0d5;
  

    
    --fuente-titulo: 'Playfair Display', Georgia, serif;
    --fuente-cuerpo: 'Arial', sans-serif;
  }

  * { margin:0; padding:0; box-sizing:border-box; }

  body{
    font-family: var(--fuente-cuerpo);
    background: var(--blanco-hueso);
    color: var(--talavera-azul);
    line-height:1.6;
  }

  h1,h2,h3{ font-family: var(--fuente-titulo); }

  /* =========================================
     2. NAVBAR
     ========================================= */
  header{
    position: fixed;
    top:0; left:0; right:0;
    background: rgba(26,26,26,0.95);
    z-index: 1000;
    padding: 18px 40px;
    display:flex;
    justify-content: space-between;
    align-items:center;
    border-bottom: 3px solid var(--azul-rey);
  }

  .logo{
    color: var(--blanco-hueso);
    font-family: var(--fuente-titulo);
    font-size: 1.6rem;
    letter-spacing: 2px;
  }
  .logo span{ color: var(--azul-rey); }

  nav ul{
    list-style:none;
    display:flex;
    gap: 35px;
  }
  nav a{
    color: var(--blanco-hueso);
    text-decoration:none;
    font-size:0.9rem;
    letter-spacing:1px;
    text-transform:uppercase;
    transition: color .3s;
    position:relative;
  }
  nav a:hover{ color: var(--cantera); }

  /* =========================================
     3. HERO
     ========================================= */
  .hero{
    height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    position:relative;
    background:
      linear-gradient(rgba(26,26,26,0.55), rgba(26,26,26,0.75)),
      url('IMG/FACHADA\ CASA.jpg') center/cover no-repeat;
    color: var(--blanco-hueso);
  }

  .hero-content h1{
    font-size: 4rem;
    margin-bottom: 15px;
    letter-spacing: 2px;
  }
  .hero-content p{
    font-size: 1.3rem;
    letter-spacing: 3px;
    color: var(--azul-presen);
    text-transform: uppercase;
  }
  .btn{
    display:inline-block;
    margin-top: 30px;
    padding: 14px 36px;
    background: var(--azul-claro);
    color: var(--blanco-hueso);
    text-decoration:none;
    letter-spacing:1px;
    text-transform:uppercase;
    font-size:0.85rem;
    transition: background .3s;
    border: 1px solid var(--azul-obscuro);
  }
  .btn:hover{ background:transparent; border-color: var(--blanco-hueso); }

  /* =========================================
     4. SECCIONES GENERALES
     ========================================= */
  section{
    padding: 100px 8%;
  }
  .section-title{
    text-align:center;
    margin-bottom: 60px;
  }
  .section-title h2{
    font-size: 2.6rem;
    position:relative;
    display:inline-block;
  }
  .section-title h2::after{
    content:'';
    display:block;
    width: 80px;
    height: 4px;
    background: var(--azul-rey);
    margin: 15px auto 0;
  }
  .section-title p{
    color: var(--gris-industrial);
    margin-top: 10px;
    letter-spacing:1px;
  }

  /* =========================================
     5. PORTAFOLIO / PROYECTOS
     ========================================= */
  .proyectos{ background: var(--blanco-hueso); }

  .grid-proyectos{
    display:grid;
    grid-template-columns: repeat(auto-fit, minmax(320px,1fr));
    gap: 30px;
  }

  .proyecto-card{
    position:relative;
    overflow:hidden;
    height: 380px;
    border: 2px solid var(--azul-obscuro);
  }
  .proyecto-card img{
    width:100%; height:100%;
    object-fit:cover;
    transition: transform .5s;
    filter: grayscale(20%);
  }
  .proyecto-card:hover img{ transform: scale(1.08); filter:grayscale(0%); }

  .proyecto-info{
    position:absolute;
    bottom:0; left:0; right:0;
    background: rgba(26,26,26,0.88);
    color: var(--blanco-hueso);
    padding: 20px;
    transform: translateY(100%);
    transition: transform .4s;
  }
  .proyecto-card:hover .proyecto-info{ transform: translateY(0); }
  .proyecto-info h3{ font-size:1.2rem; }
  .proyecto-info span{ color: var(--azul-presen); font-size:0.8rem; text-transform:uppercase; }

  /* =========================================
     6. REVISTA — SECCIÓN HEMEROTECA
     ========================================= */
  .revista{
    background: var(--negro-acero);
    color: var(--blanco-hueso);
  }
  .revista .section-title p{ color: var(--azul-blanco); }

  .grid-revista{
    display:grid;
    grid-template-columns: repeat(auto-fit, minmax(260px,1fr));
    gap: 40px;
  }

  .revista-card{
    background: var(--gris-industrial);
    border: 1px solid #444;
    transition: transform .3s;
  }
  .revista-card:hover{ transform: translateY(-10px); }

  .revista-card img{
    width:100%;
    height: 340px;
    object-fit: cover;
    border-bottom: 3px solid var(--oxido);
  }

  .revista-info{ padding: 20px; }
  .revista-info .numero{
    color: var(--oxido);
    font-size:0.8rem;
    letter-spacing:2px;
    text-transform:uppercase;
  }
  .revista-info h3{ margin: 8px 0; font-size:1.3rem; }
  .revista-info p{ color: #ccc; font-size:0.9rem; margin-bottom: 15px; }

  .revista-info a{
    color: var(--cantera);
    text-decoration:none;
    font-size:0.85rem;
    letter-spacing:1px;
    border-bottom: 1px solid var(--cantera);
    padding-bottom:3px;
  }
  .revista-info a:hover{ color: var(--blanco-hueso); border-color: var(--blanco-hueso); }

  /* Caja para embeber Canva (ver instrucciones abajo del código) */
  .canva-embed{
    position: relative;
    width: 100%;
    height: 0;
    padding-top: 141.4286%; /* proporción carta/A4 vertical, ajustable */
    margin-top: 50px;
    box-shadow: 0 2px 8px 0 rgba(0,0,0,0.5);
  }
  .canva-embed iframe{
    position: absolute;
    width:100%; height:100%;
    top:0; left:0; border: none;
  }

  /* =========================================
     7. SOBRE NOSOTROS
     ========================================= */
  .nosotros{
    display:grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items:center;
  }
  .nosotros img{
    width:100%;
    filter: sepia(15%);
    border: 4px solid var(--cantera-oscura);
  }
  .nosotros-texto h2{ font-size:2.4rem; margin-bottom:20px; }
  .nosotros-texto p{ margin-bottom:15px; color:#333; }

  /* =========================================
     8. CONTACTO
     ========================================= */
  .contacto{
    background: var(--azul-blanco);
    text-align:center;
  }
  .contacto form{
    max-width: 600px;
    margin: 0 auto;
    display:flex;
    flex-direction:column;
    gap: 18px;
  }
  .contacto input, .contacto textarea{
    padding: 14px;
    border: none;
    border-bottom: 2px solid var(--negro-acero);
    background: transparent;
    font-size:1rem;
  }
  .contacto button{
    padding: 14px;
    background: var(--negro-acero);
    color: var(--blanco-hueso);
    border:none;
    text-transform:uppercase;
    letter-spacing:1px;
    cursor:pointer;
    transition: background .3s;
  }
  .contacto button:hover{ background: var(--azul-obscuro); }

  /* =========================================
     9. FOOTER
     ========================================= */
  footer{
    background: var(--negro-acero);
    color: #f8f6f6;
    text-align:center;
    padding: 30px;
    font-size:0.85rem;
    border-top: 3px solid var(--azul-rey);
  }
  footer span{ color: var(--talavera-azul); }

    /* =========================================
     10. REDES SOCIALES
     ========================================= */
  .redes{
    display:flex;
    justify-content:center;
    gap: 22px;
    margin-bottom: 20px;
  }
  .redes a{
    color: var(--azul-obscuro);
    font-size: 1.4rem;
    width: 46px;
    height: 46px;
    display:flex;
    align-items:center;
    justify-content:center;
    border: 1px solid var(--talavera-azul);
    transition: background .3s, color .3s, transform .3s;
  }
  .redes a:hover{
    background: var(--azul-obscuro);
    color: var(--blanco-hueso);
    transform: translateY(-3px);
  }
  
    /* =========================================
     11. PROYECTOS INTERACTIVOS
     ========================================= */
  .proyecto-card{
    cursor:pointer;
    text-decoration:none;
    color:inherit;
    display:block;
  }
  .proyecto-card::after{
    content:'Ver proyecto →';
    position:absolute;
    top:18px; right:18px;
    z-index:2;
    background: var(--talavera-azul);
    color: var(--blanco-hueso);
    font-size:0.75rem;
    letter-spacing:1px;
    text-transform:uppercase;
    padding:8px 14px;
    opacity:0;
    transform: translateY(-10px);
    transition: all .3s;
  }
  .proyecto-card:hover::after{ opacity:1; transform:translateY(0); }
  .proyecto-info p{ color:#ccc; font-size:0.85rem; margin-top:4px; }

  /* ----- Vista de detalle ----- */
  .detalle{
    display:none;
    position:fixed;
    inset:0;
    z-index:2000;
    background: var(--blanco-hueso);
    overflow-y:auto;
  }
  .detalle.activo{ display:block; }

  .detalle-barra{
    position:sticky; top:0; z-index:5;
    display:flex;
    justify-content:space-between;
    align-items:center;
    background: var(--negro-acero);
    padding: 16px 8%;
    border-bottom: 3px solid var(--azul-rey);
  }
  .detalle-barra span{
    color: var(--cantera);
    letter-spacing:2px;
    font-family: var(--fuente-titulo);
  }
  .btn-volver{
    color: var(--blanco-hueso);
    text-decoration:none;
    text-transform:uppercase;
    letter-spacing:1px;
    font-size:0.85rem;
    transition: color .3s;
  }
  .btn-volver:hover{ color: var(--azul-rey); }

  .detalle-hero{
    position:relative;
    height: 70vh;
    background-size:cover;
    background-position:center;
  }
  .detalle-hero::after{
    content:'';
    position:absolute; inset:0;
    background: linear-gradient(rgba(26,26,26,0) 30%, rgba(26,26,26,0.9));
  }
  .detalle-hero-texto{
    position:absolute;
    bottom:50px; left:8%; right:8%;
    z-index:2;
    color: var(--blanco-hueso);
  }
  .detalle-hero-texto span{
    color: var(--azul-presen);
    text-transform:uppercase;
    letter-spacing:6px;
    font-size:rem;
  }
  .detalle-hero-texto h1{ font-size:3.4rem; margin:10px 0; }
  .detalle-hero-texto p{ color: var(--azul-presen); letter-spacing:1px; }

  .detalle-cuerpo{
    display:grid;
    grid-template-columns: 2fr 1fr;
    gap:60px;
    padding: 80px 8%;
  }
  .detalle-texto p{ margin-bottom:18px; font-size:1.05rem; color:#333; }

  .ficha{
    background:#2e6eb8;
    border-top:4px solid var(--oxido);
    padding:30px;
    align-self:start;
  }
  .ficha h3{ margin-bottom:15px; font-size:1.4rem; }
  .ficha-fila{
    display:flex;
    justify-content:space-between;
    padding:12px 0;
    border-bottom:1px solid #ddd;
    font-size:0.9rem;
  }
  .ficha-fila strong{
    text-transform:uppercase;
    letter-spacing:1px;
    font-size:0.75rem;
    color: var(--gris-industrial);
  }

  .detalle-bloque{ padding: 0 8% 80px; }
  .detalle-bloque h2{ font-size:2.2rem; margin-bottom:30px; }

  /* Bloque de planos con fondo azul talavera */
  .planos{
    background: var(--talavera-azul);
    color: var(--blanco-hueso);
    padding: 80px 8%;
  }
  .planos h2{ color: var(--blanco-hueso); }

  .grid-fotos{
    display:grid;
    grid-template-columns: repeat(auto-fit, minmax(280px,1fr));
    gap:20px;
  }
  .grid-fotos figure{
    margin:0;
    position:relative;
    overflow:hidden;
    border:2px solid var(--negro-acero);
    background:#fff;
    cursor:zoom-in;
  }
  .planos .grid-fotos figure{ border-color: var(--cantera); }
  .grid-fotos img{
    width:100%;
    height:280px;
    object-fit:cover;
    display:block;
    transition: transform .5s;
  }
  .planos .grid-fotos img{
    object-fit:contain;
    height:260px;
    background:#fff;
  }
  .grid-fotos figure:hover img{ transform:scale(1.05); }
  .grid-fotos figcaption{
    background: var(--negro-acero);
    color: var(--cantera);
    padding:10px 14px;
    font-size:0.85rem;
    letter-spacing:1px;
  }
  .planos .grid-fotos figcaption{
    background: var(--cantera);
    color: var(--negro-acero);
  }

  /* ----- Visor de imágenes (lightbox) ----- */
  .lightbox{
    display:none;
    position:fixed;
    inset:0;
    z-index:3000;
    background: rgba(0,0,0,0.92);
    align-items:center;
    justify-content:center;
    padding:30px;
    cursor:zoom-out;
  }
  .lightbox.activo{ display:flex; }
  .lightbox img{
    max-width:100%;
    max-height:90vh;
    border:3px solid var(--cantera);
    background:#fff;
  }
  .lightbox-cerrar{
    position:absolute;
    top:18px; right:30px;
    background:none;
    border:none;
    color:#fff;
    font-size:3rem;
    line-height:1;
    cursor:pointer;
  }

  @media(max-width:768px){
    .detalle-cuerpo{ grid-template-columns:1fr; gap:40px; }
    .detalle-hero-texto h1{ font-size:2.2rem; }
  }
  /* Responsive */
  @media(max-width:768px){
    nav ul{ display:none; } /* luego se puede añadir menú hamburguesa */
    .hero-content h1{ font-size: 2.6rem; }
    .nosotros{ grid-template-columns: 1fr; }
  }
</style>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"></head>
<body>

<!-- ============ NAVBAR ============ -->
<header>
  <div class="logo">CASTEK <span>ARQUITECTOS</span></div>
  <nav>
    <ul>
      <li><a href="#inicio">Inicio</a></li>
      <li><a href="#proyectos">Proyectos</a></li>
      <li><a href="#revista">Revista</a></li>
      <li><a href="#nosotros">Nosotros</a></li>
      <li><a href="#contacto">Contacto</a></li>
    </ul>
  </nav>
</header>

<!-- ============ HERO ============ -->
<section class="hero" id="inicio">
  <div class="hero-content">
    <h1>CASTEK ARQUITECTOS</h1>
    <p>Tradición poblana · Visión industrial</p>
    <a href="#proyectos" class="btn">Ver Proyectos</a>
  </div>
</section>

<!-- ============ PROYECTOS ============ -->
<section class="proyectos" id="proyectos">
  <div class="section-title">
    <h2>Nuestros Proyectos</h2>
    <p>"Arquitectura que se siente y vive diferente"</p>
  </div>

  <div class="grid-proyectos" id="grid-proyectos"></div>
</section>

<!-- ============ REVISTA ============ -->
<section class="revista" id="revista">
  <div class="section-title">
    <h2>Revista CASTEK</h2>
    <p>Arquitectura, diseño y patrimonio historico</p>
  </div>
<!-- ============ VISTA DE DETALLE DE PROYECTO ============ -->
<div class="detalle" id="detalle">

  <div class="detalle-barra">
    <a href="#proyectos" class="btn-volver">← Volver a proyectos</a>
    <span>CASTEK</span>
  </div>

  <div class="detalle-hero" id="d-hero">
    <div class="detalle-hero-texto">
      <span id="d-categoria"></span>
      <h1 id="d-titulo"></h1>
      <p id="d-ubicacion"></p>
    </div>
  </div>

  <div class="detalle-cuerpo">
    <div class="detalle-texto" id="d-descripcion"></div>
    <aside class="ficha" id="d-ficha"></aside>
  </div>

  <div class="detalle-bloque" id="bloque-galeria">
    <h2>Galería</h2>
    <div class="grid-fotos" id="d-galeria"></div>
  </div>

  <div class="detalle-bloque planos" id="bloque-planos">
    <h2>Planos</h2>
    <div class="grid-fotos" id="d-planos"></div>
  </div>

</div>

<!-- ============ VISOR DE IMÁGENES ============ -->
<div class="lightbox" id="lightbox">
  <button class="lightbox-cerrar" id="lb-cerrar" aria-label="Cerrar">&times;</button>
  <img id="lb-img" src="" alt="">
</div>

<!-- ============ DATOS Y LÓGICA ============ -->
<script>

const PROYECTOS = [
    {
    id: "casa-estudio-lucio-muniain",
    titulo: "Casa Estudio Lucio Muniain",
    categoria: "Residencial",
    ubicacion: "Av. Miguel Alvarado, Ciudad de Cuetzalan",
    portada: "IMG/fachada.jpg",
    descripcion: [
      "Escribe aquí el primer párrafo que describe el proyecto.",
      "Escribe aquí el segundo párrafo: el concepto, los materiales y la relación con el entorno."
    ],
    ficha: {
      "Año": "2023",
      "Superficie": "320 m²",
      "Niveles": "2",
      "Cliente": "Privado",
      "Estado": "Concluido"
    },
    galeria: [
      { src: "IMG/cocina.jpg", texto: "Cocina" },
      { src: "IMG/patio.jpg", texto: "Patio central" }
    ],
    planos: [
      { src: "IMG/casa-estudio-planta-baja.png", texto: "Planta baja" },
      { src: "IMG/casa-estudio-planta-alta.png", texto: "Planta alta" },
      { src: "IMG/casa-estudio-corte-a-a.png", texto: "Corte A-A" }
    ]
  },
  {
    id: "Hospital de especialidades",
    titulo: "Hospital de especialidades ",
    categoria: "Servicios de salud",
    ubicacion: "BUGAMBILIAS 12, SAN FRANCISCO TOTIMEHUACAN P.7259, HEROICA PUEBLA DE ZARAGOZA, PUEBLA.",
    portada: "IMG/EXTERIOR PERSPECTIVA.jpg",
    descripcion: [
      "Antigua bodega transformada en loft de uso mixto. Se conservaron las vigas de acero originales y se integraron muros de ladrillo recuperado.",
      "La intervención busca que la historia industrial del inmueble siga presente en cada espacio, con iluminación cenital y materiales honestos."
    ],
    ficha: {
      "Año": "2026",
      "Superficie": "37,507.58 m²",
      "Niveles": "3",
      "Cliente": "Privado",
      "Estado": "Concluido"
    },
    galeria: [
      { src: "IMG/sala.jpg", texto: "Sala de espera" },
      { src: "IMG/patio-hospital.jpg", texto: "Patio del hospital" }
    ],
    planos: [
      { src: "IMG/planta-baja-hospital.jpg", texto: "Planta baja" }
    ]
  },
  {
    id: "hotel 5 estrellas",
    titulo: "Hotel 5 estrellas",
    categoria: "comercial",
    ubicacion: "BUGAMBILIAS 12, SAN FRANCISCO TOTIMEHUACAN P.7259, HEROICA PUEBLA DE ZARAGOZA, PUEBLA.",
    portada: "IMG/fachadaH.jpg",
    descripcion: [
      "Restauración integral de una casona del siglo XVIII. Se recuperaron los zócalos de talavera y se reforzó la estructura sin alterar la fachada original.",
      "La propuesta incorpora instalaciones discretas y un acceso accesible, cuidando en todo momento el valor patrimonial del inmueble."
    ],
    ficha: {
      "Año": "2026",
      "Superficie": "37,507.58 m²",
      "Niveles": "3",
      "Cliente": "Privado",
      "Estado": "Concluido"
    },
    galeria: [
      { src: "IMG/pasillo.jpg", texto: "pasillos" }
    ],
    planos: [
      { src: "IMG/plano-conjuntoH.jpg", texto: "Planta de conjunto" },
      { src: "IMG/plantaH.jpg", texto: "Planta alta" }
    ]
  }
];

/* ---------- 1. GENERAR LAS TARJETAS ---------- */
const grid = document.getElementById('grid-proyectos');
grid.innerHTML = PROYECTOS.map(p => `
  <a class="proyecto-card" href="#proyecto/${p.id}">
    <img src="${p.portada}" alt="${p.titulo}">
    <div class="proyecto-info">
      <span>${p.categoria}</span>
      <h3>${p.titulo}</h3>
      <p>${p.ubicacion}</p>
    </div>
  </a>
`).join('');

/* ---------- 2. VISTA DE DETALLE ---------- */
const detalle = document.getElementById('detalle');

function fotoHTML(item){
  return `
    <figure onclick="verFoto('${item.src}')">
      <img src="${item.src}" alt="${item.texto}">
      <figcaption>${item.texto}</figcaption>
    </figure>`;
}

function abrirProyecto(id){
  const p = PROYECTOS.find(x => x.id === id);
  if(!p) return false;

  document.getElementById('d-hero').style.backgroundImage = `url('${p.portada}')`;
  document.getElementById('d-categoria').textContent = p.categoria;
  document.getElementById('d-titulo').textContent = p.titulo;
  document.getElementById('d-ubicacion').textContent = p.ubicacion;
  document.getElementById('d-descripcion').innerHTML =
    p.descripcion.map(t => `<p>${t}</p>`).join('');

  document.getElementById('d-ficha').innerHTML = `
    <h3>Ficha técnica</h3>
    ${Object.entries(p.ficha).map(([k, v]) => `
      <div class="ficha-fila"><strong>${k}</strong><span>${v}</span></div>
    `).join('')}`;

  // Si no hay fotos o planos, se oculta ese bloque
  const galeria = p.galeria || [];
  const planos = p.planos || [];
  document.getElementById('bloque-galeria').style.display = galeria.length ? '' : 'none';
  document.getElementById('bloque-planos').style.display = planos.length ? '' : 'none';
  document.getElementById('d-galeria').innerHTML = galeria.map(fotoHTML).join('');
  document.getElementById('d-planos').innerHTML = planos.map(fotoHTML).join('');

  detalle.classList.add('activo');
  detalle.scrollTop = 0;
  document.body.style.overflow = 'hidden';
  return true;
}

function cerrarProyecto(){
  if(!detalle.classList.contains('activo')) return;
  detalle.classList.remove('activo');
  document.body.style.overflow = '';

  // Si el enlace era una sección (ej. #proyectos), baja hasta ella
  const destino = document.getElementById(location.hash.slice(1));
  if(destino) destino.scrollIntoView({ behavior: 'smooth' });
}

/*控制 de navegación por enlaces (#proyecto/id) */
function manejarRuta(){
  const hash = location.hash;
  if(hash.startsWith('#proyecto/')){
    const id = decodeURIComponent(hash.replace('#proyecto/', ''));
    if(!abrirProyecto(id)) cerrarProyecto();
  } else {
    cerrarProyecto();
  }
}
window.addEventListener('hashchange', manejarRuta);
window.addEventListener('load', manejarRuta);

/* ---------- 3. VISOR DE IMÁGENES ---------- */
const lightbox = document.getElementById('lightbox');
const lbImg = document.getElementById('lb-img');

function verFoto(src){
  lbImg.src = src;
  lightbox.classList.add('activo');
}
function cerrarFoto(){
  lightbox.classList.remove('activo');
}
lightbox.addEventListener('click', e => { if(e.target !== lbImg) cerrarFoto(); });
document.addEventListener('keydown', e => { if(e.key === 'Escape') cerrarFoto(); });
</script>

</body>
  <!-- 
    AQUÍ VA TU DISEÑO DE CANVA EMBEBIDO 
    Instrucciones abajo del código para obtener el iframe
  -->
  <div style="position: relative; width: 100%; height: 0; padding-top: 129.4118%; padding-bottom: 0; box-shadow: 0 2px 8px 0 rgba(63,69,81,0.16); margin-top: 1.6em; margin-bottom: 0.9em; overflow: hidden; border-radius: 8px; will-change: transform;">  <iframe loading="lazy" style="position: absolute; width: 100%; height: 100%; top: 0; left: 0; border: none; padding: 0;margin: 0;"    src="https://www.canva.com/design/DAHcgL5xExo/RBsC_Q6EQrVV4SFRE8rhuQ/view?embed" allowfullscreen="allowfullscreen" allow="fullscreen">  </iframe></div><a href="https:&#x2F;&#x2F;www.canva.com&#x2F;design&#x2F;DAHcgL5xExo&#x2F;RBsC_Q6EQrVV4SFRE8rhuQ&#x2F;view?utm_content=DAHcgL5xExo&amp;utm_campaign=designshare&amp;utm_medium=embeds&amp;utm_source=link" target="_blank" rel="noopener">Copia de Revista Castek Arquitectos</a> de Carlos De Castilla
<a href="https:&#x2F;&#x2F;www.canva.com&#x2F;design&#x2F;DAHWhlOfDug&#x2F;DuJxOAABDN5EiLDedulumQ&#x2F;view?utm_content=DAHWhlOfDug&amp;utm_campaign=designshare&amp;utm_medium=embeds&amp;utm_source=link" target="_blank" rel="noopener">Residencial Caementi</a> de Paloma Cortés
</section>

<!-- ============ NOSOTROS ============ -->
<section class="nosotros" id="nosotros">
  <img src="https://images.unsplash.com/photo-1541888946425-d81bb19240f5?auto=format&fit=crop&w=800&q=80" alt="Equipo CASTEK">
  <div class="nosotros-texto">
    <h2>Sobre Nosotros</h2>
    <p>CASTEK ARQUITECTOS S.A. de C.V. es un estudio comprometido con la arquitectura que respeta y reinterpreta el patrimonio del centro histórico de Puebla, fusionando materiales tradicionales como la cantera y la talavera con soluciones contemporáneas de carácter industrial.</p>
    <p>Creemos en construir espacios que cuenten historias, que dialoguen con su entorno y que perduren en el tiempo.</p>
    <a href="#contacto" class="btn" style="color:var(--blanco-hueso);">Contáctanos</a>
  </div>
</section>

<!-- ============ CONTACTO ============ -->
<section class="contacto" id="contacto">
  <div class="section-title">
    <h2>Hablemos de tu proyecto</h2>
  </div>
  <form>
    <input type="text" placeholder="Nombre completo" required>
    <input type="email" placeholder="Correo electrónico" required>
    <input type="tel" placeholder="Teléfono">
    <textarea rows="5" placeholder="Cuéntanos sobre tu proyecto..."></textarea>
    <button type="submit">Enviar mensaje</button>
  </form>
</section>

<!-- ============ FOOTER ============ -->
<!-- ============ FOOTER ============ -->
<footer>
  <!-- REDES SOCIALES: cambia los href por tus enlaces reales -->
  <div class="redes">
    <a href="https://www.instagram.com/castek_arquitectos/?utm_source=ig_web_button_share_sheet
" target="_blank" rel="noopener" aria-label="Instagram">
      <i class="fa-brands fa-instagram"></i>
    </a>
    <a href="https://www.facebook.com/share/19EgfTRzc9/
" target="_blank" rel="noopener" aria-label="Facebook">
      <i class="fa-brands fa-facebook-f"></i>
    </a>
    <a href="https://www.linkedin.com/company/castek-arquitectos/" target="_blank" rel="noopener" aria-label="LinkedIn">
      <i class="fa-brands fa-linkedin-in"></i>
    </a>
    <a href="https://www.tiktok.com/@castek.arquitecto?is_from_webapp=1&sender_device=pc
" target="_blank" rel="noopener" aria-label="TikTok">
      <i class="fa-brands fa-tiktok"></i>
    </a>
    <a href="https://wa.me/522220000000" target="_blank" rel="noopener" aria-label="WhatsApp">
      <i class="fa-brands fa-whatsapp"></i>
    </a>
    <a href="CASTEKARQUITECTOS@GMAIL.COM" aria-label="Correo">
      <i class="fa-solid fa-envelope"></i>
    </a>
  </div>

  <p>&copy; 2026 <span>CASTEK ARQUITECTOS S.A. de C.V.</span> — Todos los derechos reservados</p>
  <p>Puebla, México</p>
</footer>
