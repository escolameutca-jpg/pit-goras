<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Teorema de Pitágoras</title>
  <style>
    /* Reset básico */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(to right, #74ebd5, #acb6e5);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      color: #333;
    }

    .calculadora {
      background: #fff;
      padding: 40px 30px;
      border-radius: 15px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      width: 100%;
      max-width: 400px;
      text-align: center;
      transition: transform 0.3s ease;
    }

    .calculadora:hover {
      transform: translateY(-5px);
    }

    h2 {
      margin-bottom: 25px;
      color: #2c3e50;
    }

    input {
      width: 90%;
      padding: 12px;
      margin: 10px 0;
      font-size: 16px;
      border: 2px solid #dcdcdc;
      border-radius: 8px;
      transition: border-color 0.3s;
    }

    input:focus {
      border-color: #3498db;
      outline: none;
    }

    button {
      margin-top: 15px;
      padding: 12px 25px;
      font-size: 16px;
      background: linear-gradient(to right, #6a11cb, #2575fc);
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.3s ease;
    }

    button:hover {
      background: linear-gradient(to right, #5e60ce, #00bbf0);
    }

    .resultado {
      margin-top: 25px;
      font-weight: bold;
      font-size: 20px;
      color: #2d3436;
    }

    .footer {
      margin-top: 20px;
      font-size: 12px;
      color: #888;
    }
  </style>
</head>
<body>
  <div class="calculadora">
    <h2>?? Teorema de Pitagoras</h2>
    
    <input type="number" id="cateto1" placeholder="Cateto A (deixe em branco se desconhecido)" step="any">
    <input type="number" id="cateto2" placeholder="Cateto B (deixe em branco se desconhecido)" step="any">
    <input type="number" id="hipotenusa" placeholder="Hipotenusa (deixe em branco se desconhecida)" step="any">
    
    <button onclick="calcular()">Calcular</button>
    
    <div class="resultado" id="resultado"></div>
    <div class="footer">Informe 2 lados para descobrir o terceiro.</div>
  </div>

  <script>
    function calcular() {
      const a = parseFloat(document.getElementById("cateto1").value);
      const b = parseFloat(document.getElementById("cateto2").value);
      const c = parseFloat(document.getElementById("hipotenusa").value);
      let resultado = "";

      const temA = !isNaN(a);
      const temB = !isNaN(b);
      const temC = !isNaN(c);

      if (temA && temB && !temC) {
        const hipotenusa = Math.sqrt(a * a + b * b);
        resultado = `?? Hipotenusa = ${hipotenusa.toFixed(4)}`;
      } else if (temC && temA && !temB) {
        if (c <= a) {
          resultado = "?? Erro: a hipotenusa deve ser maior que o cateto.";
        } else {
          const catetoB = Math.sqrt(c * c - a * a);
          resultado = `?? Cateto B = ${catetoB.toFixed(4)}`;
        }
      } else if (temC && temB && !temA) {
        if (c <= b) {
          resultado = "?? Erro: a hipotenusa deve ser maior que o cateto.";
        } else {
          const catetoA = Math.sqrt(c * c - b * b);
          resultado = `?? Cateto A = ${catetoA.toFixed(4)}`;
        }
      } else {
        resultado = "?? Por favor, preencha exatamente dois valores.";
      }

      document.getElementById("resultado").innerText = resultado;
    }
  </script>
</body>
</html>
