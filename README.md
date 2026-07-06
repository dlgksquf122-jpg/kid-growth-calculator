# kid-growth-calculator
Interactive child height prediction and growth tracking web application.
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>우리 아이 성장센터</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Pretendard,Arial,sans-serif;
}

body{
background:#eef4ff;
padding:30px;
}

.container{
max-width:720px;
margin:auto;
background:white;
padding:25px;
border-radius:18px;
box-shadow:0 10px 30px rgba(0,0,0,.12);
}

h1{
text-align:center;
margin-bottom:25px;
color:#1976d2;
}

.card{
background:#f7fbff;
padding:18px;
border-radius:14px;
margin-bottom:18px;
}

label{
display:block;
margin-top:12px;
font-weight:bold;
}

input,select{
width:100%;
padding:11px;
margin-top:5px;
border:1px solid #ccc;
border-radius:8px;
font-size:15px;
}

button{
width:100%;
margin-top:25px;
padding:15px;
font-size:18px;
background:#1976d2;
color:white;
border:none;
border-radius:10px;
cursor:pointer;
}

button:hover{
background:#1565c0;
}

.progress{
height:18px;
background:#ddd;
border-radius:20px;
overflow:hidden;
margin-top:10px;
}

.bar{
height:100%;
width:0%;
background:#4caf50;
transition:.6s;
}

.result{
margin-top:25px;
padding:20px;
background:#edf8ff;
border-radius:15px;
display:none;
}

.score{
font-size:40px;
color:#1976d2;
font-weight:bold;
}

.grid{
display:grid;
grid-template-columns:1fr 1fr;
gap:12px;
margin-top:15px;
}

.box{
background:white;
padding:15px;
border-radius:10px;
text-align:center;
box-shadow:0 2px 8px rgba(0,0,0,.05);
}

footer{
text-align:center;
margin-top:20px;
font-size:13px;
color:#777;
}

@media(max-width:600px){
.grid{
grid-template-columns:1fr;
}
}
</style>
</head>

<body>

<div class="container">

<h1>📏 우리 아이 성장센터</h1>

<div class="card">

<label>아이 이름</label>
<input id="name">

<label>성별</label>
<select id="gender">
<option value="boy">남아</option>
<option value="girl">여아</option>
</select>

<label>나이</label>
<input type="number" id="age">

<label>현재 키(cm)</label>
<input type="number" id="height">

<label>현재 몸무게(kg)</label>
<input type="number" id="weight">

<label>아빠 키(cm)</label>
<input type="number" id="father">

<label>엄마 키(cm)</label>
<input type="number" id="mother">

<label>평균 수면시간</label>
<select id="sleep">
<option value="40">6시간 이하</option>
<option value="70">7시간</option>
<option value="100">8시간 이상</option>
</select>

<label>운동</label>
<select id="exercise">
<option value="40">거의 안함</option>
<option value="70">주2~3회</option>
<option value="100">거의 매일</option>
</select>

<label>채소/단백질 섭취</label>
<select id="food">
<option value="40">부족</option>
<option value="70">보통</option>
<option value="100">충분</option>
</select>

<button onclick="calc()">성장 분석하기</button>

</div>

<div class="result" id="result">

<h2 id="title"></h2>

<div class="grid">

<div class="box">
예상 성인 키
<div class="score" id="pred"></div>
</div>

<div class="box">
BMI
<div class="score" id="bmi"></div>
</div>

</div>

<br>

생활습관 점수

<div class="progress">
<div class="bar" id="bar"></div>
</div>

<p id="scoreText"></p>

<br>

<div id="comment"></div>

</div>

<footer>

※ 본 결과는 참고용이며 의료적 진단이 아닙니다.

</footer>

</div>

<script>

window.onload=()=>{

let data=JSON.parse(localStorage.getItem("growth"));

if(!data)return;

Object.keys(data).forEach(id=>{

let el=document.getElementById(id);

if(el) el.value=data[id];

});

}

function calc(){

let name=document.getElementById("name").value;

let gender=document.getElementById("gender").value;

let age=parseFloat(document.getElementById("age").value);

let h=parseFloat(document.getElementById("height").value);

let w=parseFloat(document.getElementById("weight").value);

let f=parseFloat(document.getElementById("father").value);

let m=parseFloat(document.getElementById("mother").value);

if(!name||!age||!h||!w||!f||!m){

alert("모든 값을 입력해주세요.");

return;

}

let predict=gender=="boy"
?(f+m+13)/2
:(f+m-13)/2;

let bmi=(w/((h/100)*(h/100))).toFixed(1);

let score=(
Number(sleep.value)+
Number(exercise.value)+
Number(food.value))/3;

document.getElementById("bar").style.width=score+"%";

document.getElementById("scoreText").innerHTML=
"<b>"+Math.round(score)+"점</b>";

let comment="";

if(score>=90)
comment="🌟 성장 습관이 매우 좋습니다.";

else if(score>=70)
comment="👍 좋은 생활습관입니다.";

else
comment="⚠ 수면과 운동 습관을 개선하면 도움이 될 수 있습니다.";

document.getElementById("comment").innerHTML=comment;

document.getElementById("pred").innerHTML=
predict.toFixed(1)+"cm";

document.getElementById("bmi").innerHTML=bmi;

document.getElementById("title").innerHTML=
name+"의 성장 분석";

document.getElementById("result").style.display="block";

localStorage.setItem("growth",

JSON.stringify({

name:name,

gender:gender,

age:age,

height:h,

weight:w,

father:f,

mother:m,

sleep:sleep.value,

exercise:exercise.value,

food:food.value

}));

}

</script>

</body>
</html>
