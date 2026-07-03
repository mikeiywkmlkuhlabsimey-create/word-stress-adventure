#   
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Word Stress Game</title>  
  
<style>  
body{  
  font-family: Arial;  
  text-align:center;  
  background:#0f172a;  
  color:white;  
}  
  
#box button{  
  margin:5px;  
  padding:10px 14px;  
  font-size:18px;  
  border-radius:10px;  
  border:none;  
  cursor:pointer;  
  background:#334155;  
  color:white;  
}  
  
button{  
  margin-top:10px;  
  padding:10px 20px;  
  border:none;  
  border-radius:10px;  
  cursor:pointer;  
  background:#3b82f6;  
  color:white;  
}  
</style>  
</head>  
  
<body>  
  
<h1>🔥 WORD STRESS GAME</h1>  
<h2 id="level">LEVEL A1</h2>  
  
<div id="box"></div>  
  
<button onclick="next()">NEXT</button>  
<p>SCORE: <span id="score">0</span></p>  
  
<script>  
const GAME = {  
  A1: [  
    {w:"TA-BLE",a:0},  
    {w:"WA-TER",a:0},  
    {w:"DOC-TOR",a:0},  
    {w:"CHICK-EN",a:0},  
    {w:"PIZ-ZA",a:0}  
  ],  
  A2: [  
    {w:"FA-MI-LY",a:0},  
    {w:"E-LE-PHANT",a:1},  
    {w:"COM-PU-TER",a:1},  
    {w:"BA-NA-NA",a:1},  
    {w:"BEAU-TI-FUL",a:1}  
  ],  
  B1: [  
    {w:"IM-POR-TANT",a:1},  
    {w:"ED-U-CA-TION",a:2},  
    {w:"COM-MU-NI-CATE",a:3},  
    {w:"IN-FOR-MA-TION",a:2},  
    {w:"OR-GA-NI-ZA-TION",a:3}  
  ]  
};  
  
let levels=["A1","A2","B1"];  
let li=0, qi=0, score=0;  
  
function load(){  
  let q=GAME[levels[li]][qi];  
  document.getElementById("level").innerText="LEVEL "+levels[li];  
  
  let box=document.getElementById("box");  
  box.innerHTML="";  
  
  q.w.split("-").forEach((p,i)=>{  
    let b=document.createElement("button");  
    b.innerText=p;  
  
    b.onclick=()=>{  
      if(i===q.a){  
        score++;  
        document.getElementById("score").innerText=score;  
      }  
    };  
  
    box.appendChild(b);  
  });  
}  
  
function next(){  
  qi++;  
  if(qi>=GAME[levels[li]].length){  
    li++; qi=0;  
  
    if(li>=levels.length){  
      alert("FINISH SCORE: "+score);  
      return;  
    }  
  }  
  load();  
}  
  
load();  
</script>  
  
</body>  
</html>  
