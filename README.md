<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>MLBB Diamond Shop</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #0f172a;
      color: #fff;
    }
    header {
      background: #1e293b;
      padding: 15px;
      text-align: center;
      font-size: 22px;
      font-weight: bold;
    }
    .container {
      padding: 20px;
    }
    .card {
      background: #1e293b;
      padding: 15px;
      margin-bottom: 15px;
      border-radius: 10px;
    }
    button {
      background: #22c55e;
      border: none;
      padding: 10px;
      width: 100%;
      color: white;
      border-radius: 5px;
      cursor: pointer;
      font-weight: bold;
    }
    input, select {
      width: 100%;
      padding: 10px;
      margin-top: 10px;
      border-radius: 5px;
      border: none;
    }
  </style>
</head>
<body>

<header>💎 MLBB Diamond Shop</header>

<div class="container">

  <div class="card">
    <h3>Select Diamonds</h3>
    <select id="diamonds">
      <option value="50 Diamonds - ₱49">50 Diamonds - ₱49</option>
      <option value="100 Diamonds - ₱95">100 Diamonds - ₱95</option>
      <option value="250 Diamonds - ₱230">250 Diamonds - ₱230</option>
      <option value="500 Diamonds - ₱450">500 Diamonds - ₱450</option>
    </select>
  </div>

  <div class="card">
    <h3>Enter Account Details</h3>
    <input type="text" id="userId" placeholder="User ID">
    <input type="text" id="serverId" placeholder="Server ID">
  </div>

  <div class="card">
    <h3>Payment Method</h3>
    <select id="payment">
      <option>GCash</option>
      <option>PayMaya</option>
      <option>Load</option>
    </select>
  </div>

  <div class="card">
    <button onclick="placeOrder()">Place Order</button>
  </div>

</div>

<script>
function placeOrder() {
  let diamonds = document.getElementById("diamonds").value;
  let userId = document.getElementById("userId").value;
  let serverId = document.getElementById("serverId").value;
  let payment = document.getElementById("payment").value;

  if (!userId || !serverId) {
    alert("Please fill in your User ID and Server ID.");
    return;
  }

  alert(
    "Order Summary:\n\n" +
    diamonds + "\nUser ID: " + userId +
    "\nServer ID: " + serverId +
    "\nPayment: " + payment +
    "\n\nSend payment and wait for confirmation!"
  );
}
</script>

</body>
</html>
