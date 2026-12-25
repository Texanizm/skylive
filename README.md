
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SKYLIVE — Hava Durumu</title>

<style>
:root {
    --background: #f5f7f7;
    --surface: #ffffff;
    --text: #202b30;
    --muted: #738087;
    --line: #e1e7e8;
    --accent: #168d87;
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background: var(--background);
    color: var(--text);
    font-family: Arial, Helvetica, sans-serif;
}

header {
    background: var(--surface);
    border-bottom: 1px solid var(--line);
}

.header-inner {
    max-width: 1080px;
    margin: auto;
    padding: 23px 25px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 25px;
    font-weight: 800;
    letter-spacing: -1.5px;
}

.logo span {
    color: var(--accent);
}

.header-note {
    color: var(--muted);
    font-size: 13px;
}

.container {
    max-width: 1080px;
    margin: 35px auto;
    padding: 0 25px;
}

.search {
    display: flex;
    gap: 10px;
    margin-bottom: 12px;
}

.search input {
    flex: 1;
    min-width: 0;
    padding: 15px;
    border: 1px solid #cbd5d7;
    background: white;
    font-size: 15px;
    outline: none;
}

.search input:focus {
    border-color: var(--accent);
}

.search button {
    border: 0;
    background: var(--accent);
    color: white;
    padding: 0 25px;
    font-size: 14px;
    cursor: pointer;
}

.search button:hover {
    background: #11736e;
}

.status {
    min-height: 22px;
    color: var(--muted);
    font-size: 13px;
    margin-bottom: 20px;
}

.weather {
    background: white;
    border: 1px solid var(--line);
    padding: 32px;
}

.weather-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}

.city {
    font-size: 27px;
    font-weight: 700;
}

.country {
    margin-top: 6px;
    color: var(--muted);
    font-size: 14px;
}

.date {
    margin-top: 15px;
    color: var(--muted);
    font-size: 13px;
}

.temperature {
    margin-top: 13px;
    font-size: 72px;
    font-weight: 600;
    letter-spacing: -5px;
}

.description {
    font-size: 17px;
    color: #53646b;
}

.feels {
    margin-top: 9px;
    font-size: 13px;
    color: var(--muted);
}

.weather-icon {
    font-size: 85px;
    padding-right: 25px;
}

.section-title {
    margin: 34px 0 15px;
    font-size: 20px;
    font-weight: 700;
}

.details {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    background: white;
    border: 1px solid var(--line);
}

.detail {
    padding: 21px;
    border-right: 1px solid var(--line);
}

.detail:last-child {
    border-right: 0;
}

.detail-name {
    color: var(--muted);
    font-size: 13px;
}

.detail-value {
    font-size: 22px;
    font-weight: 700;
    margin-top: 10px;
}

.hourly {
    display: flex;
    overflow-x: auto;
    background: white;
    border: 1px solid var(--line);
}

.hour {
    min-width: 115px;
    padding: 20px 12px;
    text-align: center;
    border-right: 1px solid var(--line);
}

.hour-time {
    color: var(--muted);
    font-size: 13px;
}

.hour-icon {
    font-size: 27px;
    margin: 16px 0;
}

.hour-temp {
    font-size: 19px;
    font-weight: 700;
}

.forecast {
    background: white;
    border: 1px solid var(--line);
}

.day {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    align-items: center;
    padding: 17px 20px;
    border-bottom: 1px solid var(--line);
}

.day:last-child {
    border-bottom: 0;
}

.day-name {
    font-weight: 600;
}

.day-condition {
    color: #65747a;
    font-size: 14px;
}

.day-temp {
    text-align: right;
    font-weight: 600;
}

footer {
    max-width: 1080px;
    margin: 45px auto 0;
    padding: 22px 25px 30px;
    border-top: 1px solid var(--line);
    color: var(--muted);
    font-size: 12px;
    line-height: 2;
}

@media (max-width: 650px) {
    .header-inner {
        padding: 19px 17px;
    }

    .container {
        padding: 0 15px;
        margin-top: 22px;
    }

    .weather {
        padding: 23px;
    }

    .temperature {
        font-size: 61px;
    }

    .weather-icon {
        font-size: 60px;
        padding: 0;
    }

    .details {
        grid-template-columns: repeat(2, 1fr);
    }

    .detail:nth-child(2) {
        border-right: 0;
    }

    .detail:nth-child(-n+2) {
        border-bottom: 1px solid var(--line);
    }

    .day {
        padding: 16px 12px;
        font-size: 13px;
    }

    .day-condition {
        font-size: 12px;
    }

    .search button {
        padding: 0 17px;
    }
}
</style>
</head>

