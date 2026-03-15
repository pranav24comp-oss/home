<!DOCTYPE html>
<html>
<head>
<title>Hustle Theory</title>

<style>

body{
    font-family: Arial, sans-serif;
    margin:0;
    background:#f6f8fb;
}

/* NAVBAR */

.navbar{
    background:#1f2937;
    color:white;
    padding:15px 40px;
    display:flex;
    justify-content:space-between;
}

.nav-links a{
    color:white;
    text-decoration:none;
    margin-left:20px;
}

.nav-links a:hover{
    text-decoration:underline;
}


/* HERO */

.hero{
    text-align:center;
    padding:80px 20px;
    background:linear-gradient(135deg,#4f46e5,#06b6d4);
    color:white;
}

.hero h1{
    font-size:48px;
}

.hero p{
    max-width:500px;
    margin:auto;
}

.hero button{
    margin-top:20px;
    padding:12px 25px;
    border:none;
    border-radius:6px;
    background:white;
    color:#333;
    font-size:16px;
    cursor:pointer;
}

.hero button:hover{
    background:#ddd;
}


/* PROGRESS */

.progress{
    text-align:center;
    padding:50px;
}

.progress-bar{
    width:60%;
    margin:auto;
    background:#e5e7eb;
    height:25px;
    border-radius:20px;
    overflow:hidden;
}

.progress-fill{
    width:0%;
    height:100%;
    background:#22c55e;
}


/* MODULES */

.modules{
    padding:40px;
}

.modules h2{
    text-align:center;
}

.module-container{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    margin-top:30px;
}

.card{
    background:white;
    width:220px;
    padding:20px;
    margin:15px;
    border-radius:12px;
    box-shadow:0 4px 10px rgba(0,0,0,0.1);
    text-align:center;
    transition:0.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card button{
    margin-top:10px;
    padding:8px 15px;
    border:none;
    background:#4f46e5;
    color:white;
    border-radius:5px;
    cursor:pointer;
}


/* BADGES */

.badges{
    text-align:center;
    padding:50px;
    background:#eef2ff;
}

.badge{
    display:inline-block;
    background:white;
    padding:15px 25px;
    margin:10px;
    border-radius:10px;
    box-shadow:0 3px 8px rgba(0,0,0,0.1);
}


/* FOOTER */

footer{
    background:#1f2937;
    color:white;
    text-align:center;
    padding:25px;
}

</style>
</head>

<body>

<!-- NAVBAR -->

<div class="navbar">

<div><b>Hustle Theory</b></div>

<div class="nav-links">
<a href="#">Home</a>
<a href="#">Modules</a>
<a href="#">Progress</a>
<a href="#">About</a>
</div>

</div>


<!-- HERO -->

<div class="hero">

<h1>Hustle Theory</h1>

<h3>Financial Literacy Made Fun for Teens</h3>

<p>
Learn how to earn, save, invest, and stay safe with money
through games and quizzes.
</p>

<button>Start Learning</button>

</div>


<!-- PROGRESS -->

<div class="progress">

<h2>Your Progress</h2>

<p>Progress: 0% Completed</p>

<div class="progress-bar">
<div class="progress-fill"></div>
</div>

</div>


<!-- MODULES -->

<div class="modules">

<h2>Learning Modules</h2>

<div class="module-container">

<div class="card">
<h3>💰 Income & Expenses</h3>
<p>Learn how money comes and goes.</p>
<p>Unlocked ✅</p>
<button>Start</button>
</div>

<div class="card">
<h3>📈 Investments</h3>
<p>Understand how money grows.</p>
<p>Locked 🔒</p>
<button>Start</button>
</div>

<div class="card">
<h3>🛡 Insurance</h3>
<p>Protect yourself from risks.</p>
<p>Locked 🔒</p>
<button>Start</button>
</div>

<div class="card">
<h3>🏛 Taxes</h3>
<p>Learn why we pay taxes.</p>
<p>Locked 🔒</p>
<button>Start</button>
</div>

<div class="card">
<h3>⚠ Financial Scams</h3>
<p>Stay safe from fraud.</p>
<p>Locked 🔒</p>
<button>Start</button>
</div>

</div>
</div>


<!-- BADGES -->

<div class="badges">

<h2>Rewards & Badges</h2>

<div class="badge">🏆 Budget Boss</div>
<div class="badge">💰 Smart Investor</div>
<div class="badge">🛡 Scam Shield</div>

</div>


<!-- FOOTER -->

<footer>

<p>Hustle Theory – Financial Literacy for Teens</p>

<p>College Project | 2026</p>

<p>© 2026 Hustle Theory</p>

</footer>

</body>
</html>
