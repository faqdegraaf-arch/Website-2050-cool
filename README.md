<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Randstad News 2050</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f9fafb;
      color: #111;
      margin: 0;
      padding: 0;
    }
    header {
      background: #fff;
      padding: 1rem;
      box-shadow: 0 1px 3px rgba(0,0,0,0.1);
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 100;
    }
    header h1 {
      font-size: 1.5rem;
      margin: 0;
    }
    main {
      max-width: 1200px;
      margin: 0 auto;
      padding: 1rem;
    }
    .grid {
      display: grid;
      gap: 1rem;
    }
    .grid-3 {
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    }
    .card {
      background: #fff;
      border-radius: 1rem;
      box-shadow: 0 1px 3px rgba(0,0,0,0.1);
      overflow: hidden;
    }
    .card img {
      width: 100%;
      height: auto;
      display: block;
    }
    .card-content {
      padding: 1rem;
    }
    .tag {
      font-size: 0.75rem;
      color: #555;
    }
    .btn {
      display: inline-block;
      padding: 0.5rem 1rem;
      background: #059669;
      color: #fff;
      border-radius: 0.5rem;
      text-decoration: none;
      margin-top: 1rem;
    }
    aside {
      background: #fff;
      border-radius: 1rem;
      box-shadow: 0 1px 3px rgba(0,0,0,0.1);
      padding: 1rem;
    }
    .live-item {
      border: 1px solid #ddd;
      border-radius: 0.5rem;
      padding: 0.5rem 1rem;
      margin-top: 0.5rem;
      display: flex;
      justify-content: space-between;
    }
    footer {
      text-align: center;
      font-size: 0.8rem;
      padding: 2rem;
      color: #555;
    }
  </style>
</head>
<body>
  <header>
    <h1><span style="color:#7BA098">Randstad</span> News</h1>
    <button id="themeToggle">☀️</button>
  </header>
  <main>
    <section>
      <h2>Vandaag – updates</h2>
      <div class="card">
        <img src="https://source.unsplash.com/800x500/?city,future" alt="Futuristische stad met veel groen" />
        <div class="card-content">
          <div class="tag">Innovatie • 11:20</div>
          <h3>Living-lab</h3>
          <p>Steden als proeftuin voor duurzame innovaties.</p>
          <a href="#" class="btn" onclick="showArticle('Living-lab')">Lees verder</a>
        </div>
      </div>
    </section>

    <section class="grid grid-3" style="margin-top:2rem;">
      <div class="card">
        <img src="https://source.unsplash.com/600x400/?migration,climate" alt="Mensen onderweg door een droog landschap" />
        <div class="card-content">
          <div class="tag">Klimaat • 12:34</div>
          <h3>Klimaatmigratie</h3>
          <p>Hoe mensen zich verplaatsen door klimaatverandering.</p>
        </div>
      </div>
      <div class="card">
        <img src="https://source.unsplash.com/600x400/?farm,sustainability" alt="Boerderij met groene akkers" />
        <div class="card-content">
          <div class="tag">Economie • 09:05</div>
          <h3>Boer in transitie</h3>
          <p>Landbouw schakelt over naar regeneratieve modellen.</p>
        </div>
      </div>
      <div class="card">
        <img src="https://source.unsplash.com/600x400/?loneliness,people" alt="Persoon op een bankje in de stad" />
        <div class="card-content">
          <div class="tag">Sociaal • 08:15</div>
          <h3>Eenzaamheid</h3>
          <p>Nieuwe initiatieven om sociale verbondenheid te versterken.</p>
        </div>
      </div>
    </section>

    <section style="margin-top:2rem;" class="grid grid-3">
      <aside>
        <h4>Weer vandaag</h4>
        <p>Amsterdam • ☀️ 17°C</p>
        <p>max 19°C • min 12°C</p>
      </aside>
      <aside>
        <h4>Personalisatie</h4>
        <p>Kies thema's: Klimaat, Mobiliteit, Technologie</p>
      </aside>
      <aside>
        <h4>Populaire topics</h4>
        <ul>
          <li>#Klimaatmigratie</li>
          <li>#LivingLab</li>
          <li>#BoerInTransitie</li>
          <li>#Eenzaamheid</li>
        </ul>
      </aside>
    </section>

    <section style="margin-top:2rem;" class="grid grid-3">
      <div class="card" style="grid-column: span 2; padding:1rem;">
        <h2>Live</h2>
        <div class="live-item">
          <div>
            <div>Live: Parlement debatteert over waterbeleid</div>
            <small>Live verslag en livechat</small>
          </div>
          <small>14k kijkers</small>
        </div>
      </div>
      <aside>
        <h4>Nieuwsalert</h4>
        <p>Stel meldingen in voor breaking news — instant push & SMS fallback</p>
      </aside>
    </section>
  </main>
  <footer>
    © 2050 Randstad News. Nieuwsbrieven • Podcasts • Live
  </footer>

  <script>
    function showArticle(title){
      alert("Artikel openen: " + title);
    }
    document.getElementById('themeToggle').addEventListener('click', function(){
      document.body.classList.toggle('dark');
      this.textContent = document.body.classList.contains('dark') ? '🌙' : '☀️';
    });
  </script>
</body>
</html>
