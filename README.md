<!DOCTYPE html>
<html lang="tk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tiz Kömek — Санлы Тиз Көмек Улгамы</title>
  <!-- Leaflet CSS для карты Ашхабада и Туркменистана -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <!-- Верхняя панель навигации -->
  <header class="topbar">
    <div class="brand">
      <span class="cross-icon">+</span>
      <div>
        <h1 data-i18n="appTitle">Tiz Kömek Digital</h1>
        <small data-i18n="uniSubtitle">Myrat Garryýew adyndaky TDLU — Hakaton 2026</small>
      </div>
    </div>

    <div class="controls">
      <button id="btnA11y" class="btn-outline" title="Укрупненный интерфейс / Uly şrift">👁️ A+</button>
      <button id="btnOfflineSim" class="btn-outline" data-i18n="netOnline">🟢 Onlaýn</button>
      <div class="lang-switch">
        <button class="lang-btn active" data-lang="tk">TM</button>
        <button class="lang-btn" data-lang="ru">RU</button>
      </div>
      <button id="btnLogout" class="btn-danger hidden" data-i18n="logout">Çykmak</button>
    </div>
  </header>

  <!-- ЭКРАН 1: РЕГИСТРАЦИЯ И АВТОРИЗАЦИЯ ПО НОМЕРУ +993 -->
  <main id="authScreen" class="auth-container">
    <div class="auth-card">
      <div class="badge" data-i18n="authBadge">Howpsuz autentifikasiýa</div>
      <h2 data-i18n="authTitle">Ulgama girmek / Hasaba alyş</h2>
      <p class="subtitle" data-i18n="authDesc">
        Tiz kömek hyzmatyny çagyrmak ýa-da dispetçer paneline girmek üçin Türkmenistanyň telefon belgiňizi giriziň.
      </p>

      <form id="authForm">
        <label data-i18n="fullNameLabel">Adyňyz we Familiýaňyz</label>
        <input type="text" id="userName" required placeholder="Meselem: Amanow Serdar" />

        <label data-i18n="phoneLabel">Telefon belgiňiz (+993)</label>
        <div class="phone-input-group">
          <span class="prefix">🇹🇲 +993</span>
          <input 
            type="tel" 
            id="userPhone" 
            maxlength="11" 
            placeholder="65 12-34-56" 
            required 
          />
        </div>
        <small id="phoneError" class="error-text hidden" data-i18n="phoneInvalid">
          Nädogry belgi! Format: +993 61-65 XX-XX-XX ýa-da 71 XX-XX-XX
        </small>

        <label data-i18n="roleLabel">Ulgamdaky roluňyz</label>
        <select id="userRole">
          <option value="patient" data-i18n="rolePatient">Raýat / Näsag (Tiz kömek çagyrmak)</option>
          <option value="dispatcher" data-i18n="roleDispatcher">Dispetçer / Lukman (Dolandyryş paneli)</option>
        </select>

        <!-- Обязательное согласие на защиту персональных данных (п. 6.5 и 11.4) -->
        <label class="checkbox-row">
          <input type="checkbox" id="privacyConsent" required />
          <span data-i18n="privacyText">
            Şahsy we lukmançylyk maglumatlarymyň goragly saklanmagyna hem-de geolokasiýamyň tiz kömek gullugyna iberilmegine razylyk berýärin.
          </span>
        </label>

        <button type="submit" class="btn-primary full-width" data-i18n="sendSmsBtn">
          SMS kod almak we girmek →
        </button>
      </form>

      <!-- Шаг подтверждения SMS-кода (демо) -->
      <form id="smsForm" class="hidden">
        <p class="info-box" data-i18n="smsSentMsg">
          Belgiňize tassyklaýjy kod iberildi (Synag kody: <b>1234</b>)
        </p>
        <input type="text" id="smsCode" maxlength="4" placeholder="1234" required />
        <button type="submit" class="btn-primary full-width" data-i18n="verifyBtn">Tassyklamak</button>
      </form>

      <div class="disclaimer-box" data-i18n="disclaimer">
        ⚠️ Üns beriň: Bu programma üpjünçiligi diňe görkezme we synag prototipidir. Hakyky kliniki lukmançylyk hyzmatynyň ornuny tutmaýar.
      </div>
    </div>
  </main>

  <!-- ЭКРАН 2: ОСНОВНОЕ РАБОЧЕЕ ПРОСТРАНСТВО (КАРТА + ФОРМА / ДИСПЕТЧЕРСКАЯ) -->
  <section id="appScreen" class="workspace hidden">
    
    <!-- Левая / верхняя панель управления -->
    <aside class="sidebar">
      <div class="user-banner">
        <div>
          <strong id="displayUserName">Ulanyjy</strong>
          <div id="displayUserPhone" class="muted">+993 65 00-00-00</div>
        </div>
        <span id="displayUserRole" class="role-pill">Raýat</span>
      </div>

      <!-- ИНТЕРФЕЙС ПАЦИЕНТА -->
      <div id="patientPanel">
        <button id="btnSosOneClick" class="btn-sos" data-i18n="sosBtn">
          🚨 GYSSAGLY ÇAGYRYŞ (1 BASYŞ)
        </button>

        <h3 data-i18n="triageTitle">Ilkinji standart maglumatlar</h3>
        <form id="callForm">
          <label data-i18n="cityLabel">Şäher / Welaýat</label>
          <select id="regionSelect">
            <option value="ashgabat">Aşgabat şäheri</option>
            <option value="arkadag">Arkadag şäheri</option>
            <option value="ahal">Ahal welaýaty</option>
            <option value="balkan">Balkan welaýaty</option>
            <option value="dashoguz">Daşoguz welaýaty</option>
            <option value="lebap">Lebap welaýaty</option>
            <option value="mary">Mary welaýaty</option>
          </select>

          <label data-i18n="symptomLabel">Esasy sebäp / Simptomlar</label>
          <select id="symptomSelect">
            <option value="cardio" data-i18n="symCardio">Ýürek agyrysy / Basys (Kardiologiýa)</option>
            <option value="trauma" data-i18n="symTrauma">Şikeslenme / Ýol hadysasy (Trawmatologiýa)</option>
            <option value="respiratory" data-i18n="symResp">Dem gysma / Ýokary gyzgyny</option>
            <option value="pediatric" data-i18n="symPed">Çaga keseli (Pediatriýa)</option>
            <option value="general" data-i18n="symGen">Beýleki gaýragoýulmasyz ýagdaý</option>
          </select>

          <label data-i18n="urgencyLabel">Gaýragoýulmasyzlyk derejesi</label>
          <div class="urgency-group">
            <label><input type="radio" name="urgency" value="critical" checked /> <span class="tag-red" data-i18n="urgCrit">Örän gyssagly</span></label>
            <label><input type="radio" name="urgency" value="medium" /> <span class="tag-yellow" data-i18n="urgMed">Ortaça</span></label>
          </div>

          <label data-i18n="notesLabel">Goşmaça bellik (salgy, girelge, ýagdaý)</label>
          <textarea id="callNotes" rows="2" placeholder="Köçe, jaý, etaž..."></textarea>

          <div class="geo-actions">
            <button type="button" id="btnLocateMe" class="btn-outline" data-i18n="locateBtn">
              📍 Geolokasiýamy kesgitle
            </button>
          </div>

          <button type="submit" class="btn-primary full-width" data-i18n="submitCallBtn">
            Tiz kömek çagyrmak
          </button>
        </form>

        <!-- Статус активного вызова для пациента -->
        <div id="activeCallCard" class="status-card hidden">
          <h4 data-i18n="callActiveTitle">✅ Çagyryş kabul edildi!</h4>
          <p id="assignedBrigadeInfo"></p>
          <p id="etaInfo"></p>
        </div>
      </div>

      <!-- ИНТЕРФЕЙС ДИСПЕТЧЕРА / СТАТИСТИКА -->
      <div id="dispatcherPanel" class="hidden">
        <div class="stats-grid">
          <div class="stat-box">
            <span class="stat-num" id="statActiveCalls">0</span>
            <small data-i18n="statCalls">Işjeň çagyryş</small>
          </div>
          <div class="stat-box">
            <span class="stat-num" id="statFreeBrigades">4</span>
            <small data-i18n="statBrigades">Boş brigada</small>
          </div>
        </div>

        <h3 data-i18n="queueTitle">Çagyryşlaryň sanawy</h3>
        <div id="callsList" class="calls-list"></div>
      </div>
    </aside>

    <!-- Правая / нижняя часть: Интерактивная карта Ашхабада и Туркменистана -->
    <div class="map-wrapper">
      <div id="map"></div>
      <div class="map-legend">
        <span>🚑 <b data-i18n="legBrigade">Tiz kömek brigadasy</b></span>
        <span>🏥 <b data-i18n="legHospital">Hassahana / Merkez</b></span>
        <span>📍 <b data-i18n="legPatient">Näsagyň ýeri</b></span>
      </div>
    </div>

  </section>

  <!-- Leaflet JS -->
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script src="app.js"></script>
</body>
</html>
:root {
  --primary: #007a5e;       /* Медицинский изумрудный цвет */
  --primary-dark: #005944;
  --danger: #d92d20;
  --warning: #f59e0b;
  --bg: #f4f7f6;
  --card: #ffffff;
  --text: #101828;
  --muted: #667085;
  --border: #d0d5dd;
  --font-scale: 1;
}

