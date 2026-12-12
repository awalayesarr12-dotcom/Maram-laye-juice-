# Maram-laye-juice-
MARAM LAYE JUICE – Le goût naturel du plaisir ! 🍹

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maram Laye Juice</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #fffaf0;
  color: #194b2b;
}

header {
  background: linear-gradient(135deg,#104b27,#39a653);
  color: white;
  text-align: center;
  padding: 30px 15px;
}

.logo {
  display: inline-block;
  border: 2px solid #f4d47a;
  padding: 12px 22px;
  border-radius: 15px;
}

.logo h1 {
  margin: 0;
  letter-spacing: 2px;
}

.logo p {
  color: #ffe8a3;
  margin-bottom: 0;
}

nav {
  background: #103d24;
  padding: 13px;
  text-align: center;
  position: sticky;
  top: 0;
  z-index: 10;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 0 10px;
  font-weight: bold;
}

.hero {
  text-align: center;
  padding: 35px 15px;
  background: linear-gradient(120deg,#fff3ce,#e1f2dc);
}

.hero h2 {
  font-size: 32px;
  color: #17642e;
}

.hero p {
  font-size: 17px;
}

.container {
  max-width: 1100px;
  margin: auto;
  padding: 18px;
}

h2.section-title {
  text-align: center;
  color: #17642e;
  margin-top: 30px;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(145px,1fr));
  gap: 15px;
}

.product {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 3px 12px #00000015;
  text-align: center;
  padding-bottom: 15px;
}

.bottle {
  height: 195px;
  background: linear-gradient(#eff8e9,#fff7e2);
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

.bottle img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.no-photo {
  font-size: 65px;
}

.product h3 {
  margin: 12px 4px;
}

.product select,
.product input {
  width: 85%;
  padding: 10px;
  margin: 5px;
  border: 1px solid #ddd;
  border-radius: 7px;
}

.product button {
  width: 88%;
}

button {
  background: #16833b;
  color: white;
  padding: 12px;
  border: none;
  border-radius: 9px;
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
}

button:active {
  transform: scale(.97);
}

.cart, .customer {
  background: white;
  padding: 20px;
  border-radius: 15px;
  margin-top: 25px;
  box-shadow: 0 3px 12px #00000012;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  border-bottom: 1px solid #eee;
  padding: 12px 0;
}

.remove {
  background: #b52c2c;
  padding: 7px;
  font-size: 12px;
}

.customer input,
.customer textarea {
  width: 100%;
  padding: 13px;
  margin: 8px 0 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
}

.customer label {
  font-weight: bold;
}

.whatsapp {
  background: #128c42;
  width: 100%;
  padding: 16px;
  font-size: 17px;
}

.notice {
  background: #fff0c5;
  padding: 13px;
  border-radius: 8px;
  text-align: center;
}

footer {
  background: #103d24;
  color: white;
  text-align: center;
  padding: 25px;
  margin-top: 35px;
}

@media(max-width:450px) {
  nav a {
    margin: 0 5px;
    font-size: 12px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">
    <h1>🌿 MARAM LAYE</h1>
    <p>JUICE</p>
  </div>
  <h2>Le goût naturel du plaisir ! 🍹</h2>
  <p>La fraîcheur naturelle dans chaque bouteille.</p>
</header>

<nav>
  <a href="#accueil">Accueil</a>
  <a href="#jus">Nos jus</a>
  <a href="#panier">Panier</a>
  <a href="#livraison">Livraison</a>
</nav>

<section class="hero" id="accueil">
  <h2>Bienvenue chez Maram Laye Juice</h2>
  <p>Découvrez nos délicieux jus naturels et rafraîchissants.</p>
  <p>💚 Naturellement bon !</p>
</section>

<div class="container">

<h2 class="section-title" id="jus">🍹 NOS JUS NATURELS</h2>
<p style="text-align:center">
  Choisissez vos parfums et vos formats préférés.
</p>

<div class="products" id="products"></div>

<section class="cart" id="panier">
  <h2>🛒 MON PANIER</h2>
  <div id="cartList">Aucun article sélectionné.</div>
  <div class="notice">
    <strong>Prix : à confirmer par la boutique.</strong>
  </div>
</section>

<section class="customer" id="livraison">
  <h2>📦 INFORMATIONS DE LIVRAISON</h2>

  <label>Votre nom :</label>
  <input id="customerName" type="text"
  placeholder="Votre nom complet">

  <label>Votre numéro de téléphone :</label>
  <input id="customerPhone" type="tel"
  placeholder="Votre numéro">

  <label>Adresse de livraison :</label>
  <textarea id="address"
  placeholder="Votre adresse complète"
  rows="3"></textarea>

  <button class="whatsapp" onclick="sendOrder()">
    Commander sur WhatsApp 💚
  </button>
</section>

</div>

<footer>
  <h2>🌿 MARAM LAYE JUICE</h2>
  <p>Merci pour votre confiance !</p>
  <p>📞 77 06 21 90 34</p>
  <p>Le goût naturel du plaisir !</p>
  <p>© 2026 - Tous droits réservés</p>
</footer>

<script>

const products = [
  {name:"Gingembre", image:"images/gingembre.jpg"},
  {name:"Bissap blanc", image:"images/bissap-blanc.jpg"},
  {name:"Bissap rouge", image:"images/bissap-rouge.jpg"},
  {name:"Bouye", image:"images/bouye.jpg"},
  {name:"Ditakh", image:"images/ditakh.jpg"},
  {name:"Tamarin", image:"images/tamarin.jpg"},
  {name:"Orange", image:"images/orange.jpg"}
];

let cart = [];

function displayProducts() {
  const container = document.getElementById("products");

  container.innerHTML = products.map((p,i) => `
    <div class="product">

      <div class="bottle">
        <img src="${p.image}"
             alt="Bouteille de jus ${p.name}"
             onerror="this.style.display='none';
             this.nextElementSibling.style.display='block';">
        <span class="no-photo" style="display:none">🍹</span>
      </div>

      <h3>${p.name}</h3>

      <label>Format :</label>
      <select id="size${i}">
        <option value="Petite bouteille">Petite bouteille</option>
        <option value="1 litre">1 litre</option>
      </select>

      <label>Quantité :</label>
      <input type="number" id="qty${i}"
             value="1" min="1" max="100">

      <button onclick="addToCart(${i})">
        🛒 Ajouter
      </button>

    </div>
  `).join("");
}

function addToCart(i) {
  const size = document.getElementById("size"+i).value;
  const qty = parseInt(document.getElementById("qty"+i).value);

  if (!Number.isInteger(qty) || qty < 1) {
    alert("Veuillez choisir une quantité valide.");
    return;
  }

  const existing = cart.find(item =>
    item.index === i && item.size === size
  );

  if (existing) {
    existing.qty += qty;
  } else {
    cart.push({
      index: i,
      name: products[i].name,
      size: size,
      qty: qty
    });
  }

  updateCart();
  alert(products[i].name + " ajouté au panier !");
}

function removeItem(index) {
  cart.splice(index,1);
  updateCart();
}

function updateCart() {
  const list = document.getElementById("cartList");

  if (cart.length === 0) {
    list.innerHTML = "Aucun article sélectionné.";
    return;
  }

  list.innerHTML = cart.map((item,i) => `
    <div class="cart-item">
      <div>
        <strong>${item.name}</strong><br>
        ${item.size} × ${item.qty}
      </div>
      <button class="remove" onclick="removeItem(${i})">
        Supprimer
      </button>
    </div>
  `).join("") + `
    <p><strong>${cart.reduce((s,item)=>s+item.qty,0)}
    bouteille(s) au total.</strong></p>
  `;
}

function sendOrder() {
  const name = document.getElementById("customerName").value.trim();
  const phone = document.getElementById("customerPhone").value.trim();
  const address = document.getElementById("address").value.trim();

  if (!name || !phone || !address) {
    alert("Veuillez remplir toutes vos informations.");
    return;
  }

  if (cart.length === 0) {
    alert("Veuillez choisir au moins un jus.");
    return;
  }

  let message = "🍹 COMMANDE MARAM LAYE JUICE\n\n";

  message += "Nom : " + name + "\n";
  message += "Téléphone : " + phone + "\n";
  message += "Adresse : " + address + "\n\n";

  message += "MES ARTICLES :\n";

  cart.forEach(item => {
    message += "• " + item.name +
      " / " + item.size +
      " / Quantité : " + item.qty + "\n";
  });

  message += "\nMerci de me confirmer le prix total et les modalités de paiement. 💚";

  const url = "https://wa.me/221706219034?text=" +
    encodeURIComponent(message);

  window.open(url,"_blank");
}

displayProducts();

</script>

</body>
</html>

