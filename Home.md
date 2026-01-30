Welcome to the https-yourusername.github.io- wiki!
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>CyberArcade</title>

  <style>
    :root { color-scheme: dark; }

    body{
      margin:0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial;
      color:#eaeaf2;
      background: #07070c;
      overflow-x:hidden;
    }

    /* Animated neon background */
    .bg{
      position:fixed; inset:0;
      background:
        radial-gradient(circle at 15% 20%, rgba(124,58,237,.35), transparent 55%),
        radial-gradient(circle at 80% 10%, rgba(34,197,94,.25), transparent 55%),
        radial-gradient(circle at 70% 80%, rgba(59,130,246,.22), transparent 55%),
        radial-gradient(circle at 30% 85%, rgba(239,68,68,.18), transparent 55%),
        linear-gradient(180deg, #07070c 0%, #0b0b14 60%, #07070c 100%);
      filter:saturate(1.1);
      z-index:-2;
    }
    .scanlines{
      position:fixed; inset:0;
      background: repeating-linear-gradient(
        to bottom,
        rgba(255,255,255,.03),
        rgba(255,255,255,.03) 1px,
        transparent 1px,
        transparent 4px
      );
      opacity:.15;
      z-index:-1;
      pointer-events:none;
    }
    .floaters{
      position:fixed; inset:-20%;
      background-image:
        radial-gradient(circle, rgba(255,255,255,.20) 1px, transparent 1px),
        radial-gradient(circle, rgba(255,255,255,.12) 1px, transparent 1px);
      background-size: 90px 90px, 140px 140px;
      background-position: 0 0, 40px 60px;
      animation: drift 18s linear infinite;
      opacity:.25;
      z-index:-1;
      pointer-events:none;
    }
    @keyframes drift { from { transform: translate3d(0,0,0);} to { transform: translate3d(90px,120px,0);} }

    header{
      padding:18px 18px;
      display:flex;
      gap:14px;
      align-items:center;
      justify-content:space-between;
      position:sticky;
      top:0;
      background: rgba(10,10,18,.65);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(255,255,255,.08);
      z-index: 10;
    }

    .brand{
      display:flex;
      align-items:center;
      gap:12px;
      min-width: 220px;
    }

    .logo{
      width:44px;
      height:44px;
      border-radius:14px;
      background: linear-gradient(135deg, #7c3aed, #22c55e);
      box-shadow: 0 0 30px rgba(124,58,237,.40);
    }

    h1{
      font-size:18px;
      margin:0;
      letter-spacing:.7px;
      text-shadow: 0 0 12px rgba(124,58,237,.25);
    }

    .tag{
      opacity:.85;
      font-size:12px;
    }

    main{
      padding:18px;
      max-width:1150px;
      margin:0 auto;
    }

    .hero{
      background: rgba(255,255,255,.06);
      border: 1px solid rgba(255,255,255,.10);
      border-radius:18px;
      padding:16px;
      box-shadow: 0 10px 30px rgba(0,0,0,.25);
    }

    .heroTop{
      display:flex;
      gap:14px;
      flex-wrap:wrap;
      justify-content:space-between;
      align-items:flex-start;
    }

    .hero h2{ margin:0 0 6px; font-size:19px; }
    .hero p{ margin:0; opacity:.9; line-height:1.4; font-size:13px; }

    .pillRow{ display:flex; flex-wrap:wrap; gap:10px; margin-top:12px; }

    .grid{
      display:grid;
      gap:14px;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      margin-top:14px;
    }

    .card{
      background: rgba(255,255,255,.06);
      border: 1px solid rgba(255,255,255,.10);
      border-radius:16px;
      padding:14px;
      box-shadow: 0 10px 30px rgba(0,0,0,.25);
    }

    .card h3{ margin:0 0 10px; font-size:15px; }

    .btns{ display:flex; flex-wrap:wrap; gap:10px; }

    a.btn, button.btn{
      appearance:none;
      border:0;
      cursor:pointer;
      text-decoration:none;
      padding:10px 12px;
      border-radius:12px;
      background: rgba(255,255,255,.09);
      border:1px solid rgba(255,255,255,.10);
      color:#fff;
      font-weight:800;
      font-size:13px;
      transition: transform .08s ease, background .15s ease, box-shadow .15s ease;
      user-select:none;
    }
    a.btn:hover, button.btn:hover{
      background: rgba(255,255,255,.14);
      transform: translateY(-1px);
      box-shadow: 0 0 18px rgba(124,58,237,.10);
    }

    .btn.purple{ background: rgba(124,58,237,.28); border-color: rgba(124,58,237,.45); }
    .btn.green{ background: rgba(34,197,94,.22); border-color: rgba(34,197,94,.40); }
    .btn.red{ background: rgba(239,68,68,.20); border-color: rgba(239,68,68,.40); }
    .btn.blue{ background: rgba(59,130,246,.20); border-color: rgba(59,130,246,.40); }

    iframe{
      width:100%;
      aspect-ratio: 16/9;
      border:0;
      border-radius:14px;
      overflow:hidden;
      background: rgba(0,0,0,.2);
    }

    /* Search bar */
    .searchWrap{
      display:flex;
      gap:10px;
      align-items:center;
      flex-wrap:wrap;
      justify-content:flex-end;
    }
    .searchWrap input{
      width:min(360px, 72vw);
      padding:10px 12px;
      border-radius:12px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.06);
      color:#fff;
      outline:none;
      font-size:13px;
    }

    /* Favorites list */
    .favList{ display:flex; flex-direction:column; gap:10px; }
    .favItem{
      display:flex;
      justify-content:space-between;
      align-items:center;
      gap:10px;
      padding:10px;
      border-radius:14px;
      background: rgba(0,0,0,.22);
      border:1px solid rgba(255,255,255,.10);
    }
    .favItem a{
      color:#fff;
      font-weight:700;
      text-decoration:none;
    }
    .favItem small{ opacity:.75; }

    /* AI chat */
    .chatbox{ display:flex; flex-direction:column; gap:10px; }
    .messages{
      height:240px;
      overflow:auto;
      padding:10px;
      border-radius:14px;
      background: rgba(0,0,0,.25);
      border:1px solid rgba(255,255,255,.10);
      font-size:13px;
      line-height:1.35;
    }
    .msg{
      margin:8px 0;
      padding:8px 10px;
      border-radius:12px;
      max-width: 92%;
      white-space:pre-wrap;
    }
    .me{ background: rgba(124,58,237,.25); border:1px solid rgba(124,58,237,.35); margin-left:auto; }
    .ai{ background: rgba(34,197,94,.18); border:1px solid rgba(34,197,94,.30); margin-right:auto; }

    .inputrow{ display:flex; gap:10px; }
    .inputrow input{
      flex:1;
      padding:10px 12px;
      border-radius:12px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.06);
      color:#fff;
      outline:none;
      font-size:13px;
    }

    footer{
      padding:18px;
      opacity:.7;
      text-align:center;
      font-size:12px;
    }
  </style>
