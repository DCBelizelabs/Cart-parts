<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My Parts Inventory</title>
<style>
*{box-sizing:border-box;font-family:Arial}
body{background:#0a0a0a;color:#fff;padding:15px}
h1{text-align:center;color:#00c853}
input,select{width:100%;padding:12px;margin:6px 0;border-radius:8px;border:none;font-size:16px}
button{width:100%;padding:13px;border:none;border-radius:8px;background:#00c853;color:#fff;font-size:17px;font-weight:bold;margin-top:6px}
.card{background:#1a1a1a;padding:12px;border-radius:10px;margin-top:10px;display:flex;justify-content:space-between;align-items:center}
.card b{font-size:17px}
.small{color:#aaa;font-size:13px}
.qty{font-size:20px;font-weight:bold;color:#00ff88}
.minus,.plus{width:38px;padding:8px;background:#333;border-radius:8px;margin:0 3px}
.del{background:#ff1744;width:100%;margin-top:8px;padding:8px}
</style>
</head>
<body>
<h1>MY PARTS</h1>

<input id="search" placeholder="🔍 Type part name to check..." oninput="show()">

<hr>

<input id="name" placeholder="Part Name - e.g. Brake Pads">
<input id="car" placeholder="Car - e.g. Toyota Hilux 2018">
<input id="qty" type="number" placeholder="Quantity" value="1">
<input id="price" placeholder="Price - e.g. $85">
<button onclick="addPart()">+ ADD PART</button>

<div id="list"></div>

<script>
let parts = JSON.parse(localStorage.getItem('parts')||'[]');
function save(){ localStorage.setItem('parts', JSON.stringify(parts)); show(); }
function addPart(){
  let n = document.getElementById('name').value.trim();
  if(!n) return alert('Type part name');
  parts.push({
    name:n,
    car:document.getElementById('car').value,
    qty:parseInt(document.getElementById('qty').value)||1,
    price:document.getElementById('price').value
  });
  document.getElementById('name').value='';
  document.getElementById('car').value='';
  document.getElementById('price').value='';
  save();
}
function show(){
  let q = document.getElementById('search').value.toLowerCase();
  let list = document.getElementById('list');
  list.innerHTML = '';
  let filtered = parts.filter(p => p.name.toLowerCase().includes(q) || p.car.toLowerCase().includes(q));
  if(filtered.length==0 && q) list.innerHTML = '<p style="text-align:center;color:#ff5252;margin-top:15px">❌ NOT AVAILABLE</p>';
  filtered.forEach((p,i)=>{
    let realIndex = parts.indexOf(p);
    list.innerHTML += `<div class="card">
      <div><b>${p.name}</b><br><span class="small">${p.car} - $${p.price}</span></div>
      <div style="text-align:right">
        <span class="qty">${p.qty} left</span><br>
        <button class="minus" onclick="change(${realIndex},-1)">-</button>
        <button class="plus" onclick="change(${realIndex},1)">+</button>
      </div>
    </div>
    <button class="del" onclick="removePart(${realIndex})">Delete</button>`;
  });
}
function change(i,d){ parts[i].qty+=d; if(parts[i].qty<0) parts[i].qty=0; save(); }
function removePart(i){ if(confirm('Delete this part?')){ parts.splice(i,1); save(); } }
show();
</script>
</body>
</html>