/* Режим доступности для слабовидящих (п. 3.1 Положения) */
body.a11y-large {
  --font-scale: 1.2;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

body {
  background: var(--bg);
  color: var(--text);
  font-size: calc(15px * var(--font-scale));
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.hidden { display: none !important; }

/* Шапка */
.topbar {
  background: var(--card);
  border-bottom: 1px solid var(--border);
  padding: 10px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  z-index: 1000;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.cross-icon {
  background: var(--danger);
  color: white;
  font-weight: 900;
  font-size: 24px;
  width: 38px;
  height: 38px;
  border-radius: 10px;
  display: grid;
  place-items: center;
}

.brand h1 { font-size: 1.15rem; color: var(--primary-dark); }
.brand small { color: var(--muted); font-size: 0.78rem; }

.controls {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.lang-switch {
  display: inline-flex;
  border: 1px solid var(--border);
  border-radius: 8px;
  overflow: hidden;
}

.lang-btn {
  border: none;
  background: var(--card);
  padding: 6px 10px;
  cursor: pointer;
  font-weight: 600;
}

.lang-btn.active {
  background: var(--primary);
  color: white;
}

/* Кнопки и поля */
button {
  cursor: pointer;
  border-radius: 8px;
  font-weight: 600;
  transition: 0.2s;
}

.btn-primary {
  background: var(--primary);
  color: white;
  border: none;
  padding: 12px 16px;
  font-size: 1rem;
}
.btn-primary:hover { background: var(--primary-dark); }

.btn-outline {
  background: white;
  border: 1px solid var(--border);
  padding: 6px 10px;
  color: var(--text);
}

.btn-danger {
  background: var(--danger);
  color: white;
  border: none;
  padding: 6px 12px;
}

.btn-sos {
  width: 100%;
  background: var(--danger);
  color: white;
  border: none;
  padding: 16px;
  font-size: 1.1rem;
  border-radius: 12px;
  margin-bottom: 16px;
  box-shadow: 0 4px 12px rgba(217, 45, 32, 0.35);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.015); }
  100% { transform: scale(1); }
}

.full-width { width: 100%; margin-top: 10px; }

/* Экран авторизации */
.auth-container {
  flex: 1;
  display: grid;
  place-items: center;
  padding: 20px;
}

.auth-card {
  background: var(--card);
  max-width: 440px;
  width: 100%;
  padding: 28px;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.06);
}

.badge {
  display: inline-block;
  background: #e6f4f1;
  color: var(--primary-dark);
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  margin-bottom: 10px;
}

.auth-card h2 { margin-bottom: 8px; }
.subtitle { color: var(--muted); font-size: 0.9rem; margin-bottom: 18px; }

form label {
  display: block;
  font-weight: 600;
  margin: 12px 0 6px;
  font-size: 0.9rem;
}

input[type="text"], input[type="tel"], select, textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid var(--border);
  border-radius: 8px;
  font-size: 1rem;
}

