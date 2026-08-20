<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Multiverso — Ordem de Exibição</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Space+Mono:wght@400;700&family=Archivo:wght@400;500;600;700;800&display=swap');

  :root{
    --void:#0b0c10;
    --panel:#14161c;
    --panel-line:#23262f;
    --paper:#e9e6de;
    --dim:#8a8d97;
    --e616:#e8b23c;
    --e10005:#3c7de8;
    --sony:#c8433f;
    --e92131:#a15fd6;
    --anime:#3fb08a;
    --e1226:#e07b3f;
    --e928:#d63f8f;
    --tie:#6b7280;
  }

  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:var(--void);
    background-image:
      radial-gradient(ellipse 900px 500px at 15% -10%, rgba(232,178,60,0.08), transparent 60%),
      radial-gradient(ellipse 900px 500px at 90% 10%, rgba(60,125,232,0.07), transparent 60%);
    color:var(--paper);
    font-family:'Archivo', sans-serif;
    min-height:100vh;
    padding:0 0 80px 0;
  }

  header{
    padding:48px 20px 28px;
    text-align:center;
    border-bottom:1px solid var(--panel-line);
    position:relative;
    overflow:hidden;
  }
  header .kicker{
    font-family:'Space Mono', monospace;
    letter-spacing:0.35em;
    font-size:11px;
    color:var(--dim);
    text-transform:uppercase;
  }
  h1{
    font-family:'Bebas Neue', sans-serif;
    font-size:clamp(38px,9vw,64px);
    letter-spacing:0.03em;
    margin:6px 0 4px;
    background:linear-gradient(120deg, var(--e616), var(--sony) 45%, var(--e10005) 85%);
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
    line-height:0.95;
  }
  header p{
    color:var(--dim);
    font-size:14px;
    max-width:480px;
    margin:0 auto;
  }

  .overall{
    max-width:640px;
    margin:26px auto 0;
    padding:0 20px;
  }
  .overall-bar{
    height:8px;
    background:var(--panel);
    border:1px solid var(--panel-line);
    border-radius:99px;
    overflow:hidden;
  }
  .overall-fill{
    height:100%;
    width:0%;
    background:linear-gradient(90deg, var(--e616), var(--sony), var(--e10005));
    transition:width .4s ease;
  }
  .overall-label{
    font-family:'Space Mono', monospace;
    font-size:12px;
    color:var(--dim);
    margin-top:8px;
    display:flex;
    justify-content:space-between;
  }

  main{
    max-width:640px;
    margin:0 auto;
    padding:36px 16px 0;
  }

  .universe{
    margin-bottom:34px;
    border:1px solid var(--panel-line);
    background:var(--panel);
    border-radius:14px;
    overflow:hidden;
  }
  .universe-head{
    padding:18px 20px 14px;
    border-bottom:1px solid var(--panel-line);
    display:flex;
    flex-direction:column;
    gap:8px;
    position:relative;
  }
  .universe-head::before{
    content:"";
    position:absolute;
    left:0;top:0;bottom:0;
    width:4px;
    background:var(--accent);
  }
  .earth-tag{
    font-family:'Space Mono', monospace;
    font-size:11px;
    letter-spacing:0.15em;
    color:var(--accent);
    text-transform:uppercase;
  }
  .universe-title{
    font-family:'Bebas Neue', sans-serif;
    font-size:26px;
    letter-spacing:0.02em;
    line-height:1;
  }
  .universe-note{
    font-size:12.5px;
    color:var(--dim);
    line-height:1.4;
    margin-top:-2px;
  }
  .mini-bar{
    height:5px;
    background:#1c1e26;
    border-radius:99px;
    overflow:hidden;
    margin-top:2px;
  }
  .mini-fill{
    height:100%;
    width:0%;
    background:var(--accent);
    transition:width .3s ease;
  }
  .mini-count{
    font-family:'Space Mono', monospace;
    font-size:11px;
    color:var(--dim);
  }

  ul.items{
    list-style:none;
    margin:0;
    padding:6px 8px;
  }
  li.item{
    display:flex;
    align-items:flex-start;
    gap:12px;
    padding:11px 12px;
    border-radius:9px;
    cursor:pointer;
    transition:background .15s ease;
    user-select:none;
  }
  li.item:hover{
    background:#1b1d25;
  }
  li.item .box{
    flex:0 0 20px;
    width:20px;height:20px;
    border-radius:5px;
    border:2px solid #454955;
    margin-top:1px;
    display:flex;
    align-items:center;
    justify-content:center;
    transition:all .15s ease;
  }
  li.item.checked .box{
    background:var(--accent);
    border-color:var(--accent);
  }
  li.item .box svg{
    width:13px;height:13px;
    opacity:0;
    transform:scale(0.6);
    transition:all .15s ease;
  }
  li.item.checked .box svg{
    opacity:1;
    transform:scale(1);
  }
  li.item .label{
    font-size:14.5px;
    line-height:1.4;
    color:var(--paper);
    transition:color .15s ease, opacity .15s ease;
  }
  li.item.checked .label{
    color:var(--dim);
    text-decoration:line-through;
    text-decoration-color:#454955;
    opacity:0.75;
  }
  li.item .badge{
    display:inline-block;
    font-family:'Space Mono', monospace;
    font-size:9.5px;
    letter-spacing:0.05em;
    color:var(--void);
    background:var(--accent);
    padding:1.5px 6px;
    border-radius:99px;
    margin-left:7px;
    vertical-align:middle;
    position:relative;
    top:-1px;
  }

  .reset-row{
    max-width:640px;
    margin:10px auto 0;
    padding:0 20px;
    display:flex;
    justify-content:center;
  }
  .reset-btn{
    font-family:'Space Mono', monospace;
    font-size:12px;
    color:var(--dim);
    background:none;
    border:1px solid var(--panel-line);
    padding:9px 16px;
    border-radius:99px;
    cursor:pointer;
    letter-spacing:0.05em;
  }
  .reset-btn:hover{
    color:var(--paper);
    border-color:#454955;
  }

  .loading{
    text-align:center;
    color:var(--dim);
    padding:40px;
    font-family:'Space Mono', monospace;
    font-size:12px;
  }

  @media (prefers-reduced-motion: reduce){
    *{transition:none !important;}
  }
