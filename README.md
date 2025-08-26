# Website-Rio
Web ini saya buat untuk menyelesaikan tugas yang diberikan oleh Bapak Apik Sokhidin
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portal Berita Terintegrasi</title>
<style>
body, html {
    margin: 0;
    padding: 0;
    height: 100%;
    font-family: Arial, sans-serif;
}

/* Halaman landing awal */
#landing {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    height: 100%;
    background-color: #f7f1e3;
    text-align: center;
}
#landing h1 {
    font-size: 36px;
    color: #2d3436;
}
#landing button {
    margin-top: 30px;
    padding: 12px 25px;
    font-size: 18px;
    cursor: pointer;
    border: none;
    border-radius: 8px;
    background-color: #0984e3;
    color: white;
    transition: background-color 0.3s;
}
#landing button:hover { background-color: #74b9ff; }

/* Halaman welcome */
#welcome {
    display: none;
    height: 100%;
    background: linear-gradient(135deg, #ff7675, #74b9ff);
    color: white;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}
#welcome .welcome-box {
    background: rgba(0,0,0,0.3);
    padding: 40px;
    border-radius: 15px;
    max-width: 600px;
}
#welcome h1 { font-size: 40px; margin-bottom: 20px; }
#welcome p { font-size: 20px; line-height: 1.5; }
#welcome button {
    margin-top: 30px;
    padding: 12px 25px;
    font-size: 18px;
    cursor: pointer;
    border: none;
    border-radius: 8px;
    background-color: #00b894;
    color: white;
    transition: background-color 0.3s;
}
#welcome button:hover { background-color: #55efc4; }

/* Portal berita */
#portal {
    display: none;
    height: 100%;
}
#portal header {
    background-color: #f0f0f0;
    display: flex;
    align-items: center;
    padding: 5px 10px;
    border-bottom: 1px solid #ccc;
}
#portal header img { width: 120px; }

/* Container menu kiri + konten */
#portal .container { display: flex; height: calc(100vh - 70px); }

/* Menu kiri */
#portal nav {
    width: 220px;
    background-color: #f7f7f7;
    padding: 10px;
    box-sizing: border-box;
    border-right: 1px solid #ccc;
    overflow-y: auto;
}
#portal nav h3 { margin-top: 0; }
.menu-item { margin-bottom: 15px; cursor: pointer; padding: 5px; border-radius: 5px; transition: background 0.2s;}
.menu-item:hover { background-color: #dfe6e9; }
.menu-item span { display: block; font-size: 14px; color: #333; text-decoration: none; text-align: left; }

/* Konten tengah */
#portal main {
    flex: 1;
    padding: 20px;
    overflow-y: auto;
}
#portal main h2 { text-align: center; margin-bottom: 20px; }
#portal main img {
    display: block;
    margin: 20px auto;
    width: 400px;
    border-radius: 8px;
}
#portal main p { margin-bottom: 15px; line-height: 1.5; }

/* Grid Top Stories */
.top-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
}
.top-grid img {
    width: 100%;
    border-radius: 8px;
}
</style>
</head>
<body>

<!-- Landing page awal -->
<div id="landing">
    <h1>Selamat Datang di Portal Berita</h1>
    <button onclick="showWelcome()">Masuk Portal Berita</button>
</div>

<!-- Halaman welcome -->
<div id="welcome">
    <div class="welcome-box">
        <h1>Terima Kasih!</h1>
        <p>Kami senang kamu ingin mengunjungi portal berita kami. Semoga informasi yang kami sajikan bermanfaat.</p>
        <button onclick="enterPortal()">Lanjut ke Portal Berita</button>
    </div>
</div>