.phone-input-group {
  display: flex;
  align-items: center;
  border: 1px solid var(--border);
  border-radius: 8px;
  overflow: hidden;
  background: #f9fafb;
}

.phone-input-group .prefix {
  padding: 10px 12px;
  font-weight: 700;
  border-right: 1px solid var(--border);
  white-space: nowrap;
}

.phone-input-group input {
  border: none;
  background: white;
}

.checkbox-row {
  display: flex;
  gap: 10px;
  align-items: flex-start;
  font-weight: 400;
  font-size: 0.82rem;
  color: var(--muted);
  margin-top: 14px;
}

.checkbox-row input { margin-top: 3px; }
.error-text { color: var(--danger); font-size: 0.82rem; display: block; margin-top: 4px; }

.disclaimer-box {
  margin-top: 18px;
  padding: 10px;
  background: #fffbeb;
  border: 1px solid #fde68a;
  border-radius: 8px;
  font-size: 0.78rem;
  color: #92400e;
}

/* Основной экран (ПК: 2 колонки, Телефон: 1 колонка) */
.workspace {
  flex: 1;
  display: grid;
  grid-template-columns: 400px 1fr;
  height: calc(100vh - 62px);
}

.sidebar {
  background: var(--card);
  border-right: 1px solid var(--border);
  padding: 16px;
  overflow-y: auto;
}

