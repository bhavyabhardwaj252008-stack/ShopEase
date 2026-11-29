# ShopEase
E-Commerce Website

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>ShopEase | Shop online, delivered fast</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="Ecommerce.css">
</head>
<body>
  <header class="site-header">
    <a href="#" class="brand">ShopEase</a>
    <button class="cart-btn" id="openCart" aria-label="Open cart">
      Cart <span class="badge" id="cartCount">0</span>
    </button>
  </header>

  <section class="hero">
    <h1>Order today. Get it at your door tomorrow.</h1>
    <form class="search" id="searchForm" role="search">
      <label for="search" class="sr">Search products</label>
      <input id="search" type="search" placeholder="Search headphones, books, kurtas…" autocomplete="off">
    </form>
    <p class="hero-note">Free standard delivery on orders above ₹499</p>
  </section>

  <main>
    <div class="toolbar">
      <div class="chips" id="chips" role="group" aria-label="Categories"></div>
      <label class="sort">Sort by
        <select id="sort">
          <option value="featured">Featured</option>
          <option value="low">Price: low to high</option>
          <option value="high">Price: high to low</option>
          <option value="rating">Top rated</option>
        </select>
      </label>
    </div>
    <p class="result-info" id="resultInfo" aria-live="polite"></p>
    <div class="grid" id="grid"></div>
    <div class="empty" id="empty" hidden>
      <p>No products match your search.</p>
      <button class="btn ghost" id="clearFilters">Clear search and filters</button>
    </div>
  </main>

  <footer class="site-footer">ShopEase · CSE102 Capstone Project 2026-27</footer>

  <div class="overlay" id="overlay" hidden></div>
  <aside class="drawer" id="drawer" aria-label="Shopping cart" aria-hidden="true">
    <div class="drawer-head">
      <h2>Your cart</h2>
      <button class="icon-btn" id="closeCart" aria-label="Close cart">✕</button>
    </div>
    <ul class="cart-list" id="cartList"></ul>
    <p class="cart-empty" id="cartEmpty">Your cart is empty. Add something you like.</p>
    <div class="drawer-foot">
      <div class="row"><span>Subtotal</span><strong id="subtotal">₹0</strong></div>
      <button class="btn" id="checkoutBtn" disabled>Choose delivery</button>
    </div>
  </aside>

  <dialog id="checkout">
    <form id="orderForm" novalidate>
      <div class="drawer-head">
        <h2>Delivery details</h2>
        <button type="button" class="icon-btn" data-close aria-label="Close">✕</button>
      </div>
      <div class="fields">
        <label>Full name<input name="name" required minlength="3" autocomplete="name"><small class="err"></small></label>
        <label>Phone<input name="phone" required inputmode="numeric" maxlength="10" placeholder="10-digit mobile number" autocomplete="tel"><small class="err"></small></label>
        <label class="wide">Address<textarea name="address" rows="2" required minlength="8" autocomplete="street-address"></textarea><small class="err"></small></label>
        <label>PIN code<input name="pin" required inputmode="numeric" maxlength="6" placeholder="6 digits"><small class="err"></small></label>
      </div>
      <fieldset class="methods">
        <legend>Delivery method</legend>
        <label class="method"><input type="radio" name="method" value="standard" checked><span><b>Standard</b> · 3–5 days<em id="stdFee"></em></span></label>
        <label class="method"><input type="radio" name="method" value="express"><span><b>Express</b> · Next day<em>₹99</em></span></label>
        <label class="method"><input type="radio" name="method" value="pickup"><span><b>Store pickup</b> · Ready in 2 hours<em>Free</em></span></label>
      </fieldset>
      <div class="summary">
        <div class="row"><span>Subtotal</span><span id="sSub"></span></div>
        <div class="row"><span>Delivery</span><span id="sDel"></span></div>
        <div class="row total"><span>Total</span><strong id="sTotal"></strong></div>
      </div>
      <button class="btn" type="submit">Place order</button>
    </form>
  </dialog>

  <dialog id="done">
    <div class="done-box">
      <h2>Order placed</h2>
      <p id="doneMsg"></p>
      <button class="btn" data-close>Keep shopping</button>
    </div>
  </dialog>

  <div class="toast" id="toast" role="status" aria-live="polite"></div>
  <script src="Ecommerce.js"></script>
