<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OG LORDS Editor</title>

<script src="https://html2canvas.hertzen.com/dist/html2canvas.min.js"></script>

<style>

body{
    margin:0;
    background:#111;
    font-family:Arial,sans-serif;
    color:white;
    text-align:center;
}

.toolbar{
    position:sticky;
    top:0;
    background:#111;
    padding:12px;
    z-index:1000;
}

button{
    padding:12px 20px;
    border:none;
    border-radius:10px;
    margin:5px;
    background:#7b1cff;
    color:white;
    font-size:16px;
    cursor:pointer;
}

button:hover{
    opacity:0.9;
}

#board{
    width:1280px;
    height:1280px;
    margin:auto;
    position:relative;
    background:url("1000078864.png") center center no-repeat;
    background-size:cover;
}

.column{
    position:absolute;
    top:405px;
    width:570px;
    display:flex;
    flex-direction:column;
    gap:8px;
}

.left{
    left:34px;
}

.right{
    right:34px;
}

.row{
    height:42px;
    display:flex;
    align-items:center;
}

.name{
    width:280px;
    margin-left:72px;
}

.small{
    width:45px;
    margin-left:34px;
}

.total{
    width:45px;
    margin-left:15px;
    font-size:20px;
    font-weight:bold;
    color:#ffcc00;
    text-align:center;
}

input{
    width:100%;
    border:none;
    background:transparent;
    color:white;
    font-weight:bold;
    font-size:18px;
    text-align:center;
}

input:focus{
    outline:none;
}

.name input{
    text-align:left;
    padding-left:5px;
}

@media(max-width:1300px){

    #board{
        transform:scale(0.72);
        transform-origin:top center;
    }

    body{
        overflow-x:auto;
    }
}

</style>
</head>

<body>

<div class="toolbar">
    <button onclick="sortTeams()">Sort Rankings</button>
    <button onclick="downloadImage()">Download PNG</button>
</div>

<div id="board">
    <div class="column left" id="left"></div>
    <div class="column right" id="right"></div>
</div>

<script>

let teams=[];

for(let i=1;i<=24;i++){
    teams.push({
        name:"TEAM "+i,
        p:0,
        k:0,
        t:0
    });
}

function draw(){

    left.innerHTML="";
    right.innerHTML="";

    teams.forEach((team,index)=>{

        team.t = Number(team.p) + Number(team.k);

        let row=document.createElement("div");

        row.className="row";

        row.innerHTML=`
        <div class="name">
            <input
            value="${team.name}"
            onchange="teams[${index}].name=this.value">
        </div>

        <div class="small">
            <input type="number"
            value="${team.p}"
            onchange="teams[${index}].p=this.value;draw()">
        </div>

        <div class="small">
            <input type="number"
            value="${team.k}"
            onchange="teams[${index}].k=this.value;draw()">
        </div>

        <div class="total">${team.t}</div>
        `;

        if(index<12){
            left.appendChild(row);
        }else{
            right.appendChild(row);
        }

    });

}

function sortTeams(){

    teams.sort((a,b)=>{

        let totalA = Number(a.p)+Number(a.k);
        let totalB = Number(b.p)+Number(b.k);

        if(totalB !== totalA){
            return totalB-totalA;
        }

        return b.k-a.k;

    });

    draw();

}

function downloadImage(){

    html2canvas(document.getElementById("board"),{
        scale:2,
        useCORS:true
    }).then(canvas=>{

        let link=document.createElement("a");

        link.download="OG_LORDS_SCOREBOARD.png";

        link.href=canvas.toDataURL("image/png");

        link.click();

    });

}

draw();

</script>

</body>
</html>