<body>

<header>
    <div class="header-inner">
        <div class="logo">SKY<span>LIVE</span></div>
        <div class="header-note">Hava durumu</div>
    </div>
</header>

<main class="container">

    <div class="search">
        <input id="cityInput" type="text" placeholder="Şehir ara...">
        <button id="searchButton">Ara</button>
    </div>

    <div class="status" id="status">Hava durumu yükleniyor...</div>

    <section class="weather">
    <div class="weather-top">
        <div class="weather-info">
            <div class="city" id="city">İstanbul</div>
            <div class="country" id="country">Türkiye</div>
            <div class="date" id="date"></div>

            <div class="temperature" id="temperature">--°</div>
            <div class="description" id="description">Yükleniyor...</div>
            <div class="feels" id="feels">Hissedilen: --°</div>
        </div>

        <div class="weather-icon" id="weatherIcon">🌤️</div>
    </div>

    <div class="sun-times">
        <div class="sun-item">
            <span>Gün doğumu</span>
            <strong id="sunrise">--:--</strong>
        </div>

        <div class="sun-item">
            <span>Gün batımı</span>
            <strong id="sunset">--:--</strong>
        </div>
    </div>
</section>

    <h2 class="section-title">Hava durumu detayları</h2>

    <section class="details">
        <div class="detail">
            <div class="detail-name">Nem</div>
            <div class="detail-value" id="humidity">--%</div>
        </div>
        <div class="detail">
            <div class="detail-name">Rüzgâr</div>
            <div class="detail-value" id="wind">-- km/sa</div>
        </div>
        <div class="detail">
            <div class="detail-name">Yağış</div>
            <div class="detail-value" id="rain">-- mm</div>
        </div>
        <div class="detail">
            <div class="detail-name">UV indeksi</div>
            <div class="detail-value" id="uv">--</div>
        </div>
    </section>

    <h2 class="section-title">Saatlik tahmin</h2>
    <section class="hourly" id="hourly"></section>

    <h2 class="section-title">7 günlük tahmin</h2>
    <section class="forecast" id="forecast"></section>

</main>

<footer>
    SKYLIVE © 2026<br>
    Weather data provided by Open-Meteo<br>
    Designed &amp; Developed by Enes T.
</footer>

<script>
const el = id => document.getElementById(id);

const weatherTypes = {
    0: ["Açık", "☀️"],
    1: ["Çoğunlukla açık", "🌤️"],
    2: ["Parçalı bulutlu", "⛅"],
    3: ["Kapalı", "☁️"],
    45: ["Sisli", "🌫️"],
    48: ["Yoğun sis", "🌫️"],
    51: ["Hafif çisenti", "🌦️"],
    53: ["Çisenti", "🌦️"],
    55: ["Yoğun çisenti", "🌧️"],
    61: ["Hafif yağmur", "🌧️"],
    63: ["Yağmurlu", "🌧️"],
    65: ["Kuvvetli yağmur", "🌧️"],
    71: ["Hafif kar", "🌨️"],
    73: ["Karlı", "🌨️"],
    75: ["Yoğun kar", "❄️"],
    80: ["Sağanak", "🌦️"],
    81: ["Sağanak yağış", "🌧️"],
    82: ["Kuvvetli sağanak", "⛈️"],
    95: ["Gök gürültülü", "⛈️"],
    96: ["Dolu ihtimali", "⛈️"],
    99: ["Kuvvetli fırtına", "⛈️"]
};

function weatherInfo(code) {
    return weatherTypes[code] || ["Değişken hava", "🌤️"];
}

function getDay(date, index) {
    if (index === 0) return "Bugün";
    if (index === 1) return "Yarın";

    return new Intl.DateTimeFormat("tr-TR", {
        weekday: "long"
    }).format(new Date(date + "T12:00:00"));
}

function showDate() {
    el("date").textContent = new Intl.DateTimeFormat("tr-TR", {
        weekday: "long",
        day: "numeric",
        month: "long",
        year: "numeric"
    }).format(new Date());
}

