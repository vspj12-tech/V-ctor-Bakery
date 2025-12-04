# V-ctor-Bakery
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Víctor Bakery</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- Fuentes -->
<link href="https://fonts.googleapis.com/css2?family=Bree+Serif&family=Lobster&display=swap" rel="stylesheet">

<style>
body {
    margin: 0;
    font-family: 'Bree Serif', serif;
    background-color: #f5f0e6; /* beige */
}

/* ENCABEZADO */
header {
    background-color: #8b5a2b; /* marrón */
    color: white;
    text-align: center;
    padding: 25px 10px;
}

/* LOGO */
.logo {
    font-family: 'Lobster', cursive;
    font-size: 35px;
}

/* SECCIONES */
section {
    background-color: white;
    margin: 15px;
    padding: 20px;
    border-radius: 15px;
}

h2 {
    border-bottom: 2px solid #d2b48c;
    padding-bottom: 5px;
}

.producto {
    margin-bottom: 12px;
}

.precio {
    color: #2e8b57;
    font-weight: bold;
}

.opciones {
    font-size: 14px;
    color: #555;
}

/* BOTÓN WHATSAPP */
.boton-whatsapp {
    display: block;
    margin-top: 15px;
    padding: 16px;
    text-align: center;
    text-decoration: none;
    font-size: 18px;
    font-weight: bold;
    color: white;
    border-radius: 35px;
    background: linear-gradient(135deg, #25d366, #1ebc59);
}

.boton-whatsapp:hover {
    opacity: 0.9;
}

/* PIE */
footer {
    background-color: #8b5a2b;
    color: white;
    text-align: center;
    padding: 15px;
}
</style>
</head>

<body>

<header>
    <div class="logo">🍞 Víctor Bakery 🍪</div>
    <p>Panadería artesanal</p>
</header>

<section>
    <h2>🥖 Pan</h2>

    <div class="producto">
        Pan blanco <span class="precio">1,5 €</span>
        <div class="opciones">Barra · Bollos · Hogaza</div>
    </div>

    <div class="producto">
        Pan integral <span class="precio">2 €</span>
        <div class="opciones">Barra · Bollos · Hogaza</div>
    </div>

    <div class="producto">
        Pan de semillas <span class="precio">2 €</span>
        <div class="opciones">Barra · Bollos · Hogaza</div>
    </div>
</section>

<section>
    <h2>🍰 Bicocho / Coca</h2>

    <div class="producto">
        Coca pobre
        <div class="opciones">
            Media <span class="precio">2 €</span> ·
            Entera <span class="precio">4 €</span>
        </div>
    </div>

    <div class="producto">
        Coca con trocitos de chocolate negro
        <div class="opciones">
            Media <span class="precio">2,5 €</span> ·
            Entera <span class="precio">4,5 €</span>
        </div>
    </div>
</section>

<section>
    <h2>🧁 Magdalenas</h2>

    <div class="producto">
        Pack de 6 magdalenas <span class="precio">3 €</span>
    </div>
</section>

<section>
    <h2>🍪 Galletas</h2>

    <div class="producto">
        Avena con gotas de chocolate <span class="precio">3,5 €</span>
    </div>

    <div class="producto">
        Galletas con gotas de chocolate <span class="precio">3,5 €</span>
    </div>
</section>

<section>
    <h2>🥨 Salado</h2>

    <div class="producto">
        Coquetas normales <span class="precio">2,5 €</span>
    </div>

    <div class="producto">
        Coquetas de cacahuetes <span class="precio">2,5 €</span>
    </div>
</section>

<section>
    <h2>📲 Pedidos por WhatsApp</h2>
    <p>Haz tu encargo fácilmente</p>

    <a class="boton-whatsapp"
       href="https://web.whatsapp.com/send?phone=5211111111111&text=Hola%20quiero%20hacer%20un%20pedido%20en%20Víctor%20Bakery"
       target="_blank">
       Enviar pedido por WhatsApp
    </a>
</section>

<footer>
    © 2025 · Víctor Bakery
</footer>

</body>
</html>
