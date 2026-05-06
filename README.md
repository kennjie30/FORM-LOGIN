# FORM-LOGIN
 <title>Login & Register</title>
  <style>
    body {
      font-family: Arial;
      background: #1e1e2f;
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }

    .container {
      background: #2c2c3e;
      padding: 20px;
      border-radius: 10px;
      width: 300px;
      text-align: center;
    }

    input {
      width: 90%;
      padding: 10px;
      margin: 10px 0;
      border: none;
      border-radius: 5px;
    }

    button {
      padding: 10px;
      width: 100%;
      border: none;
      border-radius: 5px;
      background: hsl(192, 91%, 30%);
      color: white;
      cursor: pointer;
    }

    button:hover {
      background: #45a049;
    }

    .login-btn {
      background: #2196F3;
    }

    .login-btn:hover {
      background: #1976D2;
    }
  </style>
</head>
<body>

<div class="container">
  <h2>Register</h2>
  <input type="text" id="regUsername" placeholder="Username">
  <input type="password" id="regPassword" placeholder="Password">
  <button onclick="register()">Daftar</button>

  <h2>Login</h2>
  <input type="text" id="loginUsername" placeholder="Username">
  <input type="password" id="loginPassword" placeholder="Password">
  <button class="login-btn" onclick="login()">Login</button>
</div>

<script>
  function register() {
    let username = document.getElementById("regUsername").value;
    let password = document.getElementById("regPassword").value;

    if (username === "" || password === "") {
      alert("Isi semua field!");                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       
      return;
    }

    localStorage.setItem("username", username);
    localStorage.setItem("password", password);

    alert("Berhasil daftar!");
  }

  function login() {
    let username = document.getElementById("loginUsername").value;
    let password = document.getElementById("loginPassword").value;

    let savedUser = localStorage.getItem("username");
    let savedPass = localStorage.getItem("password");

    if (username === savedUser && password === savedPass) {
      alert("Login berhasil!");
    } else {
      alert("Login gagal! Silakan daftar dulu.");
    }
  }
</script>

</body>
</html>

