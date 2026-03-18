# RAIO-DE-SOL-1
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Raio de Sol Lanchonete</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #fff8e1;
}

/* MENU */
header {
    background: #ff9800;
    padding: 15px;
    text-align: center;
    color: white;
    font-size: 24px;
    font-weight: bold;
}

/* HERO */
.hero {
    text-align: center;
    padding: 50px 20px;
    background: linear-gradient(to right, #ff9800, #ff5722);
    color: white;
}

.hero h1 {
    font-size: 32px;
}

.btn {
    display: inline-block;
    margin-top: 20px;
    padding: 15px 25px;
    background: #25d366;
    color: white;
    text-decoration: none;
    border-radius: 8px;
    font-weight: bold;
}

/* SEÇÕES */
.section {
    padding: 40px 20px;
    text-align: center;
}

.cardapio {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}

.item {
    background: white;
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0px 2px 8px rgba(0,0,0,0.1);
}

.item h3 {
    margin: 10px 0;
}

.item button {
    background: #25d366;
    border: none;
    padding: 10px;
    color: white;
    border-radius: 5px;
    cursor: pointer;
}

/* RODAPÉ */
footer {
    background: #ff9800;
    color: white;
    text-align: center;
    padding: 20px;
}
</style>
</head>

<body>

<header>
☀️ Raio de Sol Lanchonete
</header>

<section class="hero">
<h1>O sabor que ilumina seu dia!</h1>
<p>Peça agora pelo WhatsApp</p>
<a class="btn" href="https://wa.me/5567996249305?text=Olá,%20quero%20fazer%20um%20pedido!" target="_blank">
📲 Pedir no WhatsApp
</a>
</section>

<section class="section">
<h2>Sobre Nós</h2>
<p>Na Raio de Sol você encontra lanches deliciosos, preparados com ingredientes de qualidade e muito carinho. Atendimento rápido e sabor incrível!</p>
</section>

<section class="section">
<h2>Cardápio</h2>

<div class="cardapio">

<div class="item">
<h3>🍔porção de frango </h3>
<p> 1 kilo de frango empanado</p>
<p><strong>R$ 40 RS </strong></p>
<button onclick="pedir('X-Burguer')">Pedir</button>
</div>

<div class="item">
<h3>🍔PORÇÃO DE PEIXE  </h3>
<p>400 GR DE TILAPIA </p>
<p><strong>R$ 50,00</strong></p>
<button onclick="pedir('X-Salada')">Pedir</button>
</div>

<div class="item">
<h3>🍟 BATATA PALITO</h3>
<p>400 GR BATATA </p>
<p><strong>R$ 25,00</strong></p>
<button onclick="pedir('Batata Frita')">Pedir</button>
</div>

<div class="item">
<h3>🥤 Refrigerante</h3>
<p>Lata 350ml</p>
<p><strong>R$ 6,00</strong></p>
<button onclick="pedir('Refrigerante')">Pedir</button>
</div>

</div>
</section>

<section class="section">
<h2>Contato</h2>
<p>📞 (67) 99624-9305</p>
<a class="btn" href="https://wa.me/5567996249305?text=Olá,%20quero%20fazer%20um%20pedido!" target="_blank">
Falar no WhatsApp
</a>
</section>

<footer>
<p>☀️ Raio de Sol </p>
<p>Todos os direitos reservados</p>
</footer>

<script>
function pedir(item) {
    let mensagem = `Olá, quero pedir: ${item}`;
    let url = `https://wa.me/5567996249305?text=${encodeURIComponent(mensagem)}`;
    window.open(url, '_blank');
}
</script>

</body>
</html>
