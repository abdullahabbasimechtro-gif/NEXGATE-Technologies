# NEXGATE-Technologies
Code for smart visitor and revenue counting system
// Gate counter: ESP32 WROOM + 2x HC-SR501. Wi-Fi "GateCounter", open http://192.168.4.1
#include <WiFi.h>
#include <WebServer.h>
#include <Preferences.h>

const int PIR_OUT = 27, PIR_IN = 26, LED_ENTRY = 18, LED_EXIT = 19;
const unsigned long WINDOW = 4000;

struct Day { uint32_t day, count, revenue, exits; };
struct Data {
  Day d[7];
  uint32_t price, cap, target, pendC, pendR, pendX, hourDay;
  uint16_t hr[24];
  int32_t inside;
} data;

WebServer server(80);
Preferences prefs;
uint32_t baseSec = 0;
int first = 0;
unsigned long firstAt = 0, ledAt = 0, lockAt = 0;
bool lastO = false, lastI = false, locked = false;

void save() { prefs.putBytes("data", &data, sizeof(data)); }
uint32_t nowSec() { return baseSec + millis() / 1000; }
uint32_t today() { return baseSec ? nowSec() / 86400 : 0; }
void defaults() { data = {}; data.price = 1200; data.cap = 50; data.target = 100; }

Day &slot(uint32_t day) {
  Day &s = data.d[day % 7];
  if (s.day != day) s = {day, 0, 0, 0};
  return s;
}

void entry() {
  data.inside++;
  if (baseSec) {
    uint32_t t = today();
    Day &s = slot(t); s.count++; s.revenue += data.price;
    if (data.hourDay != t) { memset(data.hr, 0, sizeof(data.hr)); data.hourDay = t; }
    data.hr[(nowSec() % 86400) / 3600]++;
  } else { data.pendC++; data.pendR += data.price; }
  Serial.println("ENTRY");
  digitalWrite(LED_ENTRY, HIGH); ledAt = millis(); save();
}

void leave() {
  if (data.inside > 0) data.inside--;
  if (baseSec) slot(today()).exits++; else data.pendX++;
  Serial.println("EXIT");
  digitalWrite(LED_EXIT, HIGH); ledAt = millis(); save();
}