async function loadWeather(latitude, longitude) {
    el("status").textContent = "Hava durumu alınıyor...";

    const url = `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,wind_speed_10m&hourly=temperature_2m,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min,uv_index_max&forecast_days=7&timezone=auto`;

    try {
        const response = await fetch(url);

        if (!response.ok) {
            throw new Error("Hava durumu verisi alınamadı.");
        }

        const data = await response.json();
        const current = data.current;
        const info = weatherInfo(current.weather_code);

        el("temperature").textContent =
            Math.round(current.temperature_2m) + "°";

        el("description").textContent = info[0];
        el("weatherIcon").textContent = info[1];

        el("feels").textContent =
            "Hissedilen: " + Math.round(current.apparent_temperature) + "°";

        el("humidity").textContent =
            current.relative_humidity_2m + "%";

        el("wind").textContent =
            Math.round(current.wind_speed_10m) + " km/sa";

        el("rain").textContent =
            current.precipitation + " mm";

        el("uv").textContent =
            data.daily.uv_index_max[0];

        showHourly(data.hourly, current.time);
        showForecast(data.daily);

        el("status").textContent = "Güncel hava durumu verileri";
    } catch (error) {
        el("status").textContent =
            "Veriler alınamadı. İnternet bağlantını kontrol et.";
        console.error(error);
    }
}

function showHourly(hourly, currentTime) {
    const container = el("hourly");
    container.innerHTML = "";

    let start = hourly.time.findIndex(time => time >= currentTime);
    if (start < 0) start = 0;

    for (let i = start; i < Math.min(start + 12, hourly.time.length); i++) {
        const info = weatherInfo(hourly.weather_code[i]);
        const time = hourly.time[i].slice(11, 16);

        const item = document.createElement("div");
        item.className = "hour";

        item.innerHTML = `
            <div class="hour-time">${i === start ? "Şimdi" : time}</div>
            <div class="hour-icon">${info[1]}</div>
            <div class="hour-temp">${Math.round(hourly.temperature_2m[i])}°</div>
        `;

        container.appendChild(item);
    }
}

function showForecast(daily) {
    const container = el("forecast");
    container.innerHTML = "";

    daily.time.forEach((date, index) => {
        const info = weatherInfo(daily.weather_code[index]);

        const item = document.createElement("div");
        item.className = "day";

        item.innerHTML = `
            <div class="day-name">${getDay(date, index)}</div>
            <div class="day-condition">${info[1]} ${info[0]}</div>
            <div class="day-temp">
                ${Math.round(daily.temperature_2m_max[index])}° /
                ${Math.round(daily.temperature_2m_min[index])}°
            </div>
        `;

        container.appendChild(item);
    });
}

async function searchCity() {
    const cityName = el("cityInput").value.trim();

    if (!cityName) {
        el("status").textContent = "Lütfen bir şehir adı gir.";
        return;
    }

    el("status").textContent = "Şehir aranıyor...";

    try {
        const url = `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(cityName)}&count=1&language=tr&format=json`;

        const response = await fetch(url);

        if (!response.ok) {
            throw new Error("Şehir aranamadı.");
        }

        const data = await response.json();

        if (!data.results || data.results.length === 0) {
            el("status").textContent = "Şehir bulunamadı.";
            return;
        }

        const place = data.results[0];

        el("city").textContent = place.name;
        el("country").textContent = place.country || "";

        await loadWeather(place.latitude, place.longitude);

    } catch (error) {
        el("status").textContent = "Arama başarısız. Tekrar dene.";
        console.error(error);
    }
}

el("searchButton").addEventListener("click", searchCity);

el("cityInput").addEventListener("keydown", event => {
    if (event.key === "Enter") searchCity();
});

showDate();

async function start() {
    try {
        const response = await fetch(
            "https://geocoding-api.open-meteo.com/v1/search?name=Istanbul&count=1&language=tr&format=json"
        );

        const data = await response.json();

        if (!data.results || !data.results.length) {
            throw new Error("Varsayılan şehir bulunamadı.");
        }

        const place = data.results[0];

        el("city").textContent = place.name;
        el("country").textContent = place.country || "";

        await loadWeather(place.latitude, place.longitude);

    } catch (error) {
        el("status").textContent =
            "Başlangıç verileri alınamadı. Sayfayı yenile.";
        console.error(error);
    }
}

start();
</script>

</body>
</html>
