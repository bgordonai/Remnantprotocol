<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Brandon Redell Gordon</title>
<style>
  body{margin:0;font-family:Arial;color:white;background:#070A1A}
  .nav{display:flex;gap:10px;padding:10px;background:rgba(255,255,255,0.05)}
  .nav button{background:#2b2b5b;color:white;border:none;padding:8px 12px;border-radius:8px}
  .nav button.active{background:#7b2cbf}
  .page{display:none;padding:20px}
  .page.active{display:block}
  .card{background:rgba(255,255,255,0.05);padding:20px;border-radius:12px;margin-top:20px}
  textarea{width:100%;height:300px;background:#000;color:white;border:none;padding:10px;border-radius:12px}
  input, select{width:100%;padding:10px;border-radius:12px;margin:10px 0;background:#111;color:white;border:none}
  iframe{width:100%;height:400px;border:none;border-radius:12px;background:white}
</style>
</head>
<body>

<div class="nav">
  <button onclick="show('home')" id="b-home" class="active">Home</button>
  <button onclick="show('music')" id="b-music">Music</button>
  <button onclick="show('pics')" id="b-pics">Pictures</button>
  <button onclick="show('vids')" id="b-vids">Videos</button>
  <button onclick="show('games')" id="b-games">Games</button>
  <button onclick="show('editor')" id="b-editor">Editor</button>
  <button onclick="show('admin')" id="b-admin">Admin</button>
</div>

<!-- HOME -->
<div id="home" class="page active">
  <div id="homeContent"></div>
</div>

<!-- MUSIC -->
<div id="music" class="page">
  <div id="musicContent"></div>
</div>

<!-- PICS -->
<div id="pics" class="page">
  <div id="picsContent"></div>
</div>

<!-- VIDEOS -->
<div id="vids" class="page">
  <div id="vidContent"></div>
</div>

<!-- GAMES -->
<div id="games" class="page">
  <div id="gamesContent"></div>
</div>

<!-- EDITOR -->
<div id="editor" class="page">
  <h2>Site Editor</h2>
  <select id="editPage">
    <option value="home">Home</option>
    <option value="music">Music</option>
    <option value="pics">Pictures</option>
    <option value="vids">Videos</option>
    <option value="games">Games</option>
  </select>

  <h3>HTML</h3>
  <textarea id="editorHtml"></textarea>

  <h3>CSS</h3>
  <textarea id="editorCss"></textarea>

  <h3>JS</h3>
  <textarea id="editorJs"></textarea>

  <button onclick="savePage()">Save Page</button>
  <button onclick="loadPage()">Load Page</button>
  <button onclick="downloadSite()">Download Full Site</button>

  <h3>Live Preview</h3>
  <iframe id="preview"></iframe>
</div>

<!-- ADMIN -->
<div id="admin" class="page">
  <h2>Admin Panel</h2>
  <input id="adminPass" placeholder="Enter code">
  <button onclick="adminLogin()">Login</button>

  <div id="adminArea" style="display:none">
    <h3>Upload Files</h3>
    <input type="file" id="uploadFiles" multiple>
    <select id="uploadType">
      <option value="image">Image</option>
      <option value="music">Music</option>
      <option value="video">Video</option>
      <option value="game">Game</option>
    </select>
    <button onclick="uploadFiles()">Upload</button>

    <h3>Uploaded Items</h3>
    <div id="uploads"></div>
  </div>
</div>

<script>
const ADMIN_CODE = "60506";

/* SITE DATA */
let site = {
  pages: {
    home: { html: "<h1>Brandon Redell Gordon</h1><p>Welcome.</p>", css: "", js: "" },
    music: { html: "<h1>Music</h1><div id='musicList'></div>", css: "", js: "" },
    pics: { html: "<h1>Pictures</h1><div id='picsList'></div>", css: "", js: "" },
    vids: { html: "<h1>Videos</h1><div id='vidList'></div>", css: "", js: "" },
    games: { html: "<h1>Games</h1><div id='gameList'></div>", css: "", js: "" }
  },
  uploads: {
    images: [],
    music: [],
    videos: [],
    games: []
  }
};

/* LOAD / SAVE */
function loadSite(){
  const saved = localStorage.getItem("site");
  if(saved) site = JSON.parse(saved);
  renderAllPages();
}
function saveSite(){
  localStorage.setItem("site", JSON.stringify(site));
}

/* NAV */
function show(page){
  document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
  document.querySelectorAll(".nav button").forEach(b=>b.classList.remove("active"));
  document.getElementById(page).classList.add("active");
  document.getElementById("b-"+page).classList.add("active");

  if(page==="editor") loadPage();
  if(page==="admin") renderUploads();
}

/* RENDER PAGES */
function renderPage(name){
  const p = site.pages[name];
  const container = document.getElementById(name+"Content");
  container.innerHTML = `
    <style>${p.css}</style>
    ${p.html}
    <script>${p.js}<\/script>
  `;
}

function renderAllPages(){
  ["home","music","pics","vids","games"].forEach(renderPage);
}

/* EDITOR */
function loadPage(){
  const name = document.getElementById("editPage").value;
  const p = site.pages[name];
  document.getElementById("editorHtml").value = p.html;
  document.getElementById("editorCss").value = p.css;
  document.getElementById("editorJs").value = p.js;
  updatePreview();
}

document.getElementById("editPage").addEventListener("change", loadPage);

function savePage(){
  const name = document.getElementById("editPage").value;
  site.pages[name] = {
    html: document.getElementById("editorHtml").value,
    css: document.getElementById("editorCss").value,
    js: document.getElementById("editorJs").value
  };
  saveSite();
  renderPage(name);
  updatePreview();
  alert("Saved");
}

function updatePreview(){
  const html = document.getElementById("editorHtml").value;
  const css = document.getElementById("editorCss").value;
  const js = document.getElementById("editorJs").value;
  document.getElementById("preview").srcdoc = `<style>${css}</style>${html}<script>${js}<\/script>`;
}

/* DOWNLOAD */
function downloadSite(){
  const blob = new Blob([document.documentElement.outerHTML], {type:"text/html"});
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "brandon_site.html";
  a.click();
  URL.revokeObjectURL(url);
}

/* ADMIN */
function adminLogin(){
  const pass = document.getElementById("adminPass").value;
  if(pass===ADMIN_CODE){
    document.getElementById("adminArea").style.display="block";
    alert("Admin access granted");
  } else {
    alert("Wrong code");
  }
}

function uploadFiles(){
  const files = document.getElementById("uploadFiles").files;
  const type = document.getElementById("uploadType").value;

  Array.from(files).forEach(file => {
    const reader = new FileReader();
    reader.onload = function(e){
      const data = e.target.result;
      if(type==="image") site.uploads.images.push({name:file.name, data});
      if(type==="music") site.uploads.music.push({name:file.name, data});
      if(type==="video") site.uploads.videos.push({name:file.name, data});
      if(type==="game") site.uploads.games.push({name:file.name, data});
      saveSite();
      renderUploads();
    };
    reader.readAsDataURL(file);
  });
}

function renderUploads(){
  const div = document.getElementById("uploads");
  div.innerHTML = "";

  ["images","music","videos","games"].forEach(type=>{
    const title = document.createElement("h3");
    title.textContent = type.toUpperCase();
    div.appendChild(title);

    site.uploads[type].forEach(item=>{
      const btn = document.createElement("button");
      btn.textContent = item.name;
      btn.onclick = () => {
        alert("To use this file, insert its data URL into your page HTML.");
      };
      div.appendChild(btn);
    });
  });
}

loadSite();
</script>
</body>
</html>
