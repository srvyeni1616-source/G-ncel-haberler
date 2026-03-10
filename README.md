<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Eslina Haber</title>

<style>

body{
margin:0;
font-family:Arial;
background:#f4f4f4;
}

header{
background:#c40000;
color:white;
padding:20px;
text-align:center;
}

nav{
background:#222;
padding:10px;
text-align:center;
}

nav a{
color:white;
margin:15px;
text-decoration:none;
font-weight:bold;
}

.container{
width:90%;
margin:auto;
margin-top:20px;
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.news{
background:white;
padding:15px;
border-radius:8px;
box-shadow:0 0 10px rgba(0,0,0,0.1);
}

.news img{
width:100%;
border-radius:5px;
}

footer{
background:#111;
color:white;
text-align:center;
padding:15px;
margin-top:30px;
}

</style>

</head>

<body>

<header>
<h1>Eslina Haber</h1>
<p>Dünya | İslam | Filistin</p>
</header>

<nav>
<a href="#">Ana Sayfa</a>
<a href="#">Dünya</a>
<a href="#">İslam</a>
<a href="#">Filistin</a>
</nav>

<div class="container">

<div class="news">
<img src="https://via.placeholder.com/400x200">
<h3>Filistin Haberleri</h3>
<p>Filistin'de yaşanan gelişmeler ve son haberler.</p>
</div>

<div class="news">
<img src="https://via.placeholder.com/400x200">
<h3>Günün Ayeti</h3>
<p>Şüphesiz Allah sabredenlerle beraberdir.</p>
</div>

<div class="news">
<img src="https://via.placeholder.com/400x200">
<h3>İslam Bilgisi</h3>
<p>İslam hakkında önemli bilgiler ve hatırlatmalar.</p>
</div>

</div>

<footer>
<p>© 2026 Eslina Haber</p>
</footer>

</body>
</html>
