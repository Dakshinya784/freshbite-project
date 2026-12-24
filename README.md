<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FreshBite - Online Food Ordering</title>
<!-- Task WD-EC-001 | Task link: https://www.freeinternships.in/blog/ -->
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600&family=Nunito:wght@400;600;800&display=swap" rel="stylesheet">
<style>
/* ===== 1. Theme and base ===== */
:root{--orange:#FF6B35;--cream:#FFF8F0;--brown:#2D1B12;--white:#fff;--muted:#7a675c;--line:#f0e0d0;--green:#2e8b57;--red:#c0392b}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:Nunito,system-ui,sans-serif;background:var(--cream);color:var(--brown);line-height:1.55}
h1,h2,h3,.logo{font-family:Fredoka,Nunito,sans-serif;line-height:1.2}
h2{font-size:1.7rem;margin:34px 0 16px}
a{color:inherit;text-decoration:none}
.container{width:min(1140px,100% - 32px);margin:auto}
main{min-height:70vh;padding-bottom:50px}
.muted{color:var(--muted);font-size:.92rem}
.error{color:var(--red);font-weight:600;min-height:1.4em}

/* ===== 2. Navigation ===== */
.navbar{background:var(--brown);color:var(--cream);position:sticky;top:0;z-index:10}
.navbar .container{display:flex;justify-content:space-between;align-items:center;min-height:64px;flex-wrap:wrap}
.logo{font-size:1.5rem}
.nav-links{display:flex;gap:4px;list-style:none}
.nav-links a{display:block;padding:8px 11px;border-radius:20px;font-weight:600}
.nav-links a:hover,.nav-links a.active{background:var(--orange);color:var(--brown)}
.cart-count{background:var(--cream);color:var(--brown);border-radius:10px;padding:0 7px;font-size:.8rem}
.menu-btn{display:none;background:none;border:0;color:inherit;font-size:1.7rem;cursor:pointer}

/* ===== 3. Components ===== */
.btn{display:inline-block;background:var(--orange);color:var(--brown);border:2px solid var(--orange);border-radius:25px;padding:8px 18px;font:800 .95rem Nunito,sans-serif;cursor:pointer;transition:.2s}
.btn:hover{transform:translateY(-2px);box-shadow:0 6px 14px #ff6b3540}
.btn.ghost{background:transparent}
.hero{background:linear-gradient(120deg,#FF6B35,#ffa26b);border-radius:24px;margin-top:20px;padding:44px 36px;display:grid;grid-template-columns:1.3fr 1fr;gap:20px;align-items:center}
.hero h1{font-size:clamp(2rem,5vw,3.3rem);margin-bottom:12px}
.hero .btn{background:var(--brown);border-color:var(--brown);color:var(--cream);margin-top:18px}
.plates{font-size:clamp(3rem,8vw,6rem);text-align:center;animation:float 3s ease-in-out infinite}
@keyframes float{50%{transform:translateY(-12px)}}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(235px,1fr));gap:18px}
.card{background:var(--white);border:1px solid var(--line);border-radius:18px;overflow:hidden;display:flex;flex-direction:column;transition:.2s;position:relative}
.card:hover{transform:translateY(-4px);box-shadow:0 10px 24px #2d1b1218}
.body{padding:14px;display:flex;flex-direction:column;gap:6px;flex:1}
.pic{height:140px;display:grid;place-items:center;font-size:4.5rem;background:linear-gradient(135deg,#ffe3cf,#ffc9a3);overflow:hidden}
.pic img{width:100%;height:100%;object-fit:cover}
.pic.big{height:340px;font-size:10rem;border-radius:20px}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.tag{display:inline-block;font-size:.75rem;font-weight:800;border:1.5px solid;border-radius:8px;padding:0 7px;margin-right:4px}
.veg{color:var(--green)}.nonveg{color:var(--red)}.info{color:var(--muted)}
.heart{position:absolute;top:8px;right:8px;background:var(--white);border:0;border-radius:50%;width:36px;height:36px;font-size:1.1rem;cursor:pointer}
.chips{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px}
.chip{background:var(--white);border:1px solid var(--line);border-radius:20px;padding:7px 15px;cursor:pointer;font:600 .9rem Nunito,sans-serif;color:var(--brown)}
.chip.on{background:var(--brown);color:var(--cream)}
input,select,textarea{width:100%;padding:11px 12px;border:1px solid #dcc6b2;border-radius:10px;font:inherit;background:var(--white);color:var(--brown)}
.filters{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px;margin-bottom:16px}
.panel{background:var(--white);border:1px solid var(--line);border-radius:18px;padding:20px;margin-bottom:16px}
.two{display:grid;grid-template-columns:1.6fr 1fr;gap:20px;align-items:start}
.half{display:grid;grid-template-columns:1fr 1fr;gap:24px;align-items:start}
.form{display:grid;gap:10px}
.line{display:flex;justify-content:space-between;gap:10px;padding:6px 0}
.total{font-size:1.25rem;font-weight:800;border-top:2px dashed var(--line);margin-top:6px}
.item{display:flex;gap:14px;align-items:center;border-bottom:1px solid var(--line);padding:12px 0;flex-wrap:wrap}
.item .pic{width:70px;height:70px;font-size:2rem;border-radius:12px}
.item .grow{flex:1;min-width:140px}
.qty button{width:30px;height:30px;border-radius:50%;border:1px solid var(--orange);background:var(--white);cursor:pointer;font-weight:800}
.qty b{display:inline-block;min-width:30px;text-align:center}
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin:14px 0}
.step{text-align:center;font-size:.82rem;border-top:6px solid var(--line);padding-top:6px}
.step.done{border-color:var(--orange);font-weight:800}
iframe{width:100%;height:300px;border:0;border-radius:16px}
footer{background:var(--brown);color:var(--cream);text-align:center;padding:26px 16px}
#toast{position:fixed;bottom:22px;left:50%;transform:translate(-50%,150px);background:var(--brown);color:var(--cream);padding:11px 20px;border-radius:25px;transition:.3s;visibility:hidden;z-index:20}
#toast.show{transform:translate(-50%,0);visibility:visible}

/* ===== 4. Responsive ===== */
@media(max-width:860px){
  .menu-btn{display:block}
  .nav-links{display:none;width:100%;flex-direction:column;padding-bottom:12px}
  .nav-links.open{display:flex}
  .hero,.two,.half{grid-template-columns:1fr}
  .hero{padding:30px 22px;text-align:center}
  .pic.big{height:240px;font-size:7rem}
}
</style>
</head>
<body>
<nav class="navbar">
  <div class="container">
    <a href="#home" class="logo">🍕 FreshBite</a>
    <button class="menu-btn" data-act="nav" aria-label="Open menu">☰</button>
    <ul class="nav-links">
      <li><a href="#home">Home</a></li>
      <li><a href="#restaurants">Restaurants</a></li>
      <li><a href="#menu">Menu</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#contact">Contact</a></li>
      <li><a href="#cart">Cart <span class="cart-count">0</span></a></li>
      <li><a href="#account" id="accountLink">Login</a></li>
    </ul>
  </div>
</nav>
<main class="container" id="app"></main>
<footer>🍕 FreshBite · Student demo project (Task WD-EC-001). No real orders or payments are processed.</footer>
<div id="toast" role="status"></div>

<script>
/* ===== 1. Data (no database: plain arrays and objects) ===== */
const restaurants = [
  {id:1,name:"Napoli Oven",cuisine:"Italian",rating:4.6,price:2,emoji:"🍕",time:30},
  {id:2,name:"Burger Barn",cuisine:"American",rating:4.3,price:1,emoji:"🍔",time:25},
  {id:3,name:"Spice Route",cuisine:"Indian",rating:4.8,price:2,emoji:"🍛",time:35},
  {id:4,name:"Wok Street",cuisine:"Chinese",rating:4.1,price:1,emoji:"🥡",time:28},
  {id:5,name:"Green Bowl",cuisine:"Healthy",rating:4.5,price:3,emoji:"🥗",time:20},
  {id:6,name:"Sweet Crumbs",cuisine:"Desserts",rating:4.7,price:2,emoji:"🍰",time:22}
];
/* To use a photo, add img:"images/pizza.jpg" to any item. The emoji shows if there is no photo. */
const food = (id,rid,name,emoji,price,category,type,gf,desc,ingredients,kcal,protein,carbs,fat) =>
  ({id,rid,name,emoji,price,category,type,gf,desc,ingredients,kcal,protein,carbs,fat});
const foodItems = [
  food(1,1,"Margherita Pizza","🍕",249,"Pizza","veg",false,"Classic pizza with tomato, mozzarella and basil.","Wheat dough, tomato, mozzarella, basil, olive oil",720,28,88,26),
  food(2,1,"Pepperoni Pizza","🍕",349,"Pizza","nonveg",false,"Loaded with pepperoni and melted cheese.","Wheat dough, tomato, mozzarella, pepperoni",890,38,86,42),
  food(3,1,"Creamy Alfredo Pasta","🍝",279,"Pasta","veg",false,"Penne in a rich parmesan cream sauce.","Penne, cream, parmesan, garlic, parsley",680,19,72,34),
  food(4,2,"Chicken Burger","🍔",189,"Burgers","nonveg",false,"Crispy chicken fillet with lettuce and mayo.","Bun, chicken, lettuce, mayonnaise",540,27,48,26),
  food(5,2,"Veggie Burger","🍔",149,"Burgers","veg",false,"Spiced potato and pea patty with fresh salad.","Bun, potato, peas, onion, lettuce",430,11,60,16),
  food(6,2,"Peri Peri Fries","🍟",119,"Sides","vegan",true,"Golden fries tossed in peri peri spice.","Potato, vegetable oil, peri peri spice",360,4,46,18),
  food(7,3,"Chicken Biryani","🍛",299,"Biryani","nonveg",true,"Fragrant basmati rice cooked with chicken.","Basmati rice, chicken, curd, onion, spices",780,36,92,28),
  food(8,3,"Paneer Butter Masala","🍲",239,"Curries","veg",true,"Soft paneer in a buttery tomato gravy.","Paneer, tomato, butter, cream, spices",520,21,18,40),
  food(9,3,"Masala Dosa","🌯",99,"South Indian","vegan",true,"Crisp dosa with potato masala and chutney.","Rice, urad dal, potato, onion, oil",390,9,62,12),
  food(10,4,"Veg Hakka Noodles","🍜",169,"Noodles","vegan",false,"Wok-tossed noodles with crunchy vegetables.","Wheat noodles, cabbage, carrot, capsicum, soy sauce",470,12,74,14),
  food(11,4,"Chicken Momos","🥟",159,"Sides","nonveg",false,"Steamed dumplings with spicy dip.","Wheat flour, chicken, onion, ginger, chilli",340,22,38,10),
  food(12,5,"Quinoa Salad","🥗",259,"Salads","vegan",true,"Quinoa, chickpeas and vegetables with lemon dressing.","Quinoa, chickpeas, cucumber, tomato, lemon, olive oil",380,14,52,13),
  food(13,5,"Grilled Chicken Bowl","🥙",319,"Salads","nonveg",true,"Grilled chicken with brown rice and greens.","Chicken, brown rice, spinach, pepper, herbs",510,42,48,15),
  food(14,6,"Chocolate Brownie","🍫",129,"Desserts","veg",false,"Warm fudgy brownie.","Wheat flour, cocoa, butter, sugar, milk",420,5,52,22),
  food(15,6,"Mango Sorbet","🍨",109,"Desserts","vegan",true,"Cool and tangy mango scoop.","Mango, sugar, lemon juice",160,1,40,0)
];
const coupons = {
  FRESH50:{text:"50% off up to ₹100 on orders above ₹299",min:299,off:s=>Math.min(s*0.5,100)},
  SAVE75:{text:"Flat ₹75 off on orders above ₹499",min:499,off:()=>75},
  FREEDEL:{text:"Free delivery on orders above ₹199",min:199,off:()=>40}
};

/* ===== 2. Saved state (localStorage) ===== */
const load = (key,fallback) => { try { return JSON.parse(localStorage.getItem("fb_"+key)) ?? fallback; } catch { return fallback; } };
const save = (key,value) => { try { localStorage.setItem("fb_"+key,JSON.stringify(value)); } catch {} };
let cart = load("cart",[]);          // [{id, qty}]
let users = load("users",{});        // {email: {name, pass, orders, addresses, wishlist}}
let current = load("current",null);  // email of logged-in user
let reviews = load("reviews",{});    // {foodId: [{name, stars, text}]}
let coupon = load("coupon",null);
let filters = {diet:"all",cat:"All",rid:0,q:""};
let rf = {cuisine:"All",rating:0,price:0};

/* ===== 3. Helpers ===== */
const $ = s => document.querySelector(s);
const app = $("#app");
const user = () => users[current];
const money = n => "₹"+Math.round(n);
/* Escape typed text before putting it into HTML */
const esc = s => String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const byId = id => foodItems.find(f=>f.id===Number(id));
/* Demo only: scrambles the password. Real sites must check passwords on a server. */
const hash = s => [...s].reduce((h,c)=>(h*31+c.charCodeAt(0))|0,7);
let toastTimer;
function toast(msg){
  const t=$("#toast"); t.textContent=msg; t.classList.add("show");
  clearTimeout(toastTimer); toastTimer=setTimeout(()=>t.classList.remove("show"),2000);
}
const pic = (f,cls="") => `<div class="pic ${cls}">${f.img?`<img src="${f.img}" alt="${f.name}">`:`<span role="img" aria-label="${f.name}">${f.emoji}</span>`}</div>`;
const tags = f => `<span class="tag ${f.type==="nonveg"?"nonveg":"veg"}">${{veg:"Veg",nonveg:"Non-Veg",vegan:"Vegan"}[f.type]}</span>${f.gf?'<span class="tag info">Gluten-Free</span>':""}`;
const liked = id => !!user()?.wishlist.includes(id);

function foodCard(f){
  return `<article class="card">
    <button class="heart" data-act="wish" data-id="${f.id}" aria-label="Toggle wishlist">${liked(f.id)?"❤️":"🤍"}</button>
    <a href="#item/${f.id}">${pic(f)}</a>
    <div class="body"><h3><a href="#item/${f.id}">${f.name}</a></h3><div>${tags(f)}</div>
      <p class="muted">${f.desc}</p>
      <div class="row" style="margin-top:auto"><b>${money(f.price)}</b><button class="btn" data-act="add" data-id="${f.id}">Add to cart</button></div>
    </div></article>`;
}
const restaurantCard = r => `<article class="card"><div class="pic">${r.emoji}</div><div class="body">
  <h3>${r.name}</h3><p class="muted">${r.cuisine} · ${"₹".repeat(r.price)} · ${r.time} min</p>
  <div class="row"><b>⭐ ${r.rating}</b><button class="btn" data-act="restaurant" data-id="${r.id}">View menu</button></div></div></article>`;

/* ===== 4. Cart calculations ===== */
function totals(){
  const sub = cart.reduce((s,c)=>s+byId(c.id).price*c.qty,0);
  const delivery = sub ? 40 : 0, tax = Math.round(sub*0.05);
  const c = coupons[coupon];
  const off = c && sub>=c.min ? Math.round(c.off(sub)) : 0;
  return {sub,delivery,tax,off,total:sub+delivery+tax-off};
}
function summary(){
  const t=totals();
  return `<div class="line"><span>Subtotal</span><span>${money(t.sub)}</span></div>
    <div class="line"><span>Delivery fee</span><span>${money(t.delivery)}</span></div>
    <div class="line"><span>GST (5%)</span><span>${money(t.tax)}</span></div>
    ${t.off?`<div class="line veg"><span>Coupon ${coupon}</span><span>−${money(t.off)}</span></div>`:""}
    <div class="line total"><span>Total</span><span>${money(t.total)}</span></div>`;
}

/* ===== 5. Pages ===== */
const pages = {
home(){
  const cats=[...new Set(foodItems.map(f=>f.category))];
  return `<section class="hero"><div><h1>Hot, fresh food at your door</h1>
      <p>Explore 6 restaurants and order your favourites in a few taps.</p><a class="btn" href="#menu">Order now</a></div>
      <div class="plates" aria-hidden="true">🍕🍔<br>🍛🍰</div></section>
    <h2>Categories</h2><div class="chips">${cats.map(c=>`<button class="chip" data-act="homecat" data-val="${c}">${c}</button>`).join("")}</div>
    <h2>Special offers</h2><div class="grid">${Object.entries(coupons).map(([k,c])=>`<div class="panel"><h3>🎁 ${k}</h3><p class="muted">${c.text}</p></div>`).join("")}</div>
    <h2>Featured dishes</h2><div class="grid">${[1,7,4,14].map(id=>foodCard(byId(id))).join("")}</div>
    <h2>Top restaurants</h2><div class="grid">${[...restaurants].sort((a,b)=>b.rating-a.rating).slice(0,3).map(restaurantCard).join("")}</div>`;
},
restaurants(){
  const list=restaurants.filter(r=>(rf.cuisine==="All"||r.cuisine===rf.cuisine)&&r.rating>=rf.rating&&(!rf.price||r.price===rf.price));
  const opt=(v,label,sel)=>`<option value="${v}" ${String(v)===String(sel)?"selected":""}>${label}</option>`;
  return `<h2>Restaurants</h2><div class="filters">
    <select data-filter="cuisine" aria-label="Cuisine">${["All",...restaurants.map(r=>r.cuisine)].map(c=>opt(c,c==="All"?"All cuisines":c,rf.cuisine)).join("")}</select>
    <select data-filter="rating" aria-label="Rating">${opt(0,"Any rating",rf.rating)}${opt(4.3,"4.3 and above",rf.rating)}${opt(4.6,"4.6 and above",rf.rating)}</select>
    <select data-filter="price" aria-label="Price">${opt(0,"Any price",rf.price)}${opt(1,"₹ Budget",rf.price)}${opt(2,"₹₹ Mid-range",rf.price)}${opt(3,"₹₹₹ Premium",rf.price)}</select></div>
    <div class="grid">${list.map(restaurantCard).join("")||"<p>No restaurants match these filters.</p>"}</div>`;
},
menu(){
  const chip=(act,val,label,on)=>`<button class="chip ${on?"on":""}" data-act="${act}" data-val="${val}">${label}</button>`;
  return `<h2>Menu</h2>
    <div class="filters"><input id="search" type="search" placeholder="Search dishes" value="${esc(filters.q)}" aria-label="Search dishes">
    <select data-menu="rid" aria-label="Restaurant"><option value="0">All restaurants</option>${restaurants.map(r=>`<option value="${r.id}" ${r.id===filters.rid?"selected":""}>${r.name}</option>`).join("")}</select></div>
    <div class="chips">${[["all","All"],["veg","Veg"],["nonveg","Non-Veg"],["vegan","Vegan"],["gf","Gluten-Free"]].map(([v,l])=>chip("diet",v,l,filters.diet===v)).join("")}</div>
    <div class="chips">${["All",...new Set(foodItems.map(f=>f.category))].map(c=>chip("cat",c,c,filters.cat===c)).join("")}</div>
    <div class="grid" id="results">${menuResults()}</div>`;
},
item(id){
  const f=byId(id); if(!f) return "<h2>Dish not found</h2>";
  const r=restaurants.find(x=>x.id===f.rid), list=reviews[f.id]||[];
  const avg=list.length?(list.reduce((s,x)=>s+x.stars,0)/list.length).toFixed(1)+" ⭐":"No ratings yet";
  return `<p style="margin-top:20px"><a href="#menu">← Back to menu</a></p>
    <div class="half" style="margin-top:12px">${pic(f,"big")}<div><h1>${f.name}</h1><p class="muted">${r.name} · ${avg}</p><div>${tags(f)}</div>
      <p style="margin:12px 0">${f.desc}</p><p><b>Ingredients:</b> ${f.ingredients}</p>
      <div class="panel" style="margin:14px 0"><b>Nutrition per serving (approx.)</b>
        ${[["Calories",f.kcal+" kcal"],["Protein",f.protein+" g"],["Carbohydrates",f.carbs+" g"],["Fat",f.fat+" g"]].map(([a,b])=>`<div class="line"><span>${a}</span><span>${b}</span></div>`).join("")}</div>
      <div class="row"><h2 style="margin:0">${money(f.price)}</h2><button class="btn" data-act="add" data-id="${f.id}">Add to cart</button>
      <button class="btn ghost" data-act="wish" data-id="${f.id}">${liked(f.id)?"❤️ Saved":"🤍 Wishlist"}</button></div></div></div>
    <h2>Customer reviews</h2>
    ${list.map(x=>`<div class="panel"><b>${esc(x.name)}</b> ${"⭐".repeat(x.stars)}<p>${esc(x.text)}</p></div>`).join("")||"<p>Be the first to review this dish.</p>"}
    <form class="panel form" data-form="review" data-id="${f.id}">
      <select name="stars" aria-label="Rating">${[5,4,3,2,1].map(n=>`<option value="${n}">${n} star${n>1?"s":""}</option>`).join("")}</select>
      <textarea name="text" rows="3" placeholder="Write your review" required></textarea><button class="btn">Post review</button></form>`;
},
cart(){
  if(!cart.length) return `<h2>Your cart is empty</h2><a class="btn" href="#menu">Browse the menu</a>`;
  return `<h2>Shopping cart</h2><div class="two"><div class="panel">${cart.map(c=>{const f=byId(c.id);return `<div class="item">${pic(f)}
      <div class="grow"><b>${f.name}</b><div class="muted">${money(f.price)} each</div></div>
      <div class="qty"><button data-act="qty" data-id="${f.id}" data-val="-1" aria-label="Decrease">−</button><b>${c.qty}</b><button data-act="qty" data-id="${f.id}" data-val="1" aria-label="Increase">+</button></div>
      <b>${money(f.price*c.qty)}</b><button class="chip" data-act="remove" data-id="${f.id}">Remove</button></div>`}).join("")}</div>
    <aside class="panel"><form class="form" data-form="coupon"><input name="code" placeholder="Coupon code" value="${coupon||""}"><button class="btn ghost">Apply coupon</button></form>
      <p class="muted">${Object.keys(coupons).join(" · ")}</p>${summary()}<a class="btn" href="#checkout">Proceed to checkout</a></aside></div>`;
},
checkout(){
  if(!cart.length) return pages.cart();
  if(!user()) return `<h2>Please log in to check out</h2><a class="btn" href="#account">Login or register</a>`;
  return `<h2>Checkout</h2><form data-form="order" class="two"><div>
    <div class="panel form"><h3>Delivery address</h3>
      ${user().addresses.length?`<select data-saved aria-label="Saved addresses"><option value="">Use a saved address</option>${user().addresses.map(a=>`<option>${esc(a)}</option>`).join("")}</select>`:""}
      <input name="n