.user-banner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #f8fafc;
  padding: 10px 12px;
  border-radius: 10px;
  margin-bottom: 14px;
  border: 1px solid var(--border);
}

.role-pill {
  background: var(--primary);
  color: white;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 0.78rem;
}

.urgency-group {
  display: flex;
  gap: 14px;
}

.tag-red { color: var(--danger); font-weight: 700; }
.tag-yellow { color: #b45309; font-weight: 700; }

.geo-actions { margin-top: 10px; }

.status-card {
  margin-top: 16px;
  padding: 14px;
  background: #ecfdf5;
  border: 1px solid #a7f3d0;
  border-radius: 10px;
}

/* Панель диспетчера */
.stats-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 16px;
}

.stat-box {
  background: #f8fafc;
  border: 1px solid var(--border);
  padding: 12px;
  border-radius: 10px;
  text-align: center;
}

.stat-num {
  display: block;
  font-size: 1.6rem;
  font-weight: 800;
  color: var(--primary);
}

.call-item {
  border: 1px solid var(--border);
  border-left: 5px solid var(--danger);
  border-radius: 10px;
  padding: 12px;
  margin-bottom: 10px;
  background: #fff;
}

/* Карта */
.map-wrapper {
  position: relative;
  width: 100%;
  height: 100%;
  min-height: 400px;
}

#map {
  width: 100%;
  height: 100%;
}

.map-legend {
  position: absolute;
  bottom: 20px;
  left: 20px;
  background: rgba(255, 255, 255, 0.95);
  padding: 8px 14px;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  z-index: 900;
  display: flex;
  gap: 14px;
  font-size: 0.82rem;
  flex-wrap: wrap;
}