<!-- Portal berita utama -->
<div id="portal">
    <header>
        <img src="https://news.uad.ac.id/wp-content/uploads/Suara-Merdeka.png" alt="Logo Suara Merdeka">
    </header>

    <div class="container">
        <nav>
            <h3>Daftar Berita</h3>
            <div class="menu-item" onclick="showContent('topstories')">
                <span>Top Stories</span>
            </div>
            <div class="menu-item" onclick="showContent('honda')">
                <span>Honda Masuk Sekolah Kejuruan</span>
            </div>
            <div class="menu-item" onclick="showContent('peugeot')">
                <span>Peugeot 5008 Rp 475,5 Juta</span>
            </div>
            <div class="menu-item" onclick="showContent('fj')">
                <span>Toyota Pasarkan FJ Cruiser</span>
            </div>
            <div class="menu-item" onclick="showContent('ular')">
                <span>"Ular Kobra" Berkeliaran</span>
            </div>
        </nav>

        <main id="content">
            <!-- Konten awal Top Stories -->
            <h2>Top Stories</h2>
            <div class="top-grid">
                <img src="https://source.unsplash.com/400x300/?news,1" alt="Top Story 1">
                <img src="https://source.unsplash.com/400x300/?news,2" alt="Top Story 2">
                <img src="https://source.unsplash.com/400x300/?news,3" alt="Top Story 3">
                <img src="https://source.unsplash.com/400x300/?news,4" alt="Top Story 4">
            </div>
        </main>
    </div>
</div>

<script>
function showWelcome() {
    document.getElementById('landing').style.display = 'none';
    document.getElementById('welcome').style.display = 'flex';
}

function enterPortal() {
    document.getElementById('welcome').style.display = 'none';
    document.getElementById('portal').style.display = 'block';
}