</head>

<body>
  <div class="bg"></div>
  <div class="floaters"></div>
  <div class="scanlines"></div>

  <header>
    <div class="brand">
      <div class="logo"></div>
      <div>
        <h1>CyberArcade</h1>
        <div class="tag">Play • Watch • Favorites • AI</div>
      </div>
    </div>

    <div class="searchWrap">
      <input id="search" placeholder="Search CyberArcade… (try: roblox, fortnite, youtube)" />
      <button class="btn blue" onclick="searchHub()">Search</button>
      <button class="btn" onclick="webSearch()">Web</button>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="heroTop">
        <div>
          <h2>Welcome to CyberArcade 🎮⚡</h2>
          <p>
            Your gaming hub for Roblox, Fortnite, CyberTanks, YouTube, plus AI ideas.
            You can add favorites and it saves on your Chromebook.
          </p>
        </div>
        <div class="pillRow">
          <a class="btn purple" href="#games">Games</a>
          <a class="btn red" href="#youtube">YouTube</a>
          <a class="btn green" href="#ai">AI Chat</a>
          <a class="btn blue" href="#favorites">Favorites</a>
        </div>
      </div>
    </section>

    <div class="grid">

      <!-- QUICK LAUNCH -->
      <section class="card" id="games">
        <h3>🔥 Quick Launch</h3>
        <div class="btns">
          <a class="btn red" href="https://www.roblox.com/" target="_blank" data-name="Roblox" data-url="https://www.roblox.com/">Roblox</a>
          <a class="btn purple" href="https://www.fortnite.com/" target="_blank" data-name="Fortnite" data-url="https://www.fortnite.com/">Fortnite</a>
          <a class="btn green" href="https://cybertanks.io/" target="_blank" data-name="CyberTanks" data-url="https://cybertanks.io/">CyberTanks</a>
          <a class="btn blue" href="https://www.youtube.com/gaming" target="_blank" data-name="YouTube Gaming" data-url="https://www.youtube.com/gaming">YouTube Gaming</a>
        </div>

        <div class="btns" style="margin-top:10px;">
          <button class="btn" onclick="addFav('Roblox','https://www.roblox.com/')">⭐ Favorite Roblox</button>
          <button class="btn" onclick="addFav('Fortnite','https://www.fortnite.com/')">⭐ Favorite Fortnite</button>
          <button class="btn" onclick="addFav('CyberTanks','https://cybertanks.io/')">⭐ Favorite CyberTanks</button>
        </div>

        <p style="margin-top:10px; opacity:.85; font-size:12px;">
          Note: This hub links to official sites (safe + allowed).
        </p>
      </section>

      <!-- YOUTUBE -->
      <section class="card" id="youtube">
        <h3>📺 YouTube Zone</h3>

        <iframe id="ytFrame"
          src="https://www.youtube.com/embed/dQw4w9WgXcQ"
          title="YouTube video"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
          allowfullscreen></iframe>

        <div class="inputrow" style="margin-top:10px;">
          <input id="ytLink" placeholder="Paste a YouTube link to change the video…" />
          <button class="btn red" onclick="setYouTube()">Set</button>
        </div>

        <div class="btns" style="margin-top:10px;">
          <a class="btn blue" href="https://www.youtube.com/" target="_blank">Open YouTube</a>
          <button class="btn" onclick="addFav('My YouTube','https://www.youtube.com/')">⭐ Favorite YouTube</button>
        </div>

        <p style="margin-top:10px; opacity:.85; font-size:12px;">
          Tip: Copy a YouTube URL (like https://youtube.com/watch?v=xxxx) and hit Set.
        </p>
      </section>

      <!-- FAVORITES -->
      <section class="card" id="favorites">
        <h3>⭐ Favorites (Saved on this Chromebook)</h3>

        <div class="inputrow">
          <input id="favName" placeholder="Favorite name (ex: My Roblox Game)" />
          <input id="favUrl" placeholder="Favorite link (ex: https://roblox.com/...)" />
        </div>
        <div class="btns" style="margin-top:10px;">
          <button class="btn blue" onclick="addFavFromInputs()">Add Favorite</button>
          <button class="btn" onclick="clearFavs()">Clear All</button>
        </div>

        <div class="favList" id="favList" style="margin-top:12px;"></div>

        <p style="margin-top:10px; opacity:.85; font-size:12px;">
          Your favorites save automatically. If you close Chrome and come back, they’re still here.
        </p>
      </section>

      <!-- AI CHAT -->
      <section class="card" id="ai">
        <h3>🤖 CyberArcade AI Chat (Demo)</h3>

        <div class="chatbox">
          <div class="messages" id="messages">
            <div class="msg ai">
Yo! I’m CyberArcade AI 😄

Try commands:
- "roblox idea"
- "fortnite idea"
- "cybertanks tip"
- "username"
- "upgrade ideas"
            </div>
          </div>

          <div class="inputrow">
            <input id="userInput" placeholder="Type: roblox idea" />
            <button class="btn green" onclick="sendMsg()">Send</button>
          </div>

          <div class="btns">
            <button class="btn purple" onclick="quick('roblox idea')">Roblox idea</button>
            <button class="btn red" onclick="quick('fortnite idea')">Fortnite idea</button>
            <button class="btn blue" onclick="quick('username')">Username</button>
            <button class="btn" onclick="quick('upgrade ideas')">Upgrade ideas</button>
          </div>

          <p style="margin:0; opacity:.8; font-size:12px;">
            Want REAL AI later? I can help you add an API version (optional).
          </p>
        </div>
      </section>

      <!-- NEWS LINKS -->
      <section class="card" id="news">
        <h3>📰 Gaming News Links</h3>
        <div class="btns">
          <a class="btn" href="https://www.roblox.com/discover/" target="_blank">Roblox Discover</a>
          <a class="btn purple" href="https://www.fortnite.com/news" target="_blank">Fortnite News</a>
          <a class="btn blue" href="https://www.youtube.com/gaming" target="_blank">YouTube Gaming</a>
        </div>
        <p style="margin-top:10px; opacity:.85; font-size:12px;">
          Want me to add YOUR favorite YouTubers here? Tell me their channel names.
        </p>
      </section>

    </div>

    <footer>
      CyberArcade ⚡ Built by you + ChatGPT • 2026
    </footer>
  </main>

  <script>
    // -------- SEARCH ----------
    function searchHub(){
      const q = document.getElementById("search").value.trim().toLowerCase();
      if(!q) return;

      const sections = [
        {name:"Games", id:"games", keywords:["games","roblox","fortnite","cybertanks","launch"]},
        {name:"YouTube", id:"youtube", keywords:["youtube","video","gaming","embed"]},
        {name:"Favorites", id:"favorites", keywords:["favorites","star","save","links"]},
        {name:"AI Chat", id:"ai", keywords:["ai","chat","bot","ideas"]},
        {name:"News", id:"news", keywords:["news","updates","fortnite news","roblox discover"]},
      ];

      const hit = sections.find(s => s.keywords.some(k => k.includes(q) || q.includes(k)));
      if(hit){
        location.hash = "#" + hit.id;
      }else{
        alert("No match found in CyberArcade. Try Web search!");
      }
    }

    function webSearch(){
      const q = document.getElementById("search").value.trim();
      if(!q) return;
      window.open("https://www.google.com/search?q=" + encodeURIComponent(q), "_blank");
    }

    // -------- YOUTUBE EMBED CHANGER ----------
    function extractYouTubeId(url){
      try{
        // Works with: https://www.youtube.com/watch?v=ID, youtu.be/ID
        const u = new URL(url);
        if(u.hostname.includes("youtu.be")){
          return u.pathname.replace("/","");
        }
        if(u.searchParams.get("v")) return u.searchParams.get("v");
        // Shorts: /shorts/ID
        if(u.pathname.includes("/shorts/")){
          return u.pathname.split("/shorts/")[1].split("/")[0];
        }
        return null;
      }catch(e){
        return null;
      }
    }

    function setYouTube(){
      const link = document.getElementById("ytLink").value.trim();
      const id = extractYouTubeId(link);
      if(!id){
        alert("That link didn’t work. Paste a real YouTube link like: https://youtube.com/watch?v=XXXXX");
        return;
      }
      document.getElementById("ytFrame").src = "https://www.youtube.com/embed/" + id;
      document.getElementById("ytLink").value = "";
    }

    // -------- FAVORITES (LocalStorage) ----------
    const FAV_KEY = "cyberarcade_favorites_v1";

    function loadFavs(){
      const raw = localStorage.getItem(FAV_KEY);
      try{ return raw ? JSON.parse(raw) : []; }
      catch{ return []; }
    }

    function saveFavs(list){
      localStorage.setItem(FAV_KEY, JSON.stringify(list));
      renderFavs();
    }

    function addFav(name, url){
      const list = loadFavs();
      if(!name || !url) return;
      if(!url.startsWith("http")){
        alert("Links must start with https://");
        return;
      }
      // prevent duplicates
      if(list.some(x => x.url === url)) {
        alert("That favorite is already saved!");
        return;
      }
      list.unshift({name, url, added: new Date().toISOString()});
      saveFavs(list);
      location.hash = "#favorites";
    }

    function addFavFromInputs(){
      const name = document.getElementById("favName").value.trim();
      const url = document.getElementById("favUrl").value.trim();
      if(!name || !url){
        alert("Add a name and a link.");
        return;
      }
      addFav(name, url);
      document.getElementById("favName").value = "";
      document.getElementById("favUrl").value = "";
    }

    function removeFav(url){
      const list = loadFavs().filter(x => x.url !== url);
      saveFavs(list);
    }

    function clearFavs(){
      if(confirm("Clear all favorites?")){
        localStorage.removeItem(FAV_KEY);
        renderFavs();
      }
    }

    function renderFavs(){
      const list = loadFavs();
      const box = document.getElementById("favList");
      box.innerHTML = "";

      if(list.length === 0){
        box.innerHTML = `<div style="opacity:.8; font-size:13px;">No favorites yet. Add some ⭐</div>`;
        return;
      }

      for(const item of list){
        const div = document.createElement("div");
        div.className = "favItem";
        div.innerHTML = `
          <div style="display:flex; flex-direction:column; gap:2px;">
            <a href="${item.url}" target="_blank">${item.name}</a>
            <small>${item.url}</small>
          </div>
          <button class="btn red" onclick="removeFav('${item.url.replaceAll("'", "\\'")}')">Remove</button>
        `;
        box.appendChild(div);
      }
    }

    renderFavs();

    // -------- AI CHAT (Demo) ----------
    const messages = document.getElementById("messages");
    const input = document.getElementById("userInput");

    function addMessage(text, who){
      const div = document.createElement("div");
      div.className = "msg " + who;
      div.textContent = text;
      messages.appendChild(div);
      messages.scrollTop = messages.scrollHeight;
    }

    function aiReply(userText){
      const t = userText.toLowerCase().trim();

      if (t === "roblox idea" || (t.includes("roblox") && t.includes("idea"))){
        return "🔥 Roblox idea: 'Neon Maze Runner' — a glowing maze, traps, power-ups, and a boss room at the end!";
      }
      if (t === "fortnite idea" || (t.includes("fortnite") && t.includes("idea"))){
        return "🎯 Fortnite idea: Make a 'loot path' — land edge, get shields, then rotate early and take high ground!";
      }
      if (t.includes("cybertanks")){
        return "🛡️ CyberTanks tip: Use corners like shields—peek, shoot, hide, repeat. Save big attacks for finishers.";
      }
      if (t.includes("username")){
        return "😎 Username ideas: CyberArcAngel, NeonTankKid, PixelPulse, VibeBlaster, ArcadiumX, StormByte!";
      }
      if (t.includes("upgrade ideas")){
        return "⚡ Upgrade ideas: add a custom logo upload, a leaderboard, a mini clicker game, and a 'My YouTubers' page.";
      }
      if (t.startsWith("add favorite ")){
        const rest = t.replace("add favorite ","").trim();
        return "Try this format: Add Favorite NAME | https://link.com";
      }
      if (t.includes("help")){
        return "Try: 'roblox idea', 'fortnite idea', 'username', or ask 'how do I launch this?'";
      }

      return "⚡ I got you. Try typing: roblox idea / fortnite idea / cybertanks tip / username / upgrade ideas";
    }

    function sendMsg(){
      const text = input.value.trim();
      if(!text) return;

      addMessage(text, "me");
      input.value = "";

      setTimeout(() => {
        addMessage(aiReply(text), "ai");
      }, 250);
    }

    function quick(text){
      input.value = text;
      sendMsg();
    }

    input.addEventListener("keydown", (e) => {
      if(e.key === "Enter") sendMsg();
    });
  </script>
</body>
</html>