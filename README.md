<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<title>ALICE IN THE WONDERLAND</title>
<style>
/* === Fundo GAME === */

#titulo{

font-family:"AliceFont";

font-size:70px;

color:white;

text-shadow:
0 0 10px rgb(155, 17, 17),
0 0 20px rgb(231, 5, 5),
0 0 40px rgb(253, 6, 6);

margin-bottom:30px;

}
body {
    margin: 0;
    padding: 0;
    min-height: 100vh;

    background-image: url("audio/video/video/tela.ng.png");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
}


/* === Telas === */
.tela{ display:none; }

/* === Menu === */
h1{ font-size:48px; text-shadow:3px 3px 10px rgba(0,0,0,0.5); }

/* === Caixa do jogo === */
#gameBox{
background:rgba(255,255,255,0.92);
  color:rgb(19, 8, 8); max-width:520px;
width:90%;
  margin:auto; padding:30px;
  border-radius:20px; box-shadow:0 0 40px rgba(0,0,0,0.4);
  position:relative;
}

/* === Botões === */
@font-face{
    font-family:"AliceFont";
    src:url("audio/video/video/Alice_in_Wonderland_3.ttf");
}
#menu{
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    min-height:100vh;
    gap:20px;
}
#menu button{
    font-family:"AliceFont";
    font-size:42px;
    letter-spacing:2px;
    color:#2a1608;
}


#botaoPlay{
    width:250px;
    cursor:pointer;
    transition:0.3s;
}

#botaoPlay:hover{
    transform:scale(1.1);
}
#menu button{
    width:280px;
    padding:18px 35px;
    font-size:22px;

    border:none;
    border-radius:20px;

    background:linear-gradient(45deg,hsl(0, 19%, 93%),#f3f1f1);

    color:#0f0e0e;
    cursor:pointer;
}
.menuBotao:hover{

transform:

translateY(-5px)

scale(1.05);

box-shadow:

0 0 25px gold;

}

/* === Tabuleiro === */
#tabuleiro{ display:flex; justify-content:center; gap:10px; margin:20px; }
.letra{
  width:55px; height:55px; background:#071d96;
  display:flex; align-items:center; justify-content:center;
  font-size:28px; border-radius:10px;
}
#letrasDisponiveis{
    display:grid;
    grid-template-columns:repeat(5,60px);
    gap:10px;
    justify-content:center;
    margin-top:20px;
}

#letrasDisponiveis button{
    width:60px;
    height:60px;
    font-size:24px;
    border-radius:12px;
    cursor:pointer;
}
/* === Personagens === */
.personagem{ font-size:36px; cursor:pointer; margin:10px; transition:0.3s; }
.personagem:hover{ transform:scale(1.3) rotate(5deg); }

/* === Vitória === */
.animVitoria{ font-size:60px; animation:pulsar 1s infinite; }
@keyframes pulsar{0%{transform:scale(1)}50%{transform:scale(1.2)}100%{transform:scale(1)}}

