# web
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Etkinlikler</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h2>📅 Etkinlikler</h2>
    <nav>
      <a href="#anaSayfa">Ana Sayfa</a>
      <a href="#etkinlikler">Etkinlikler</a>
      <a href="#hakkimizda">Hakkımızda</a>
      <a href="#iletisim">İletişim</a>
    </nav>
  </header>

  <section id="anaSayfa">
    <div>
      <h1>Dolu Dolu Etkinlikler</h1>
      <p id="aciklama">Hayatınıza renk katacak etkinlikleri keşfetmek için doğru yerdesiniz!</p>
      <a class="buton" href="#etkinlikler">Etkinlikleri Gör</a>
    </div>
    <span class="takvim">🗓️</span>
  </section>

  <main id="etkinlikler">
    <article class="kart">
      <div class="resim muzik">🎤</div>
      <h3>Yaz Festivali</h3>
      <p>📅 20 Temmuz 2026</p>
      <p>Müzik dolu bir gün sizleri bekliyor.</p>
      <button class="buton" onclick="detayGoster('yaz')">Detayları Gör</button>
    </article>

    <article class="kart">
      <div class="resim film">🎬🍿</div>
      <h3>Film Gecesi</h3>
      <p>📅 12 Ağustos 2026</p>
      <p>En sevilen filmlerle açık hava sineması keyfi!</p>
      <button class="buton" onclick="detayGoster('film')">Detayları Gör</button>
    </article>

    <article class="kart">
      <div class="resim yemek">🚚🍔</div>
      <h3>Yemek Festivali</h3>
      <p>📅 5 Eylül 2026</p>
      <p>Farklı lezzetleri bir arada keşfedin.</p>
      <button class="buton" onclick="detayGoster('yemek')">Detayları Gör</button>
    </article>
  </main>

  <section id="hakkimizda">
    <h3>Hakkımızda</h3>
    <p>Şehrin en güzel etkinliklerini sizin için bir araya getiriyoruz.</p>
  </section>
  <section id="iletisim">
    <h3>İletişim</h3>
    <p>info@etkinlikdunyasi.com</p>
  </section>

  <div id="pencere">
    <div class="kutu">
      <h3>ℹ️ Bilgi</h3>
      <p id="mesaj"></p>
      <button class="buton" onclick="pencereKapat()">Tamam</button>
    </div>
  </div>

  <footer>© 2026 Etkinlik Dünyası | Tüm Hakları Saklıdır.</footer>
  <script src="script.js"></script>
</body>
</html>









/* Element seçicileri */
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body { margin: 0; font-family: Arial, sans-serif; background: #f5f6fb; color: #222; }
h1 { font-size: 38px; margin: 0 0 10px; }
h3 { font-size: 21px; margin: 12px 0 6px; }
p { font-size: 15px; line-height: 1.5; }
header { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; padding: 0 40px; background: #27235c; color: white; }
nav a { display: inline-block; color: white; text-decoration: none; margin: 8px; padding: 8px 12px; border-radius: 20px; }
nav a:hover { background: #5b4bd6; }
footer { text-align: center; padding: 20px; background: #27235c; color: white; }

/* ID seçicileri */
#anaSayfa { display: flex; justify-content: space-between; align-items: center; width: 90%; margin: 20px auto; padding: 35px; background: #e6e3fb; }
#etkinlikler { display: flex; flex-wrap: wrap; justify-content: center; }
#hakkimizda, #iletisim { text-align: center; margin: 10px; }
#pencere { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.4); justify-content: center; align-items: center; }

/* Class seçicileri */
.takvim { font-size: 100px; }
.kart { width: 300px; margin: 15px; padding: 15px; border: 1px solid #ccc; border-radius: 10px; background: white; }
.resim { padding: 35px; text-align: center; font-size: 55px; border-radius: 8px; }
.muzik { background: #3b2667; }
.film { background: #1f3c5a; }
.yemek { background: #8a4b23; }
.buton { display: inline-block; border: none; border-radius: 20px; padding: 10px 20px; background: #5b4bd6; color: white; cursor: pointer; text-decoration: none; }
.buton:hover { background: #4334b5; }
.kutu { width: 320px; margin: 15px; padding: 20px; border: 1px solid #ccc; border-radius: 10px; background: white; }






// Değişkenler
const pencere = document.getElementById("pencere");
const mesaj = document.getElementById("mesaj");
const aciklama = document.getElementById("aciklama");

// 1. fonksiyon: seçilen etkinliğe göre bilgi gösterir
function detayGoster(etkinlik) {
  let bilgi;
  let ad;

  if (etkinlik === "yaz") {
    ad = "Yaz Festivali";
    bilgi = "Yaz Festivali, 20 Temmuz 2026 tarihinde gerçekleştirilecektir.";
  } else if (etkinlik === "film") {
    ad = "Film Gecesi";
    bilgi = "Film Gecesi, 12 Ağustos 2026 tarihinde açık havada yapılacaktır.";
  } else {
    ad = "Yemek Festivali";
    bilgi = "Yemek Festivali, 5 Eylül 2026 tarihinde sizleri bekliyor.";
  }

  mesaj.textContent = bilgi;
  aciklama.textContent = "Seçtiğiniz etkinlik: " + ad; // sayfadaki metni değiştirir
  pencere.style.display = "flex";
}

// 2. fonksiyon: bilgi penceresini kapatır
function pencereKapat() {
  pencere.style.display = "none";
}

