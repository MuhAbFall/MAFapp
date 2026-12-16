
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<title>PlayMAFapp - Game Download Center</title>
<meta name="description" content="Download game gratis di PlayMAFapp. Temukan game favoritmu di sini.">

<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0b1120;
  color: white;
}
header {
  background: #111b2e;
  padding: 18px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #263449;
}
.logo {
  font-size: 24px;
  font-weight: bold;
  color: #a78bfa;
}
nav a {
  color: white;
  text-decoration: none;
  margin-left: 20px;
  font-size: 14px;
}
.hero {
  text-align: center;
  padding: 65px 20px;
  background: linear-gradient(135deg,#312e81,#111827 65%);
}
.hero h1 { font-size: 38px; margin: 0 0 15px; }
.hero p { color: #cbd5e1; }
.search {
  max-width: 480px;
  width: 100%;
  padding: 15px;
  border: 1px solid #475569;
  border-radius: 10px;
  background: #1e293b;
  color: white;
  margin-top: 20px;
  font-size: 15px;
}
.container {
  max-width: 1100px;
  margin: auto;
  padding: 35px 20px;
}
.section-title {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}
.section-title h2 { font-size: 23px; }
.games {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(230px,1fr));
  gap: 22px;
}
.game {
  background: #172338;
  border: 1px solid #293750;
  border-radius: 15px;
  overflow: hidden;
  transition: .2s;
}
.game:hover { transform: translateY(-4px); }
.cover {
  height: 155px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 65px;
  background: linear-gradient(135deg,#4f46e5,#9333ea);
}
.game:nth-child(2) .cover {
  background: linear-gradient(135deg,#0f766e,#164e63);
}
.game:nth-child(3) .cover {
  background: linear-gradient(135deg,#b45309,#9f1239);
}
.info { padding: 17px; }
.info h3 { margin: 0 0 9px; }
.info p {
  color: #aebbd0;
  font-size: 13px;
  line-height: 1.5;
}
.meta {
  color: #a78bfa;
  font-size: 12px;
  margin: 12px 0;
}
.download {
  display: block;
  text-align: center;
  padding: 12px;
  background: #7c3aed;
  color: white;
  text-decoration: none;
  border-radius: 8px;
  font-weight: bold;
}
.download:hover { background: #6d28d9; }
.empty {
  display: none;
  color: #cbd5e1;
  text-align: center;
  padding: 30px;
}
.about {
  background: #111b2e;
  padding: 35px 20px;
  text-align: center;
  color: #cbd5e1;
}
footer {
  text-align: center;
  padding: 22px;
  color: #94a3b8;
  font-size: 13px;
  background: #080e19;
}
@media(max-width:600px) {
  header { padding: 16px; }
  nav a { margin-left: 9px; font-size: 12px; }
  .hero h1 { font-size: 29px; }
  .container { padding: 20px 15px; }
}
</style>
</head>

<body>

<header>
  <div class="logo">🎮 PlayMAFapp</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#games">Games</a>
    <a href="#about">About</a>
  </nav>
</header>

<section class="hero" id="home">
  <h1>Welcome to PlayMAFapp</h1>
  <p>Temukan dan download game favoritmu secara gratis!</p>
  <input
    class="search"
    type="search"
    id="search"
    placeholder="🔍 Cari nama game..."
    aria-label="Cari game"
  >
</section>

<main class="container" id="games">
  <div class="section-title">
    <h2>🔥 Daftar Game</h2>
    <span style="color:#a78bfa;font-size:13px">Game Collection</span>
  </div>

  <div class="games" id="gameList">

    <!-- GAME 1 -->
    <article class="game" data-name="my first game">
      <div class="cover">🎮</div>
      <div class="info">
        <h3>My First Game</h3>
        <p>Game pertama yang tersedia di PlayMAFapp.</p>
        <div class="meta">Versi 1.0 | Android</div>
        <a class="download" href="#"
           onclick="return downloadGame(this)"
           data-link="">
          ⬇ Download Game
        </a>
      </div>
    </article>

    <!-- GAME 2 -->
    <article class="game" data-name="adventure game">
      <div class="cover">⚔️</div>
      <div class="info">
        <h3>Adventure Game</h3>
        <p>Game petualangan seru untuk dimainkan.</p>
        <div class="meta">Versi 1.0 | Android</div>
        <a class="download" href="#"
           onclick="return downloadGame(this)"
           data-link="">
          ⬇ Download Game
        </a>
      </div>
    </article>

    <!-- GAME 3 -->
    <article class="game" data-name="racing game">
      <div class="cover">🏎️</div>
      <div class="info">
        <h3>Racing Game</h3>
        <p>Game balapan dengan pengalaman seru.</p>
        <div class="meta">Versi 1.0 | Android</div>
        <a class="download" href="#"
           onclick="return downloadGame(this)"
           data-link="">
          ⬇ Download Game
        </a>
      </div>
    </article>

  </div>

  <div class="empty" id="empty">
    Game tidak ditemukan.
  </div>
</main>

<section class="about" id="about">
  <h2>About PlayMAFapp</h2>
  <p>
    PlayMAFapp adalah website untuk membagikan game
    hasil karya developer kepada para pemain.
  </p>
  <p>Terima kasih telah mengunjungi PlayMAFapp!</p>
</section>

<footer>
  © 2026 PlayMAFapp. All Rights Reserved.
</footer>

<script>
const search = document.getElementById("search");
const games = [...document.querySelectorAll(".game")];
const empty = document.getElementById("empty");

search.addEventListener("input", function() {
  const keyword = this.value.toLowerCase().trim();
  let visible = 0;

  games.forEach(game => {
    const match = game.innerText.toLowerCase().includes(keyword);
    game.style.display = match ? "" : "none";
    if (match) visible++;
  });

  empty.style.display = visible ? "none" : "block";
});

function downloadGame(button) {
  const link = button.dataset.link;

  if (!link) {
    alert("Link download belum dipasang oleh admin PlayMAFapp.");
    return false;
  }

  window.open(link, "_blank", "noopener");
  return false;
}
</script>

</body>
</html>