</style>
</head>
<body>

<header>
  <div class="kicker">Marvel · Fox · Sony · Animação · Tokusatsu</div>
  <h1>ORDEM DO MULTIVERSO</h1>
  <p>Marque o que já assistiu. Seu progresso fica salvo automaticamente.</p>
</header>

<div class="overall">
  <div class="overall-bar"><div class="overall-fill" id="overallFill"></div></div>
  <div class="overall-label"><span id="overallCount">0 / 0</span><span id="overallPct">0%</span></div>
</div>

<main id="main">
  <div class="loading">carregando...</div>
</main>

<div class="reset-row">
  <button class="reset-btn" id="resetBtn">reiniciar progresso</button>
</div>

<script>
const DATA = [
  {
    earth: "Terra-10005",
    title: "Franquia X-Men",
    accent: "var(--e10005)",
    key: "xmen",
    note: "Assista este bloco inteiro (pelo menos até Logan) antes de \"Deadpool & Wolverine\" lá no bloco MCU — é a única ponte direta entre continuidades diferentes desta lista.",
    items: [
      "X-Men: First Class",
      "X-Men Origins: Wolverine",
      "X-Men",
      "X2: X-Men United",
      "X-Men: The Last Stand",
      "The Wolverine",
      "X-Men: Days of Future Past",
      "X-Men: Apocalypse",
      "Dark Phoenix",
      "Deadpool",
      "Deadpool 2",
      "The New Mutants",
      "Logan",
      "Deadpool & Wolverine"
    ]
  },
  {
    earth: "Terra-616 / Os Defensores",
    title: "MCU e Os Defensores",
    accent: "var(--e616)",
    key: "mcu",
    note: "\"Deadpool & Wolverine\" aqui embaixo só faz sentido pleno depois de você ter passado pelo bloco X-Men (Fox) acima.",
    items: [
      "Eyes of Wakanda",
      "Captain America: The First Avenger",
      "Marvel One-Shot: Agent Carter",
      "Agent Carter (Temporadas 1 e 2)",
      "The Fantastic Four: First Steps",
      "Captain Marvel",
      "Iron Man",
      "Iron Man 2",
      "The Incredible Hulk",
      "Marvel One-Shot: A Funny Thing Happened on the Way to Thor's Hammer",
      "Thor",
      "Marvel One-Shot: The Consultant",
      "The Avengers (Avengers Assemble)",
      "Marvel One-Shot: Item 47",
      "Iron Man 3",
      "Marvel One-Shot: All Hail the King",
      "Agents of S.H.I.E.L.D. (S1: Ep. 1-7)",
      "Thor: The Dark World",
      "Agents of S.H.I.E.L.D. (S1: Ep. 8-16)",
      "Captain America: The Winter Soldier",
      "Agents of S.H.I.E.L.D. (S1: Ep. 17-22)",
      "Guardians of the Galaxy",
      "Guardians of the Galaxy Vol. 2",
      "I Am Groot (Curtas S1 e S2)",
      "Daredevil (Temporada 1)",
      "Jessica Jones (Temporada 1)",
      "Avengers: Age of Ultron",
      "Ant-Man",
      "Daredevil (Temporada 2)",
      "Luke Cage (Temporada 1)",
      "Iron Fist (Temporada 1)",
      "The Defenders",
      "Captain America: Civil War",
      "Black Widow",
      "Black Panther",
      "Spider-Man: Homecoming",
      "The Punisher (Temporada 1)",
      "Doctor Strange",
      "Jessica Jones (Temporada 2)",
      "Luke Cage (Temporada 2)",
      "Iron Fist (Temporada 2)",
      "Daredevil (Temporada 3)",
      "Thor: Ragnarok",
      "The Punisher (Temporada 2)",
      "Jessica Jones (Temporada 3)",
      "Avengers: Infinity War",
      "Ant-Man and the Wasp",
      "Avengers: Endgame",
      "Loki (Temporadas 1 e 2)",
      "What If...? (Temporadas 1 e 2)",
      "WandaVision",
      "Shang-Chi and the Legend of the Ten Rings",
      "The Falcon and the Winter Soldier",
      "Spider-Man: Far From Home",
      "Eternals",
      "Spider-Man: No Way Home",
      "Doctor Strange in the Multiverse of Madness",
      "Hawkeye",
      "Moon Knight",
      "Black Panther: Wakanda Forever",
      "Marvel Studios Special Presentation: Werewolf by Night",
      "She-Hulk: Attorney at Law & Ms. Marvel",
      "Secret Invasion",
      "Ant-Man and the Wasp: Quantumania",
      "Guardians of the Galaxy Holiday Special & Vol. 3",
      "Echo",
      "The Marvels",
      "Agatha All Along",
      "Deadpool & Wolverine",
      "Your Friendly Neighborhood Spider-Man (Temporada 1)",
      "Captain America: Brave New World",
      "Daredevil: Born Again",
      "Ironheart",
      "Thunderbolts*",
      "Marvel Zombies",
      "What If...? (Temporada 3)",
      "Wonder Man",
      "Spider-Man: Brand New Day",
      "Avengers: Doomsday",
      "Avengers: Secret Wars"
    ]
  },
  {
    earth: "Vários universos",
    title: "Universos Autónomos e a Era Sony",
    accent: "var(--sony)",
    key: "sony",
    items: [
      "Howard the Duck",
      "Blade",
      "Blade II",
      "Blade: Trinity",
      "Spider-Man",
      "Spider-Man 2",
      "Spider-Man 3",
      "Daredevil",
      "Elektra",
      "Fantastic Four",
      "Fantastic Four: Rise of the Silver Surfer",
      "The Punisher",
      "Ghost Rider",
      "Punisher: War Zone",
      "Ghost Rider: Spirit of Vengeance",
      "The Amazing Spider-Man",
      "The Amazing Spider-Man 2",
      "Venom",
      "Venom: Let There Be Carnage",
      "Morbius",
      "Madame Web",
      "Kraven the Hunter",
      "Venom: The Last Dance",
      "Fantastic Four (Reboot de 2015)"
    ]
  },
  {
    earth: "Terra-928",
    title: "Aranhaverso (Spider-Verse animado, Sony)",
    accent: "var(--e928)",
    key: "spiderverse",
    note: "Universo animado próprio, separado do resto da era Sony em live-action.",
    items: [
      "Spider-Man: Into the Spider-Verse",
      "Spider-Man: Across the Spider-Verse",
      "Spider-Man: Beyond the Spider-Verse"
    ]
  },
  {
    earth: "Terra-92131",
    title: "Universo Animado dos Anos 90",
    accent: "var(--e92131)",
    key: "anim92131",
    items: [
      "X-Men TAS (Temporadas 1 e 2)",
      "X-Men TAS (Temporada 3)",
      "Spider-Man TAS (Temporada 1)",
      "Spider-Man TAS (Temporada 2) e X-Men TAS (Temporada 4)",
      "Spider-Man TAS (Temporadas 3, 4 e 5)",
      "X-Men TAS (Temporada 5)",
      "X-Men '97 (Temporadas 1 e 2)"
    ]
  },
  {
    earth: "Madhouse",
    title: "Universo Marvel Anime",
    accent: "var(--anime)",
    key: "anime",
    items: [
      "Iron Man",
      "Wolverine",
      "X-Men",
      "Blade",
      "Iron Man: Rise of Technovore",
      "Avengers Confidential: Black Widow & Punisher"
    ]
  },
  {
    earth: "Terra-1226",
    title: "Eixo Tokusatsu e A Iniciativa Hulu",
    accent: "var(--e1226)",
    key: "toku1226",
    items: [
      "Spider-Man / Supaidāman",
      "Marvel's M.O.D.O.K.",
      "Hit-Monkey"
    ]
  },
  {
    earth: "Continuidades soltas",
    title: "Ligadas mas Fora do Cânone Principal",
    accent: "var(--tie)",
    key: "tiein",
    note: "Conexões tangenciais ao universo X-Men da Fox e outras continuidades animadas fora da Terra-92131.",
    items: [
      "Legion (FX)",
      "The Gifted (Fox)",
      "X-Men: Evolution",
      "Wolverine and the X-Men (2008)",
      "Iron Man: Armored Adventures (2008-2012)",
      "The Super Hero Squad Show (2009-2011)"
    ]
  },
  {
    earth: "Terra-19999",
    title: "Avengers: Earth's Mightiest Heroes",
    accent: "var(--tie)",
    key: "emh",
    note: "Continuidade própria (2010-2012), sem ligação direta com as outras animações.",
    items: [
      "Avengers: Earth's Mightiest Heroes (Temporada 1)",
      "Avengers: Earth's Mightiest Heroes (Temporada 2)"
    ]
  },
  {
    earth: "Terra-12041",
    title: "Universo Animado Ultimate (Disney XD)",
    accent: "var(--anime)",
    key: "ultimate",
    note: "Ultimate Spider-Man, Avengers Assemble, Guardiões e Hulk compartilham essa continuidade e se cruzam entre si.",
    items: [
      "Ultimate Spider-Man (Temporadas 1 e 2)",
      "Avengers Assemble (Temporada 1)",
      "Ultimate Spider-Man (Temporada 3: Web Warriors)",
      "Avengers Assemble (Temporada 2: Ultron Revolution)",
      "Ultimate Spider-Man (Temporada 4: Spider-Man vs. the Sinister Six)",
      "Avengers Assemble (Temporada 3: Vingadores da Costa a Costa)",
      "Guardians of the Galaxy (Temporada 1)",
      "Hulk and the Agents of S.M.A.S.H. (Temporadas 1 e 2)",
      "Avengers Assemble (Temporada 4: Guerra Civil)",
      "Guardians of the Galaxy (Temporada 2)",
      "Avengers Assemble (Temporada 5: Pantera Negra's Quest)",
      "Marvel Super Hero Adventures (spin-off infantil)"
    ]
  },
  {
    earth: "Vários (Japão)",
    title: "Anime Marvel Fora do Bloco Madhouse",
    accent: "var(--anime)",
    key: "animejp",
    note: "Coproduções japonesas independentes do bloco Madhouse já listado acima.",
    items: [
      "Marvel Disk Wars: The Avengers (2014)",
      "Marvel Future Avengers (2017-2018)"
    ]
  },
  {
    earth: "Universo derivado",
    title: "Marvel Rising",
    accent: "var(--e928)",
    key: "rising",
    note: "Linha de especiais animados (2018-2019) com nova geração de heroínas.",
    items: [
      "Marvel Rising: Secret Warriors",
      "Marvel Rising: Chasing Ghosts",
      "Marvel Rising: Heart of Iron",
      "Marvel Rising: Battle of the Bands",
      "Marvel Rising: Ultimate Comics"
    ]
  },
  {
    earth: "Preschool",
    title: "Programação Infantil Atual",
    accent: "var(--e616)",
    key: "spidey",
    note: "Universo simplificado, à parte, para o público infantil.",
    items: [
      "Marvel's Spidey and His Amazing Friends (2021-atual)"
    ]
  },
  {
    earth: "Marvel Knights",
    title: "Filmes Animados Avulsos (Lionsgate)",
    accent: "var(--tie)",
    key: "knights",
    note: "Longas animados direto-para-vídeo dos anos 2006-2011, majoritariamente standalone.",
    items: [
      "Ultimate Avengers",
      "Ultimate Avengers 2",
      "Doctor Strange: The Sorcerer Supreme (2007)",
      "Next Avengers: Heroes of Tomorrow (2008)",
      "Hulk Vs (Wolverine e Thor) (2009)",
      "Planet Hulk (2010)",
      "Thor: Tales of Asgard (2011)"
    ]
  },
  {
    earth: "Era clássica de TV",
    title: "Desenhos Standalone (Anos 60-90)",
    accent: "var(--tie)",
    key: "classic",
    note: "Séries sem continuidade compartilhada entre si; ordem por ano de estreia.",
    items: [
      "The Marvel Super Heroes (1966)",
      "Spider-Man (1967)",
      "The Fantastic Four (1967)",
      "Spider-Woman (1979)",
      "Spider-Man and His Amazing Friends (1981)",
      "The Incredible Hulk (1982)",
      "X-Men: Pryde of the X-Men (1989, piloto)",
      "Fantastic Four (1994)",
      "Iron Man (1994)",
      "The Incredible Hulk (1996)",
      "Silver Surfer (1998)"
    ]
  },
  {
    earth: "Era clássica live-action",
    title: "TV Movies Avulsas (Anos 70-90)",
    accent: "var(--tie)",
    key: "tvmovies",
    note: "Filmes de TV isolados, sem ligação entre si.",
    items: [
      "The Amazing Spider-Man (1977)",
      "Spider-Man Strikes Back (1978)",
      "Spider-Man: The Dragon's Challenge (1979)",
      "Dr. Strange (1978)",
      "Captain America (1979)",
      "Captain America II: Death Too Soon (1979)",
      "The Incredible Hulk Returns (1988)",
      "The Trial of the Incredible Hulk (1989)",
      "The Death of the Incredible Hulk (1990)",
      "Generation X (1996)",
      "Nick Fury: Agent of S.H.I.E.L.D. (1998)"
    ]
  },
  {
    earth: "Bônus",
    title: "Documentários e Extras (Não-Canônicos)",
    accent: "var(--tie)",
    key: "docs",
    note: "Não fazem parte de nenhuma história, mas existem para assistir.",
    items: [
      "Marvel Studios: Assembled",
      "Marvel 616",
      "Voices of Marvel"
    ]
  }
];