/* === Mapa em trilha === */
#mapaJogo{ position:relative; width:100%; height:auto; margin:auto; background:rgba(0,0,0,0.1); overflow:hidden; }
.fase{
  position:absolute; width:70px; height:70px; background:#c40b0b;
  border-radius:50%; display:flex; align-items:center; justify-content:center;
  font-size:18px; cursor:pointer; transition:0.3s; z-index:2;
}
.fase:hover{ transform:scale(1.2); }
.fase.atual{ animation:brilhar 1s infinite alternate; box-shadow:0 0 15px #1c0ed8; }
@keyframes brilhar{0%{box-shadow:0 0 5px #fff;}100%{box-shadow:0 0 25px #100df1;}}

/* Canvas trilha */
#canvasTrilha{ position:absolute; top:0; left:0; width:100%; height:100%; z-index:1; }

</style>
</head>
<body>



<!-- === MENU === -->
<div id="menu" class="tela" style="display:block">
<h1 id="titulo">
ALICE IN WONDERLAND
</h1>
<button onclick="continuarJogo()">⏳ CONTINUE</button>

<button onclick="abrirMapa()">🎩NEW GAME</button>

<button onclick="como()"> 📜ABOUT</button>

<button onclick="resetarJogo()">♠RESET TO PLAY</button>
</div>

<!-- === Como jogar === -->
<div id="como" class="tela">
  <h2>Como Jogar</h2>
  <p>Complete as palavras clicando nas letras disponíveis!</p>
  <button onclick="menu()">Voltar</button>
</div>

<!-- === Mapa === -->
<div id="mapa" class="tela">
  <h2>🗺️ Mapa de Fases</h2>
  <canvas id="canvasTrilha"></canvas>
  <div id="mapaJogo"></div>
</div>

<!-- === Jogo === -->
<div id="jogo" class="tela">
  <div id="gameBox">
    <h2 id="faseTitulo"></h2>
    <h3 id="charada"></h3>
    <div id="tabuleiro"></div>
    <div id="letrasDisponiveis"></div>

    <button onclick="verificar()">Verificar</button>

    <button onclick="apagarLetra()">⌫ Apagar</button>
   
    <button onclick="voltarMapa()">⬅ Voltar</button>
    

   <h3>Alice está de volta!</h3>

<p id="fala"></p>
<p id="mensagem"></p>

</div>

</div>

<!-- === Vitória === -->
<div id="vitoria" class="tela">
  <h1 class="animVitoria">🏆 Você venceu!</h1>
  <h2>Você resolveu todos os mistérios!</h2>
  <p id="pontuacaoFinal"></p>
  <button onclick="menu()">Voltar ao menu</button>
</div>

<!-- Música -->
<audio id="musica" loop>
  <source src="audio/alices.mp3.mp3"           type="audio/mpeg">
</audio>
<button id="controleMusica">🎵 Ligar música</button>

<script>

// === Música ===
let musica = document.getElementById("musica");
let botao = document.getElementById("controleMusica");
botao.onclick = function(){
  if(musica.paused){ musica.play(); botao.textContent="🔊 Pausar música"; }
  else{ musica.pause(); botao.textContent="🎵 Ligar música"; }
}

// === Fases e emojis ===
let fases = [
{charada:"Sou a menina que atravessou a toca do coelho.", resposta:"alice"},
{charada:"Estou sempre atrasado e carrego um relógio.", resposta:"coelho"},
{charada:"Meu sorriso permanece quando desapareço.", resposta:"cheshire"},
{charada:"Sou a rainha que manda cortar cabeças.", resposta:"copas"},
{charada:"Sou o chapeleiro mais maluco da literatura.", resposta:"chapeleiro"},
{charada:"Durmo durante a festa do chá.", resposta:"dormidongo"},
{charada:"Fumo narguilé e faço perguntas estranhas.", resposta:"lagarta"},
{charada:"Posso fazer Alice crescer ou diminuir.", resposta:"cogumelo"},
{charada:"Sou uma pequena porta para um grande jardim.", resposta:"porta"},
{charada:"Abro a entrada para o jardim encantado.", resposta:"chave"},

{charada:"Sou uma corrida onde todos vencem.", resposta:"caucusrace"},
{charada:"Sou metade leão e metade águia.", resposta:"grifo"},
{charada:"Sou uma tartaruga que não é tartaruga.", resposta:"mockturtle"},
{charada:"Sou o poema mais famoso do espelho.", resposta:"jabberwocky"},
{charada:"Sou derrotado pela espada Vorpal.", resposta:"jabberwocky"},
{charada:"Sou uma espada lendária.", resposta:"vorpal"},
{charada:"Sou um pássaro perigoso do poema.", resposta:"jubjub"},
{charada:"Sou uma criatura feroz do mesmo poema.", resposta:"bandersnatch"},
{charada:"Sou uma palavra que significa maravilhoso.", resposta:"frabjous"},
{charada:"Sou uma palavra inventada explicada por Humpty Dumpty.", resposta:"slithy"},

{charada:"Sou um ovo que discute significados.", resposta:"humptydumpty"},
{charada:"Sou um dos irmãos gêmeos.", resposta:"tweedledum"},
{charada:"Sou o outro irmão gêmeo.", resposta:"tweedledee"},
{charada:"Sou o cavaleiro inventor.", resposta:"cavaleirobranco"},
{charada:"Corro para permanecer no mesmo lugar.", resposta:"rainhavermelha"},
{charada:"Lembro do futuro antes do passado.", resposta:"rainhabranca"},
{charada:"Sou o mundo além do espelho.", resposta:"espelho"},
{charada:"Alice começa como esta peça de xadrez.", resposta:"peao"},
{charada:"Ao final Alice torna-se esta peça.", resposta:"rainha"},
{charada:"Todo o livro é baseado neste jogo.", resposta:"xadrez"},

{charada:"Sou um flamingo usado no croqué.", resposta:"flamingo"},
{charada:"Sou a bola do croqué da Rainha.", resposta:"ourico"},
{charada:"Sou a flor mais famosa do jardim.", resposta:"rosa"},
{charada:"Sou a bebida da festa eterna.", resposta:"cha"},
{charada:"Sou o bolo que altera tamanhos.", resposta:"bolo"},
{charada:"Sou a garrafa com instruções misteriosas.", resposta:"garrafa"},
{charada:"Sou o relógio do Coelho Branco.", resposta:"relogio"},
{charada:"Sou o jardim que Alice deseja visitar.", resposta:"jardim"},
{charada:"Sou o tribunal mais absurdo da literatura.", resposta:"tribunal"},
{charada:"Sou o baralho que ganha vida.", resposta:"cartas"},

{charada:"Sou a carta que governa Wonderland.", resposta:"rainha"},
{charada:"Sou o rei das cartas.", resposta:"rei"},
{charada:"Sou uma das casas do baralho.", resposta:"copas"},
{charada:"Sou outra casa do baralho.", resposta:"ouros"},
{charada:"Sou outra casa do baralho.", resposta:"espadas"},
{charada:"Sou outra casa do baralho.", resposta:"paus"},
{charada:"Sou o gato que confunde viajantes.", resposta:"gato"},
{charada:"Sou a toca que inicia a aventura.", resposta:"toca"},
{charada:"Sou o sonho por trás da história.", resposta:"sonho"},
{charada:"Sou o autor da aventura.", resposta:"carroll"},

{charada:"Nome verdadeiro de Lewis Carroll.", resposta:"dodgson"},
{charada:"Cidade onde Alice vive antes da aventura.", resposta:"oxford"},
{charada:"Sou a menina que inspirou a personagem.", resposta:"liddell"},
{charada:"Sou a irmã mais velha de Alice.", resposta:"irma"},
{charada:"Sou o rio onde nasceu a história.", resposta:"tamisa"},
{charada:"Sou um poema nonsense.", resposta:"nonsense"},
{charada:"Sou a lógica invertida do espelho.", resposta:"inversao"},
{charada:"Sou a floresta onde esquecem os nomes.", resposta:"bosque"},
{charada:"Sou a casa da Lebre de Março.", resposta:"lebre"},
{charada:"Sou o local da festa eterna.", resposta:"mesa"},

{charada:"Sou uma palavra do poema Jabberwocky.", resposta:"mimsy"},
{charada:"Sou outra palavra inventada.", resposta:"borogoves"},
{charada:"Sou mais uma palavra inventada.", resposta:"tulgey"},
{charada:"Sou mais uma palavra inventada.", resposta:"raths"},
{charada:"Sou mais uma palavra inventada.", resposta:"mome"},
{charada:"Sou mais uma palavra inventada.", resposta:"uffish"},
{charada:"Sou mais uma palavra inventada.", resposta:"galumphing"},
{charada:"Sou mais uma palavra inventada.", resposta:"beamish"},
{charada:"Sou mais uma palavra inventada.", resposta:"outgrabe"},
{charada:"Sou mais uma palavra inventada.", resposta:"brillig"},

{charada:"Sou uma criatura do bosque.", resposta:"unicornio"},
{charada:"Luto frequentemente contra o unicórnio.", resposta:"leao"},
{charada:"Sou um dos personagens do poema das ostras.", resposta:"walrus"},
{charada:"Sou o parceiro da Morsa.", resposta:"carpenter"},
{charada:"Somos enganadas pela Morsa.", resposta:"ostras"},
{charada:"Sou a estrada para a oitava casa.", resposta:"caminho"},
{charada:"Sou uma cor dominante da Rainha.", resposta:"vermelho"},
{charada:"Sou a cor da outra Rainha.", resposta:"branco"},
{charada:"Sou um objeto refletor mágico.", resposta:"espelho"},
{charada:"Sou uma aventura impossível.", resposta:"fantasia"},

{charada:"Sou o lugar onde tudo começa.", resposta:"wonderland"},
{charada:"Sou uma palavra associada ao impossível.", resposta:"absurdo"},
{charada:"Sou uma palavra associada ao inesperado.", resposta:"misterio"},
{charada:"Sou uma palavra associada à curiosidade.", resposta:"curiosidade"},
{charada:"Sou uma palavra associada à imaginação.", resposta:"imaginacao"},
{charada:"Sou uma palavra associada ao encanto.", resposta:"encanto"},
{charada:"Sou uma palavra associada à descoberta.", resposta:"descoberta"},
{charada:"Sou uma palavra associada ao enigma.", resposta:"enigma"},
{charada:"Sou uma palavra associada ao segredo.", resposta:"segredo"},
{charada:"Sou uma palavra associada ao impossível.", resposta:"impossivel"},

{charada:"Sou o último desafio do jogo.", resposta:"final"},
{charada:"Sou o prêmio de quem conclui tudo.", resposta:"vitoria"},
{charada:"Sou o objetivo principal do jogador.", resposta:"resolver"},
{charada:"Sou aquilo que cada fase apresenta.", resposta:"charada"},
{charada:"Sou aquilo que o jogador procura.", resposta:"resposta"},
{charada:"A chave para vencer.", resposta:"conhecimento"},
{charada:"Alice nunca perdeu.", resposta:"curiosidade"},
{charada:"Sou aquilo que o Gato adora criar.", resposta:"confusao"},
{charada:"O Chapeleiro adora contar.", resposta:"enigmas"},
{charada:"Parabéns! Você encontrou a centésima resposta.", resposta:"alice"}
];

let emojisMapa = [
"🐇","🎩","👑","🐱","🃏","🍄","⏰","🚪","🔑","🫖",
"🌹","✨","🌙","🍪","📜","🕰️","🎭","🧁","🪄","🌳",
"🦋","🍃","🐛","🌼","🌟","🎠","🍬","🍓","🍒","🧃",
"🍯","🥀","🎶","💎","🧩","🪞","🧸","📖","🔮","🕯️",
"🏰","🌈","🧭","🎈","⚜️","🦄","🐿️","🦉","🌺","🃑",

"📚","📝","🎪","🎨","🎵","🎲","🎯","🏆","💫","⭐",
"🌠","☁️","🌧️","⛈️","🌊","🦀","🐠","🐚","🦜","🦚",
"🦋","🐝","🐞","🌻","🌷","🌸","🍀","🌿","🌵","🍁",
"🍂","❄️","☃️","🔥","💡","🕵️","🔍","🗝️","📦","🎁",
"⚙️","🔬","🧪","📡","💭","💖","🧠","👁️","🌌","👑"
];

let faseAtual = parseInt(localStorage.getItem("faseAlice") || 0);
let palavra="", resposta=[];

// === Menu / telas ===
function menu(){ trocarTela("menu"); }
function como(){ trocarTela("como"); }
function abrirMapa(){ trocarTela("mapa"); criarMapa(); }
function continuarJogo(){ abrirFase(faseAtual); }
function resetarJogo(){ localStorage.clear(); faseAtual=0; menu(); }

// Trocar telas
function trocarTela(id){
  document.querySelectorAll(".tela").forEach(t=>t.style.display="none");
  document.getElementById(id).style.display="block";
}

// === Mapa em trilha com linha e fase atual ===
function criarMapa(){

  let mapaDiv = document.getElementById("mapaJogo");
  mapaDiv.innerHTML="";

  const colunas = 10; // 10 fases por linha
  const espacamentoX = 100;
  const espacamentoY = 90;

  for(let i=0;i<fases.length;i++){

    let linha = Math.floor(i / colunas);
    let coluna = i % colunas;

    // efeito zigue-zague
    if(linha % 2 !== 0){
      coluna = (colunas - 1) - coluna;
    }

    let x = 50 + coluna * espacamentoX;
    let y = 50 + linha * espacamentoY;

    let fase = document.createElement("div");

    fase.className = "fase";

    fase.innerHTML =
      emojisMapa[i % emojisMapa.length] +
      "<br>" +
      (i + 1);

    if(i === faseAtual){
      fase.classList.add("atual");
    }

    fase.style.left = x + "px";
    fase.style.top = y + "px";

    if(i<=faseAtual){
    abrirFase(i);
}

    mapaDiv.appendChild(fase);
  }

  mapaDiv.style.height =
    (Math.ceil(fases.length / colunas) * espacamentoY + 100) + "px";
}

// === Abrir fase ===
function abrirFase(n){

faseAtual = n;

if(faseAtual >= fases.length){
trocarTela("vitoria");
return;
}

palavra = fases[n].resposta;
resposta = [];

trocarTela("jogo");

document.getElementById("faseTitulo").innerText =
"Fase " + (n+1);

document.getElementById("charada").innerText =
fases[n].charada;

desenhar();
}

// Atualiza destaque fase atual
function atualizarMapaFaseAtual(){
  document.querySelectorAll(".fase").forEach(f=>f.classList.remove("atual"));
  let fasesDiv = document.querySelectorAll(".fase");
  if(fasesDiv[faseAtual]) fasesDiv[faseAtual].classList.add("atual");
}

// === Tabuleiro ===
function desenhar(){
  let tab=document.getElementById("tabuleiro");
  tab.innerHTML="";
  for(let i=0;i<palavra.length;i++){
    let d=document.createElement("div");
    d.className="letra"; d.innerText="_";
    tab.appendChild(d);
  }
  // Letras da resposta
let letras = palavra.toUpperCase().split("");

// Alfabeto
const alfabeto = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";

// Adiciona letras aleatórias até completar 20 letras
while (letras.length < 20) {
    let letra = alfabeto[Math.floor(Math.random() * alfabeto.length)];
    letras.push(letra);
}
for (let i = letras.length - 1; i > 0; i--) {
    let j = Math.floor(Math.random() * (i + 1));
    [letras[i], letras[j]] = [letras[j], letras[i]];
}
  letras.sort(() => Math.random() - 0.5);
  let area=document.getElementById("letrasDisponiveis"); area.innerHTML="";
  letras.forEach(l=>{
    let b=document.createElement("button"); b.innerText=l;
    b.onclick=function(){ resposta.push(l); atualizar(); }
    area.appendChild(b);
  });
}

function atualizar(){
  let letras=document.querySelectorAll("#tabuleiro .letra");
  for(let i=0;i<letras.length;i++){
    letras[i].innerText = resposta[i] || "_";
  }
}

function apagarLetra(){ resposta.pop(); atualizar(); }

// === Verificar palavra ===
function verificar(){
  let tentativa = resposta.join("");
  if(tentativa.toLowerCase()===palavra.toLowerCase()){
    document.getElementById("mensagem").innerText="🎉 Acertou!";
    document.getElementById("mensagem").innerHTML="";
    faseAtual++;
  if(faseAtual>=fases.length){ trocarTela("vitoria"); }
  else{ abrirFase(faseAtual); }
  } else{
    document.getElementById("mensagem").innerText="❌ Tente novamente";
    resposta=[];
    atualizar();
  }
}
// fun voltar //
function voltarMapa(){
  trocarTela("mapa");
  criarMapa();
}


let lista = frases[p];

function mostrarFrase(personagem){

    let lista = frases[personagem];

    document.getElementById("fala").innerText =
        lista[Math.floor(Math.random()*lista.length)];

}

// Inicializar
menu();

</script>
</body>
</html>
