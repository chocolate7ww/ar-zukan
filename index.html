<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ガチャゴチャメイト AR図鑑</title>
<style>
  body { 
    font-family: sans-serif; 
    background: linear-gradient(180deg, #fff3cd 0%, #ffe0a3 100%); /* 明るい黄色〜オレンジ系の背景 */
    min-height: 100vh;
    color: #333; 
    margin: 0; 
    padding: 15px; 
    text-align: center; 
  }
  h2 { font-size: 20px; color: #e65100; margin-bottom: 5px; text-shadow: 1px 1px 0px #ffffff; }
  .counter { font-size: 14px; font-weight: bold; color: #6d4c41; margin-bottom: 15px; }

  .grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; max-width: 500px; margin: auto; }
  
  .card { 
    background: #ffffff; 
    border: 2px solid #ffcc80; /* カードの枠線もやさしいオレンジ */
    border-radius: 14px; 
    padding: 14px 10px; 
    box-shadow: 0 3px 8px rgba(230, 81, 0, 0.12); 
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }
  .badge-img { width: 105px; height: 105px; object-fit: contain; margin: 0 auto; transition: 0.3s; }
  .locked { filter: grayscale(100%) brightness(60%) opacity(0.5); }
  
  .title { font-weight: bold; margin: 8px 0 4px; font-size: 14px; color: #222; }
  .status { font-size: 11px; font-weight: bold; color: #d84315; background: #fff3e0; padding: 4px; border-radius: 6px; margin-bottom: 6px; }
  .skill { font-size: 11px; color: #555; line-height: 1.4; text-align: left; background: #fafafa; padding: 6px; border-radius: 6px; margin-bottom: 8px; }

  .btn { display: block; width: 100%; padding: 9px 0; border: none; border-radius: 8px; font-weight: bold; font-size: 12px; cursor: pointer; margin-top: 4px; }
  .btn-unlock { background: #ff9800; color: white; }
  .btn-ar { background: #007bff; color: white; display: none; }
  .unlocked .btn-unlock { background: #28a745; color: white; cursor: default; }
  .unlocked .btn-ar { display: block; }

  /* ARカメラ画面 */
  #ar-screen { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: black; z-index: 9999; overflow: hidden; }
  #camera-feed { width: 100%; height: 100%; object-fit: cover; }
  #ar-badge { position: absolute; top: 35%; left: 35%; width: 130px; height: 130px; touch-action: none; filter: drop-shadow(0 10px 15px rgba(0,0,0,0.5)); }
  #ar-controls { position: absolute; bottom: 25px; left: 0; width: 100%; display: flex; justify-content: center; gap: 15px; }
  .ar-btn { background: rgba(255,255,255,0.9); border: none; padding: 12px 20px; border-radius: 25px; font-weight: bold; font-size: 14px; }
</style>
</head>
<body>

<h2>★ガチャゴチャメイト AR図鑑★</h2>
<div class="counter" id="counter">コレクション：0 / 0 個</div>

<div class="grid" id="badge-list"></div>

<div id="ar-screen">
  <video id="camera-feed" autoplay playsinline></video>
  <img id="ar-badge" src="">
  <div id="ar-controls">
    <button class="ar-btn" onclick="changeSize(0.8)">小さく</button>
    <button class="ar-btn" onclick="changeSize(1.2)">大きく</button>
    <button class="ar-btn" style="background:#ff4444;color:white;" onclick="closeAR()">閉じる</button>
  </div>
</div>

<script>
const badges = [
  { 
    id: 1, 
    pass: "nyan01",
    name: "No.01 ニャンクル", 
    status: "体力8 / 攻撃&防御2",
    skill: "【スキル】ここにニャンクルのスキル説明文が入ります（何文字でもOK）。", 
    img: "SEnzOo3u0xt3ckM1796785635_1796785859.png" 
  },
  { 
    id: 2, 
    pass: "yume02",
    name: "No.02 ユメミミア", 
    status: "体力5 / 攻撃&アタック5",
    skill: "【スキル】ここにユメミミアのスキル説明文が入ります（何文字でもOK）。", 
    img: "plQmLt2DjNVy1dY1796786399_1796786453.png" 
  }
];

let unlockedIds = JSON.parse(localStorage.getItem('gachagocha_badges') || '[]');
let currentScale = 1;

function render() {
  const list = document.getElementById('badge-list');
  const counter = document.getElementById('counter');
  counter.innerText = `コレクション：${unlockedIds.length} / ${badges.length} 個`;
  
  list.innerHTML = '';
  badges.forEach(b => {
    const isUnlocked = unlockedIds.includes(b.id);
    const card = document.createElement('div');
    card.className = 'card ' + (isUnlocked ? 'unlocked' : '');
    card.innerHTML = `
      <div>
        <img src="${b.img}" class="badge-img ${isUnlocked ? '' : 'locked'}">
        <div class="title">${isUnlocked ? b.name : 'No.0' + b.id + ' ？？？'}</div>
        ${isUnlocked ? `<div class="status">${b.status}</div>` : ''}
        <div class="skill">${isUnlocked ? b.skill : '？？？<br>合言葉を入力するとステータスとスキルが解放されます。'}</div>
      </div>
      <div>
        <button class="btn btn-unlock" onclick="tryUnlock(${b.id})">
          ${isUnlocked ? '✓ 所持済み' : '🔑 合言葉で解放'}
        </button>
        <button class="btn btn-ar" onclick="openAR('${b.img}')">📷 ARで表示</button>
      </div>
    `;
    list.appendChild(card);
  });
}

function tryUnlock(id) {
  if (unlockedIds.includes(id)) return;
  const target = badges.find(b => b.id === id);
  const input = prompt(`「${target.name}」の合言葉を入力してください：`);
  if (input === null) return;
  if (input.trim() === target.pass) {
    unlockedIds.push(id);
    localStorage.setItem('gachagocha_badges', JSON.stringify(unlockedIds));
    alert(`おめでとう！「${target.name}」が図鑑に登録されました！`);
    render();
  } else {
    alert('合言葉がちがいます！缶バッジに同封された合言葉を確認してね。');
  }
}

async function openAR(imgUrl) {
  const screen = document.getElementById('ar-screen');
  const video = document.getElementById('camera-feed');
  const badge = document.getElementById('ar-badge');
  badge.src = imgUrl;
  currentScale = 1;
  badge.style.transform = 'scale(1)';
  screen.style.display = 'block';

  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } });
    video.srcObject = stream;
  } catch (e) {
    alert('カメラの許可をオンにしてください');
  }
}

function closeAR() {
  const video = document.getElementById('camera-feed');
  if (video.srcObject) {
    video.srcObject.getTracks().forEach(t => t.stop());
  }
  document.getElementById('ar-screen').style.display = 'none';
}

function changeSize(factor) {
  currentScale *= factor;
  document.getElementById('ar-badge').style.transform = `scale(${currentScale})`;
}

const arBadge = document.getElementById('ar-badge');
arBadge.addEventListener('touchmove', function(e) {
  const touch = e.touches[0];
  arBadge.style.left = (touch.clientX - 65) + 'px';
  arBadge.style.top = (touch.clientY - 65) + 'px';
});

render();
</script>
</body>
</html>
