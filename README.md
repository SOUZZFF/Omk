<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gerador Tio Tok - Sensibilidade Free Fire 2026</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;800&display=swap" rel="stylesheet">
  <style>
    *{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}
    body{
      background:linear-gradient(135deg,#0f0c29,#302b63,#24243e);
      min-height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      color:white;
    }
    .card{
      width:100%;
      max-width:420px;
      background:rgba(0,0,0,0.55);
      border-radius:20px;
      padding:25px;
      box-shadow:0 0 25px rgba(0,0,0,.8);
      text-align:center;
    }
    h1{
      font-weight:800;
      font-size:1.8rem;
      margin-bottom:10px;
      color:#00ffd5;
    }
    .subtitle{
      font-size:.9rem;
      opacity:.8;
      margin-bottom:20px;
    }
    select,button{
      width:100%;
      padding:12px;
      margin-top:12px;
      border:none;
      border-radius:12px;
      font-size:1rem;
      outline:none;
    }
    select{
      background:#1e1e1e;
      color:white;
    }
    button{
      background:linear-gradient(135deg,#00ffd5,#00a8ff);
      color:#000;
      font-weight:700;
      cursor:pointer;
      transition:.3s;
    }
    button:hover{transform:scale(1.04)}
    .result{
      margin-top:20px;
      background:rgba(255,255,255,.05);
      border-radius:15px;
      padding:15px;
      display:none;
    }
    .result p{margin:6px 0;font-weight:500}
    footer{
      margin-top:15px;
      font-size:.75rem;
      opacity:.7;
    }
  </style>
</head>
<body>  <div class="card">
    <h1>🔥 GERADOR TIO TOK 🔥</h1>
    <p class="subtitle">Sensibilidade perfeita para subir capa no Free Fire</p><select id="device">
  <option value="">Escolha seu celular</option>
  <option>Samsung</option>
  <option>Xiaomi</option>
  <option>Realme</option>
  <option>Motorola</option>
  <option>iPhone</option>
  <option>Outro</option>
</select>

<button onclick="gerar()">GERAR SENSIBILIDADE</button>

<div class="result" id="result"></div>

<footer>© 2026 • Gerador Tio Tok</footer>

  </div><script>
function gerar(){
  let geral = rand(90,100);
  let red = rand(80,95);
  let holo = rand(75,90);
  let awm = rand(45,65);
  let free = rand(60,85);

  document.getElementById('result').style.display='block';
  document.getElementById('result').innerHTML = `
    <p>🎯 Geral: <b>${geral}</b></p>
    <p>🔴 Ponto Vermelho: <b>${red}</b></p>
    <p>📌 Mira 2x: <b>${holo}</b></p>
    <p>🔭 Mira AWM: <b>${awm}</b></p>
    <p>💥 Olhadinha: <b>${free}</b></p>
  `;
}

function rand(min,max){
  return Math.floor(Math.random()*(max-min+1))+min;
}
</script></body>
</html>
