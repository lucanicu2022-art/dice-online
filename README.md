<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dice Online</title>

<style>
body{
    margin:0;
    font-family:Arial,sans-serif;
    background:#0f172a;
    color:white;
    text-align:center;
    padding-top:40px;
}

h1{
    font-size:40px;
    margin-bottom:20px;
}

.container{
    display:flex;
    justify-content:center;
    gap:20px;
    margin:40px 0;
    flex-wrap:wrap;
}

.dice{
    width:135px;
    height:135px;
    border-radius:28px;
    position:relative;
    background:#fff;
    box-shadow:0 0 25px rgba(255,255,255,0.15);
    border:3px solid rgba(255,255,255,0.25);
    transition:0.2s;
    overflow:hidden;
}

.dice::before{
    content:"";
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
    width:36px;
    height:36px;
    background:white;
    border-radius:50%;
    box-shadow:
        0 0 10px rgba(255,255,255,0.7),
        0 0 18px rgba(255,255,255,0.3);
}

.rolling{
    filter: blur(1.5px);
}

.bounce{
    animation: bounce 0.25s ease;
}

@keyframes bounce{
    0%{transform:scale(1.1);}
    50%{transform:scale(0.9);}
    100%{transform:scale(1);}
}

button{
    padding:15px 40px;
    font-size:20px;
    border:none;
    border-radius:12px;
    cursor:pointer;
    background:#6366f1;
    color:white;
}

.result{
    margin-top:20px;
    font-size:24px;
    min-height:30px;
}
</style>
</head>

<body>

<h1>🎲 DICE ONLINE</h1>

<div class="container">
    <div class="dice" id="d1"></div>
    <div class="dice" id="d2"></div>
    <div class="dice" id="d3"></div>
    <div class="dice" id="d4"></div>
</div>

<button onclick="roll()" id="btn">ROLL</button>

<div class="result" id="result"></div>

<script>

const colors = [
 {name:"RED",color:"#ff2d55"},
 {name:"ORANGE",color:"#ff9f0a"},
 {name:"YELLOW",color:"#ffd60a"},
 {name:"GREEN",color:"#32d74b"},
 {name:"BLUE",color:"#0a84ff"},
 {name:"PURPLE",color:"#bf5af2"}
];

const dice = [
 document.getElementById("d1"),
 document.getElementById("d2"),
 document.getElementById("d3"),
 document.getElementById("d4")
];

const result = document.getElementById("result");
const btn = document.getElementById("btn");

function rand(){
    return colors[Math.floor(Math.random()*colors.length)];
}

function roll(){

    if(btn.disabled) return;

    btn.disabled = true;
    result.innerHTML = "Rolling... 🎲";

    let counter = 0;

    const interval = setInterval(()=>{

        counter++;

        dice.forEach(d=>{
            d.classList.add("rolling");
        });

        const rotate = (Math.random() - 0.5) * 40;

        dice.forEach(d=>{
            d.style.transform = `scale(1.08) rotate(${rotate}deg)`;
        });

        if(counter > 18){

            clearInterval(interval);
            btn.disabled = false;

            dice.forEach(d=>{
                d.classList.remove("rolling");
                d.classList.add("bounce");
                d.style.transform = "scale(1)";
            });

            const results = dice.map(d=>{
                const c = rand();
                d.style.background = c.color;
                return c.name;
            });

            setTimeout(()=>{
                dice.forEach(d=>d.classList.remove("bounce"));
            },300);

            result.innerHTML = results.join(" | ");
        }

    },60);
}

</script>

</body>
</html>
