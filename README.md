<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Arturo Santander - Diseñador Web</title>

<style>
body{
    margin:0;
    font-family: Arial, sans-serif;
    background:#0f172a;
    color:white;
    overflow:hidden;
}

.presentation{
    display:flex;
    width:100%;
    height:100vh;
    transition: transform 0.6s ease;
}

.slide{
    min-width:100%;
    display:flex;
    justify-content:center;
    align-items:center;
    padding:40px;
}

.slide-content{
    max-width:900px;
    text-align:center;
}

h1{font-size:50px;}
h2{color:#60a5fa;}

.btn{
    padding:12px 25px;
    border-radius:20px;
    border:none;
    background:#3b82f6;
    color:white;
    cursor:pointer;
    margin:10px;
}

.nav{
    position:fixed;
    bottom:20px;
    left:50%;
    transform:translateX(-50%);
}

</style>
</head>

<body>

<div class="presentation" id="presentation">

<!-- Slide 1 -->
<div class="slide">
<div class="slide-content">
<h1>Arturo Santander</h1>
<p>Diseñador de Páginas Web</p>
<p>Transformo negocios en experiencias digitales</p>
</div>
</div>

<!-- Slide 2 -->
<div class="slide">
<div class="slide-content">
<h2>¿Por qué una página web?</h2>
<p>Más clientes, más confianza y presencia online 24/7</p>
</div>
</div>

<!-- Slide 3 -->
<div class="slide">
<div class="slide-content">
<h2>Servicios</h2>
<p>Webs modernas, tiendas online, integración WhatsApp</p>
</div>
</div>

<!-- Slide 4 -->
<div class="slide">
<div class="slide-content">
<h2>Contacto</h2>
<a href="https://wa.me/595993286841">
<button class="btn">Hablar por WhatsApp</button>
</a>
</div>
</div>

</div>

<div class="nav">
<button class="btn" onclick="prev()">←</button>
<button class="btn" onclick="next()">→</button>
</div>

<script>
let index=0;
const slides=document.getElementById("presentation");

function update(){
    slides.style.transform=`translateX(-${index*100}%)`;
}

function next(){
    if(index<3){index++}
    update();
}

function prev(){
    if(index>0){index--}
    update();
}
</script>

</body>
</html>
