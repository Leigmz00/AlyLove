<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>will you be my valentine?</title>

<style>
body{
  margin:0;
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  background:#f6efe7;
  font-family:"Comic Sans MS","Bradley Hand","Segoe Script",cursive;
  overflow:hidden;
  padding:1rem
}

/* Lace Border Effect */
#lace{
  padding:12px;
  border-radius:34px;
  background:
    repeating-radial-gradient(circle at top left,#e6cfc2 0 4px,transparent 5px 10px),
    repeating-radial-gradient(circle at top right,#e6cfc2 0 4px,transparent 5px 10px),
    repeating-radial-gradient(circle at bottom left,#e6cfc2 0 4px,transparent 5px 10px),
    repeating-radial-gradient(circle at bottom right,#e6cfc2 0 4px,transparent 5px 10px);
}

#box{
  background:#fffaf4;
  padding:2.2rem 1.7rem;
  border-radius:28px;
  box-shadow:0 18px 40px rgba(180,140,100,.25);
  text-align:center;
  width:100%;
  max-width:360px;
  position:relative;
  z-index:2
}

h1{color:#c97c5d;font-size:1.6rem}

button{
  padding:14px 28px;
  font-size:1.05rem;
  border:0;
  border-radius:40px;
  font-weight:bold;
  cursor:pointer;
  margin:10px;
  font-family:inherit
}

#yes{background:#e8b7a6;color:#fff}
#no{
  background:#f1d5c9;
  color:#fff;
  position:absolute
}

.heart{
  position:absolute;
  bottom:-40px;
  animation:float 4s linear forwards,pulse 1.8s ease-in-out infinite;
  pointer-events:none
}
.sparkle{
  position:absolute;
  animation:spark 1s ease-out forwards;
  pointer-events:none
}

@keyframes float{
  to{transform:translateY(-110vh);opacity:0}
}
@keyframes spark{
  to{transform:translateY(-40px) scale(1.4);opacity:0}
}
@keyframes pulse{
  0%,100%{transform:scale(1)}
  50%{transform:scale(1.15)}
}
</style>
</head>

<body>
<div id="lace">
  <div id="box">
    <div style="font-size:2.5rem">🎀🤍🕊️</div>
    <h1>Will you be my Valentine, My Wife? ♡</h1>
    <button id="yes">YES 🤍</button>
    <button id="no">NO ☁️</button>
  </div>
</div>

<script>
const yes=document.getElementById("yes"),
no=document.getElementById("no"),
box=document.getElementById("box");

function heart(){
  const h=document.createElement("div");
  h.className="heart";
  h.textContent="🤍";
  h.style.left=Math.random()*100+"vw";
  h.style.fontSize=14+Math.random()*16+"px";
  document.body.appendChild(h);
  setTimeout(()=>h.remove(),4000)
}
setInterval(heart,1100);

function sparkle(x,y){
  const s=document.createElement("div");
  s.className="sparkle";
  s.textContent="✨";
  s.style.left=x+"px";
  s.style.top=y+"px";
  document.body.appendChild(s);
  setTimeout(()=>s.remove(),1000)
}
document.addEventListener("touchstart",e=>{
  const t=e.touches[0];
  sparkle(t.clientX,t.clientY)
});
document.addEventListener("click",e=>{
  sparkle(e.clientX,e.clientY)
});

function moveNo(){
  const x=Math.random()*(box.offsetWidth-90);
  const y=Math.random()*(box.offsetHeight-60);
  no.style.left=x+"px";
  no.style.top=y+"px";
}
no.addEventListener("mouseenter",moveNo);
no.addEventListener("touchstart",moveNo);

yes.onclick=()=>{
  box.innerHTML=`
    <div style="font-size:3.5rem">🎀💐🤍</div>
    <h1>Forever us ♡</h1>
    <p style="color:#c97c5d;line-height:1.6">
      My Wife, you are my gentle place,
      my favorite thought, my always 🌷
    </p>
    <p style="font-weight:bold;color:#b86b4c;font-size:1.1rem">
      Forever yours ♡
    </p>
    <div style="font-size:2rem">🧸☁️🎀</div>
  `;
  for(let i=0;i<80;i++)setTimeout(heart,i*30)
};
</script>
</body>
</html>
