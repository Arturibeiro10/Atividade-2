# Atividade-2
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Situação Acadêmica do Aluno</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #f4f6f8;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
  }
  .card {
    background: #fff;
    padding: 30px 40px;
    border-radius: 10px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
    max-width: 420px;
  }
  h1 {
    font-size: 22px;
    margin-bottom: 10px;
    color: #2c3e50;
  }
  p {
    font-size: 15px;
    color: #444;
    line-height: 1.5;
  }
  button {
    margin-top: 15px;
    padding: 10px 18px;
    background: #2c7be5;
    color: #fff;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-size: 14px;
  }
  button:hover {
    background: #1a5fc4;
  }
  #resultado {
    margin-top: 20px;
    padding: 15px;
    background: #f0f4f8;
    border-radius: 6px;
    white-space: pre-line;
    font-size: 14px;
  }
  .aprovado { color: #1e8e3e; font-weight: bold; }
  .recuperacao { color: #d9822b; font-weight: bold; }
  .reprovado { color: #d93025; font-weight: bold; }
</style>
</head>
<body>

<div class="card">
  <h1>📋 Situação Acadêmica do Aluno</h1>
  <p>Clique no botão para informar os dados do aluno. Os resultados também serão exibidos no console (F12 → Console).</p>
  <button onclick="verificarSituacao()">Iniciar Avaliação</button>
  <div id="resultado"></div>
</div>

<script>
function verificarSituacao() {
  // Variável para armazenar o nome do aluno
  let nomeAluno = prompt("Digite o nome do aluno:");

  // Variáveis para armazenar as notas da primeira e segunda avaliação
  let nota1 = parseFloat(prompt("Digite a nota da 1ª avaliação:"));
  let nota2 = parseFloat(prompt("Digite a nota da 2ª avaliação:"));

  // Cálculo da média das duas notas
  let media = (nota1 + nota2) / 2;

  // Constante com a média mínima para aprovação
  const MEDIA_MINIMA = 7;

  let situacao = "";
  let notaRecuperacao = null;

  // Determina a situação do aluno
  if (media >= MEDIA_MINIMA) {
    situacao = "APROVADO";
  } else if (media >= 5 && media < MEDIA_MINIMA) {
    situacao = "RECUPERAÇÃO";

    // Solicita nota de recuperação
    notaRecuperacao = parseFloat(prompt("Aluno em recuperação. Digite a nota de recuperação:"));

    if (notaRecuperacao < 5) {
      situacao = "REPROVADO";
    } else {
      situacao = "APROVADO";
    }
  } else {
    situacao = "REPROVADO";
  }

  // Exibe os dados no console
  console.log("----- SITUAÇÃO ACADÊMICA -----");
  console.log("Nome do aluno: " + nomeAluno);
  console.log("Nota 1: " + nota1);
  console.log("Nota 2: " + nota2);
  console.log("Média: " + media.toFixed(2));
  if (notaRecuperacao !== null) {
    console.log("Nota de Recuperação: " + notaRecuperacao);
  }
  console.log("Situação: " + situacao);
  console.log("-------------------------------");

  // Exibe também na página, para facilitar a visualização
  let classeCss = situacao === "APROVADO" ? "aprovado" :
                   situacao === "RECUPERAÇÃO" ? "recuperacao" : "reprovado";

  let textoRecuperacao = notaRecuperacao !== null
    ? "Nota de Recuperação: " + notaRecuperacao + "\n"
    : "";

  document.getElementById("resultado").innerHTML =
    "Nome do aluno: " + nomeAluno + "\n" +
    "Nota 1: " + nota1 + "\n" +
    "Nota 2: " + nota2 + "\n" +
    "Média: " + media.toFixed(2) + "\n" +
    textoRecuperacao +
    "Situação: <span class='" + classeCss + "'>" + situacao + "</span>";
}
</script>

</body>
</html>
