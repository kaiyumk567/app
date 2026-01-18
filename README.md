# app
web developer 
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>EarnX - Earn Money</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{font-family:Arial;background:#f4f6f8;margin:0}
.header{background:#0d6efd;color:#fff;padding:15px;text-align:center}
.card{background:#fff;margin:15px;padding:15px;border-radius:10px}
.btn{background:#0d6efd;color:#fff;padding:12px;border:none;border-radius:8px;width:100%;margin-top:10px;font-size:16px}
.balance{font-size:22px;font-weight:bold}
input{width:100%;padding:10px;margin-top:8px}
</style>
</head>

<body>

<div class="header">
<h2>EarnX</h2>
<p>Your Balance: <span class="balance" id="bal">0</span> coins</p>
</div>

<div class="card">
<h3>Daily Check-in</h3>
<button class="btn" onclick="earn(10)">Get 10 Coins</button>
</div>

<div class="card">
<h3>Watch Ad</h3>
<button class="btn" onclick="earn(20)">Watch & Earn 20</button>
</div>

<div class="card">
<h3>Complete Task</h3>
<button class="btn" onclick="earn(30)">Task Done +30</button>
</div>

<div class="card">
<h3>Withdraw</h3>
<input placeholder="Bkash / Nagad Number">
<input placeholder="Coins Amount">
<button class="btn">Submit Request</button>
</div>

<script>
let balance = 0;
function earn(x){
  balance += x;
  document.getElementById("bal").innerText = balance;
  alert("You earned "+x+" coins");
}
</script>

</body>
</html>
