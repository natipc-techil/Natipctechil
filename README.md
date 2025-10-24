<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>נתי הרכבת מחשב</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<style>
/* === העיצוב שלך בדיוק כמו שהיה === */
* {margin:0; padding:0; box-sizing:border-box; font-family:'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;}
body {overflow-x:hidden; min-height:100vh; background: linear-gradient(135deg,#0f0f0f,#1a1a2e); color:white; padding:20px; position:relative;}
.star {position:absolute;width:3px;height:3px;background:white;border-radius:50%;opacity:0.8;animation-name:fall;animation-timing-function:linear;animation-iteration-count:infinite;}
@keyframes fall {0%{transform:translateY(-10px);opacity:0;}10%{opacity:1;}100%{transform:translateY(100vh);opacity:0;}}
@keyframes entrance {0%{opacity:0;transform:scale(0.5) rotate(-10deg);}50%{opacity:1;transform:scale(1.05) rotate(5deg);}100%{opacity:1;transform:scale(1) rotate(0deg);}}
header {background:rgba(0,0,0,0.3);backdrop-filter:blur(10px);border-bottom:1px solid #4a5568;padding:24px;margin-bottom:32px;border-radius:16px;animation:entrance 1s ease-out;}
.header-content {display:flex;justify-content:space-between;align-items:center;}
.logo {display:flex;align-items:center;gap:12px;}
.logo i {font-size:32px;color:#63b3ed;animation:spin 4s linear infinite;}
.logo h1 {font-size:28px;font-weight:bold;background:linear-gradient(90deg,#63b3ed,#9f7aea);-webkit-background-clip:text;-webkit-text-fill-color:transparent;animation:glow 2s infinite alternate;}
@keyframes spin {0%{transform:rotate(0deg);}100%{transform:rotate(360deg);}}
@keyframes glow {0%{text-shadow:0 0 5px #63b3ed;}100%{text-shadow:0 0 20px #9f7aea;}}
.grid {display:grid;grid-template-columns:1fr;gap:32px;animation:entrance 1.2s ease-out;}
@media(min-width:768px){.grid{grid-template-columns:1fr 1fr;}}
.section-title{text-align:center;margin-bottom:32px;}
.section-title h2{font-size:32px;font-weight:bold;margin-bottom:8px;animation:bounceIn 1s;}
.section-title p{color:#a0aec0;}
@keyframes bounceIn{0%{transform:scale(0.5);}50%{transform:scale(1.2);}70%{transform:scale(0.9);}100%{transform:scale(1);}}
.components-grid{display:grid;grid-template-columns:1fr 1fr;gap:24px;}
.component-card{background:rgba(45,55,72,0.5);backdrop-filter:blur(10px);border:1px solid #4a5568;border-radius:16px;padding:24px;cursor:pointer;transition:all 0.3s ease;animation:fadeInUp 1s ease forwards;}
.component-card:hover{transform:scale(1.05);box-shadow:0 0 20px #63b3ed,0 0 40px #9f7aea;}
.component-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px;}
.component-icon{width:48px;height:48px;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:24px;animation:jump 2s infinite;}
.blue{background:#3182ce;} .red{background:#e53e3e;} .green{background:#38a169;} .purple{background:#805ad5;}
.price{font-size:24px;font-weight:bold;color:#68d391;}
.component-card h3{font-size:20px;font-weight:600;margin-bottom:8px;}
.component-card p{color:#a0aec0;font-size:14px;margin-bottom:16px;}
.btn{width:100%;padding:12px 16px;border-radius:12px;border:none;font-weight:600;cursor:pointer;transition:all 0.2s ease;position:relative;overflow:hidden;}
.btn-add{background:#2d3748;color:white;animation:colorShift 6s infinite alternate;}
.btn-checkout{background:linear-gradient(90deg,#3182ce,#805ad5);color:white;}
.btn-checkout:hover{opacity:0.9;transform:scale(1.1);animation:pulse 1s infinite;}
.btn-back{background:#718096;color:white;}
.btn-back:hover{transform:scale(1.05);}
@keyframes colorShift{0%{background:#3182ce;}25%{background:#9f7aea;}50%{background:#e53e3e;}75%{background:#38a169;}100%{background:#805ad5;}}
@keyframes fadeInUp{0%{opacity:0;transform:translateY(50px);}100%{opacity:1;transform:translateY(0);}}
@keyframes jump{0%,100%{transform:translateY(0);}50%{transform:translateY(-10px);}}
@keyframes pulse{0%{transform:scale(1);}50%{transform:scale(1.1);}100%{transform:scale(1);}}
.cart-container{background:rgba(45,55,72,0.5);backdrop-filter:blur(10px);border:1px solid #4a5568;border-radius:16px;padding:24px;animation:fadeInUp 1.5s;}
.cart-empty{text-align:center;padding:48px 0;}
.cart-empty i{font-size:64px;color:#718096;margin-bottom:16px;}
.cart-items{max-height:400px;overflow-y:auto;margin-bottom:24px;}
.cart-item{display:flex;justify-content:space-between;align-items:center;background:rgba(58,68,89,0.5);padding:16px;border-radius:12px;margin-bottom:12px;border:1px solid #4a5568;transition:all 0.3s;}
.cart-item:hover{transform:scale(1.05);box-shadow:0 0 20px #63b3ed;}
.item-info{display:flex;align-items:center;gap:12px;}
.item-icon{width:40px;height:40px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:20px;}
.item-details h4{font-weight:600;margin-bottom:4px;}
.item-details .item-price{color:#68d391;font-size:14px;}
.remove-btn{background:none;border:none;color:#fc8181;cursor:pointer;font-size:20px;padding:4px;border-radius:6px;transition:all 0.2s ease;}
.remove-btn:hover{background:rgba(252,129,129,0.1);color:#feb2b2;}
.total-section{display:flex;justify-content:space-between;align-items:center;padding-top:16px;border-top:1px solid #4a5568;margin-top:16px;}
.total-label{font-size:20px;font-weight:bold;}
.total-amount{font-size:28px;font-weight:bold;color:#68d391;}
.btn-group{display:flex;flex-direction:column;gap:12px;margin-top:24px;}
.info-box{background:rgba(58,68,89,0.5);backdrop-filter:blur(10px);padding:20px;border-radius:16px;margin-bottom:24px;transition:all 0.3s;animation:fadeInUp 1.5s;}
.info-box:hover{transform:scale(1.05);box-shadow:0 0 20px #63b3ed;}
</style>
</head>
<body>

<!-- ====== כוכבים נופלים ====== -->
<script>
for(let i=0;i<50;i++){
  let star=document.createElement('div');
  star.className='star';
  star.style.left=Math.random()*100+'%';
  star.style.top=Math.random()*100+'%';
  star.style.width=(2+Math.random()*2)+'px';
  star.style.height=(2+Math.random()*2)+'px';
  star.style.animationDuration=(5+Math.random()*5)+'s';
  document.body.appendChild(star);
}
</script>

<header>
  <div class="header-content">
    <div class="logo"><i class="fas fa-box"></i><h1>נתי הרכבת מחשב</h1></div>
    <div class="cart-info"><i class="fas fa-shopping-cart"></i><span class="cart-count">0</span><span> פריטים</span></div>
  </div>
</header>

<div class="info-box"><h3>למה להרכיב אצלנו?</h3><p>אני בונה מחשבים בלבד, <strong>מגיע לביקור רק בצפון</strong>.</p></div>
<div class="info-box"><h3>טיפים לבחירת רכיבים</h3><p>בחר מעבד תואם ללוח אם, זיכרון RAM מספק, ואחסון מהיר.</p></div>

<div class="components-section">
  <div class="section-title"><h2>רכיבי מחשב</h2><p>בחר את הרכיבים להרכבת המחשב האישי שלך</p></div>
  <div class="components-grid">
    <div class="component-card" onclick="addToCart('כרטיס מסך',50,'blue')">
      <div class="component-header"><div class="component-icon blue"><i class="fas fa-tv"></i></div><div class="price">50₪</div></div>
      <h3>כרטיס מסך</h3><p>כרטיס מסך איכותי למשחקים ועבודה מקצועית</p><button class="btn btn-add">הוסף לסל</button>
    </div>
    <div class="component-card" onclick="addToCart('מעבד (CPU)',50,'red')">
      <div class="component-header"><div class="component-icon red"><i class="fas fa-microchip"></i></div><div class="price">50₪</div></div>
      <h3>מעבד (CPU)</h3><p>מעבד דור חדש לביצועים מרביים</p><button class="btn btn-add">הוסף לסל</button>
    </div>
    <div class="component-card" onclick="addToCart('זיכרון RAM',50,'green')">
      <div class="component-header"><div class="component-icon green"><i class="fas fa-memory"></i></div><div class="price">50₪</div></div>
      <h3>זיכרון RAM</h3><p>זיכרון DDR4 מהיר לרב-משימות חלק</p><button class="btn btn-add">הוסף לסל</button>
    </div>
    <div class="component-card" onclick="addToCart('NVMe SSD',50,'purple')">
      <div class="component-header"><div class="component-icon purple"><i class="fas fa-hdd"></i></div><div class="price">50₪</div></div>
      <h3>NVMe SSD</h3><p>אחסון NVMe על-מהיר להפעלה וטעינה מהירה</p><button class="btn btn-add">הוסף לסל</button>
    </div>
  </div>
  <button id="contactBtn" class="btn btn-add" style="margin-top:20px;">צור קשר</button>
</div>

<div class="cart-section">
  <div class="section-title"><h2>סל הקניות</h2><p>הרכיבים שבחרת</p></div>
  <div class="cart-container" id="cartContainer">
    <div class="cart-empty" id="cartEmpty"><i class="fas fa-shopping-cart"></i><p>הסל שלך ריק</p></div>
    <div class="cart-items" id="cartItemsList" style="display:none;"></div>
    <div class="total-section" id="totalSection" style="display:none;"><span class="total-label">סה"כ:</span><span class="total-amount" id="totalAmount">0₪</span></div>
    <div class="btn-group" id="buttonGroup" style="display:none;">
      <button class="btn btn-clear" onclick="clearCart()"><i class="fas fa-trash"></i> נקה סל</button>
      <button id="continueToPayment" class="btn btn-checkout" onclick="showPayment()">המשך לתשלום</button>
    </div>
  </div>

  <div class="payment-section" id="paymentSection" style="display:none;">
    <div class="section-title"><h2>תשלום</h2><p>בחר שיטת תשלום:</p></div>
    <div class="cart-container">
      <div id="paypal-container"></div>
      <button class="btn btn-add" onclick="alert('לשלם במזומן או קאשקאש')">מזומן / KashKash</button>
      <button class="btn btn-back" onclick="hidePayment()">חזרה לעגלת הקניות</button>
    </div>
  </div>
</div>

<!-- ====== PayPal SDK ====== -->
<script src="https://www.paypal.com/sdk/js?client-id=AZvzYHlGeFvGV6qzJtrZdVEOOn6VGFGCeRL473ccrrgzhk9W49FSACVhnz267yAyjJmVAOBLziQcOZKU&currency=ILS"></script>

<script>
let cart = [];
let totalPrice = 0;

function addToCart(name, price, color){
  cart.push({name, price, color});
  updateCart();
}
function removeFromCart(index){cart.splice(index,1);updateCart();}
function clearCart(){cart=[];updateCart();}
function getItemIcon(name){
  switch(name){
    case 'כרטיס מסך': return '<i class="fas fa-tv"></i>';
    case 'מעבד (CPU)': return '<i class="fas fa-microchip"></i>';
    case 'זיכרון RAM': return '<i class="fas fa-memory"></i>';
    case 'NVMe SSD': return '<i class="fas fa-hdd"></i>';
    default: return '<i class="fas fa-box"></i>';
  }
}

function updateCart(){
  const cartItemsList=document.getElementById('cartItemsList');
  const cartEmpty=document.getElementById('cartEmpty');
  const totalSection=document.getElementById('totalSection');
  const buttonGroup=document.getElementById('buttonGroup');
  const cartCount=document.querySelector('.cart-count');
  totalPrice = cart.reduce((sum,item)=>sum+item.price,0);
  if(cart.length===0){
    cartEmpty.style.display='block';
    cartItemsList.style.display='none';
    totalSection.style.display='none';
    buttonGroup.style.display='none';
    cartCount.textContent='0';
  } else {
    cartEmpty.style.display='none';
    cartItemsList.style.display='block';
    totalSection.style.display='flex';
    buttonGroup.style.display='flex';
    cartCount.textContent=cart.length;
    cartItemsList.innerHTML = cart.map((item,index)=>`
      <div class="cart-item">
        <div class="item-info">
          <div class="item-icon ${item.color}">${getItemIcon(item.name)}</div>
          <div class="item-details"><h4>${item.name}</h4><div class="item-price">${item.price}₪</div></div>
        </div>
        <button class="remove-btn" onclick="removeFromCart(${index})"><i class="fas fa-trash"></i></button>
      </div>`).join('');
    document.getElementById('totalAmount').textContent = totalPrice + '₪';
  }
}

function showPayment(){
  if(cart.length === 0) return alert('הסל ריק!');
  document.getElementById('paymentSection').style.display='block';
  renderPaypalButton();
}
function hidePayment(){
  document.getElementById('paymentSection').style.display='none';
}

function renderPaypalButton() {
  const container = document.getElementById('paypal-container');
  container.innerHTML = '';
  paypal.Buttons({
    createOrder: (data, actions) => actions.order.create({
      purchase_units: [{ amount: { value: totalPrice.toString() } }]
    }),
    onApprove: (data, actions) => actions.order.capture().then(details => {
      alert('תודה על התשלום, ' + details.payer.name.given_name + '!');
      clearCart();
      hidePayment();
    })
  }).render('#paypal-container');
}
</script>

</body>
</html>
