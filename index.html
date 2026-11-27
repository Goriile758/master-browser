
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MASTER-BROWSER</title>
<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  background: #111318;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  height: 65px;
  background: #1b1e25;
  display: flex;
  align-items: center;
  padding: 0 20px;
  gap: 15px;
  border-bottom: 1px solid #30343e;
}

.logo {
  font-size: 19px;
  font-weight: bold;
  letter-spacing: 1px;
  white-space: nowrap;
}

.logo span { color: #777dff; }

.address-bar {
  display: flex;
  flex: 1;
  gap: 8px;
}

input {
  flex: 1;
  min-width: 0;
  background: #292d36;
  color: white;
  border: 1px solid #414653;
  border-radius: 9px;
  padding: 12px;
  outline: none;
  font-size: 14px;
}

input:focus { border-color: #777dff; }

button {
  background: #303541;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 10px 14px;
  cursor: pointer;
}

button:hover { background: #454c5c; }

#go { background: #686cff; }

main {
  height: calc(100vh - 65px);
  display: flex;
  flex-direction: column;
}

#message {
  margin: auto;
  text-align: center;
  padding: 20px;
  color: #a7aab5;
}

#message h1 {
  color: white;
  font-size: 34px;
}

iframe {
  width: 100%;
  flex: 1;
  border: none;
  background: white;
  display: none;
}

@media(max-width: 550px) {
  header { padding: 0 8px; gap: 7px; }
  .logo { font-size: 14px; }
  button { padding: 10px; }
}
</style>
</head>
<body>

<header>
  <div class="logo">MASTER<span>-BROWSER</span></div>

  <button onclick="back()">←</button>
  <button onclick="forward()">→</button>
  <button onclick="reload()">↻</button>

  <div class="address-bar">
    <input id="url" placeholder="Rechercher ou saisir une adresse web..."
    onkeydown="if(event.key==='Enter') go()">
    <button id="go" onclick="go()">Aller</button>
  </div>
</header>

<main>
  <div id="message">
    <h1>MASTER-BROWSER</h1>
    <p>Votre navigateur, votre univers.</p>
    <p>Entrez une adresse web pour commencer.</p>
  </div>

  <iframe id="browser"></iframe>
</main>

<script>
const frame = document.getElementById("browser");
const input = document.getElementById("url");
const message = document.getElementById("message");

function go() {
  let value = input.value.trim();
  if (!value) return;

  if (!value.includes(".") && !value.startsWith("http")) {
    value = "https://www.google.com/search?q=" +
      encodeURIComponent(value);
  } else if (!value.startsWith("http://") &&
             !value.startsWith("https://")) {
    value = "https://" + value;
  }

  frame.src = value;
  frame.style.display = "block";
  message.style.display = "none";
}

function back() {
  try { frame.contentWindow.history.back(); } catch(e) {}
}

function forward() {
  try { frame.contentWindow.history.forward(); } catch(e) {}
}

function reload() {
  try { frame.contentWindow.location.reload(); } catch(e) {}
}
</script>

</body>
</html>
