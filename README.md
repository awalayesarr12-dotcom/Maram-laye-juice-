# Maram-laye-juice-
MARAM LAYE JUICE – Le goût naturel du plaisir ! 🍹
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maram Laye Juice</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #fffaf0;
  color: #24452c;
}

header {
  background: linear-gradient(135deg,#164d2b,#43a65c);
  color: white;
  text-align: center;
  padding: 35px 15px;
}

.logo {
  border: 2px solid #f5d77b;
  display: inline-block;
  padding: 12px 20px;
  border-radius: 12px;
}

.logo h1 {
  margin: 0;
  font-size: 25px;
  letter-spacing: 2px;
}

.logo p { margin: 5px 0 0; color: #ffe8a3; }

h2 {
  text-align: center;
  color: #216735;
}

.container {
  max-width: 1000px;
  margin: auto;
  padding: 15px;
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
  padding-bottom: 15px;
  box-shadow: 0 3px 12px #00000012;
}

.bottle {
  height: 190px;
  background: #e6f1e4;
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
}

.bottle img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.label {
  position: absolute;
  bottom: 12px;
  left: 10%;
  width: 80%;
  background: #f9f1d7;
  border: 2px solid #d5a93f;
  border-radius: 8px;
  text-align: center;
  padding: 8px 3px;
  color: #245331;
  font-size: 12px;
  font-weight: bold;
}

.label strong {
  display: block;
  font-size: 14px;
  color: #a06d15;
}

.product h3 {
  text-align: center;
  margin: 12px 5px;
}

.product label {
  display: block;
  margin: 10px;
  font-size: 14px;
}

.product select,
.product input {
  width: 100%;
  padding: 9px;
  border: 1px solid #ddd;
  border-radius: 7px;
  margin-top: 5px;
}

.choose {
  display: flex !important;
  align-items: center;
  gap: 8px;
}

.choose input {
  width: auto;
  accent-color: green;
}

.cart, .customer {
  background: white;
  padding: 20px;
  border-radius: 15px;
  margin-top: 25px;
}

.customer input, .customer textarea {
  width: 100%;
  padding: 13px;
  margin: 8px 0 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
}

button {
  width: 100%;
  background: #218b43;
  color: white;
  padding: 15px;
  border: none;
  border-radius: 9px;
  font-size: 16px;
  font-weight: bold;
}

footer {
  background: #164d2b;
  color: white;
  text-align: center;
  padding: 22px;
  margin-top: 35px;
}
</style>
</head>

<body>

<header>
  <div class="logo">
    <h1>🍹 MARAM LAYE</h1>
    <p>JUICE</p>
  </div>
  <p>La fraîcheur naturelle dans chaque bouteille !</p>
</header>

<div class="container">

<h2>🍊 NOS JUS NATURELS</h2>
<p style="text-align:center">
  Choisissez vos parfums et vos formats préférés.
</p>

<div class="products" id="products"></div>

<div class="cart">
  <h2>🛒 MON PANIER</h2>
  <div id="cartList">Aucun article sélectionné.</div>
  <p><strong>Prix : à confirmer par la boutique.</strong></p>
</div>

<div class="customer">
  <h2>📦 INFORMATIONS DE LIVRAISON</h2>

  <label>Votre nom :</label>
  <input id="customerName" placeholder="Votre nom">

  <label>Votre numéro de téléphone :</label>
  <input id="customerPhone" type="tel"
         placeholder="Votre numéro">

  <label>Adresse de livraison :</label>
  <textarea id="address"
    placeholder="Votre adresse"></textarea>

  <button onclick="sendOrder()">
    Commander sur WhatsApp 💚
  </button>
</div>

</div>

<footer>
  <h3>MARAM LAYE JUICE</h3>
  <p>Merci pour votre confiance !</p>
  <p>© 2026 - Tous droits réservés</p>
</footer>

<script>

// LES 7 PARFUMS DE LA BOUTIQUE
const products = [
  {name:"Gingembre", image:"images/gingembre.jpg"},
  {name:"Bissap blanc", image:"images/bissap-blanc.jpg"},
  {name:"Bissap rouge", image:"images/bissap-rouge.jpg"},
  {name:"Bouye", image:"images/bouye.jpg"},
  {name:"Ditakh", image:"images/ditakh.jpg"},
  {name:"Tamarin", image:"images/tamarin.jpg"},
  {name:"Orange", image:"images/orange.jpg"}
];

const selected = {};

function displayProducts() {
  document.getElementById("products").innerHTML =
    products.map((p,i) => `
      <div class="product">

        <div class="bottle">
          <img src="${p.image}" alt="${p.name}"
            onerror="this.style.display='none'">

          <div class="label">
            <strong>MARAM LAYE</strong>
            JUICE
            <div>${p.name}</div>
            <small>100% FRAÎCHEUR</small>
          </div>
        </div>

        <h3>${p.name}</h3>

        <label class="choose">
          <input type="checkbox"
            onchange="toggle(${i},this.checked)">
          Choisir ce parfum
        </label>

        <label>Format :
          <select id="size${i}" onchange="updateCart()">
            <option value="Petite bouteille">
              Petite bouteille
            </option>
            <option value="1 litre">1 litre</option>
          </select>
        </label>

        <label>Quantité :
          <input type="number" id="qty${i}"
            min="1" value="1" onchange="updateCart()">
        </label>

      </div>
    `).join("");
}

function toggle(i, checked) {
  if(checked) {
    selected[i] = true;
  } else {
    delete selected[i];
  }
  updateCart();
}

function updateCart() {
  let html = "";

  for(let i in selected) {
    const qty = Math.max(1,
      parseInt(document.getElementById("qty"+i).value) || 1);

    const size = document.getElementById("size"+i).value;

    html += `<p>✓ ${products[i].name} - ${size} x ${qty}</p>`;
  }

  document.getElementById("cartList").innerHTML =
    html || "Aucun article sélectionné.";
}

function sendOrder() {
  const name = document.getElementById("customerName").value.trim();
  const phone = document.getElementById("customerPhone").value.trim();
  const address = document.getElementById("address").value.trim();

  if(!name || !phone || !address) {
    alert("Veuillez remplir toutes vos informations.");
    return;
  }

  if(Object.keys(selected).length === 0) {
    alert("Veuillez choisir au moins un jus.");
    return;
  }

  let message = "🍹 COMMANDE MARAM LAYE JUICE\n\n";

  message += "Nom : " + name + "\n";
  message += "Téléphone : " + phone + "\n";
  message += "Adresse : " + address + "\n\n";
  message += "MES ARTICLES :\n";

  for(let i in selected) {
    const qty = Math.max(1,
      parseInt(document.getElementById("qty"+i).value) || 1);

    const size = document.getElementById("size"+i).value;

    message += "• " + products[i].name +
      " / " + size + " / Quantité : " + qty + "\n";
  }

  message += "\nMerci de me confirmer le prix total et le paiement.";

  const url = "https://wa.me/221706219034?text=" +
    encodeURIComponent(message);

  window.open(url, "_blank");
}

displayProducts();

</script>
</body>
</html>