/* Адаптация под смартфоны */
@media (max-width: 860px) {
  .workspace {
    grid-template-columns: 1fr;
    height: auto;
  }
  .map-wrapper {
    height: 420px;
    order: -1; /* На телефоне карта сверху для быстрого выбора точки */
  }
}
// === 1. СЛОВАРЬ ПЕРЕВОДОВ (ТУРКМЕНСКИЙ / РУССКИЙ) ===
const i18n = {
  tk: {
    appTitle: "Tiz Kömek Digital",
    uniSubtitle: "Myrat Garryýew adyndaky TDLU — Hakaton 2026",
    netOnline: "🟢 Onlaýn",
    netOffline: "🟠 Oflaýn (Nobatda)",
    logout: "Çykmak",
    authBadge: "Howpsuz autentifikasiýa",
    authTitle: "Ulgama girmek / Hasaba alyş",
    authDesc: "Tiz kömek hyzmatyny çagyrmak ýa-da dispetçer paneline girmek üçin Türkmenistanyň telefon belgiňizi giriziň.",
    fullNameLabel: "Adyňyz we Familiýaňyz",
    phoneLabel: "Telefon belgiňiz (+993)",
    phoneInvalid: "Nädogry belgi! Format: +993 61-65 XX-XX-XX ýa-da 71 XX-XX-XX",
    roleLabel: "Ulgamdaky roluňyz",
    rolePatient: "Raýat / Näsag (Tiz kömek çagyrmak)",
    roleDispatcher: "Dispetçer / Lukman (Dolandyryş paneli)",
    privacyText: "Şahsy we lukmançylyk maglumatlarymyň goragly saklanmagyna hem-de geolokasiýamyň tiz kömek gullugyna iberilmegine razylyk berýärin.",
    sendSmsBtn: "SMS kod almak we girmek →",
    smsSentMsg: "Belgiňize tassyklaýjy kod iberildi (Synag kody: 1234)",
    verifyBtn: "Tassyklamak",
    disclaimer: "⚠️ Üns beriň: Bu programma üpjünçiligi diňe görkezme we synag prototipidir. Hakyky kliniki lukmançylyk hyzmatynyň ornuny tutmaýar.",
    sosBtn: "🚨 GYSSAGLY ÇAGYRYŞ (1 BASYŞ)",
    triageTitle: "Ilkinji standart maglumatlar",
    cityLabel: "Şäher / Welaýat",
    symptomLabel: "Esasy sebäp / Simptomlar",
    symCardio: "Ýürek agyrysy / Basyş (Kardiologiýa)",
    symTrauma: "Şikeslenme / Ýol hadysasy (Trawmatologiýa)",
    symResp: "Dem gysma / Ýokary gyzgyny",
    symPed: "Çaga keseli (Pediatriýa)",
    symGen: "Beýleki gaýragoýulmasyz ýagdaý",
    urgencyLabel: "Gaýragoýulmasyzlyk derejesi",
    urgCrit: "Örän gyssagly",
    urgMed: "Ortaça",
    notesLabel: "Goşmaça bellik (salgy, girelge, ýagdaý)",
    locateBtn: "📍 Geolokasiýamy kesgitle",
    submitCallBtn: "Tiz kömek çagyrmak",
    callActiveTitle: "✅ Çagyryş kabul edildi!",
    statCalls: "Işjeň çagyryş",
    statBrigades: "Boş brigada",
    queueTitle: "Çagyryşlaryň sanawy",
    legBrigade: "Tiz kömek brigadasy",
    legHospital: "Hassahana / Merkez",
    legPatient: "Näsagyň ýeri"
  },
  ru: {
    appTitle: "Tiz Kömek Digital",
    uniSubtitle: "ГМУТ им. Мырата Гаррыева — Хакатон 2026",
    netOnline: "🟢 Онлайн",
    netOffline: "🟠 Офлайн (В очередь)",
    logout: "Выйти",
    authBadge: "Безопасная аутентификация",
    authTitle: "Вход / Регистрация",
    authDesc: "Введите номер телефона Туркменистана для вызова скорой помощи или входа в панель диспетчера.",
    fullNameLabel: "Имя и Фамилия",
    phoneLabel: "Ваш номер телефона (+993)",
    phoneInvalid: "Неверный формат! Допустимы коды +993 61-65 и 71",
    roleLabel: "Ваша роль в системе",
    rolePatient: "Гражданин / Пациент (Вызов скорой)",
    roleDispatcher: "Диспетчер / Врач (Панель управления)",
    privacyText: "Я даю согласие на защиту персональных медицинских данных и передачу моей геолокации службе скорой помощи.",
    sendSmsBtn: "Получить SMS-код и войти →",
    smsSentMsg: "На ваш номер отправлен код подтверждения (Демо-код: 1234)",
    verifyBtn: "Подтвердить",
    disclaimer: "⚠️ Внимание: Данное ПО является демонстрационным прототипом и не заменяет реальную клиническую медицинскую помощь.",
    sosBtn: "🚨 ЭКСТРЕННЫЙ ВЫЗОВ (В 1 КЛИК)",
    triageTitle: "Первичные стандартные данные",
    cityLabel: "Город / Велаят",
    symptomLabel: "Основная причина / Симптомы",
    symCardio: "Боль в сердце / Давление (Кардиология)",
    symTrauma: "Травма / ДТП (Травматология)",
    symResp: "Одышка / Высокая температура",
    symPed: "Детское заболевание (Педиатрия)",
    symGen: "Другое неотложное состояние",
    urgencyLabel: "Степень срочности",
    urgCrit: "Критическая",
    urgMed: "Средняя",
    notesLabel: "Примечание (улица, дом, подъезд)",
    locateBtn: "📍 Определить мою геолокацию",
    submitCallBtn: "Вызвать скорую помощь",
    callActiveTitle: "✅ Вызов принят!",
    statCalls: "Активных вызовов",
    statBrigades: "Свободных бригад",
    queueTitle: "Очередь вызовов",
    legBrigade: "Бригада скорой помощи",
    legHospital: "Больница / Медцентр",
    legPatient: "Местоположение пациента"
  }
};

