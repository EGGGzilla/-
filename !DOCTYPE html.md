#   
  
  
  
<!DOCTYPE html>  
<html>  
<head>  
<meta charset="UTF-8">  
<title>Hex Map</title>  
  
<style>  
  
body{  
margin:0;  
background:#111;  
color:white;  
font-family:sans-serif;  
overflow:hidden;  
}  
  
#ui{  
position:fixed;  
top:10px;  
left:10px;  
background:#222;  
padding:10px;  
border-radius:8px;  
z-index:10;  
}  
  
button{  
margin:2px;  
}  
  
canvas{  
display:block;  
}  
  
</style>  
  
</head>  
  
<body>  
  
<div id="ui">  
  
지형<br>  
  
<button onclick="terrain='red'">빨</button>  
<button onclick="terrain='orange'">주</button>  
<button onclick="terrain='yellow'">노</button>  
<button onclick="terrain='green'">초</button>  
<button onclick="terrain='blue'">파</button>  
<button onclick="terrain='navy'">남</button>  
<button onclick="terrain='purple'">보</button>  
  
<br>  
  
<button onclick="mode='paint'">칠하기</button>  
<button onclick="mode='object'">오브젝트</button>  
<button onclick="mode='erase'">지우개</button>  
  
</div>  
  
<canvas id="c"></canvas>  
  
<script>  
  
const canvas = document.getElementById("c")  
const ctx = canvas.getContext("2d")  
  
canvas.width = window.innerWidth  
canvas.height = window.innerHeight  
  
let mapW = 300  
let mapH = 300  
  
let size = 40  
let zoom = 1  
  
let offsetX = 0  
let offsetY = 0  
  
let terrain = "green"  
let mode = "paint"  
  
let tiles = {}  
let objects = {}  
  
function hex(x,y,r){  
  
let a = Math.PI/3  
  
ctx.beginPath()  
  
for(let i=0;i<6;i++){  
  
let px = x + r*Math.cos(a*i)  
let py = y + r*Math.sin(a*i)  
  
if(i==0) ctx.moveTo(px,py)  
else ctx.lineTo(px,py)  
  
}  
  
ctx.closePath()  
  
}  
  
function draw(){  
  
ctx.clearRect(0,0,canvas.width,canvas.height)  
  
ctx.save()  
  
ctx.translate(offsetX,offsetY)  
ctx.scale(zoom,zoom)  
  
for(let q=0;q<mapW;q++){  
  
for(let r=0;r<mapH;r++){  
  
let x = size*1.5*q  
let y = size*Math.sqrt(3)*(r+q/2)  
  
if(x<-200||y<-200||x>canvas.width+200||y>canvas.height+200) continue  
  
let key=q+","+r  
  
let color = tiles[key] || "#333"  
  
hex(x,y,size)  
  
ctx.fillStyle=color  
ctx.fill()  
  
ctx.strokeStyle="#000"  
ctx.stroke()  
  
if(objects[key]){  
  
ctx.fillStyle="white"  
  
ctx.beginPath()  
ctx.arc(x,y,size/3,0,Math.PI*2)  
ctx.fill()  
  
}  
  
}  
  
}  
  
ctx.restore()  
  
}  
  
canvas.onclick=function(e){  
  
let rect = canvas.getBoundingClientRect()  
  
let mx=(e.clientX-rect.left-offsetX)/zoom  
let my=(e.clientY-rect.top-offsetY)/zoom  
  
let q=Math.round(mx/(size*1.5))  
let r=Math.round(my/(size*Math.sqrt(3))-q/2)  
  
let key=q+","+r  
  
if(mode=="paint") tiles[key]=terrain  
if(mode=="object") objects[key]=true  
if(mode=="erase"){  
delete tiles[key]  
delete objects[key]  
}  
  
draw()  
  
}  
  
let dragging=false  
let lastX=0  
let lastY=0  
  
canvas.onmousedown=e=>{  
dragging=true  
lastX=e.clientX  
lastY=e.clientY  
}  
  
canvas.onmouseup=()=>dragging=false  
  
canvas.onmousemove=e=>{  
  
if(!dragging) return  
  
offsetX+=e.clientX-lastX  
offsetY+=e.clientY-lastY  
  
lastX=e.clientX  
lastY=e.clientY  
  
draw()  
  
}  
  
canvas.onwheel=e=>{  
  
zoom+=e.deltaY*-0.001  
  
zoom=Math.min(Math.max(.3,zoom),4)  
  
draw()  
  
}  
  
draw()  
  
</script>  
  
</body>  
</html>  
