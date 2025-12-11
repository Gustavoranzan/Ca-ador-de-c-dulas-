self.addEventListener("install", e => {
  e.waitUntil(
    caches.open("cacador-cache").then(cache => {
      return cache.addAll([
        "/",
        "/index.html",
        "/style.css",
        "/script.js",
        "/manifest.json",
        "/icon.png",
        "/bill.png"
      ]);
    })
  );
});

self.addEventListener("fetch", e => {
  e.respondWith(
    caches.match(e.request).then(resp => resp || fetch(e.request))
  );
});
{
  "name": "Ca\u00e7ador de C\u00e9dulas",
  "short_name": "C\u00e9dulas",
  "start_url": ".",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#4caf50",
  "icons": [
    {
      "src": "icon.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
  let score = 0;
const gameArea = document.getElementById("game-area");
const scoreBox = document.getElementById("score");

// cria uma cédula aleatória
function spawnBill() {
  const bill = document.createElement("img");
  bill.src = "bill.png";
  bill.className = "bill";

  const x = Math.random() * (gameArea.clientWidth - 80);
  const y = Math.random() * (gameArea.clientHeight - 80);

  bill.style.left = x + "px";
  bill.style.top = y + "px";

  bill.onclick = () => {
    score++;
    scoreBox.innerText = "Pontuação: " + score;
    bill.remove();
  };

  gameArea.appendChild(bill);

  setTimeout(() => {
    if (document.body.contains(bill)) {
      bill.remove();
    }
  }, 1500);
}

setInterval(spawnBill, 1000);
body {
  background: #f0f0f0;
  text-align: center;
  font-family: Arial, sans-serif;
}

#game-area {
  width: 100%;
  height: 70vh;
  background: #ffffff;
  border: 2px solid #888;
  position: relative;
  overflow: hidden;
  margin-top: 10px;
}

.bill {
  width: 80px;
  position: absolute;
  cursor: pointer;
  transition: transform 0.1s;
}

.bill:active {
  transform: scale(0.9);
}

#score {
  margin-top: 20px;
  font-size: 24px;
  font-weight: bold;
}
https://drive.google.com/file/d/1WlFWdHGqaWaFH9IvE7vMPYIGEDzMTJG1/view?usp=drivesdk
https://drive.google.com/file/d/1360aUhXpOYrHzly11vfBvpYcdu3LsZYf/view?usp=drivesdk
https://drive.google.com/file/d/14aHAv8ZUUwqs6A479Edb49ml9JYaETGA/view?usp=drivesdk
