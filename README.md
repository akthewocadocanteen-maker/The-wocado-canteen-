<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Wocado Canteen</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f7f7f7;color:#222}
header{background:#7b1e1e;color:white;text-align:center;padding:24px 12px}
header h1{margin:0 0 8px;font-size:28px}
header p{margin:4px 0;opacity:0.95}
.container{max-width:1100px;margin:auto;padding:15px}
.filters{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;background:white;padding:18px;border-radius:12px;margin-bottom:20px;box-shadow:0 2px 8px #0001}
@media(max-width:700px){.filters{grid-template-columns:1fr}}
label{font-weight:bold;font-size:14px;display:block;margin-bottom:4px}
select,input[type="text"],input[type="tel"],input[type="date"],input[type="time"],textarea,input[type="number"]{
width:100%;padding:11px;border:1px solid #ccc;border-radius:7px;font-size:15px;margin-bottom:10px}
.section-title{color:#7b1e1e;border-bottom:2px solid #7b1e1e;padding-bottom:8px;margin:28px 0 15px;font-size:22px}
.menu-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.item-card{background:white;border-radius:12px;overflow:hidden;box-shadow:0 2px 8px #0002;display:flex;flex-direction:column}
.item-card img{width:100%;height:160px;object-fit:cover;background:#eee}
.item-info{padding:12px;flex:1;display:flex;flex-direction:column}
.item-info h3{margin:0 0 6px;font-size:16px;line-height:1.3}
.badge{display:inline-block;font-size:11px;padding:2px 8px;border-radius:20px;margin-bottom:6px;font-weight:bold}
.badge.veg{background:#e8f5e9;color:#2e7d32}
.badge.nonveg{background:#ffebee;color:#c62828}
.description{font-size:12px;color:#666;min-height:18px;margin-bottom:6px}
.price{font-weight:bold;color:#16813c;font-size:18px;margin:6px 0 10px}
.quantity-control{display:flex;align-items:center;gap:8px;margin-top:auto}
.quantity-control button{border:0;background:#7b1e1e;color:white;width:34px;height:34px;font-size:18px;border-radius:6px;cursor:pointer;flex-shrink:0}
.quantity-control input[type="number"]{width:60px;text-align:center;padding:6px 4px;border:1px solid #ccc;border-radius:6px;font-size:15px;font-weight:bold;-moz-appearance:textfield}
.quantity-control input[type="number"]::-webkit-outer-spin-button,
.quantity-control input[type="number"]::-webkit-inner-spin-button{-webkit-appearance:none;margin:0}
.packing-note{background:#fff2d9;border-left:4px solid #d28b19;padding:12px;border-radius:6px;margin:20px 0;font-weight:bold}
.cart,.order-form{background:white;padding:18px;border-radius:12px;margin-bottom:20px;box-shadow:0 2px 8px #0001}
.cart h2,.order-form h2{color:#7b1e1e;margin-bottom:12px}
#cartItems p{margin:6px 0;font-size:15px}
.total{font-size:22px;font-weight:bold;color:#16813c;margin-top:12px}
.action-buttons{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:15px}
@media(max-width:500px){.action-buttons{grid-template-columns:1fr}}
.action-buttons button{padding:14px;border:0;border-radius:8px;color:white;font-size:16px;font-weight:bold;cursor:pointer}
.whatsapp{background:#168c45}
.email{background:#2465a8}
footer{text-align:center;padding:20px;background:#7b1e1e;color:white;margin-top:30px}
footer p{margin:4px 0}
.clear-btn{background:#999;color:white;border:0;padding:8px 16px;border-radius:6px;cursor:pointer;font-size:14px;margin-top:10px}
</style>
</head>
<body>

<header>
  <h1>The Wocado Canteen</h1>
  <p>Fresh Food • Quality • Happiness</p>
  <p>Order Your Favourite Food</p>
</header>

<div class="container">

  <div class="filters">
    <div>
      <label>Category</label>
      <select id="category">
        <option value="">All Categories</option>
        <option>Sweets</option>
        <option>Snacks</option>
        <option>Pastries & Bakery</option>
        <option>Dry Fruits</option>
        <option>Biryani</option>
        <option>Sandwiches</option>
        <option>Pizza & Rolls</option>
        <option>Bulk Food</option>
        <option>Thali</option>
      </select>
    </div>
    <div>
      <label>Food Type</label>
      <select id="foodType">
        <option value="">All Food Types</option>
        <option value="Veg">Veg</option>
        <option value="Non-Veg">Non-Veg</option>
      </select>
    </div>
    <div>
      <label>Search</label>
      <input type="text" id="search" placeholder="Search item...">
    </div>
  </div>

  <div id="menu"></div>

  <div class="packing-note">Packing charges will apply.</div>

  <div class="cart">
    <h2>Your Order Summary</h2>
    <div id="cartItems">No items selected.</div>
    <p class="total">Total: ₹<span id="total">0</span></p>
    <button class="clear-btn" onclick="clearCart()">Clear Cart</button>
  </div>

  <div class="order-form">
    <h2>Customer Details</h2>
    <label>School / Organisation Name *</label>
    <input id="school" placeholder="Enter school or organisation name">
    
    <label>Your Name *</label>
    <input id="person" placeholder="Enter your name">
    
    <label>Phone Number *</label>
    <input id="phone" type="tel" placeholder="Enter phone number">
    
    <label>Delivery Date *</label>
    <input id="date" type="date">
    
    <label>Delivery Time *</label>
    <input id="time" type="time">
    
    <label>Delivery Address *</label>
    <textarea id="address" rows="3" placeholder="Enter delivery address"></textarea>

    <div class="action-buttons">
      <button class="whatsapp" onclick="sendWhatsApp()">Order on WhatsApp</button>
      <button class="email" onclick="sendEmail()">Order through Email</button>
    </div>
  </div>
</div>

<footer>
  <p><strong>The Wocado Canteen</strong></p>
  <p>WhatsApp: +91 8541076876</p>
  <p>Email: akthewocadocanteen@gmail.com</p>
</footer>

<script>
const items = [
  // SWEETS
  {name:"Gulab Jamun", price:15, group:"Sweets", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/8/8d/Gulab_jamun_%28homemade_style%29.jpg/640px-Gulab_jamun_%28homemade_style%29.jpg"},
  {name:"Rasgulla", price:15, group:"Sweets", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/2/2b/Rasgulla.JPG/640px-Rasgulla.JPG"},
  {name:"Peda", price:12, group:"Sweets", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/0/0e/Mathura_Peda.jpg/640px-Mathura_Peda.jpg"},
  {name:"Laddu", price:12, group:"Sweets", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/0/0c/Laddu.jpg/640px-Laddu.jpg"},
  {name:"Kaju Katli", price:25, group:"Sweets", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/Kaju_Katli.JPG/640px-Kaju_Katli.JPG"},
  {name:"Ras Kadam", price:35, group:"Sweets", type:"Veg"},
  {name:"Kaju Laddu", price:60, group:"Sweets", type:"Veg"},
  {name:"Kheer Mohan", price:20, group:"Sweets", type:"Veg"},
  {name:"Kaju Pateesa", price:70, group:"Sweets", type:"Veg"},
  {name:"Pateesa", price:35, group:"Sweets", type:"Veg"},
  {name:"Gond Ka Laddu", price:45, group:"Sweets", type:"Veg"},
  {name:"Nariyal Ka Laddu", price:45, group:"Sweets", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/8/8a/Coconut_Ladoo.jpg/640px-Coconut_Ladoo.jpg"},
  {name:"Khoa Wali Mithai", price:25, group:"Sweets", type:"Veg"},
  {name:"Besan Ka Laddu", price:20, group:"Sweets", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/d/d7/Besan_ladoo.jpg/640px-Besan_ladoo.jpg"},
  {name:"Motichoor Ka Laddu", price:25, group:"Sweets", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/0/0c/Laddu.jpg/640px-Laddu.jpg"},
  {name:"Kaju Barfi", price:30, group:"Sweets", type:"Veg"},
  {name:"Simple Barfi", price:20, group:"Sweets", type:"Veg"},
  {name:"Horlicks Barfi", price:35, group:"Sweets", type:"Veg"},
  {name:"Lal Barfi", price:30, group:"Sweets", type:"Veg"},
  {name:"Cream Chop", price:40, group:"Sweets", type:"Veg"},
  {name:"Bada Cream Chop", price:50, group:"Sweets", type:"Veg"},
  {name:"Kala Jamun Cream Chop", price:25, group:"Sweets", type:"Veg"},
  {name:"Gud Wali Ras Madhuri", price:60, group:"Sweets", type:"Veg"},
  {name:"Cheeni Wali Ras Madhuri", price:55, group:"Sweets", type:"Veg"},
  {name:"Cheeni Wala Kala Kand", price:45, group:"Sweets", type:"Veg"},
  {name:"Gud Wala Kala Kand", price:50, group:"Sweets", type:"Veg"},
  {name:"Chandrakala", price:30, group:"Sweets", type:"Veg"},
  {name:"Laung Lata", price:30, group:"Sweets", type:"Veg"},
  {name:"खोवा गाजर का हलवा", price:65, group:"Sweets", type:"Veg", description:"100 Gram", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/0/0c/Gajar_ka_halwa.jpg/640px-Gajar_ka_halwa.jpg"},

  // SNACKS
  {name:"Samosa", price:12, group:"Snacks", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/c/c7/Samosa-01.jpg/640px-Samosa-01.jpg"},
  {name:"Kachori", price:15, group:"Snacks", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/f/f5/Kachori.jpg/640px-Kachori.jpg"},
  {name:"Nimki", price:10, group:"Snacks", type:"Veg"},
  {name:"Veg Cutlet (1 Piece)", price:35, group:"Snacks", type:"Veg"},
  {name:"Paneer Pakoda (1 Piece)", price:45, group:"Snacks", type:"Veg", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/e/e9/Paneer_Pakoda.JPG/640px-Paneer_Pakoda.JPG"},
  {name:"Potato Chips", price:10, group:"Snacks", type:"Veg"},
  {name:"Bangla Kachori", price:15, group:"Snacks", type:"Veg"},
  {name:"Bangla Nimki", price:10, group:"Snacks", type:"Veg"},
  {name:"Mathri (50 Gram)", price:30, group:"Snacks", type:"Veg"},
  {name:"Namkeen", price:10, group:"Snacks", type:"Veg"},
  {name:"Biscuits (₹10)", price:10, group:"Snacks", type:"Veg"},
  {name:"Fruit", price:15, group:"Snacks", type:"Veg"},
  {name:"Juice", price:20, group:"Snacks", type:"Veg"},
  {name:"Water Bottle", price:10, group:"Snacks", type:"Veg"},

  // PASTRIES & BAKERY
  {name:"Vanilla Pastry", price:60, group:"Pastries & Bakery", type:"Veg"},
  {name:"Chocolate Pastry", price:60, group:"Pastries & Bakery", type:"Veg"},
  {name:"Chocolate Lava Pastry", price:70, group:"Pastries & Bakery", type:"Veg"},
  {name:"Packet Cake (₹10)", price:10, group:"Pastries & Bakery", type:"Veg"},
  {name:"Aloo Patties", price:15, group:"Pastries & Bakery", type:"Veg"},
  {name:"Paneer Patties", price:35, group:"Pastries & Bakery", type:"Veg"},
  {name:"Mushroom Patties", price:45, group:"Pastries & Bakery", type:"Veg"},

  // DRY FRUITS
  {name:"Kaju Fried (50 Gram)", price:50, group:"Dry Fruits", type:"Veg"},
  {name:"Makhana Fried (50 Gram)", price:50, group:"Dry Fruits", type:"Veg"},
  {name:"Pista (50 Gram)", price:60, group:"Dry Fruits", type:"Veg"},

  // BIRYANI
  {name:"Desi Ghee Hyderabadi Veg Biryani", price:190, group:"Biryani", type:"Veg", description:"Paneer Biryani Rice, Paneer, Mushroom, Veggies, Raita + Onion", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/Hyderabadi_Vegetable_Biryani.jpg/640px-Hyderabadi_Vegetable_Biryani.jpg"},
  {name:"Desi Ghee Hyderabadi Chicken Biryani with Egg", price:210, group:"Biryani", type:"Non-Veg", description:"Dum Biryani Rice, 2 Chicken Pieces, 1 Egg, Raita + Onion", image:"https://upload.wikimedia.org/wikipedia/commons/thumb/1/18/Chicken_Biryani.jpg/640px-Chicken_Biryani.jpg"},

  // SANDWICHES
  {name:"Big Sandwich", price:30, group:"Sandwiches", type:"Veg"},
  {name:"Small Sandwich", price:25, group:"Sandwiches", type:"Veg"},
  {name:"Paneer Sandwich", price:50, group:"Sandwiches", type:"Veg"},

  // PIZZA & ROLLS
  {name:"Mexican Style Pizza Slice", price:70, group:"Pizza & Rolls", type:"Veg"},
  {name:"Italian Roll (1 Piece)", price:70, group:"Pizza & Rolls", type:"Veg"},

  // BULK FOOD
  {name:"Packet Cake (₹5)", price:5, group:"Bulk Food", type:"Veg"},
  {name:"Packet Cake (₹20)", price:20, group:"Bulk Food", type:"Veg"},
  {name:"Toffee", price:2, group:"Bulk Food", type:"Veg"},
  {name:"Chocolate (₹10)", price:10, group:"Bulk Food", type:"Veg"},
  {name:"Lotto Choco Pie", price:10, group:"Bulk Food", type:"Veg"},
  {name:"Packet Biscuit (₹5)", price:5, group:"Bulk Food", type:"Veg"},
  {name:"Packet Biscuit (₹10)", price:10, group:"Bulk Food", type:"Veg"},
  {name:"Peanut Packet", price:5, group:"Bulk Food", type:"Veg"},
  {name:"Haldi Nam Bhujia", price:5, group:"Bulk Food", type:"Veg"},
  {name:"Perk", price:5, group:"Bulk Food", type:"Veg"},
  {name:"Five Star (₹5)", price:5, group:"Bulk Food", type:"Veg"},
  {name:"Five Star (₹10)", price:10, group:"Bulk Food", type:"Veg"},
  {name:"Dairy Milk (₹5)", price:5, group:"Bulk Food", type:"Veg"},
  {name:"Dairy Milk (₹10)", price:10, group:"Bulk Food", type:"Veg"},

  // THALI
  {name:"Veg Thali", price:280, group:"Thali", type:"Veg", description:"2 Roti, India Gate Rice, Dal Tadka, Salad, Small Pickle, Mix Veg Sabzi, Paneer Sabzi, Ghee Gulab Jamun, 1 Spoon. Packed."},
  {name:"Chicken Thali", price:350, group:"Thali", type:"Non-Veg", description:"2 Roti, India Gate Rice, 2 Chicken Pieces, Salad, Ghee Gulab Jamun, Small Pickle."},
  {name:"Mutton Thali", price:450, group:"Thali", type:"Non-Veg", description:"2 Mutton Pieces, India Gate Rice, 2 Roti, Salad, Ghee Gulab Jamun, Pickle."}
];

const groupOrder = [
  "Sweets","Snacks","Pastries & Bakery","Dry Fruits",
  "Biryani","Sandwiches","Pizza & Rolls","Bulk Food","Thali"
];

const quantities = {};

function createImage(item) {
  const img = document.createElement("img");
  img.alt = item.name;
  img.loading = "lazy";

  if (item.image) {
    img.src = item.image;
  } else {
    // Nice colored placeholder with item name
    const colors = ["7b1e1e","16813c","2465a8","d28b19","5d4e37"];
    const color = colors[item.name.length % colors.length];
    img.src = `https://placehold.co/400x300/${color}/ffffff?text=${encodeURIComponent(item.name.substring(0,18))}`;
  }

  img.onerror = function() {
    this.onerror = null;
    this.src = `https://placehold.co/400x300/e8e8e8/555555?text=${encodeURIComponent(item.name.substring(0,18))}`;
  };
  return img;
}

function renderMenu() {
  const menu = document.getElementById("menu");
  menu.innerHTML = "";

  const catFilter = document.getElementById("category").value;
  const typeFilter = document.getElementById("foodType").value;
  const search = document.getElementById("search").value.trim().toLowerCase();

  groupOrder.forEach(group => {
    if (catFilter && group !== catFilter) return;

    const groupItems = items
      .map((item, index) => ({...item, index}))
      .filter(item => {
        if (item.group !== group) return false;
        if (typeFilter && item.type !== typeFilter) return false;
        if (search && !item.name.toLowerCase().includes(search)) return false;
        return true;
      });

    if (!groupItems.length) return;

    const heading = document.createElement("h2");
    heading.className = "section-title";
    heading.textContent = group;
    menu.appendChild(heading);

    const grid = document.createElement("div");
    grid.className = "menu-grid";

    groupItems.forEach(item => {
      const card = document.createElement("div");
      card.className = "item-card";
      card.appendChild(createImage(item));

      const info = document.createElement("div");
      info.className = "item-info";

      const badge = document.createElement("span");
      badge.className = "badge " + (item.type === "Veg" ? "veg" : "nonveg");
      badge.textContent = item.type;

      const name = document.createElement("h3");
      name.textContent = item.name;

      const desc = document.createElement("p");
      desc.className = "description";
      desc.textContent = item.description || "";

      const price = document.createElement("div");
      price.className = "price";
      price.textContent = "₹" + item.price + (item.name === "खोवा गाजर का हलवा" ? " / 100 Gram" : "");

      const controls = document.createElement("div");
      controls.className = "quantity-control";

      const minus = document.createElement("button");
      minus.textContent = "−";
      minus.onclick = () => changeQuantity(item.index, -1);

      const qtyInput = document.createElement("input");
      qtyInput.type = "number";
      qtyInput.min = "0";
      qtyInput.value = quantities[item.index] || 0;
      qtyInput.id = "qty-" + item.index;
      qtyInput.addEventListener("change", function() {
        let val = parseInt(this.value) || 0;
        if (val < 0) val = 0;
        quantities[item.index] = val;
        this.value = val;
        updateCart();
      });
      qtyInput.addEventListener("keydown", function(e) {
        if (e.key === "Enter") {
          this.blur();
        }
      });

      const plus = document.createElement("button");
      plus.textContent = "+";
      plus.onclick = () => changeQuantity(item.index, 1);

      controls.append(minus, qtyInput, plus);
      info.append(badge, name, desc, price, controls);
      card.appendChild(info);
      grid.appendChild(card);
    });

    menu.appendChild(grid);
  });
}

function changeQuantity(index, change) {
  quantities[index] = Math.max(0, (quantities[index] || 0) + change);
  const input = document.getElementById("qty-" + index);
  if (input) input.value = quantities[index];
  updateCart();
}

function updateCart() {
  const cart = document.getElementById("cartItems");
  cart.innerHTML = "";
  let total = 0;
  let hasItems = false;

  items.forEach((item, index) => {
    const qty = quantities[index] || 0;
    if (qty > 0) {
      hasItems = true;
      const amount = qty * item.price;
      total += amount;
      const line = document.createElement("p");
      line.textContent = `${item.name} × ${qty} = ₹${amount}`;
      cart.appendChild(line);
    }
  });

  if (!hasItems) cart.textContent = "No items selected.";
  document.getElementById("total").textContent = total;
}

function clearCart() {
  for (let key in quantities) {
    quantities[key] = 0;
  }
  renderMenu();
  updateCart();
}

function getOrderMessage() {
  const school = document.getElementById("school").value.trim();
  const person = document.getElementById("person").value.trim();
  const phone = document.getElementById("phone").value.trim();
  const date = document.getElementById("date").value;
  const time = document.getElementById("time").value;
  const address = document.getElementById("address").value.trim();

  let message = "THE WOCADO CANTEEN - NEW ORDER\n\n";
  message += "School / Organisation: " + school + "\n";
  message += "Name: " + person + "\n";
  message += "Phone: " + phone + "\n";
  message += "Delivery Date: " + date + "\n";
  message += "Delivery Time: " + time + "\n";
  message += "Address: " + address + "\n\n";
  message += "ORDER DETAILS:\n";

  let total = 0;
  let hasItems = false;

  items.forEach((item, index) => {
    const qty = quantities[index] || 0;
    if (qty > 0) {
      hasItems = true;
      const amount = qty * item.price;
      total += amount;
      message += item.name + " × " + qty + " = ₹" + amount + "\n";
    }
  });

  if (!hasItems) {
    alert("Please select at least one item.");
    return null;
  }

  message += "\nTotal: ₹" + total;
  message += "\nPacking charges will apply.";
  message += "\n\nThank you for choosing The Wocado Canteen!";
  return message;
}

function validateOrder() {
  const fields = ["school", "person", "phone", "date", "time", "address"];
  for (const id of fields) {
    const field = document.getElementById(id);
    if (!field.value.trim()) {
      alert("Please fill all required customer details.");
      field.focus();
      return false;
    }
  }
  return true;
}

function sendWhatsApp() {
  if (!validateOrder()) return;
  const message = getOrderMessage();
  if (!message) return;
  const url = "https://wa.me/918541076876?text=" + encodeURIComponent(message);
  window.open(url, "_blank");
}

function sendEmail() {
  if (!validateOrder()) return;
  const message = getOrderMessage();
  if (!message) return;
  const subject = encodeURIComponent("New Order - T