const STORAGE_KEY = "marvel-multiverse-tracker-state-v1";
let state = {};

function slug(text){
  return text
    .toLowerCase()
    .normalize("NFD").replace(/[\u0300-\u036f]/g, "")
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-+|-+$/g, "")
    .slice(0, 48);
}

function itemKey(sectionKey, label){
  return sectionKey + ":" + slug(label);
}

async function loadState(){
  try{
    const res = await window.storage.get(STORAGE_KEY, false);
    if(res && res.value){
      state = JSON.parse(res.value);
    }
  }catch(e){
    state = {};
  }
  // default: Eyes of Wakanda pre-checked, matching the original list
  if(Object.keys(state).length === 0){
    state[itemKey("mcu", "Eyes of Wakanda")] = true;
  }
}

async function saveState(){
  try{
    await window.storage.set(STORAGE_KEY, JSON.stringify(state), false);
  }catch(e){
    console.error("Falha ao salvar progresso:", e);
  }
}

function render(){
  const main = document.getElementById("main");
  main.innerHTML = "";

  DATA.forEach(section => {
    const wrap = document.createElement("div");
    wrap.className = "universe";
    wrap.style.setProperty("--accent", section.accent);

    const head = document.createElement("div");
    head.className = "universe-head";
    head.innerHTML = `
      <div class="earth-tag">${section.earth}</div>
      <div class="universe-title">${section.title}</div>
      ${section.note ? `<div class="universe-note">${section.note}</div>` : ""}
      <div class="mini-bar"><div class="mini-fill" id="fill-${section.key}"></div></div>
      <div class="mini-count" id="count-${section.key}"></div>
    `;
    wrap.appendChild(head);

    const ul = document.createElement("ul");
    ul.className = "items";

    section.items.forEach(label => {
      const k = itemKey(section.key, label);
      const checked = !!state[k];

      const li = document.createElement("li");
      li.className = "item" + (checked ? " checked" : "");
      li.innerHTML = `
        <div class="box">
          <svg viewBox="0 0 24 24" fill="none" stroke="#0b0c10" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="20 6 9 17 4 12"></polyline>
          </svg>
        </div>
        <div class="label">${label}</div>
      `;
      li.addEventListener("click", async () => {
        const nowChecked = !state[k];
        state[k] = nowChecked;
        li.classList.toggle("checked", nowChecked);
        updateProgress();
        await saveState();
      });
      ul.appendChild(li);
    });

    wrap.appendChild(ul);
    main.appendChild(wrap);
  });

  updateProgress();

  function updateProgress(){
    let overallChecked = 0;
    let overallTotal = 0;
    DATA.forEach(section => {
      let sc = 0;
      section.items.forEach(label => {
        overallTotal++;
        if(state[itemKey(section.key, label)]){ sc++; overallChecked++; }
      });
      const pct = section.items.length ? Math.round((sc / section.items.length) * 100) : 0;
      const fill = document.getElementById("fill-" + section.key);
      const count = document.getElementById("count-" + section.key);
      if(fill) fill.style.width = pct + "%";
      if(count) count.textContent = sc + " / " + section.items.length;
    });
    const overallPct = overallTotal ? Math.round((overallChecked / overallTotal) * 100) : 0;
    document.getElementById("overallFill").style.width = overallPct + "%";
    document.getElementById("overallCount").textContent = overallChecked + " / " + overallTotal;
    document.getElementById("overallPct").textContent = overallPct + "%";
  }
}

document.getElementById("resetBtn").addEventListener("click", async () => {
  if(confirm("Reiniciar todo o progresso?")){
    state = {};
    await saveState();
    render();
  }
});

(async function init(){
  await loadState();
  render();
})();
</script>

</body>
</html>