const contents = {
    honda: `
        <h2>Honda Masuk Sekolah-Sekolah Kejuruan</h2>
        <img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgHX-1G4qZmF4F7F_MWf0EGMZVJAK8VcIsTZF_KUSfEvr4XRyWJTV6-VxHITHv8XXeng8J1trqvWdR2TYq2AJMk2Uks2aCR99DBAvZSKFjXvgfH074uwXSk-01zva0S7OUhqm-Igl5n/s1600/smk.jpg">
        <p>JAKARTA, KOMPAS.com –PT
Astra Honda Motor (AHM), agen
tunggal pemegang merek Honda di

Indonesia akan masuk ke sekolah-
sekolah, khususnya sekolah menengah

kejuruan (SMK) di beberapa kota besar
di Tanah Air. Lo, mau jualan untuk
memenuhi target! Mereka ingin
meningkatkan kualitas pendidikan di
bidang otomotif, khususnya kendaraan

roda dua.
Program ini merupakan salah satu bentuk perwujudan corporate social responsibility
(CSR) AHM di bidang pendidikan. Menurut Head of Corporate Communication PT AHM
Kristanto, untuk tahap awal ini pihaknya menunjuk Jakarta dan Bandung untuk
mengembangkan laboratorium otomotif Honda dengan menggandeng dealer utama di
kedua kota tersebut (PT Daya Adira Mustika, Jabar) dan PT Wahana Makmur Sejati,
Jakarta dan Tangerang) sebagai pelaksana.
AHM telah menyediakan 12 unit sepeda motor sebagai sarana untuk praktik di
laboratorium untuk para siswa SMK yang terpilih, terutama terkait dengan pemberian
materi pelatihan ketrampilan seputar roda dua terhadap para guru dan instruktur di
setiap sekolah.
"Kami memilih SMK karena dianggap mampu menghasilkan lulusan yang siap kerja.
Kementrian pendidikan Nasional melalui direktorat Pendidikan Menengah Kejuruan
sedang gencar mempromosikan SMK sebagai alternatif pendidikan tingkat menengah,"
urai Kristanto, dalam rilisnya yang diterima Kompas.com hari ini (26/11/2010).
Menurutnya, tahun ini AHM sudah mendonasikan 54 unit kendaraan ke-31 SMK dan
Balai Latihan Kerja yang tersebar di berbagai kota</p>
    `,
    peugeot: `
        <h2>Peugeot 5008 Dipasarkan Rp 475,5 Juta</h2>
        <img src="https://asset.kompas.com/crops/1ClXpdu1nbbRQAo6oPlwDO9b1j8=/0x0:0x0/780x390/data/photo/2010/11/26/1750086620X310.jpg">
        <p>JAKARTA, KOMPAS.com — Setelah
informasinya sempat dibocorkan oleh
Kompas.com pada awal bulan ini,

akhirnya PT Astra International Tbk-
Peugeot Sales Operation

meluncurkan Peugeot 5008. Multi
purpose vehicle (MPV) premium ini
dibanderol Rp 475,5 juta on the road
Jakarta atau lebih tinggi dari yang
digosipkan awalnya, Rp 475 juta.
Unit ini diboyong secara utuh (CBU) dari Perancis dan akan bersaing dengan pemain
lain, seperti Honda Odyssey dan Mitsubishi Grandis. Dengan banderol segitu, 5008
jauh lebih kompetitif dari Odyssey yang ditawarkan pada harga Rp 536 juta. Walau
demikian, 5008 juga masih lebih mahal dari Grandis yang dihargai Rp 375 juta.
Salah satu kelebihan MPV 7-penumpang ini adalah mesin baru EP6CDT Turbo 16
Valve VVT VVL berkapasitas 1.598 cc yang juga dipakai pada seri 308. Tenaga yang
dihasilkan mencapai 156 hp pada 5.800 rpm dan torsi 240 Nm pada 1.400 rpm.
"Sampai sekarang sudah ada dua sampai tiga konsumen di Jakarta yang menyatakan
ketertarikannya membeli unit ini. Setelah Jakarta, baru kemudian kita promosikan di
kota besar lain," ujar Danik Irawati Promotion, Customer Service & Training

Departement Head PT Astra International Tbk-Peugeot, kepada Kompas.com di sela-
sela peluncuran 5008 di Jakarta, hari ini.

Peugeot berencana melepas dua varian di Indonesia, yakni 5008 Premium dan 5008
Premium Pack, yang baru masuk minggu depan. Perbedaannya ada pada kelengkapan
fitur yang ditawarkan. Khusus untuk varian Premium Pack, konsumen akan
mendapatkan Cielo Roof (serupa dengan atap panoramik), balutan bahan kulit pada
tempat duduk, dan sistem hiburan DVD untuk penumpang belakang.</p>
    `,
    fj: `
        <h2>Toyota Pasarkan FJ Cruiser</h2>
        <img src="https://www.min-chu.com/car_img/UPDUD/15865/1/dPtxkjqy047EUkLqQX8wFFPlJH3fqdGZ">
        <p>TOYOTA CITY, KOMPAS.com — Toyota
Motor Corporation (TMC) mengumumkan
akan mulai menjual FJ Cruiser di Jepang
pada 4 Desember mendatang. FJ Cruiser
dirakit di Hamura, perakitan Hino di
Jepang. Penampilannya berbeda
dibandingkan dengan SUV Toyota lain,
seperti Land Cruiser. FJ Curiser dirancang
dengan bodi besar, kap mesin panjang,

dan bodi dengan lekukan sederhana sehingga memberi kesan kekar.
Konsep desain FJ Cruiser pertama kali diperkenalkan pada 2003 di Detroit Auto Show.
Tiga tahun kemudian, 2006, mobil ini diluncurkan hanya untuk pasar Amerika Utara.
Untuk performa, Toyota merancang SUV untuk pemakaian di jalan raya dan off-road.
Karena itu pula, sistem 4 x 4 yang diaplikasikan adalah part time. Sewaktu-waktu,
sistem itu bisa diubah menjadi 4 x 2 atau 4 x 4 sesuai dengan kondisi medan.
Transmisi otomatik
FJ Cruiser menggunakan mesin bensin 1GR-FE berkapasitas 4,0 liter dengan teknologi
D-VVT-i (Double Variable Valve Timing-intelligent), saluran isap yang bisa
diperpanjang atau diperpendek sesuai kondisi kerja mesin.
Untuk transmisi, Toyota menggunakan 5 Super ECT (otomatik). Di Jepang, SUV ini
dijual dengan harga mulai 3.140.000 yen (Rp 323 juta) dan paket untuk off-road
3.320.000 yen (Rp 341 juta). Tenaga mesin yang dihasilkan tidak disebutkan. Konsumsi
bahan bakar diklaim 8,4 km/liter dengan emisi CO2 mencapai 276 g/km.
Dalam debut FJ di Jepang, pembeli memiliki kesempatan untuk langsung menentukan
pilihan (customized) sesuai selera dan kebutuhan mereka. Dari depan, SUV ini tampak
kokoh karena kabinnya lurus dan berbodi besar. Kaca spion samping juga berukuran
besar, sedangkan bemper depan tampil dengan bagian tengah yang dicat silver.
Kombinasi warna bodi dengan atap putih memberi kesan khusus pada produk Toyota
yang satu ini. Pintu sampingnya menggunakan engsel di belakang sehingga bisa
membuka kabin lebih lega, memudahkan pengemudi dan penumpang masuk-keluar.</p>
    `,
    ular: `
        <h2>"Ular Kobra" Berkeliaran di Jalan Raya</h2>
        <img src="https://asset-2.tstatic.net/palembang/foto/berita/2010/11/28/Kobra.jpg">
        <p>PERANCIS, KOMPAS.com — "Wow", itulah kata
pertama yang keluar dari mulut Anda begitu
melihat sepeda motor ini. Desainnya sangat
nyeleneh. Bruno Delussu asal Perancis selaku
perancang motor tersebut menamakannya
"Cobra Road". Ia mengkiaskan karyanya itu
sebagai kobra yang hendak menerkam mangsa.
Delussu menciptakan konsep "Cobra Road" ini setelah terinspirasi oleh desain-desain sepeda
motor unik karya Simon Daniel, yang di antaranya bakal tampil dalam film Tron Legacy.
Banyak hal menarik dari karya Delessu, tapi tidak diungkapkan secara detail bagian per bagian.
Detail itu misalnya soal bagian depan dengan suspensi tunggal yang juga dipasangi semacam
peredam. Uniknya, pegangan suspensi atau peredam itu bertumpu pada penutup roda dan
posisinya pun rebah (sejajar dengan jalan).
Hal menarik lainnya, posisi knalpot agak tak lazim. Umumnya, ujung knalpot pada motor
terletak di samping belakang atau di tengah. Namun, Delussu justru menempatkannya di depan
tempat pengendara.
Tak dijelaskan juga, apakah pergerakan roda ini menggunakan rantai atau yang lain. Selain itu,
desain lengan ayun pun cukup unik, yakni menyatu dengan velg. Adapun seluruh bodi yang
menyerupai kobra itu terbuat dari bahan serat kaca. Tujuannya untuk mengurangi bobot dan
tarikan.
Untuk mesin, kabarnya motor ini akan dibekali mesin elektrik. Namun, ia ternyata tetap
dipasangi jantung pacu dengan sistem pembakaran</p>
    `,
    topstories: `
        <h2>Top Stories</h2>
        <div class="top-grid">
            <img src=https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgHX-1G4qZmF4F7F_MWf0EGMZVJAK8VcIsTZF_KUSfEvr4XRyWJTV6-VxHITHv8XXeng8J1trqvWdR2TYq2AJMk2Uks2aCR99DBAvZSKFjXvgfH074uwXSk-01zva0S7OUhqm-Igl5n/s1600/smk.jpg alt="Top Story 1">
            <img src=https://asset.kompas.com/crops/1ClXpdu1nbbRQAo6oPlwDO9b1j8=/0x0:0x0/780x390/data/photo/2010/11/26/1750086620X310.jpg alt="Top Story 2">
            <img src=https://www.min-chu.com/car_img/UPDUD/15865/1/dPtxkjqy047EUkLqQX8wFFPlJH3fqdGZ alt="Top Story 3">
            <img src=https://asset-2.tstatic.net/palembang/foto/berita/2010/11/28/Kobra.jpg alt="Top Story 4">
        </div>
    `
};

function showContent(key) {
    document.getElementById('content').innerHTML = contents[key];
}
</script>
</body>
</html>