const char PAGE[] PROGMEM = R"HTML(<!DOCTYPE html><html><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1"><title>Gate Counter</title><style>
:root{--g:#2dff7a;--c:#27e6e0;color-scheme:dark}
body{margin:0 auto;max-width:480px;padding:14px;background:#030a07;color:#e8fff0;font-family:Verdana,sans-serif;font-size:14px}
header{display:flex;justify-content:space-between;align-items:center;border-bottom:2px solid var(--g);box-shadow:0 8px 14px -10px var(--g);padding-bottom:10px}
h1{font-size:19px;margin:0}h2{font-size:13px;margin:0 0 10px;text-transform:uppercase}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px 0}
.card{background:linear-gradient(160deg,#0b2316,#06120c);border:1px solid #1d7a43;border-radius:12px;padding:12px;box-shadow:0 0 10px #2dff7a22}
section.card{margin-bottom:12px}
.big{display:block;font-size:30px;font-weight:bold;color:var(--g);text-shadow:0 0 10px #2dff7a88;margin-top:6px}
svg{width:100%;display:block}text{fill:#9fc7ae;font-size:10px}
.bar{height:10px;background:#123322;border-radius:5px;overflow:hidden;margin:6px 0 12px}.bar i{display:block;height:100%;background:var(--g);box-shadow:0 0 8px var(--g)}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;background:#1d4a30;margin:0 4px 0 10px}.on{background:var(--c);box-shadow:0 0 8px var(--c)}
label{display:flex;justify-content:space-between;align-items:center;margin:6px 0}
input,button{font:inherit;padding:9px;border-radius:8px;border:1px solid #1d7a43;background:#06120c;color:#e8fff0}input{width:110px}
button{border-color:var(--g);color:var(--g);margin:6px 6px 0 0}
</style></head><body>
<header><h1>GATE COUNTER</h1><span id="live" style="color:var(--c)">● LIVE</span></header>
<div class="grid">
<div class="card">Visitors today<span class="big" id="tc">0</span></div>
<div class="card">Revenue today (Rs)<span class="big" id="tr">0</span></div>
<div class="card">Inside now<span class="big" id="in">0</span></div>
<div class="card">Exits today<span class="big" id="x">0</span></div></div>
<section class="card"><h2>Crowd level: <span id="st">OK</span></h2><div class="bar"><i id="cb"></i></div>
<h2>Daily target: <span id="tp">0%</span></h2><div class="bar"><i id="tb"></i></div></section>
<section class="card"><h2>Visitors by hour (today)</h2><svg id="hc" viewBox="0 0 240 90"></svg></section>
<section class="card"><h2>Last 7 days</h2><svg id="wk" viewBox="0 0 240 90"></svg>
<p>Visitors <b id="wc">0</b> · Revenue Rs <b id="wr">0</b></p></section>
<section class="card"><h2>Sensors</h2><span class="dot" id="s1"></span>PIR 1 outside<span class="dot" id="s2"></span>PIR 2 inside</section>
<section class="card"><h2>Settings</h2>
<label>Ticket price (Rs)<input id="p" type="number" min="0"></label>
<label>Capacity<input id="cap" type="number" min="1"></label>
<label>Daily target<input id="tg" type="number" min="1"></label>
<button onclick="saveSet()">Save</button><button onclick="csv()">Download CSV</button><button id="rb" onclick="resetAll()">Reset totals</button></section>
<script>
const $=i=>document.getElementById(i);
const now=()=>Math.floor(Date.now()/1000)-new Date().getTimezoneOffset()*60;
const date=n=>new Date(n*86400000).toISOString().slice(0,10);
let j,filled=false,armed=false;
function bars(id,v,names,col){const m=Math.max(1,...v),w=240/v.length;
$(id).innerHTML=v.map((n,i)=>`<rect x="${i*w+1}" y="${74-n/m*60}" width="${w-3}" height="${n/m*60+1}" fill="${col}"/>`+
(names[i]!==''?`<text x="${i*w+1}" y="87">${names[i]}</text>`:'')+(n&&v.length<10?`<text x="${i*w+4}" y="${70-n/m*60}">${n}</text>`:'')).join('')}
async function load(){try{j=await(await fetch('/data?t='+now())).json()}catch(e){$('live').textContent='○ OFFLINE';return}
$('live').textContent='● LIVE';for(const k of ['tc','tr','in','x','wc','wr'])$(k).textContent=j[k].toLocaleString();
const c=j.in/j.cap,t=j.tc/j.tg;$('st').textContent=c>=1?'FULL':c>=.8?'Almost full':'OK';
$('cb').style.width=Math.min(100,c*100)+'%';$('cb').style.background=c>=1?'#ff4d4d':c>=.8?'#ffc940':'#2dff7a';
$('tb').style.width=Math.min(100,t*100)+'%';$('tp').textContent=Math.round(t*100)+'%';
bars('hc',j.h,j.h.map((_,i)=>i%6?'':i+':00'),'#2dff7a');
bars('wk',j.w,j.w.map((_,i)=>date(j.day-6+i).slice(8)),'#27e6e0');
$('s1').className='dot'+(j.s1?' on':'');$('s2').className='dot'+(j.s2?' on':'');
if(!filled){$('p').value=j.p;$('cap').value=j.cap;$('tg').value=j.tg;filled=true}}
async function saveSet(){await fetch(`/set?p=${$('p').value}&cap=${$('cap').value}&tg=${$('tg').value}`,{method:'POST'});filled=false;load()}
function csv(){if(!j)return;const rows=['date,visitors,revenue_pkr',...j.w.map((n,i)=>`${date(j.day-6+i)},${n},${j.r[i]}`)];
const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([rows.join('\n')],{type:'text/csv'}));a.download='gate_report.csv';a.click()}
async function resetAll(){if(!armed){armed=true;$('rb').textContent='Tap again to erase';setTimeout(()=>{armed=false;$('rb').textContent='Reset totals'},3000);return}
armed=false;$('rb').textContent='Reset totals';await fetch('/reset',{method:'POST'});load()}
load();setInterval(load,1000);
</script></body></html>)HTML";

void sendData() {
  if (server.hasArg("t")) {
    baseSec = strtoul(server.arg("t").c_str(), nullptr, 10) - millis() / 1000;
    if (data.pendC || data.pendX) {
      Day &s = slot(today()); s.count += data.pendC; s.revenue += data.pendR; s.exits += data.pendX;
      data.pendC = data.pendR = data.pendX = 0; save();
    }
  }
  uint32_t t = today(), tc = 0, tr = 0, x = 0, wc = 0, wr = 0;
  String w, r, h;
  for (int k = 6; k >= 0; k--) {
    Day &s = data.d[(t - k) % 7];
    bool ok = s.day == t - k;
    uint32_t c = ok ? s.count : 0, v = ok ? s.revenue : 0;
    wc += c; wr += v;
    w += String(c) + (k ? "," : ""); r += String(v) + (k ? "," : "");
    if (k == 0 && ok) { tc = c; tr = v; x = s.exits; }
  }
  for (int i = 0; i < 24; i++) h += String(data.hourDay == t ? data.hr[i] : 0) + (i < 23 ? "," : "");
  String j = "{\"tc\":" + String(tc) + ",\"tr\":" + tr + ",\"x\":" + x + ",\"in\":" + data.inside +
    ",\"wc\":" + wc + ",\"wr\":" + wr + ",\"p\":" + data.price + ",\"cap\":" + data.cap +
    ",\"tg\":" + data.target + ",\"s1\":" + digitalRead(PIR_OUT) + ",\"s2\":" + digitalRead(PIR_IN) +
    ",\"day\":" + t + ",\"w\":[" + w + "],\"r\":[" + r + "],\"h\":[" + h + "]}";
  server.send(200, "application/json", j);
}

void setSettings() {
  if (server.arg("p").length()) data.price = server.arg("p").toInt();
  if (server.arg("cap").toInt() > 0) data.cap = server.arg("cap").toInt();
  if (server.arg("tg").toInt() > 0) data.target = server.arg("tg").toInt();
  save(); server.send(200);
}

void resetTotals() {
  uint32_t p = data.price, c = data.cap, t = data.target;
  defaults(); data.price = p; data.cap = c; data.target = t;
  save(); server.send(200);
}

void setup() {
  Serial.begin(115200);
  pinMode(PIR_OUT, INPUT_PULLDOWN); pinMode(PIR_IN, INPUT_PULLDOWN);
  pinMode(LED_ENTRY, OUTPUT); pinMode(LED_EXIT, OUTPUT);
  prefs.begin("gate");
  if (prefs.getBytesLength("data") != sizeof(data)) defaults();
  else prefs.getBytes("data", &data, sizeof(data));
  WiFi.softAP("GateCounter", "counter123");
  server.on("/", [] { server.send_P(200, "text/html", PAGE); });
  server.on("/data", sendData);
  server.on("/set", HTTP_POST, setSettings);
  server.on("/reset", HTTP_POST, resetTotals);
  server.begin();
  Serial.println("Warming up PIRs, wait 30 s...");
  while (millis() < 30000) { server.handleClient(); delay(5); }
  Serial.println("Ready. Open http://192.168.4.1");
}

void loop() {
  server.handleClient();
  unsigned long m = millis();
  bool o = digitalRead(PIR_OUT), i = digitalRead(PIR_IN);
  bool riseO = o && !lastO, riseI = i && !lastI;
  if (o != lastO || i != lastI) Serial.printf("PIR1(D27)=%d  PIR2(D26)=%d\n", o, i);
  lastO = o; lastI = i;

  if (locked) { if (m - lockAt > 500) locked = false; }
  else {
    if (first && m - firstAt > WINDOW) first = 0;
    if (riseO && riseI) first = 0;
    else if (riseO) {
      if (first == 2) { leave(); first = 0; locked = true; lockAt = m; }
      else { first = 1; firstAt = m; }
    } else if (riseI) {
      if (first == 1) { entry(); first = 0; locked = true; lockAt = m; }
      else { first = 2; firstAt = m; }
    }
  }
  if (m - ledAt > 200) { digitalWrite(LED_ENTRY, LOW); digitalWrite(LED_EXIT, LOW); }
}