</body>
</html>

:root{
  --paper:#f4f6f1; --card:#fff; --ink:#15211f; --muted:#5d6b68;
  --brand:#0e6b5c; --brand-dark:#0a4f44; --accent:#f2b705; --line:#dde3dc; --danger:#b3261e;
  --r:14px;
}
*{box-sizing:border-box;margin:0}
body{font-family:"Bricolage Grotesque",system-ui,sans-serif;background:var(--paper);color:var(--ink);line-height:1.5}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer}

.site-header{position:sticky;top:0;z-index:20;display:flex;justify-content:space-between;align-items:center;padding:.8rem 1.25rem;background:var(--brand-dark);color:#fff}
.brand{font-weight:800;font-size:1.5rem;color:#fff;text-decoration:none;letter-spacing:-.02em}
.cart-btn{background:var(--accent);color:var(--ink);border:0;border-radius:999px;padding:.45rem 1rem;font-weight:600;display:flex;gap:.5rem;align-items:center}
.badge{background:var(--ink);color:#fff;border-radius:999px;min-width:1.5rem;padding:0 .4rem;text-align:center;font-size:.85rem}
.badge.bump{animation:bump .3s}
@keyframes bump{50%{transform:scale(1.35)}}

.hero{background:var(--brand);color:#fff;padding:3rem 1.25rem 2.5rem;text-align:left}
.hero>*{max-width:760px;margin-inline:auto}
.hero h1{font-size:clamp(2rem,6vw,3.6rem);line-height:1.05;font-weight:800;letter-spacing:-.03em;margin-bottom:1.5rem}
.search input{width:100%;padding:1rem 1.2rem;border-radius:var(--r);border:0;font-size:1.05rem;color:var(--ink)}
.hero-note{margin-top:.8rem;opacity:.85;font-size:.95rem}

main{max-width:1180px;margin:0 auto;padding:1.5rem 1.25rem 3rem}
.toolbar{display:flex;flex-wrap:wrap;gap:1rem;justify-content:space-between;align-items:center}
.chips{display:flex;gap:.5rem;overflow-x:auto;padding-bottom:.25rem}
.chip{white-space:nowrap;border:1.5px solid var(--line);background:var(--card);border-radius:999px;padding:.4rem 1rem}
.chip[aria-pressed="true"]{background:var(--ink);color:#fff;border-color:var(--ink)}
.sort{display:flex;gap:.5rem;align-items:center;color:var(--muted)}
.sort select{padding:.4rem .6rem;border-radius:8px;border:1.5px solid var(--line);background:var(--card)}
.result-info{margin:1rem 0;color:var(--muted)}

.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:1.1rem}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--r);overflow:hidden;display:flex;flex-direction:column}
.thumb{font-size:4rem;display:grid;place-items:center;height:140px}
.card-body{padding:1rem;display:flex;flex-direction:column;gap:.35rem;flex:1}
.card h3{font-size:1.05rem;font-weight:600;line-height:1.25}
.meta{color:var(--muted);font-size:.9rem}
.price{font-size:1.3rem;font-weight:800;margin-top:auto}
.price s{font-weight:400;color:var(--muted);font-size:.9rem;margin-left:.4rem}
.btn{background:var(--brand);color:#fff;border:0;border-radius:10px;padding:.7rem 1.2rem;font-weight:600;width:100%}
.btn:hover:not(:disabled){background:var(--brand-dark)}
.btn:disabled{background:#b9c4c0;cursor:not-allowed}
.btn.ghost{background:transparent;color:var(--brand);border:1.5px solid var(--brand);width:auto}
.empty{text-align:center;padding:3rem 0}.empty p{margin-bottom:1rem}

.overlay{position:fixed;inset:0;background:rgba(10,20,18,.5);z-index:30}
.drawer{position:fixed;top:0;right:0;height:100%;width:min(400px,100%);background:var(--card);z-index:40;display:flex;flex-direction:column;transform:translateX(100%);transition:transform .25s}
.drawer.open{transform:none}
.drawer-head{display:flex;justify-content:space-between;align-items:center;padding:1rem 1.25rem;border-bottom:1px solid var(--line)}
.icon-btn{background:none;border:0;font-size:1.2rem;padding:.3rem .6rem}
.cart-list{list-style:none;padding:0;overflow-y:auto;flex:1}
.cart-item{display:grid;grid-template-columns:48px 1fr auto;gap:.75rem;align-items:center;padding:.9rem 1.25rem;border-bottom:1px solid var(--line)}
.cart-item .e{font-size:2rem;text-align:center}
.cart-item p{font-weight:600;font-size:.95rem;line-height:1.2}
.qty{display:flex;align-items:center;gap:.4rem;margin-top:.3rem}
.qty button{width:28px;height:28px;border-radius:50%;border:1.5px solid var(--line);background:#fff}
.rm{background:none;border:0;color:var(--danger);font-size:.85rem}
.cart-empty{padding:2rem 1.25rem;color:var(--muted)}
.drawer-foot{padding:1.25rem;border-top:1px solid var(--line)}
.row{display:flex;justify-content:space-between;margin-bottom:.7rem}

dialog{border:0;border-radius:var(--r);padding:0;width:min(560px,calc(100% - 1.5rem));max-height:92vh;margin:auto}
dialog::backdrop{background:rgba(10,20,18,.55)}
#orderForm{padding-bottom:1.25rem}#orderForm>.btn{width:calc(100% - 2.5rem);margin:0 1.25rem}
.fields{display:grid;grid-template-columns:1fr 1fr;gap:.9rem;padding:1.25rem}
.fields label{display:flex;flex-direction:column;gap:.25rem;font-weight:600;font-size:.9rem}
.wide{grid-column:1/-1}
.fields input,.fields textarea{padding:.65rem;border:1.5px solid var(--line);border-radius:8px;font-weight:400}
.fields .invalid{border-color:var(--danger)}
.err{color:var(--danger);font-weight:400;min-height:1em}
.methods{border:0;padding:0 1.25rem;display:grid;gap:.5rem}
.methods legend{font-weight:600;font-size:.9rem;margin-bottom:.4rem}
.method{display:flex;gap:.7rem;border:1.5px solid var(--line);border-radius:10px;padding:.7rem .9rem;cursor:pointer}
.method:has(input:checked){border-color:var(--brand);background:#e9f4f1}
.method span{display:flex;justify-content:space-between;flex:1;gap:.5rem}
.method em{font-style:normal;font-weight:600}
.summary{padding:1.25rem}.total{font-size:1.15rem;border-top:1px solid var(--line);padding-top:.7rem}
.done-box{padding:2rem;text-align:center;display:grid;gap:1rem}

.toast{position:fixed;left:50%;bottom:1.25rem;transform:translate(-50%,150%);background:var(--ink);color:#fff;padding:.7rem 1.2rem;border-radius:10px;z-index:60;transition:transform .25s}
.toast.show{transform:translate(-50%,0)}
.site-footer{text-align:center;padding:1.5rem;color:var(--muted);border-top:1px solid var(--line)}

@media (max-width:520px){.fields{grid-template-columns:1fr}.grid{grid-template-columns:repeat(2,1fr);gap:.7rem}.thumb{height:100px;font-size:3rem}}
@media (prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}

const PRODUCTS = [
  {id:1,name:"Wireless Headphones",cat:"Electronics",price:1499,mrp:2499,rating:4.4,emoji:"🎧"},
  {id:2,name:"Smart Watch",cat:"Electronics",price:2299,mrp:3999,rating:4.2,emoji:"⌚"},
  {id:3,name:"Power Bank 10000mAh",cat:"Electronics",price:899,mrp:1299,rating:4.5,emoji:"🔋"},
  {id:4,name:"Cotton Kurta",cat:"Fashion",price:799,mrp:1199,rating:4.1,emoji:"👘"},
  {id:5,name:"Running Shoes",cat:"Fashion",price:1899,mrp:2999,rating:4.6,emoji:"👟"},
  {id:6,name:"Canvas Backpack",cat:"Fashion",price:999,mrp:1499,rating:4.3,emoji:"🎒"},
  {id:7,name:"Desk Lamp",cat:"Home",price:649,mrp:899,rating:4.0,emoji:"💡"},
  {id:8,name:"Steel Water Bottle",cat:"Home",price:349,mrp:499,rating:4.7,emoji:"🍶"},
  {id:9,name:"Coffee Mug Set",cat:"Home",price:549,mrp:799,rating:4.2,emoji:"☕"},
  {id:10,name:"Web Development Handbook",cat:"Books",price:499,mrp:699,rating:4.8,emoji:"📘"},
  {id:11,name:"Notebook Pack (5)",cat:"Books",price:249,mrp:349,rating:4.3,emoji:"📓"},
  {id:12,name:"Mixed Dry Fruits 500g",cat:"Grocery",price:599,mrp:749,rating:4.5,emoji:"🥜"}
];
const $ = s => document.querySelector(s);
const money = n => "₹" + n.toLocaleString("en-IN");
const state = {q:"", cat:"All", sort:"featured", cart: load()};

function load(){ try{ return JSON.parse(localStorage.getItem("shopease-cart")) || {}; }catch{ return {}; } }
function save(){ try{ localStorage.setItem("shopease-cart", JSON.stringify(state.cart)); }catch{} }

/* ---------- Product list: search, filter, sort ---------- */
function visible(){
  let list = PRODUCTS.filter(p =>
    (state.cat === "All" || p.cat === state.cat) &&
    (p.name + " " + p.cat).toLowerCase().includes(state.q.toLowerCase().trim()));
  if(state.sort === "low") list.sort((a,b)=>a.price-b.price);
  if(state.sort === "high") list.sort((a,b)=>b.price-a.price);
  if(state.sort === "rating") list.sort((a,b)=>b.rating-a.rating);
  return list;
}
function renderChips(){
  const cats = ["All", ...new Set(PRODUCTS.map(p=>p.cat))];
  $("#chips").innerHTML = cats.map(c =>
    `<button class="chip" aria-pressed="${c===state.cat}" data-cat="${c}">${c}</button>`).join("");
}
function renderGrid(){
  const list = visible();
  $("#grid").innerHTML = list.map(p => `
    <article class="card">
      <div class="thumb" aria-hidden="true">${p.emoji}</div>
      <div class="card-body">
        <h3>${p.name}</h3>
        <p class="meta">${p.cat} · ★ ${p.rating}</p>
        <p class="price">${money(p.price)}<s>${money(p.mrp)}</s></p>
        <button class="btn" data-add="${p.id}">Add to cart</button>
      </div>
    </article>`).join("");
  $("#empty").hidden = list.length > 0;
  $("#resultInfo").textContent = `${list.length} product${list.length===1?"":"s"}`;
}

/* ---------- Cart ---------- */
const entries = () => Object.entries(state.cart).map(([id,q]) => ({p:PRODUCTS.find(x=>x.id==id), q}));
const subtotal = () => entries().reduce((s,{p,q}) => s + p.price*q, 0);
const count = () => Object.values(state.cart).reduce((a,b)=>a+b,0);

function renderCart(){
  const items = entries();
  $("#cartList").innerHTML = items.map(({p,q}) => `
    <li class="cart-item">
      <span class="e" aria-hidden="true">${p.emoji}</span>
      <div><p>${p.name}</p>
        <div class="qty">
          <button data-dec="${p.id}" aria-label="Decrease quantity">−</button>
          <span>${q}</span>
          <button data-inc="${p.id}" aria-label="Increase quantity">+</button>
        </div></div>
      <div><strong>${money(p.price*q)}</strong><br><button class="rm" data-rm="${p.id}">Remove</button></div>
    </li>`).join("");
  $("#cartEmpty").hidden = items.length > 0;
  $("#subtotal").textContent = money(subtotal());
  $("#checkoutBtn").disabled = items.length === 0;
  const badge = $("#cartCount");
  badge.textContent = count();
  badge.classList.remove("bump"); void badge.offsetWidth; badge.classList.add("bump");
  save();
}
function change(id, d){
  state.cart[id] = (state.cart[id] || 0) + d;
  if(state.cart[id] <= 0) delete state.cart[id];
  renderCart();
}
function toast(msg){
  const t = $("#toast"); t.textContent = msg; t.classList.add("show");
  clearTimeout(toast.t); toast.t = setTimeout(()=>t.classList.remove("show"), 1800);
}
function setDrawer(open){
  $("#drawer").classList.toggle("open", open);
  $("#drawer").setAttribute("aria-hidden", !open);
  $("#overlay").hidden = !open;
  if(open) $("#closeCart").focus();
}

/* ---------- Delivery & checkout ---------- */
function deliveryFee(method){
  if(method === "express") return 99;
  if(method === "pickup") return 0;
  return subtotal() >= 499 ? 0 : 49;
}
function updateSummary(){
  const m = document.querySelector("[name=method]:checked").value;
  const fee = deliveryFee(m);
  $("#stdFee").textContent = subtotal() >= 499 ? "Free" : "₹49";
  $("#sSub").textContent = money(subtotal());
  $("#sDel").textContent = fee ? money(fee) : "Free";
  $("#sTotal").textContent = money(subtotal() + fee);
}
const rules = {
  name: v => v.trim().length >= 3 || "Enter your full name.",
  phone: v => /^[6-9]\d{9}$/.test(v) || "Enter a valid 10-digit mobile number.",
  address: v => v.trim().length >= 8 || "Enter your full address.",
  pin: v => /^\d{6}$/.test(v) || "PIN code must be 6 digits."
};
function validate(form){
  let ok = true;
  for(const [name, rule] of Object.entries(rules)){
    const input = form.elements[name];
    const res = rule(input.value);
    input.classList.toggle("invalid", res !== true);
    input.nextElementSibling.textContent = res === true ? "" : res;
    if(res !== true) ok = false;
  }
  return ok;
}
const ETA = {standard:"in 3–5 days", express:"tomorrow", pickup:"in 2 hours at our store"};

/* ---------- Events ---------- */
$("#searchForm").addEventListener("submit", e => e.preventDefault());
$("#search").addEventListener("input", e => { state.q = e.target.value; renderGrid(); });
$("#sort").addEventListener("change", e => { state.sort = e.target.value; renderGrid(); });
$("#chips").addEventListener("click", e => {
  const c = e.target.dataset.cat; if(!c) return;
  state.cat = c; renderChips(); renderGrid();
});
$("#clearFilters").addEventListener("click", () => {
  state.q = ""; state.cat = "All"; $("#search").value = ""; renderChips(); renderGrid();
});
$("#grid").addEventListener("click", e => {
  const id = e.target.dataset.add; if(!id) return;
  change(+id, 1); toast(PRODUCTS.find(p=>p.id==id).name + " added to cart");
});
$("#cartList").addEventListener("click", e => {
  const d = e.target.dataset;
  if(d.inc) change(+d.inc, 1);
  if(d.dec) change(+d.dec, -1);
  if(d.rm) change(+d.rm, -state.cart[d.rm]);
});
$("#openCart").addEventListener("click", () => setDrawer(true));
$("#closeCart").addEventListener("click", () => setDrawer(false));
$("#overlay").addEventListener("click", () => setDrawer(false));
document.addEventListener("keydown", e => { if(e.key === "Escape") setDrawer(false); });

$("#checkoutBtn").addEventListener("click", () => { setDrawer(false); updateSummary(); $("#checkout").showModal(); });
document.querySelectorAll("[name=method]").forEach(r => r.addEventListener("change", updateSummary));
document.querySelectorAll("[data-close]").forEach(b => b.addEventListener("click", () => b.closest("dialog").close()));
$("#orderForm").addEventListener("submit", e => {
  e.preventDefault();
  if(!validate(e.target)) return;
  const f = e.target.elements, m = f.method.value;
  $("#doneMsg").textContent = `Thanks, ${f.name.value.trim().split(" ")[0]}! Your order of ${money(subtotal()+deliveryFee(m))} will arrive ${ETA[m]}.`;
  state.cart = {}; renderCart(); e.target.reset();
  $("#checkout").close(); $("#done").showModal();
});

renderChips(); renderGrid(); renderCart();
