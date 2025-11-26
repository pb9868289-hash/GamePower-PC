<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Loja Gamer - PCs e PlayStation 1, 2, 3, 4 e 5</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f4f4f4;
    }
    header {
      background: #1a1a1a;
      color: white;
      padding: 25px;
      text-align: center;
    }
    nav {
      background: #333;
      padding: 12px;
      text-align: center;
    }
    nav a {
      color: white;
      text-decoration: none;
      font-weight: bold;
      margin: 0 15px;
    }
    .banner {
      background: url('https://via.placeholder.com/1200x300?text=Loja+Gamer') center/cover no-repeat;
      height: 300px;
    }
    .container {
      max-width: 1200px;
      margin: auto;
      padding: 20px;
    }
    .card {
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      margin-bottom: 20px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.15);
    }
    .produtos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }
    .produto {
      background: #ffffff;
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.2);
      text-align: center;
    }
    .produto img {
      width: 100%;
      border-radius: 10px;
      margin-bottom: 10px;
    }
    .produto h3 {
      margin: 10px 0;
    }
    .produto button {
      background: #1a1a1a;
      color: white;
      border: none;
      padding: 10px 15px;
      border-radius: 5px;
      cursor: pointer;
      font-weight: bold;
    }
    footer {
      background: #000;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Loja Gamer</h1>
    <p>PC Gamer e PlayStation 1, 2, 3, 4 e 5</p>
  </header>

  <nav>
    <a href="#pcgamer">PC Gamer</a>
    <a href="#playstation">PlayStation</a>
    <a href="#contato">Contato</a>
  </nav>

  <div class="banner"></div>

  <div class="container">

    <section id="pcgamer" class="card">
      <h2>PC Gamer</h2>
      <div class="produtos">
        <div class="produto">
          <img src="https://via.placeholder.com/250x200?text=PC+Gamer+1" />
          <h3>PC Gamer Básico</h3>
          <p>R$ 2.500,00</p>
          <button>Comprar</button>
        </div>
        <div class="produto">
          <img src="https://via.placeholder.com/250x200?text=PC+Gamer+2" />
          <h3>PC Gamer Intermediário</h3>
          <p>R$ 4.500,00</p>
          <button>Comprar</button>
        </div>
        <div class="produto">
          <img src="https://via.placeholder.com/250x200?text=PC+Gamer+3" />
          <h3>PC Gamer Ultra</h3>
          <p>R$ 8.000,00</p>
          <button>Comprar</button>
        </div>
      </div>
    </section>

    <section id="playstation" class="card">
      <h2>PlayStation</h2>
      <div class="produtos">
        <div class="produto">
          <img src="https://via.placeholder.com/250x200?text=PS1" />
          <h3>PlayStation 1</h3>
          <p>R$ 300,00</p>
          <button>Comprar</button>
        </div>
        <div class="produto">
          <img src="https://via.placeholder.com/250x200?text=PS2" />
          <h3>PlayStation 2</h3>
          <p>R$ 450,00</p>
          <button>Comprar</button>
        </div>
        <div class="produto">
          <img src="https://via.placeholder.com/250x200?text=PS3" />
          <h3>PlayStation 3</h3>
          <p>R$ 800,00</p>
          <button>Comprar</button>
        </div>
        <div class="produto">
          <img src="https://via.placeholder.com/250x200?text=PS4" />
          <h3>PlayStation 4</h3>
          <p>R$ 1.600,00</p>
          <button>Comprar</button>
        </div>
        <div class="produto">
          <img src="https://via.placeholder.com/250x200?text=PS5" />
          <h3>PlayStation 5</h3>
          <p>R$ 3.500,00</p>
          <button>Comprar</button>
        </div>
      </div>
    </section>

    <section id="contato" class="card">
      <h2>Contato</h2>
      <p><strong>WhatsApp:</strong> (00) 90000-0000</p>
      <p><strong>Endereço:</strong> Av. Gamer, 777 - Centro</p>
      <p><strong>Email:</strong> lojagamer@contato.com</p>
    </section>

  </div>

  <footer>
    © 2025 Loja Gamer - Todos os direitos reservados
  </footer>
</body>
</html>