let currentLang = "tk";
let isOffline = false;
let currentUser = null;
let map, patientMarker, routeLine;
let patientCoords = [37.9350, 58.3833]; // Центр Ашхабада по умолчанию

// Координаты центров велаятов и городов Туркменистана
const regionCenters = {
  ashgabat: [37.9350, 58.3833],
  arkadag: [38.0550, 58.0810],
  ahal: [37.9920, 58.5320],
  balkan: [39.5110, 54.3670],
  dashoguz: [41.8360, 59.9660],
  lebap: [39.0730, 63.5780],
  mary: [37.5930, 61.8300]
};

// Реальные медцентры и подстанции в Ашхабаде
const hospitals = [
  { name: "Tiz kömek merkezi (Ашхабад)", coords: [37.9215, 58.3712] },
  { name: "Halkara kardiologiýa merkezi", coords: [37.8935, 58.3620] },
  { name: "Halkara trawmatologiýa merkezi", coords: [37.8960, 58.3550] },
  { name: "Ene mähri merkezi", coords: [37.9480, 58.3420] }
];

// Бригады скорой помощи на карте Ашхабада
const brigades = [
  { id: "BR-01 (Kardiologiýa)", coords: [37.9410, 58.3950], busy: false },
  { id: "BR-02 (Reanimasiýa)", coords: [37.9180, 58.3610], busy: false },
  { id: "BR-03 (Umumy)", coords: [37.9520, 58.3720], busy: false },
  { id: "BR-04 (Pediatriýa)", coords: [37.9290, 58.4120], busy: false }
];

let activeCalls = JSON.parse(localStorage.getItem("tk_ems_calls") || "[]");

// === 2. ПЕРЕКЛЮЧЕНИЕ ЯЗЫКА И ДОСТУПНОСТИ ===
function applyTranslations() {
  document.querySelectorAll("[data-i18n]").forEach(el => {
    const key = el.getAttribute("data-i18n");
    if (i18n[currentLang][key]) {
      el.innerHTML = i18n[currentLang][key];
    }
  });
}

document.querySelectorAll(".lang-btn").forEach(btn => {
  btn.addEventListener("click", () => {
    document.querySelectorAll(".lang-btn").forEach(b => b.classList.remove("active"));
    btn.classList.add("active");
    currentLang = btn.dataset.lang;
    applyTranslations();
  });
});

document.getElementById("btnA11y").addEventListener("click", () => {
  document.body.classList.toggle("a11y-large");
});

document.getElementById("btnOfflineSim").addEventListener("click", (e) => {
  isOffline = !isOffline;
  e.target.setAttribute("data-i18n", isOffline ? "netOffline" : "netOnline");
  applyTranslations();
});

