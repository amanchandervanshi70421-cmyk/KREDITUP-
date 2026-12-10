# KREDITUP-
KREDITUP Customer Loan Repayment Portal

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KREDITUP - Login</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;font-family:Arial,sans-serif;
 background:#f1f5fb;min-height:100vh;
 display:flex;align-items:center;justify-content:center;
 padding:20px
}
.card{
 background:white;width:100%;max-width:390px;
 border-radius:20px;overflow:hidden;
 box-shadow:0 8px 30px #102b5020
}
.header{
 background:#102b50;color:white;padding:32px 25px
}
.logo{font-size:27px;font-weight:bold}
.header h1{font-size:25px;margin:35px 0 8px}
.header p{color:#d3dfef;font-size:14px}
.content{padding:28px 24px}
label{font-weight:bold;font-size:14px}
.phone{
 display:flex;align-items:center;
 border:1px solid #ccd5e2;border-radius:10px;
 margin-top:12px;padding:14px
}
.phone span{font-weight:bold;margin-right:10px}
.phone input{
 border:0;outline:none;width:100%;font-size:16px
}
button{
 width:100%;background:#1769c2;color:white;
 border:0;border-radius:10px;padding:16px;
 font-size:16px;font-weight:bold;margin-top:20px
}
button:disabled{opacity:.5}
.note{text-align:center;color:#777;font-size:12px;margin-top:22px}
#message{font-size:13px;text-align:center;margin-top:15px}
</style>
</head>
<body>
<div class="card">
 <div class="header">
  <div class="logo">◆ KREDITUP</div>
  <h1>Welcome Back!</h1>
  <p>Customer Login Portal</p>
 </div>
 <div class="content">
  <h2>Login to your account</h2>
  <p>Enter your registered mobile number.</p>
  <form id="loginForm">
   <label for="mobile">Mobile Number</label>
   <div class="phone">
    <span>+91</span>
    <input id="mobile" type="tel"
     inputmode="numeric" maxlength="10"
     placeholder="Enter 10 digit number" required>
   </div>
   <button id="continueBtn" type="submit">CONTINUE</button>
  </form>
  <div id="message"></div>
  <p class="note">KREDITUP Customer Portal<br>
  Demo version – Login is not yet verified.</p>
 </div>
</div>
<script>
document.getElementById("loginForm").addEventListener("submit",function(e){
 e.preventDefault();
 const number=document.getElementById("mobile").value;
 const msg=document.getElementById("message");
 if(!/^[6-9][0-9]{9}$/.test(number)){
  msg.textContent="Please enter a valid 10-digit mobile number.";
  msg.style.color="red";
  return;
 }
 msg.textContent="Demo screen only. Real OTP verification is not enabled.";
 msg.style.color="#1769c2";
});
</script>
</body>
</html>

