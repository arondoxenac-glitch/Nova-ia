# Nova-ia
My personal AI assistant Nova
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Nova — Assistant IA</title>
  <style>
    :root {
      color-scheme: dark;*Thinking...*

> **Building Nova’s prototype**
> 
> I’m taking “keep Nova” as the go-ahead to continue with that name. Since the goal is to create an AI app for web and mobile, I’m moving from naming into a first usable prototype rather than asking another setup question.
> 
> I’m preparing a self-contained interface that can demonstrate Nova’s core chat experience, with responsive styling so it works across screen sizes. For now, it can serve as the visual foundation; real AI responses and backend features can be connected afterward.
> 
> **Creating Nova’s prototype**
> 
> I’m treating the confirmation as approval to build the first version. I’m making a responsive, standalone HTML prototype with no external resources, so it can run immediately in a browser and adapt to mobile screens.
> 
> I’m including the main modes—chat, image concepts, study, and writing—with simulated responses. This demonstrates the interface without pretending that real AI generation is already connected; a backend API would be needed for that next step. I’m also keeping the implementation beginner-friendly so it’s easy to customize.
> 
> **Building a simple prototype**
> 
> I’m creating a self-contained HTML demo with static sections, dynamic text updates, and event handlers for the navigation and buttons. Each mode will have its own prompt area: chat returns a generic response, image mode generates a stylized graphic with a caption, study mode creates a quiz, and writing mode produces a draft.
> 
> I’m keeping the implementation concise and beginner-friendly, avoiding external dependencies. The layout will be responsive, with left-side navigation and shared interface elements. Since this is a demo rather than a real AI system, I’ll make that behavior clear while keeping everything functional.

Super, on garde le nom **Nova**. Voici une première maquette fonctionnelle, adaptée au web et aux écrans mobiles. Elle permet de tester le chat, l’aide aux révisions, l’écriture et une simulation de génération d’images.

Copie le code dans un fichier nommé `index.html`, puis ouvre-le dans un navigateur. **À noter :** c’est un prototype de démonstration ; pour obtenir de vraies réponses d’IA et générer de vraies images, il faudra ensuite le connecter à un service d’IA.

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Nova — Assistant IA</title>
  <style>
    :root {
      color-scheme: dark;
      --bg: #101117;
      --panel: #181a24;
      --panel-light: #202330;
      --text: #f4f4f7;
      --muted: #a2a4b4;
      --purple: #a78bfa;
      --pink: #f0abfc;
      --border: #2c2f3d;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    button, textarea { font: inherit; }

    .app {
      display: grid;
      grid-template-columns: 250px 1fr;
      min-height: 100vh;
    }

    aside {
      padding: 24px 16px;
      border-right: 1px solid var(--border);
      background: #14151c;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      margin: 2px 8px 34px;
      font-size: 22px;
      font-weight: 750;
      letter-spacing: .2px;
    }

    .logo {
      display: grid;
      width: 38px;
      height: 38px;
      place-items: center;
      border-radius: 13px;
      background: linear-gradient(135deg, var(--purple), var(--pink));
      color: #171322;
      font-size: 20px;
    }

    .nav-label {
      margin: 0 10px 10px;
      color: var(--muted);
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .nav-button {
      display: flex;
      width: 100%;
      align-items: center;
      gap: 12px;
      margin: 5px 0;
      padding: 12px;
      border: 1px solid transparent;
      border-radius: 12px;
      background: transparent;
      color: #d2d3dc;
      text-align: left;
      cursor: pointer;
    }

    .nav-button:hover, .nav-button.active {
      border-color: var(--border);
      background: var(--panel-light);
      color: white;
    }

    .nav-icon { width: 22px; text-align: center; }

    .side-note {
      margin: 34px 8px 0;
      color: var(--muted);
      font-size: 13px;
      line-height: 1.55;
    }

    main {
      width: min(100%, 980px);
      margin: 0 auto;
      padding: 32px 28px 44px;
    }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 48px;
    }

    .tag {
      padding: 7px 11px;
      border: 1px solid var(--border);
      border-radius: 999px;
      color: var(--muted);
      font-size: 12px;
    }

    .welcome { margin-bottom: 30px; }

    h1 {
      margin: 0 0 9px;
      font-size: clamp(30px, 5vw, 43px);
      letter-spacing: -1.5px;
    }

    .subtitle { margin: 0; color: var(--muted); }

    .cards {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
      margin: 28px 0;
    }

    .card {
      min-height: 118px;
      padding: 19px;
      border: 1px solid var(--border);
      border-radius: 17px;
      background: var(--panel);
      color: var(--text);
      text-align: left;
      cursor: pointer;
      transition: transform .15s, border-color .15s;
    }

    .card:hover {
      transform: translateY(-2px);
      border-color: #66568e;
    }

    .card-icon { display: block; margin-bottom: 11px; font-size: 22px; }
    .card strong { display: block; margin-bottom: 5px; }
    .card span:last-child { color: var(--muted); font-size: 13px; }

    .workspace {
      min-height: 270px;
      padding: 22px;
      border: 1px solid var(--border);
      border-radius: 18px;
      background: var(--panel);
    }

    .workspace h2 { margin: 0 0 8px; font-size: 19px; }
    .hint { margin: 0 0 18px; color: var(--muted); font-size: 14px; }

    .input-row {
      display: flex;
      align-items: end;
      gap: 10px;
      padding: 10px;
      border: 1px solid var(--border);
      border-radius: 14px;
      background: #111219;
    }

    textarea {
      width: 100%;
      min-height: 44px;
      max-height: 150px;
      resize: vertical;
      padding: 11px;
      border: 0;
      outline: 0;
      background: transparent;
      color: var(--text);
    }

    .send {
      flex: 0 0 auto;
      padding: 11px 16px;
      border: 0;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--purple), var(--pink));
      color: #191421;
      font-weight: 700;
      cursor: pointer;
    }

    .result {
      margin-top: 18px;
      padding: 15px;
      border: 1px solid var(--border);
      border-radius: 12px;
      background: #14151c;
      line-height: 1.6;
      white-space: pre-wrap;
    }

    .art {
      display: grid;
      min-height: 180px;
      margin-top: 16px;
      place-items: center;
      overflow: hidden;
      border-radius: 14px;
      background:
        radial-gradient(circle at 30% 35%, #f9a8d4 0 8%, transparent 27%),
        radial-gradient(circle at 70% 65%, #818cf8 0 11%, transparent 34%),
        linear-gradient(135deg, #33215e, #121729 65%, #4c1d56);
      color: white;
      text-align: center;
    }

    .art span {
      max-width: 80%;
      padding: 15px;
      border-radius: 12px;
      background: #11182788;
      font-weight: 650;
    }

    .hidden { display: none; }

    footer {
      margin-top: 18px;
      color: var(--muted);
      font-size: 12px;
      text-align: center;
    }

    @media (max-width: 700px) {
      .app { display: block; }
      aside {
        position: sticky;
        z-index: 2;
        top: 0;
        display: flex;
        align-items: center;
        gap: 8px;
        padding: 10px 12px;
        overflow-x: auto;
        border-right: 0;
        border-bottom: 1px solid var(--border);
      }
      .brand { flex: 0 0 auto; margin: 0 10px 0 0; font-size: 18px; }
      .logo { width: 34px; height: 34px; }
      .nav-label, .side-note { display: none; }
      .nav-button {
        flex: 0 0 auto;
        width: auto;
        margin: 0;
        padding: 9px 11px;
        font-size: 13px;
      }
      .nav-icon { width: auto; }
      main { padding: 25px 16px 35px; }
      .topbar { margin-bottom: 35px; }
      .cards { gap: 10px; }
      .card { padding: 15px; }
      .workspace { padding: 17px; }
      .send { padding: 11px 12px; }
    }

    @media (max-width: 390px) {
      .nav-button { gap: 6px; padding: 8px; }
      .cards { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <div class="app">
    <aside>
      <div class="brand"><span class="logo">✦</span> Nova</div>
      <p class="nav-label">Espace de travail</p>
      <button class="nav-button active" data-mode="chat"><span class="nav-icon">💬</span> Chat</button>
      <button class="nav-button" data-mode="image"><span class="nav-icon">🎨</span> Images</button>
      <button class="nav-button" data-mode="study"><span class="nav-icon">📚</span> Étudier</button>
      <button class="nav-button" data-mode="write"><span class="nav-icon">✍️</span> Écrire</button>
      <p class="side-note">Ton assistant pour apprendre, créer et donner vie à tes idées.</p>
    </aside>

    <main>
      <div class="topbar">
        <span class="tag">Prototype · Version démo</span>
        <span aria-label="Compte">👤</span>
      </div>

      <section class="welcome">
        <h1 id="title">Bonjour, que veux-tu explorer ?</h1>
        <p class="subtitle" id="subtitle">Pose une question ou choisis un outil pour commencer.</p>
      </section>

      <section class="cards" id="homeCards">
        <button class="card" data-go="chat">
          <span class="card-icon">💬</span>
          <strong>Discuter avec Nova</strong>
          <span>Pose une question et échange.</span>
        </button>
        <button class="card" data-go="image">
          <span class="card-icon">🎨</span>
          <strong>Créer une image</strong>
          <span>Décris l’image que tu imagines.</span>
        </button>
        <button class="card" data-go="study">
          <span class="card-icon">📚</span>
          <strong>Réviser un sujet</strong>
          <span>Prépare une fiche ou un quiz.</span>
        </button>
        <button class="card" data-go="write">
          <span class="card-icon">✍️</span>
          <strong>Améliorer un texte</strong>
          <span>Rédige, corrige ou reformule.</span>
        </button>
      </section>

      <section class="workspace">
        <h2 id="toolTitle">Chat avec Nova</h2>
        <p class="hint" id="toolHint">Écris ta question ci-dessous pour commencer.</p>
        <div class="input-row">
          <textarea id="prompt" placeholder="Écris ton message…"></textarea>
          <button class="send" id="submit">Envoyer</button>
        </div>
        <div id="output" aria-live="polite"></div>
      </section>

      <footer>Nova peut parfois se tromper : vérifie les informations importantes.</footer>
    </main>
  </div>

  <script>
    const modes = {
      chat: {
        title: "Chat avec Nova",
        heading: "Bonjour, que veux-tu explorer ?",
        subtitle: "Pose une question ou choisis un outil pour commencer.",
        hint: "Écris ta question ci-dessous pour commencer.",
        placeholder: "Écris ton message…",
        button: "Envoyer"
      },
      image: {
        title: "Générer une image",
        heading: "Imaginons quelque chose.",
        subtitle: "Décris l’image que tu aimerais créer.",
        hint: "Par exemple : une petite maison dans une forêt magique, au coucher du soleil.",
        placeholder: "Décris ton image…",
        button: "Créer"
      },
      study: {
        title: "Mode étude",
        heading: "Apprenons quelque chose.",
        subtitle: "Demande une explication, une fiche ou un quiz.",
        hint: "Indique le sujet et ton niveau pour une aide adaptée.",
        placeholder: "Ex. : explique-moi les volcans, niveau collège…",
        button: "Réviser"
      },
      write: {
        title: "Assistant d’écriture",
        heading: "Trouvons les bons mots.",
        subtitle: "Nova peut t’aider à rédiger et à améliorer tes textes.",
        hint: "Dis ce que tu veux écrire ou colle ton texte à corriger.",
        placeholder: "Écris ton texte ou donne une consigne…",
        button: "Rédiger"
      }
    };

    let currentMode = "chat";
    const output = document.getElementById("output");
    const promptBox = document.getElementById("prompt");

    function setMode(mode) {
      currentMode = mode;
      const config = modes[mode];
      document.getElementById("title").textContent = config.heading;
      document.getElementById("subtitle").textContent = config.subtitle;
      document.getElementById("toolTitle").textContent = config.title;
      document.getElementById("toolHint").textContent = config.hint;
      promptBox.placeholder = config.placeholder;
      document.getElementById("submit").textContent = config.button;
      output.replaceChildren();

      document.querySelectorAll(".nav-button").forEach(button => {
        button.classList.toggle("active", button.dataset.mode === mode);
      });
    }

    document.querySelectorAll(".nav-button").forEach(button => {
      button.addEventListener("click", () => setMode(button.dataset.mode));
    });

    document.querySelectorAll("[data-go]").forEach(button => {
      button.addEventListener("click", () => setMode(button.dataset.go));
    });

    function showResult(text) {
      const box = document.createElement("div");
      box.className = "result";
      box.textContent = text;
      output.replaceChildren(box);
    }

    document.getElementById("submit").addEventListener("click", () => {
      const text = promptBox.value.trim();
      if (!text) {
        promptBox.focus();
        return;
      }

      if (currentMode === "chat") {
        showResult("Tu as demandé : « " + text + " »\n\nCeci est une réponse de démonstration. Connecte Nova à un service d’IA pour recevoir une vraie réponse.");
      } else if (currentMode === "study") {
        showResult("Fiche de révision — " + text + "\n\n1. Repère les idées principales.\n2. Note les mots importants et leur définition.\n3. Essaie de résumer le sujet avec tes propres mots.\n\nQuiz : quelle est l’idée la plus importante à retenir ?");
      } else if (currentMode === "write") {
        showResult("Voici un point de départ pour ta demande :\n\n« " + text + " »\n\nCette maquette ne rédige pas encore avec une vraie IA. Une fois connectée, Nova pourra proposer, corriger et reformuler des textes.");
      } else {
        const art = document.createElement("div");
        art.className = "art";
        const caption = document.createElement("span");
        caption.textContent = "Aperçu de démonstration : " + text;
        art.appendChild(caption);
        output.replaceChildren(art);
      }

      promptBox.value = "";
    });

    promptBox.addEventListener("keydown", event => {
      if (event.key === "Enter" && !event.shiftKey) {
        event.preventDefault();
        document.getElementById("submit").click();
      }
    });
  </script>
</body>
</html>
```
      --bg: #101117;
      --panel: #181a24;
      --panel-light: #202330;
      --text: #f4f4f7;
      --muted: #a2a4b4;
      --purple: #a78bfa;
      --pink: #f0abfc;
      --border: #2c2f3d;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    button, textarea { font: inherit; }

    .app {
      display: grid;
      grid-template-columns: 250px 1fr;
      min-height: 100vh;
    }

    aside {
      padding: 24px 16px;
      border-right: 1px solid var(--border);
      background: #14151c;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      margin: 2px 8px 34px;
      font-size: 22px;
      font-weight: 750;
      letter-spacing: .2px;
    }

    .logo {
      display: grid;
      width: 38px;
      height: 38px;
      place-items: center;
      border-radius: 13px;
      background: linear-gradient(135deg, var(--purple), var(--pink));
      color: #171322;
      font-size: 20px;
    }

    .nav-label {
      margin: 0 10px 10px;
      color: var(--muted);
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .nav-button {
      display: flex;
      width: 100%;
      align-items: center;
      gap: 12px;
      margin: 5px 0;
      padding: 12px;
      border: 1px solid transparent;
      border-radius: 12px;
      background: transparent;
      color: #d2d3dc;
      text-align: left;
      cursor: pointer;
    }

    .nav-button:hover, .nav-button.active {
      border-color: var(--border);
      background: var(--panel-light);
      color: white;
    }

    .nav-icon { width: 22px; text-align: center; }

    .side-note {
      margin: 34px 8px 0;
      color: var(--muted);
      font-size: 13px;
      line-height: 1.55;
    }

    main {
      width: min(100%, 980px);
      margin: 0 auto;
      padding: 32px 28px 44px;
    }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 48px;
    }

    .tag {
      padding: 7px 11px;
      border: 1px solid #4ade8055;
      border-radius: 999px;
      background: #4ade8015;
      color: #86efac;
      font-size: 12px;
    }

    .welcome { margin-bottom: 30px; }

    h1 {
      margin: 0 0 9px;
      font-size: clamp(30px, 5vw, 43px);
      letter-spacing: -1.5px;
    }

    .subtitle { margin: 0; color: var(--muted); }

    .cards {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
      margin: 28px 0;
    }

    .card {
      min-height: 118px;
      padding: 19px;
      border: 1px solid var(--border);
      border-radius: 17px;
      background: var(--panel);
      color: var(--text);
      text-align: left;
      cursor: pointer;
      transition: transform .15s, border-color .15s;
    }

    .card:hover {
      transform: translateY(-2px);
      border-color: #66568e;
    }

    .card-icon { display: block; margin-bottom: 11px; font-size: 22px; }
    .card strong { display: block; margin-bottom: 5px; }
    .card span:last-child { color: var(--muted); font-size: 13px; }

    .workspace {
      min-height: 270px;
      padding: 22px;
      border: 1px solid var(--border);
      border-radius: 18px;
      background: var(--panel);
    }

    .workspace h2 { margin: 0 0 8px; font-size: 19px; }
    .hint { margin: 0 0 18px; color: var(--muted); font-size: 14px; }

    .input-row {
      display: flex;
      align-items: end;
      gap: 10px;
      padding: 10px;
      border: 1px solid var(--border);
      border-radius: 14px;
      background: #111219;
    }

    textarea {
      width: 100%;
      min-height: 44px;
      max-height: 150px;
      resize: vertical;
      padding: 11px;
      border: 0;
      outline: 0;
      background: transparent;
      color: var(--text);
    }

    .send {
      flex: 0 0 auto;
      padding: 11px 16px;
      border: 0;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--purple), var(--pink));
      color: #191421;
      font-weight: 700;
      cursor: pointer;
    }

    .send:disabled {
      opacity: 0.5;
      cursor: wait;
    }

    .result {
      margin-top: 18px;
      padding: 15px;
      border: 1px solid var(--border);
      border-radius: 12px;
      background: #14151c;
      line-height: 1.6;
      white-space: pre-wrap;
    }

    .generated-img {
      display: block;
      max-width: 100%;
      margin-top: 18px;
      border-radius: 14px;
      border: 1px solid var(--border);
    }

    footer {
      margin-top: 18px;
      color: var(--muted);
      font-size: 12px;
      text-align: center;
    }

    @media (max-width: 700px) {
      .app { display: block; }
      aside {
        position: sticky;
        z-index: 2;
        top: 0;
        display: flex;
        align-items: center;
        gap: 8px;
        padding: 10px 12px;
        overflow-x: auto;
        border-right: 0;
        border-bottom: 1px solid var(--border);
      }
      .brand { flex: 0 0 auto; margin: 0 10px 0 0; font-size: 18px; }
      .logo { width: 34px; height: 34px; }
      .nav-label, .side-note { display: none; }
      .nav-button {
        flex: 0 0 auto;
        width: auto;
        margin: 0;
        padding: 9px 11px;
        font-size: 13px;
      }
      .nav-icon { width: auto; }
      main { padding: 25px 16px 35px; }
      .topbar { margin-bottom: 35px; }
      .cards { gap: 10px; }
      .card { padding: 15px; }
      .workspace { padding: 17px; }
      .send { padding: 11px 12px; }
    }

    @media (max-width: 390px) {
      .nav-button { gap: 6px; padding: 8px; }
      .cards { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <div class="app">
    <aside>
      <div class="brand"><span class="logo">✦</span> Nova</div>
      <p class="nav-label">Espace de travail</p>
      <button class="nav-button active" data-mode="chat"><span class="nav-icon">💬</span> Chat</button>
      <button class="nav-button" data-mode="image"><span class="nav-icon">🎨</span> Images</button>
      <button class="nav-button" data-mode="study"><span class="nav-icon">📚</span> Étudier</button>
      <button class="nav-button" data-mode="write"><span class="nav-icon">✍️</span> Écrire</button>
      <p class="side-note">IA connectée et 100 % gratuite, sans aucun compte requis.</p>
    </aside>

    <main>
      <div class="topbar">
        <span class="tag">● IA en ligne (Sans compte)</span>
        <span aria-label="Compte">👤</span>
      </div>

      <section class="welcome">
        <h1 id="title">Bonjour, que veux-tu explorer ?</h1>
        <p class="subtitle" id="subtitle">Pose une question ou choisis un outil pour commencer.</p>
      </section>

      <section class="cards" id="homeCards">
        <button class="card" data-go="chat">
          <span class="card-icon">💬</span>
          <strong>Discuter avec Nova</strong>
          <span>Pose une question et échange.</span>
        </button>
        <button class="card" data-go="image">
          <span class="card-icon">🎨</span>
          <strong>Créer une image</strong>
          <span>Décris l’image que tu imagines.</span>
        </button>
        <button class="card" data-go="study">
          <span class="card-icon">📚</span>
          <strong>Réviser un sujet</strong>
          <span>Prépare une fiche ou un quiz.</span>
        </button>
        <button class="card" data-go="write">
          <span class="card-icon">✍️</span>
          <strong>Améliorer un texte</strong>
          <span>Rédige, corrige ou reformule.</span>
        </button>
      </section>

      <section class="workspace">
        <h2 id="toolTitle">Chat avec Nova</h2>
        <p class="hint" id="toolHint">Écris ta question ci-dessous pour commencer.</p>
        <div class="input-row">
          <textarea id="prompt" placeholder="Écris ton message…"></textarea>
          <button class="send" id="submit">Envoyer</button>
        </div>
        <div id="output" aria-live="polite"></div>
      </section>

      <footer>Nova peut parfois se tromper : vérifie les informations importantes.</footer>
    </main>
  </div>

  <script>
    const modes = {
      chat: {
        title: "Chat avec Nova",
        heading: "Bonjour, que veux-tu explorer ?",
        subtitle: "Pose une question ou choisis un outil pour commencer.",
        hint: "Écris ta question ci-dessous pour commencer.",
        placeholder: "Écris ton message…",
        button: "Envoyer",
        system: "Tu es Nova, un assistant IA utile, amical et clair. Réponds toujours en français."
      },
      image: {
        title: "Générer une image",
        heading: "Imaginons quelque chose.",
        subtitle: "Décris l’image que tu aimerais créer.",
        hint: "Par exemple : un chat astronaute sur la lune, style dessin animé.",
        placeholder: "Décris ton image…",
        button: "Créer"
      },
      study: {
        title: "Mode étude",
        heading: "Apprenons quelque chose.",
        subtitle: "Demande une explication, une fiche ou un quiz.",
        hint: "Indique le sujet et ton niveau pour une aide adaptée.",
        placeholder: "Ex. : explique-moi les volcans, niveau collège…",
        button: "Réviser",
        system: "Tu es Nova, un professeur patient. Fais une fiche de révision claire et termine par une petite question quiz. Réponds en français."
      },
      write: {
        title: "Assistant d’écriture",
        heading: "Trouvons les bons mots.",
        subtitle: "Nova peut t’aider à rédiger et à améliorer tes textes.",
