
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080808">
<title>NEXOPLAY - Seu universo de entretenimento</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #080808;
  color: white;
  font-family: Arial, sans-serif;
}
header {
  padding: 22px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #302617;
}
.logo {
  color: #d5ad55;
  font-size: 27px;
  font-weight: 900;
}
nav { color: #ddd; font-size: 14px; }
.hero {
  padding: 65px 25px;
  background: linear-gradient(90deg,#080808,#302617,#080808);
}
.hero h1 { font-size: 36px; color: #e2bd70; }
.hero p { color: #ddd; line-height: 1.6; }
h2 { color: #d5ad55; padding: 0 20px; }
.catalog {
  display: flex;
  gap: 14px;
  overflow-x: auto;
  padding: 15px 20px 30px;
}
.movie {
  min-width: 145px;
  height: 205px;
  border-radius: 9px;
  background: linear-gradient(145deg,#493820,#151515);
  display: flex;
  align-items: end;
  padding: 12px;
  color: white;
  font-weight: bold;
  border: 1px solid #574326;
}
footer {
  padding: 25px;
  color: #999;
  text-align: center;
}
</style>
</head>
<body>
<header>
  <div class="logo">NEXOPLAY</div>
  <nav>INÍCIO &nbsp; FILMES &nbsp; SÉRIES</nav>
</header>
<section class="hero">
  <h1>Seu universo de entretenimento</h1>
  <p>Grandes histórias, grandes emoções.<br>
  Bem-vindo à NEXOPLAY.</p>
</section>
<h2>Filmes em destaque</h2>
<div class="catalog">
  <div class="movie">Cinema 01</div>
  <div class="movie">Cinema 02</div>
  <div class="movie">Cinema 03</div>
  <div class="movie">Cinema 04</div>
</div>
<h2>Séries em destaque</h2>
<div class="catalog">
  <div class="movie">Série 01</div>
  <div class="movie">Série 02</div>
  <div class="movie">Série 03</div>
</div>
<footer>NEXOPLAY © 2026 — Entretenimento com qualidade.</footer>
</body>
</html>
