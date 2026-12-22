<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Сон у Ґравіті Фолз 3D — Кнопки та керування</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      background: #091322;
      color: #f8fafc;
      font-family: Arial, Helvetica, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 10px;
    }
    .topbar {
      width: 100%;
      max-width: 920px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: #111f36;
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 8px 12px;
    }
    .title {
      font-weight: bold;
      font-size: 15px;
    }
    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }
    button, select {
      background: #1e293b;
      color: #f8fafc;
      border: 1px solid #64748b;
      border-radius: 8px;
      padding: 7px 12px;
      font-size: 13px;
      cursor: pointer;
      touch-action: manipulation;
    }
    button:hover { background: #334155; }
    button:active { transform: scale(0.98); }
    button.primary { background: #1d4ed8; border-color: #60a5fa; }
    button.green { background: #15803d; border-color: #4ade80; }
    button.amber { background: #b45309; border-color: #fbbf24; }
    button.purple { background: #6d28d9; border-color: #c4b5fd; }

    .stage-wrap {
      position: relative;
      width: 100%;
      max-width: 920px;
      background: #070e1a;
      border: 1px solid #334155;
      border-radius: 14px;
      overflow: hidden;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.45);
    }
    canvas {
      display: block;
      width: 100%;
      height: auto;
      cursor: pointer;
    }

    .action-bar {
      width: 100%;
      max-width: 920px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      justify-content: center;
      background: #111f36;
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 8px 12px;
    }

    .modal-overlay {
      position: absolute;
      inset: 0;
      background: rgba(9, 19, 34, 0.92);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 20;
    }
    .modal-card {
      background: #111f36;
      border: 1px solid #475569;
      border-radius: 14px;
      padding: 22px;
      max-width: 470px;
      width: 100%;
      text-align: center;
    }
    .modal-card h2 {
      margin: 0 0 10px;
      font-size: 20px;
      color: #fde047;
    }
    .btn-row {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
      margin-top: 14px;
    }
    .touch-pad {
      display: none;
      position: absolute;
      left: 16px;
      bottom: 16px;
      grid-template-columns: repeat(3, 56px);
      grid-template-rows: repeat(2, 50px);
      gap: 6px;
      opacity: 0.78;
      z-index: 10;
    }
    .touch-pad.visible { display: grid; }
    .touch-pad button {
      padding: 0;
      font-weight: bold;
      font-size: 16px;
      background: rgba(30, 41, 59, 0.82);
      backdrop-filter: blur(5px);
    }
    .empty { visibility: hidden; pointer-events: none; }
    .hint {
      font-size: 12px;
      color: #cbd5e1;
      text-align: center;
      max-width: 920px;
    }
  </style>
</head>
<body>
  <div class="topbar">
    <div class="title" id="uiTitle">Сон у Ґравіті Фолз 3D</div>
    <div class="controls">
      <select id="langSelect" aria-label="Language">
        <option value="uk">Українська</option>
        <option value="en">English</option>
        <option value="pl">Polski</option>
        <option value="de">Deutsch</option>
        <option value="fr">Français</option>
        <option value="es">Español</option>
        <option value="it">Italiano</option>
        <option value="pt">Português</option>
        <option value="ja">日本語</option>
        <option value="zh">中文</option>
        <option value="ko">한국어</option>
        <option value="tr">Türkçe</option>
      </select>
      <button id="deviceBtn" type="button" onclick="openSetup()">Пристрій</button>
      <button class="amber" id="nextBtn" type="button" onclick="nextStage()">Далі</button>
      <button type="button" onclick="resetGame()">Спочатку</button>
    </div>
  </div>

  <div class="stage-wrap">
    <canvas id="gameCanvas" width="920" height="540"></canvas>

    <div class="touch-pad" id="touchPad">
      <span class="empty"></span>
      <button type="button" onclick="moveHero(0, -1)">▲</button>
      <span class="empty"></span>
      <button type="button" onclick="moveHero(-1, 0)">◀</button>
      <button type="button" onclick="moveHero(0, 1)">▼</button>
      <button type="button" onclick="moveHero(1, 0)">▶</button>
    </div>

    <div class="modal-overlay" id="setupModal">
      <div class="modal-card">
        <h2 id="setupHeading">Обери пристрій</h2>
        <p id="setupSub">З якого пристрою граєш?</p>
        <div class="btn-row" id="deviceStep">
          <button class="primary" type="button" onclick="pickDevice('pc')">Комп'ютер (WASD / Стрілки)</button>
          <button class="green" type="button" onclick="pickPhoneStep()">Телефон</button>
        </div>
        <div class="btn-row" id="phoneStep" style="display:none;">
          <button class="primary" type="button" onclick="pickPhoneModel('Android')">Android</button>
          <button class="green" type="button" onclick="pickPhoneModel('iPhone')">iPhone</button>
          <button type="button" onclick="backToDeviceStep()">Назад</button>
        </div>
      </div>
    </div>
  </div>

  <div class="action-bar" id="actionBar">
    <button class="green" type="button" onclick="triggerTreat('drink')">🥤 Живчик</button>
    <button class="amber" type="button" onclick="triggerTreat('rusks')">🥨 Сухарики</button>
    <button class="purple" type="button" onclick="goToLights()">✨ Вогні зі Стеном</button>
    <button class="primary" type="button" onclick="goToTrip()">🚲 Поїздка Україною</button>
    <button type="button" onclick="goToSophia()">🏛️ Софія Київська (Харків)</button>
  </div>

  <div class="hint" id="hintBar">Керування: W A S D або стрілки • Клік по сцені • Кнопки дій</div>

  <script>
    const LANGS = {
      uk: {
        title: "Сон у Ґравіті Фолз 3D",
        setupH: "Обери пристрій",
        setupSub: "З якого пристрою граєш?",
        phoneH: "Обери модель телефона",
        phoneSub: "Підлаштуємо прозоре керування під твій телефон",
        next: "Далі",
        deviceBtn: "Пристрій",
        s0: "1. Блокнот і соняшник (turtle) — натисни «Далі» або обери етап нижче",
        s1a: "2. Хижина Чудес: натисни «Живчик» або підійди до зеленої мітки для Діппера і Зуса",
        s1b: "2. Хижина Чудес: натисни «Сухарики» або підійди до помаранчевої мітки",
        s1c: "2. Друзів пригостили, раунд виграно! Тисни «Вогні зі Стеном» або «Далі»",
        s2: "3. Святкові вогні з дядьком Стеном — клікай по небу для вогнів або тисни «Поїздка Україною»",
        s3: "4. Поїздка з Діппером і Зусом — локація: {city} (Козова → Львів → Карпати → Харків)",
        s4: "5. Харків — Софія Київська (малюнок у стилі turtle) • Тисни «Спочатку» для повтору"
      },
      en: {
        title: "Gravity Falls Dream 3D",
        setupH: "Choose your device",
        setupSub: "Which device are you playing on?",
        phoneH: "Choose your phone model",
        phoneSub: "Adjusting translucent controls for your phone",
        next: "Next",
        deviceBtn: "Device",
        s0: "1. Notebook & Sunflower (turtle) — click Next or choose a stage below",
        s1a: "2. Mystery Shack: click Soda or reach the green mark for Dipper & Soos",
        s1b: "2. Mystery Shack: click Rusks or reach the orange mark",
        s1c: "2. Friends fed & round won! Click Lights with Stan or Next",
        s2: "3. Festive lights with Grunkle Stan — click sky for lights or click Bike Trip",
        s3: "4. Bike trip with Dipper & Soos — stop: {city} (Kozova → Lviv → Carpathians → Kharkiv)",
        s4: "5. Kharkiv — Saint Sophia Cathedral (turtle drawing) • Click Reset to replay"
      },
      pl: {
        title: "Sen w Gravity Falls 3D",
        setupH: "Wybierz urządzenie",
        setupSub: "Na jakim urządzeniu grasz?",
        phoneH: "Wybierz model telefonu",
        phoneSub: "Dopasowujemy półprzezroczyste sterowanie",
        next: "Dalej",
        deviceBtn: "Urządzenie",
        s0: "1. Notatnik i słonecznik (turtle) — kliknij Dalej lub wybierz etap poniżej",
        s1a: "2. Chatka Tajemnic: kliknij Napój lub podejdź do zielonego punktu",
        s1b: "2. Chatka Tajemnic: kliknij Grzanki lub podejdź do pomarańczowego punktu",
        s1c: "2. Przyjaciele nakarmieni! Kliknij Światła ze Stanem lub Dalej",
        s2: "3. Świąteczne światła z wujkiem Stanem — kliknij Dalej na rowery",
        s3: "4. Wycieczka z Dipperem i Soosem — miejsce: {city} (Kozowa → Lwów → Karpaty → Charków)",
        s4: "5. Charków — Sobór Mądrości Bożej (rysunek turtle) • Kliknij od nowa"
      },
      de: {
        title: "Traum in Gravity Falls 3D",
        setupH: "Gerät wählen",
        setupSub: "Auf welchem Gerät spielst du?",
        phoneH: "Handymodell wählen",
        phoneSub: "Steuerung wird für dein Handy angepasst",
        next: "Weiter",
        deviceBtn: "Gerät",
        s0: "1. Notizbuch & Sonnenblume (turtle) — klicke Weiter oder wähle unten",
        s1a: "2. Mystery Shack: klicke Limo oder gehe zur grünen Markierung",
        s1b: "2. Mystery Shack: klicke Zwieback oder gehe zur orangen Markierung",
        s1c: "2. Freunde versorgt! Klicke Lichter mit Stan oder Weiter",
        s2: "3. Festliche Lichter mit Onkel Stan — klicke Weiter zur Radtour",
        s3: "4. Radtour mit Dipper & Soos — Ort: {city} (Kosowa → Lwiw → Karpaten → Charkiw)",
        s4: "5. Charkiw — Sophienkathedrale (turtle-Zeichnung) • Neustart möglich"
      },
      fr: {
        title: "Rêve à Gravity Falls 3D",
        setupH: "Choisis ton appareil",
        setupSub: "Sur quel appareil joues-tu ?",
        phoneH: "Choisis le modèle de téléphone",
        phoneSub: "Adaptation des commandes tactiles",
        next: "Suivant",
        deviceBtn: "Appareil",
        s0: "1. Carnet & Tournesol (turtle) — clique sur Suivant ou choisis ci-dessous",
        s1a: "2. Cabane de l'Épouvante : clique sur Boisson ou va vers la cible verte",
        s1b: "2. Cabane de l'Épouvante : clique sur Biscuits ou va vers la cible orange",
        s1c: "2. Amis servis ! Clique sur Lumières avec Stan ou Suivant",
        s2: "3. Lumières festives avec Oncle Stan — clique sur Suivant pour rouler",
        s3: "4. Balade avec Dipper et Soos — lieu : {city} (Kozova → Lviv → Carpates → Kharkiv)",
        s4: "5. Kharkiv — Cathédrale Sainte-Sophie (dessin turtle) • Recommencer possible"
      },
      es: {
        title: "Sueño en Gravity Falls 3D",
        setupH: "Elige tu dispositivo",
        setupSub: "¿En qué dispositivo juegas?",
        phoneH: "Elige el modelo de teléfono",
        phoneSub: "Adaptando controles táctiles",
        next: "Siguiente",
        deviceBtn: "Dispositivo",
        s0: "1. Cuaderno y girasol (turtle) — pulsa Siguiente o elige abajo",
        s1a: "2. Cabaña del Misterio: pulsa Bebida o ve a la marca verde",
        s1b: "2. Cabaña del Misterio: pulsa Picatostes o ve a la marca naranja",
        s1c: "2. ¡Amigos listos! Pulsa Luces con Stan o Siguiente",
        s2: "3. Luces festivas con el tío Stan — pulsa Siguiente para ir en bici",
        s3: "4. Ruta con Dipper y Soos — lugar: {city} (Kozova → Leópolis → Cárpatos → Járkov)",
        s4: "5. Járkov — Catedral de Santa Sofía (dibujo turtle) • Reiniciar disponible"
      },
      it: {
        title: "Sogno a Gravity Falls 3D",
        setupH: "Scegli il dispositivo",
        setupSub: "Su quale dispositivo giochi?",
        phoneH: "Scegli il modello di telefono",
        phoneSub: "Adattamento controlli touch",
        next: "Avanti",
        deviceBtn: "Dispositivo",
        s0: "1. Quaderno e girasole (turtle) — premi Avanti o scegli qui sotto",
        s1a: "2. Baitolo dei Misteri: premi Bibita o raggiungi il punto verde",
        s1b: "2. Baitolo dei Misteri: premi Crostini o raggiungi il punto arancione",
        s1c: "2. Amici pronti! Premi Luci con Stan o Avanti",
        s2: "3. Luci di festa con Zio Stan — premi Avanti per andare in bici",
        s3: "4. Giro con Dipper e Soos — luogo: {city} (Kozova → Leopoli → Carpazi → Kharkiv)",
        s4: "5. Kharkiv — Cattedrale di Santa Sofia (disegno turtle) • Riavvio disponibile"
      },
      pt: {
        title: "Sonho em Gravity Falls 3D",
        setupH: "Escolhe o dispositivo",
        setupSub: "Em que dispositivo estás a jogar?",
        phoneH: "Escolhe o modelo do telemóvel",
        phoneSub: "A adaptar controlos táteis",
        next: "Seguinte",
        deviceBtn: "Dispositivo",
        s0: "1. Caderno e girassol (turtle) — clica em Seguinte ou escolhe abaixo",
        s1a: "2. Cabana do Mistério: clica em Bebida ou vai até à marca verde",
        s1b: "2. Cabana do Mistério: clica em Tostas ou vai até à marca laranja",
        s1c: "2. Amigos prontos! Clica em Luzes com Stan ou Seguinte",
        s2: "3. Luzes festivas com o Tio Stan — clica em Seguinte para pedalar",
        s3: "4. Passeio com Dipper e Soos — local: {city} (Kozova → Lviv → Cárpatos → Kharkiv)",
        s4: "5. Kharkiv — Catedral de Santa Sofia (desenho turtle) • Reiniciar disponível"
      },
      ja: {
        title: "怪奇ゾーンの夢 3D",
        setupH: "デバイスを選択",
        setupSub: "どの端末で遊びますか？",
        phoneH: "スマホの機種を選択",
        phoneSub: "スマホ向け操作を表示します",
        next: "次へ",
        deviceBtn: "端末",
        s0: "1. ノートとヒマワリ (turtle) — 次へを押すか下から選択",
        s1a: "2. ミステリーハウス：ジュースを押すか緑の印へ進もう",
        s1b: "2. ミステリーハウス：ラスクを押すかオレンジの印へ進もう",
        s1c: "2. 完了！光のショーまたは次へを押そう",
        s2: "3. スタンおじさんと光のショー — 次へを押して自転車旅へ",
        s3: "4. 自転車旅：都市 {city}（コゾヴァ → リヴィウ → カルパティア → ハルキウ）",
        s4: "5. ハルキウ — 聖ソフィア大聖堂 (turtle描画) • リセット可能"
      },
      zh: {
        title: "怪诞小镇之梦 3D",
        setupH: "选择设备",
        setupSub: "你使用哪种设备游玩？",
        phoneH: "选择手机型号",
        phoneSub: "为你适配半透明触控操作",
        next: "下一步",
        deviceBtn: "设备",
        s0: "1. 笔记本与向日葵 (turtle) — 点击下一步或选择下方步骤",
        s1a: "2. 神秘小屋：点击汽水或前往绿色标记",
        s1b: "2. 神秘小屋：点击脆饼干或前往橙色标记",
        s1c: "2. 完成！点击灯光秀或下一步",
        s2: "3. 与斯坦叔公的灯光秀 — 点击下一步开始骑行",
        s3: "4. 骑行之旅 — 城市：{city}（科佐瓦 → 利沃夫 → 喀尔巴阡 → 哈尔科夫）",
        s4: "5. 哈尔科夫 — 圣索菲亚大教堂 (turtle绘制) • 可重新开始"
      },
      ko: {
        title: "중력폭포의 꿈 3D",
        setupH: "기기 선택",
        setupSub: "어떤 기기로 플레이하나요?",
        phoneH: "휴대폰 모델 선택",
        phoneSub: "반투명 터치 UI를 적용합니다",
        next: "다음",
        deviceBtn: "기기",
        s0: "1. 노트와 해바라기 (turtle) — 다음을 누르거나 아래 단계 선택",
        s1a: "2. 미스터리 섁: 음료를 누르거나 초록색 표식으로 이동하세요",
        s1b: "2. 미스터리 섁: 러스크를 누르거나 주황색 표식으로 이동하세요",
        s1c: "2. 완료! 빛 축제 또는 다음을 누르세요",
        s2: "3. 스탠 할아버지와 빛 축제 — 다음을 눌러 자전거 이동",
        s3: "4. 자전거 여행 — 도시: {city} (코조바 → 리비우 → 카르파티아 → 하르키우)",
        s4: "5. 하르키우 — 성 소피아 대성당 (turtle 그림) • 다시 시작 가능"
      },
      tr: {
        title: "Esrarengiz Kasaba Rüyası 3D",
        setupH: "Cihaz seç",
        setupSub: "Hangi cihazdan oynuyorsun?",
        phoneH: "Telefon modelini seç",
        phoneSub: "Telefon kontrol düzeni ayarlanıyor",
        next: "İleri",
        deviceBtn: "Cihaz",
        s0: "1. Defter ve Ayçiçeği (turtle) — İleri'ye bas veya aşağıdan seç",
        s1a: "2. Gizem Kulübesi: İçecek'e bas veya yeşil hedefe git",
        s1b: "2. Gizem Kulübesi: Kruton'a bas veya turuncu hedefe git",
        s1c: "2. Tamam! Işık Gösterisi veya İleri'ye bas",
        s2: "3. Stan Amca ile Işık Gösterisi — bisiklet turu için İleri'ye bas",
        s3: "4. Bisiklet Turu — şehir: {city} (Kozova → Lviv → Karpatlar → Harkiv)",
        s4: "5. Harkiv — Ayasofya Katedrali (turtle çizimi) • Yeniden başlatılabilir"
      }
    };

    const CITIES = ["Козова", "Львів", "Карпати", "Харків"];
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");

    const state = {
      lang: "uk",
      device: "pc",
      phoneModel: null,
      stage: 0,
      treats: 0,
      cityIdx: 0,
      hero: { x: 460, y: 345 },
      goal: { x: 640, y: 315 },
      sparks: []
    };

    function T() {
      return LANGS[state.lang] || LANGS.uk;
    }

    function openSetup() {
      document.getElementById("deviceStep").style.display = "flex";
      document.getElementById("phoneStep").style.display = "none";
      document.getElementById("setupHeading").textContent = T().setupH;
      document.getElementById("setupSub").textContent = T().setupSub;
      document.getElementById("setupModal").style.display = "flex";
    }

    function pickDevice(dev) {
      state.device = dev;
      state.phoneModel = null;
      document.getElementById("touchPad").classList.remove("visible");
      document.getElementById("setupModal").style.display = "none";
      updateUI();
      draw();
    }

    function pickPhoneStep() {
      document.getElementById("deviceStep").style.display = "none";
      document.getElementById("phoneStep").style.display = "flex";
      document.getElementById("setupHeading").textContent = T().phoneH;
      document.getElementById("setupSub").textContent = T().phoneSub;
    }

    function backToDeviceStep() {
      document.getElementById("phoneStep").style.display = "none";
      document.getElementById("deviceStep").style.display = "flex";
      document.getElementById("setupHeading").textContent = T().setupH;
      document.getElementById("setupSub").textContent = T().setupSub;
    }

    function pickPhoneModel(model) {
      state.device = "phone";
      state.phoneModel = model;
      document.getElementById("touchPad").classList.add("visible");
      document.getElementById("setupModal").style.display = "none";
      updateUI();
      draw();
    }

    function placeGoal() {
      state.goal.x = 150 + Math.random() * (canvas.width - 300);
      state.goal.y = 265 + Math.random() * 185;
    }

    function setStage(idx) {
      state.stage = idx;
      state.hero = { x: 460, y: 350 };
      if (idx === 1) {
        state.treats = 0;
        placeGoal();
      } else if (idx === 2) {
        spawnSparks();
      } else if (idx === 3) {
        state.cityIdx = 0;
        placeGoal();
      }
      updateUI();
      draw();
    }

    function spawnSparks() {
      state.sparks = Array.from({ length: 44 }, () => ({
        x: 80 + Math.random() * (canvas.width - 160),
        y: 65 + Math.random() * 230,
        r: 5 + Math.random() * 10,
        c: ["#facc15", "#38bdf8", "#ec4899", "#4ade80", "#fb923c"][Math.floor(Math.random() * 5)]
      }));
    }

    function nextStage() {
      if (state.stage < 4) {
        setStage(state.stage + 1);
      }
    }

    function triggerTreat(kind) {
      if (state.stage !== 1) setStage(1);
      if (kind === "drink") {
        state.treats = Math.max(state.treats, 1);
        placeGoal();
      } else if (kind === "rusks") {
        state.treats = 2;
      }
      updateUI();
      draw();
    }

    function goToLights() {
      setStage(2);
    }

    function goToTrip() {
      if (state.stage === 3) {
        state.cityIdx = (state.cityIdx + 1) % CITIES.length;
        placeGoal();
        updateUI();
        draw();
      } else {
        setStage(3);
      }
    }

    function goToSophia() {
      setStage(4);
    }

    function resetGame() {
      state.treats = 0;
      state.cityIdx = 0;
      setStage(0);
    }

    function moveHero(dx, dy) {
      if (![1, 2, 3].includes(state.stage)) return;
      const step = state.stage === 3 ? 24 : 18;
      state.hero.x = Math.max(50, Math.min(canvas.width - 50, state.hero.x + dx * step));
      state.hero.y = Math.max(235, Math.min(canvas.height - 45, state.hero.y + dy * step));

      if ([1, 3].includes(state.stage)) {
        const dist = Math.hypot(state.hero.x - state.goal.x, state.hero.y - state.goal.y);
        if (dist < 38) {
          if (state.stage === 1) {
            state.treats += 1;
            if (state.treats < 2) placeGoal();
          } else if (state.stage === 3) {
            state.cityIdx += 1;
            if (state.cityIdx < CITIES.length) {
              placeGoal();
            } else {
              state.stage = 4;
            }
          }
        }
      }
      updateUI();
      draw();
    }

    function updateUI() {
      const t = T();
      document.getElementById("nextBtn").textContent = t.next;
      document.getElementById("deviceBtn").textContent = state.phoneModel
        ? `${t.deviceBtn}: ${state.phoneModel}`
        : `${t.deviceBtn}: ${state.device.toUpperCase()}`;

      let line = "";
      if (state.stage === 0) line = t.s0;
      else if (state.stage === 1) {
        line = state.treats === 0 ? t.s1a : state.treats === 1 ? t.s1b : t.s1c;
      } else if (state.stage === 2) line = t.s2;
      else if (state.stage === 3) {
        const city = CITIES[Math.min(state.cityIdx, CITIES.length - 1)];
        line = t.s3.replace("{city}", city);
      } else if (state.stage === 4) line = t.s4;

      document.getElementById("uiTitle").textContent = `${t.title} • ${state.phoneModel || state.device.toUpperCase()}`;
      document.getElementById("hintBar").textContent = line;
    }

    function drawSkyAndGround(topSky, botSky, groundCol) {
      const grad = ctx.createLinearGradient(0, 0, 0, 260);
      grad.addColorStop(0, topSky);
      grad.addColorStop(1, botSky);
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, canvas.width, 260);

      ctx.fillStyle = groundCol;
      ctx.fillRect(0, 220, canvas.width, canvas.height - 220);
    }

    function draw3DCharacter(x, y, shirtColor, hatColor, isSoos = false) {
      ctx.fillStyle = "rgba(0, 0, 0, 0.35)";
      ctx.beginPath();
      ctx.ellipse(x, y + 36, 18, 7, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#1e293b";
      ctx.fillRect(x - 10, y + 12, 7, 22);
      ctx.fillRect(x + 3, y + 12, 7, 22);

      ctx.fillStyle = shirtColor;
      ctx.fillRect(x - 14, y - 16, 28, 30);

      ctx.fillStyle = "#f1c27d";
      ctx.fillRect(x - 20, y - 14, 6, 22);
      ctx.fillRect(x + 14, y - 14, 6, 22);

      ctx.fillStyle = "#f1c27d";
      ctx.beginPath();
      ctx.arc(x, y - 28, 13, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = hatColor;
      ctx.beginPath();
      ctx.arc(x, y - 32, 13.5, Math.PI, 0);
      ctx.fill();
      ctx.fillRect(x - 15, y - 33, isSoos ? 30 : 22, 4);

      ctx.fillStyle = "#0f172a";
      ctx.beginPath();
      ctx.arc(x - 4, y - 28, 1.8, 0, Math.PI * 2);
      ctx.arc(x + 4, y - 28, 1.8, 0, Math.PI * 2);
      ctx.fill();
      ctx.strokeStyle = "#0f172a";
      ctx.lineWidth = 1.6;
      ctx.beginPath();
      ctx.arc(x, y - 24, 4.5, 0.15 * Math.PI, 0.85 * Math.PI);
      ctx.stroke();
    }

    function drawShackAndGarage() {
      ctx.fillStyle = "#7c3f1d";
      ctx.fillRect(140, 115, 230, 130);
      ctx.fillStyle = "#334155";
      ctx.beginPath();
      ctx.moveTo(122, 115);
      ctx.lineTo(255, 45);
      ctx.lineTo(388, 115);
      ctx.closePath();
      ctx.fill();

      ctx.fillStyle = "#fef08a";
      ctx.fillRect(175, 148, 44, 42);
      ctx.fillRect(292, 148, 44, 42);

      ctx.fillStyle = "#1e293b";
      ctx.fillRect(370, 135, 165, 110);
      ctx.fillStyle = "#0f172a";
      ctx.fillRect(382, 148, 141, 97);

      for (const bx of [415, 455, 495]) {
        ctx.strokeStyle = "#38bdf8";
        ctx.lineWidth = 2.5;
        ctx.beginPath();
        ctx.arc(bx - 10, 224, 9, 0, Math.PI * 2);
        ctx.arc(bx + 10, 224, 9, 0, Math.PI * 2);
        ctx.moveTo(bx - 10, 224);
        ctx.lineTo(bx, 210);
        ctx.lineTo(bx + 10, 224);
        ctx.stroke();
      }
    }

    function drawSunflowerStage() {
      drawSkyAndGround("#1e293b", "#475569", "#365314");
      ctx.fillStyle = "#f8fafc";
      ctx.fillRect(280, 65, 360, 390);
      ctx.strokeStyle = "#94a3b8";
      ctx.lineWidth = 3;
      ctx.strokeRect(280, 65, 360, 390);

      ctx.strokeStyle = "#16a34a";
      ctx.lineWidth = 8;
      ctx.beginPath();
      ctx.moveTo(460, 415);
      ctx.lineTo(460, 235);
      ctx.stroke();

      for (let i = 0; i < 16; i++) {
        const ang = (i * Math.PI * 2) / 16;
        ctx.fillStyle = "#facc15";
        ctx.beginPath();
        ctx.ellipse(460 + Math.cos(ang) * 44, 212 + Math.sin(ang) * 44, 21, 10, ang, 0, Math.PI * 2);
        ctx.fill();
      }

      ctx.fillStyle = "#78350f";
      ctx.beginPath();
      ctx.arc(460, 212, 27, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawShackStage() {
      drawSkyAndGround("#1e293b", "#ea8c55", "#6b7c43");
      drawShackAndGarage();

      for (const sx of [65, 105]) {
        ctx.strokeStyle = "#15803d";
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.moveTo(sx, 265);
        ctx.lineTo(sx, 215);
        ctx.stroke();
        ctx.fillStyle = "#facc15";
        ctx.beginPath();
        ctx.arc(sx, 208, 12, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = "#713f12";
        ctx.beginPath();
        ctx.arc(sx, 208, 5, 0, Math.PI * 2);
        ctx.fill();
      }

      draw3DCharacter(290, 285, "#2563eb", "#e2e8f0", false);
      draw3DCharacter(360, 282, "#16a34a", "#1e293b", true);

      if (state.treats < 2) {
        ctx.fillStyle = state.treats === 0 ? "#22c55e" : "#fb923c";
        ctx.beginPath();
        ctx.arc(state.goal.x, state.goal.y, 17, 0, Math.PI * 2);
        ctx.fill();
      }

      draw3DCharacter(state.hero.x, state.hero.y, "#06b6d4", "#78350f", false);
    }

    function drawLightsStage() {
      drawSkyAndGround("#0f172a", "#312e81", "#1e293b");
      for (const s of state.sparks) {
        ctx.fillStyle = s.c;
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fill();
      }
      draw3DCharacter(370, 335, "#f59e0b", "#f8fafc", true);
      draw3DCharacter(state.hero.x, state.hero.y, "#06b6d4", "#78350f", false);
    }

    function drawTripStage() {
      drawSkyAndGround("#1e3a5f", "#60a5fa", "#3f6212");
      ctx.fillStyle = "#334155";
      ctx.fillRect(0, 285, canvas.width, 130);
      ctx.strokeStyle = "#fde047";
      ctx.lineWidth = 3;
      ctx.setLineDash([20, 14]);
      ctx.beginPath();
      ctx.moveTo(0, 350);
      ctx.lineTo(canvas.width, 350);
      ctx.stroke();
      ctx.setLineDash([]);

      for (let i = 0; i < 4; i++) {
        const hx = 90 + i * 210;
        ctx.fillStyle = i % 2 === 0 ? "#b45309" : "#0369a1";
        ctx.fillRect(hx, 185, 110, 85);
        ctx.fillStyle = "#1e293b";
        ctx.beginPath();
        ctx.moveTo(hx - 10, 185);
        ctx.lineTo(hx + 55, 140);
        ctx.lineTo(hx + 120, 185);
        ctx.closePath();
        ctx.fill();
      }

      ctx.fillStyle = "#38bdf8";
      ctx.beginPath();
      ctx.arc(state.goal.x, state.goal.y, 17, 0, Math.PI * 2);
      ctx.fill();

      draw3DCharacter(240, 325, "#2563eb", "#e2e8f0", false);
      draw3DCharacter(315, 325, "#16a34a", "#1e293b", true);
      draw3DCharacter(state.hero.x, state.hero.y, "#facc15", "#78350f", false);
    }

    function drawSophiaStage() {
      drawSkyAndGround("#0f172a", "#1e293b", "#1e293b");
      ctx.fillStyle = "#f8fafc";
      ctx.fillRect(270, 225, 380, 215);
      ctx.strokeStyle = "#cbd5e1";
      ctx.lineWidth = 3;
      ctx.strokeRect(270, 225, 380, 215);

      const domes = [
        { x: 460, y: 225, r: 58 },
        { x: 330, y: 225, r: 34 },
        { x: 590, y: 225, r: 34 }
      ];
      for (const d of domes) {
        ctx.fillStyle = "#facc15";
        ctx.beginPath();
        ctx.arc(d.x, d.y, d.r, Math.PI, 0);
        ctx.fill();

        ctx.strokeStyle = "#fde047";
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(d.x, d.y - d.r);
        ctx.lineTo(d.x, d.y - d.r - 22);
        ctx.moveTo(d.x - 8, d.y - d.r - 13);
        ctx.lineTo(d.x + 8, d.y - d.r - 13);
        ctx.stroke();
      }
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      if (state.stage === 0) drawSunflowerStage();
      else if (state.stage === 1) drawShackStage();
      else if (state.stage === 2) drawLightsStage();
      else if (state.stage === 3) drawTripStage();
      else drawSophiaStage();
    }

    canvas.addEventListener("click", (e) => {
      const rect = canvas.getBoundingClientRect();
      const cx = ((e.clientX - rect.left) / rect.width) * canvas.width;
      const cy = ((e.clientY - rect.top) / rect.height) * canvas.height;

      if (state.stage === 2) {
        state.sparks.push({
          x: cx,
          y: cy,
          r: 7 + Math.random() * 8,
          c: ["#facc15", "#38bdf8", "#ec4899", "#4ade80", "#fb923c"][Math.floor(Math.random() * 5)]
        });
        draw();
        return;
      }

      if ([1, 3].includes(state.stage)) {
        const dx = cx > state.hero.x ? 1 : cx < state.hero.x ? -1 : 0;
        const dy = cy > state.hero.y ? 1 : cy < state.hero.y ? -1 : 0;
        moveHero(dx, dy);
      }
    });

    document.getElementById("langSelect").addEventListener("change", (e) => {
      state.lang = e.target.value;
      updateUI();
    });

    window.addEventListener("keydown", (e) => {
      const k = e.key.toLowerCase();
      if (k === "w" || e.key === "ArrowUp") moveHero(0, -1);
      else if (k === "s" || e.key === "ArrowDown") moveHero(0, 1);
      else if (k === "a" || e.key === "ArrowLeft") moveHero(-1, 0);
      else if (k === "d" || e.key === "ArrowRight") moveHero(1, 0);
    });

    updateUI();
    draw();
  </script>
</body>
</html>