// === 3. АВТОРИЗАЦИЯ ПО НОМЕРУ +993 ===
const phoneInput = document.getElementById("userPhone");
phoneInput.addEventListener("input", (e) => {
  let digits = e.target.value.replace(/\D/g, "").slice(0, 8);
  let formatted = digits;
  if (digits.length > 2) formatted = digits.slice(0, 2) + " " + digits.slice(2);
  if (digits.length > 4) formatted = formatted.slice(0, 5) + "-" + digits.slice(4);
  if (digits.length > 6) formatted = formatted.slice(0, 8) + "-" + digits.slice(6);
  e.target.value = formatted;
});

document.getElementById("authForm").addEventListener("submit", (e) => {
  e.preventDefault();
  const rawDigits = phoneInput.value.replace(/\D/g, "");
  // Валидация операторов Туркменистана: 61, 62, 63, 64, 65 (TMCELL) и 71 (AŞTU)
  const validPrefix = /^(61|62|63|64|65|71)\d{6}$/.test(rawDigits);
  const errEl = document.getElementById("phoneError");

  if (!validPrefix) {
    errEl.classList.remove("hidden");
    return;
  }
  errEl.classList.add("hidden");

  currentUser = {
    name: document.getElementById("userName").value.trim(),
    phone: "+993 " + phoneInput.value,
    role: document.getElementById("userRole").value
  };

  document.getElementById("authForm").classList.add("hidden");
  document.getElementById("smsForm").classList.remove("hidden");
});

document.getElementById("smsForm").addEventListener("submit", (e) => {
  e.preventDefault();
  enterWorkspace();
});

document.getElementById("btnLogout").addEventListener("click", () => {
  location.reload();
});

function enterWorkspace() {
  document.getElementById("authScreen").classList.add("hidden");
  document.getElementById("appScreen").classList.remove("hidden");
  document.getElementById("btnLogout").classList.remove("hidden");

  document.getElementById("displayUserName").textContent = currentUser.name;
  document.getElementById("displayUserPhone").textContent = currentUser.phone;
  document.getElementById("displayUserRole").textContent =
    currentUser.role === "dispatcher" ? "Dispetçer" : "Raýat";

  if (currentUser.role === "dispatcher") {
    document.getElementById("patientPanel").classList.add("hidden");
    document.getElementById("dispatcherPanel").classList.remove("hidden");
  }

  initMap();
  renderDispatcherCalls();
}

// === 4. КАРТА ТУРКМЕНИСТАНА / АШХАБАДА И МАРШРУТИЗАЦИЯ ===
function initMap() {
  map = L.map("map").setView(patientCoords, 13);

  L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
    attribution: "© OpenStreetMap | Tiz Kömek TM"
  }).addTo(map);

  // Маркер пациента (можно перетаскивать или кликать по карте)
  patientMarker = L.marker(patientCoords, { draggable: true })
    .addTo(map)
    .bindPopup("📍 Siz şu ýerde / Ваше местоположение")
    .openPopup();

  patientMarker.on("dragend", () => {
    const pos = patientMarker.getLatLng();
    patientCoords = [pos.lat, pos.lng];
  });

  map.on("click", (e) => {
    patientCoords = [e.latlng.lat, e.latlng.lng];
    patientMarker.setLatLng(patientCoords);
  });

  // Добавляем больницы
  hospitals.forEach(h => {
    L.circleMarker(h.coords, { radius: 8, color: "#007a5e", fillOpacity: 0.9 })
      .addTo(map)
      .bindPopup(`🏥 <b>${h.name}</b>`);
  });

  // Добавляем бригады скорой
  brigades.forEach(b => {
    const icon = L.divIcon({ html: "🚑", className: "amb-icon", iconSize: [28, 28] });
    b.marker = L.marker(b.coords, { icon })
      .addTo(map)
      .bindPopup(`<b>${b.id}</b>`);
  });
}

// Выбор региона Туркменистана
document.getElementById("regionSelect").addEventListener("change", (e) => {
  const coords = regionCenters[e.target.value];
  if (coords && map) {
    patientCoords = coords;
    map.setView(coords, 13);
    patientMarker.setLatLng(coords);
  }
});

