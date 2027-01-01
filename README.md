# Paramotor-ai-dashboard-
Personal ai powered paramotor flight 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Paramotor AI Command Center</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090f19;color:#e8edf5;font-family:Arial,sans-serif}
header{padding:24px 18px;background:#101c2d;border-bottom:1px solid #263b55}
h1{font-size:23px;margin:0;color:#48baff}
.sub{color:#91a6bd;font-size:12px;margin-top:7px}
main{padding:18px;max-width:900px;margin:auto}
.demo{background:#493719;color:#ffd58b;border:1px solid #80602a;padding:11px;border-radius:9px;font-size:12px;margin-bottom:17px}
h2{font-size:16px;margin:24px 0 13px}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:11px}
.card{background:#121f31;border:1px solid #263d59;border-radius:12px;padding:15px}
.metric{font-size:25px;font-weight:bold;margin:9px 0 5px}
.caption{font-size:12px;color:#92a6bd}
.blue{color:#49baff}
.green{color:#55d6a1}
.flights{width:100%;border-collapse:collapse;font-size:13px}
.flights td{padding:13px 5px;border-bottom:1px solid #26364b}
.flights th{text-align:left;color:#91a6bd;font-weight:normal;padding:8px 5px}
button{background:#147ab6;color:white;border:0;padding:12px 16px;border-radius:8px;font-size:14px;margin:5px 4px 5px 0}
button.secondary{background:#243750}
input{width:100%;background:#0b1523;border:1px solid #344b65;color:white;padding:12px;border-radius:8px;margin:7px 0}
.panel{background:#121f31;border:1px solid #263d59;border-radius:12px;padding:16px;margin-top:12px}
#answer{white-space:pre-wrap;color:#c8d7e8;font-size:14px;line-height:1.5;margin-top:12px}
footer{text-align:center;color:#70849a;font-size:11px;padding:30px}
@media(min-width:650px){.grid{grid-template-columns:repeat(4,1fr)}}
</style>
</head>
<body>
<header>
  <h1>PARAMOTOR AI</h1>
  <div class="sub">FLIGHT COMMAND CENTER · PERSONAL AVIATION ANALYTICS</div>
</header>
<main>
  <div class="demo">DEMO MODE · Sample figures below are not your actual Gaggle records.</div>

  <h2>Flight overview</h2>
  <div class="grid">
    <div class="card"><div class="caption">TOTAL FLIGHT TIME</div><div class="metric blue">--</div><div class="caption">Awaiting Gaggle data</div></div>
    <div class="card"><div class="caption">TOTAL FLIGHTS</div><div class="metric">--</div><div class="caption">Awaiting Gaggle data</div></div>
    <div class="card"><div class="caption">TOTAL DISTANCE</div><div class="metric">--</div><div class="caption">Miles flown</div></div>
    <div class="card"><div class="caption">LONGEST FLIGHT</div><div class="metric green">--</div><div class="caption">Flight duration</div></div>
  </div>

  <h2>Flight history</h2>
  <div class="panel">
    <p class="caption">Your Gaggle flights will appear here once connected.</p>
    <table class="flights">
      <thead><tr><th>DATE</th><th>DURATION</th><th>DISTANCE</th></tr></thead>
      <tbody><tr><td colspan="3" class="caption">No flight records loaded yet.</td></tr></tbody>
    </table>
  </div>

  <h2>AI flight analyst</h2>
  <div class="panel">
    <div class="caption">Ask questions about your flying once your flight history is connected.</div>
    <input id="question" placeholder="Example: Compare my last 10 flights">
    <button onclick="ask()">Ask flight analyst</button>
    <button class="secondary" onclick="document.getElementById('question').value='Show my flight statistics'">Example question</button>
    <div id="answer"></div>
  </div>

  <h2>Fuel calculator</h2>
  <div class="panel">
    <label class="caption">Fuel consumption (gallons per hour)</label>
    <input id="fuel" type="number" step="0.1" placeholder="Enter gallons per hour">
    <label class="caption">Flight duration (hours)</label>
    <input id="hours" type="number" step="0.1" placeholder="Enter flight duration">
    <button onclick="calculate()">Calculate fuel usage</button>
    <div id="fuelResult" class="metric green"></div>
  </div>

  <h2>Connection status</h2>
  <div class="card">
    <p class="caption">Gaggle API</p>
    <div class="metric">Not connected</div>
    <p class="caption">Secure server connection will be added in the next stage.</p>
    <p class="caption">OpenAI AI analysis will also be connected in the next stage.</p>
  </div>
</main>
<footer>PARAMOTOR AI COMMAND CENTER · PERSONAL FLIGHT DATA</footer>
<script>
function calculate(){
 const f=Number(document.getElementById('fuel').value);
 const h=Number(document.getElementById('hours').value);
 if(f<=0||h<=0){document.getElementById('fuelResult').textContent='Enter both values';return}
 document.getElementById('fuelResult').textContent=(f*h).toFixed(2)+' gallons estimated';
}
function ask(){
 document.getElementById('answer').textContent=
 'Your Gaggle flight records are not connected yet. Once connected, I can analyze your actual flights and answer this question using your recorded data.';
}
</script>
</body>
</html>
