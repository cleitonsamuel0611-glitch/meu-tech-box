<!DOCTYPE html>

<html lang="pt-BR">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Minha IPTV</title>

<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>

<style>

* { box-sizing:border-box }

body {

  margin:0;

  background:#101116;

  color:white;

  font-family:Arial,sans-serif;

}

header {

  padding:22px;

  background:#191b23;

  border-bottom:2px solid #e50938;

}

header h1 { margin:0;color:#ff1744 }

main { padding:18px;max-width:850px;margin:auto }

input,button {

  width:100%;

  padding:14px;

  margin:7px 0;

  border:0;

  border-radius:8px;

  font-size:15px;

}

input { background:#252833;color:white }

button {

  background:#e50938;

  color:white;

  font-weight:bold;

  cursor:pointer;

}

video {

  width:100%;

  background:black;

  border-radius:12px;

  margin-top:15px;

}

#channels {

  margin-top:18px;

  display:grid;

  grid-template-columns:repeat(auto-fill,minmax(140px,1fr));

  gap:9px;

}

.channel {

  background:#252833;

  padding:13px;

  border-radius:8px;

  cursor:pointer;

  overflow-wrap:anywhere;

}

.channel:hover { background:#414655 }

small { color:#aaa }

</style>

</head>

<body>

<header>

  <h1>▶ MINHA IPTV</h1>

  <small>Seu entretenimento em um só lugar</small>

</header>

<main>

  <h3>Adicionar lista M3U</h3>

  <input id="playlist"

    placeholder="Cole aqui o endereço da sua lista M3U">

  <button onclick="loadPlaylist()">CARREGAR LISTA</button>

  <input type="file" id="file" accept=".m3u,.m3u8">

  <h3>Agora assistindo</h3>

  <video id="player" controls playsinline></video>

  <h3>Canais disponíveis</h3>

  <input id="search" placeholder="Pesquisar canal..."

    oninput="filterChannels()">

  <div id="channels"></div>

  <p id="status"><small>Nenhuma lista carregada.</small></p>

</main>

<script>

let channels = [];

let hls = null;

async function loadPlaylist() {

  const url = document.getElementById('playlist').value.trim();

  if (!url) return alert('Digite o endereço da lista M3U.');

  document.getElementById('status').textContent = 'Carregando...';

  try {

    const response = await fetch(url);

    if (!response.ok) throw new Error('Não foi possível carregar.');

    const text = await response.text();

    parsePlaylist(text);

  } catch (error) {

    document.getElementById('status').textContent =

      'Erro ao carregar. Verifique o endereço ou as permissões CORS.';

  }

}

document.getElementById('file').addEventListener('change', e => {

  const file = e.target.files[0];

  if (!file) return;

  const reader = new FileReader();

  reader.onload = () => parsePlaylist(reader.result);

  reader.readAsText(file);

});

function parsePlaylist(text) {

  channels = [];

  let current = {};

  text.split(/\r?\n/).forEach(line => {

    line = line.trim();

    if (line.startsWith('#EXTINF:')) {

      current = {

        name: line.split(',').pop().trim() || 'Canal',

        group: (line.match(/group-title="([^"]*)"/) || [,''])[1]

      };

    } else if (line && !line.startsWith('#')) {

      channels.push({...current, url:line});

      current = {};

    }

  });

  renderChannels(channels);

  document.getElementById('status').textContent =

    channels.length + ' canais encontrados.';

}

function renderChannels(list) {

  const container = document.getElementById('channels');

  container.innerHTML = '';

  list.forEach(channel => {

    const item = document.createElement('div');

    item.className = 'channel';

    const name = document.createElement('strong');

    name.textContent = channel.name;

    item.appendChild(name);

    const group = document.createElement('small');

    group.textContent = channel.group || 'Canal';

    item.appendChild(document.createElement('br'));

    item.appendChild(group);

    item.onclick = () => playChannel(channel.url);

    container.appendChild(item);

  });

}

function filterChannels() {

  const term = document.getElementById('search')

    .value.toLowerCase();

  renderChannels(channels.filter(c =>

    c.name.toLowerCase().includes(term)

  ));

}

function playChannel(url) {

  const video = document.getElementById('player');

  if (hls) {

    hls.destroy();

    hls = null;

  }

  if (Hls.isSupported()) {

    hls = new Hls();

    hls.loadSource(url);

    hls.attachMedia(video);

    hls.on(Hls.Events.ERROR, function(event, data) {

      if (data.fatal) {

        document.getElementById('status').textContent =

          'Não foi possível reproduzir este canal.';

      }

    });

  } else if (video.canPlayType('application/vnd.apple.mpegurl')) {

    video.src = url;

  } else {

    alert('Formato de vídeo não suportado neste navegador.');

    return;

  }

  video.play().catch(() => {});

}

</script>

</body>

</html>