// GPS-геолокация устройства
document.getElementById("btnLocateMe").addEventListener("click", () => {
  if (!navigator.geolocation) return;
  navigator.geolocation.getCurrentPosition((pos) => {
    patientCoords = [pos.coords.latitude, pos.coords.longitude];
    map.setView(patientCoords, 15);
    patientMarker.setLatLng(patientCoords).openPopup();
  });
});

// Расчет расстояния (км) и подбор ближайшей бригады (алгоритм из п. 2.2 и 3.1)
function findNearestBrigade(targetCoords) {
  let best = brigades[0];
  let minDist = Infinity;

  brigades.forEach(b => {
    const dLat = b.coords[0] - targetCoords[0];
    const dLng = b.coords[1] - targetCoords[1];
    const distKm = Math.sqrt(dLat * dLat + dLng * dLng) * 111;
    if (!b.busy && distKm < minDist) {
      minDist = distKm;
      best = b;
    }
  });

  // Оценка времени прибытия с учетом городского трафика (~40 км/ч)
  const etaMinutes = Math.max(3, Math.round((minDist / 40) * 60));
  return { brigade: best, distKm: minDist.toFixed(1), etaMinutes };
}

// === 5. СОЗДАНИЕ ВЫЗОВА И ДИСПЕТЧЕРСКАЯ ===
function dispatchEmergency(isOneClickSos = false) {
  const { brigade, distKm, etaMinutes } = findNearestBrigade(patientCoords);

  const callData = {
    id: "CALL-" + Math.floor(1000 + Math.random() * 9000),
    patient: currentUser.name,
    phone: currentUser.phone,
    symptom: isOneClickSos ? "SOS (1-basyş)" : document.getElementById("symptomSelect").value,
    urgency: isOneClickSos ? "critical" : document.querySelector("input[name='urgency']:checked").value,
    notes: document.getElementById("callNotes").value || "—",
    coords: patientCoords,
    brigade: brigade.id,
    eta: etaMinutes,
    offlineQueued: isOffline,
    time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })
  };

  activeCalls.unshift(callData);
  localStorage.setItem("tk_ems_calls", JSON.stringify(activeCalls));

  // Отрисовка оптимального маршрута на карте
  if (routeLine) map.removeLayer(routeLine);
  routeLine = L.polyline([brigade.coords, patientCoords], {
    color: "#d92d20",
    weight: 4,
    dashArray: "8, 8"
  }).addTo(map);
  map.fitBounds(routeLine.getBounds(), { padding: [40, 40] });

  // Уведомление пациенту
  const card = document.getElementById("activeCallCard");
  card.classList.remove("hidden");
  document.getElementById("assignedBrigadeInfo").textContent =
    `🚑 Brigada: ${brigade.id} (${distKm} km)`;
  document.getElementById("etaInfo").textContent =
    isOffline
      ? "🟠 Oflaýn nobata goşuldy. Internet dikeldilende awtomatiki iberiler."
      : `⏱️ Çak edilýän wagt: ~${etaMinutes} min`;

  renderDispatcherCalls();
}

document.getElementById("callForm").addEventListener("submit", (e) => {
  e.preventDefault();
  dispatchEmergency(false);
});

document.getElementById("btnSosOneClick").addEventListener("click", () => {
  dispatchEmergency(true);
});

function renderDispatcherCalls() {
  const list = document.getElementById("callsList");
  document.getElementById("statActiveCalls").textContent = activeCalls.length;
  list.innerHTML = "";

  activeCalls.forEach((c) => {
    const div = document.createElement("div");
    div.className = "call-item";
    div.innerHTML = `
      <strong>${c.id} • ${c.patient}</strong> (${c.time})<br/>
      <span>📞 ${c.phone}</span><br/>
      <span>🩺 ${c.symptom} | 🚑 <b>${c.brigade}</b> (~${c.eta} min)</span><br/>
      <small>📝 ${c.notes}</small>
    `;
    div.addEventListener("click", () => {
      map.setView(c.coords, 15);
    });
    list.appendChild(div);
  });
}

applyTranslations();
