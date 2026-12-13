# IceCube Geant4 — Buzda Müon ve Cherenkov Işığı Simülasyonu

IceCube benzeri bir buz Cherenkov dedektörünün küçük ölçekli **Geant4** simülasyonu.
Bir nötrino kaynağı yönünden (varsayılan: blazar **TXS 0506+056**, IceCube-170922A)
gelen yüksek enerjili müonun buzda bıraktığı enerjiyi, ürettiği Cherenkov fotonlarını,
bu fotonların derinliğe bağlı buzda soğurulup saçılmasını ve DOM sensörlerine ulaşmasını
modeller. Ardından Python analiziyle müonun yönü ve enerjisi geri çatılır (rekonstrüksiyon)
ve kaynak bir AGN kataloğuyla eşleştirilir.

## Dedektör modeli

| Öğe | Değer |
|---|---|
| Buz bloğu | 20 × 20 × 20 m, yoğunluk 0.917 g/cm³, üst yüzey ~2000 m derinlikte |
| Buz katmanları | 4 katman; her birinin soğurma ve saçılma uzunluğu farklı, 3. katman "toz katmanı" |
| Sensörler (DOM) | 3 × 3 = 9 string, string başına 4 DOM → **36 DOM**; 33 cm çaplı cam küre |
| String aralığı | Varsayılan 6 m (`/icecube/stringSpacing` ile değiştirilebilir) |
| Kırılma indisi | Price & Bergström (1997) dispersiyon bağıntısı (400 nm'de ~1.32) |
| Soğurma | Toz bileşeni (λ^-1.08) + buzun kendi soğurması |
| Saçılma | Rayleigh (λ^4) **ya da** Mie / Henyey-Greenstein (g = 0.9, λ^0.9); makroda seçilir |
| Kuantum verimi | 10" bialkali fotoçoğaltıcı için temsili eğri (300–600 nm) |

Fizik listesi **QBBC + G4OpticalPhysics**'tir: Cherenkov, soğurma, Rayleigh/Mie ve sınır
süreçleri açık, sintilasyon ve dalga boyu kaydırma kapalı. 100 TeV'de radyatif kayıplar eksik
kalmasın diye EM tabloları 10 PeV'e genişletilmiştir. Simülasyon çok thread'li çalışır.

## Gereksinimler

- Geant4 11.x (`ui_all` ve `vis_all` ile derlenmiş; görselleştirme için OpenGL)
- CMake ≥ 3.16, C++17 derleyici
- Analiz için Python 3: `numpy`, `pandas`, `scipy`, `matplotlib`
- PDF raporlar için ek olarak `reportlab`

## Derleme ve çalıştırma

```bash
source /yol/geant4/bin/geant4.sh
mkdir build && cd build
cmake .. && make -j

./sim                      # görsel arayüz (vis.mac)
./sim test.mac             # hızlı test: 4 olay
./sim run1TeV.mac          # 1 TeV, 100 olay, tüm çekirdekler
./sim run1TeV.mac 4        # aynı koşu, 4 thread
```

### Makro komutları

| Komut | Varsayılan | Açıklama |
|---|---|---|
| `/icecube/particle` | `mu-` | Birincil parçacık |
| `/icecube/energy` | 1 TeV | Müon kinetik enerjisi |
| `/icecube/sourceRA`, `/icecube/sourceDec` | 77.358°, 5.693° | Kaynağın gökyüzü konumu |
| `/icecube/angularSpread` | 0.5° | Nötrino → müon açısal sapması (1σ) |
| `/icecube/offsetRadius` | 3 m | İzin dedektör merkezinden rastgele kayması |
| `/icecube/stringSpacing` | 6 m | String aralığı (`/run/initialize`'dan **önce**) |
| `/icecube/prefix` | `data/run` | Çıktı CSV'lerinin ön eki |
| `/icecube/photonSaveEvents` | 1 | Fotonları tek tek yazılacak olay sayısı |
| `/icecube/saveHitPhotons`, `/icecube/saveMuonSteps` | açık | Ayrıntılı kayıt (yüksek enerjide kapatın) |

Buz modeli `/run/initialize` sonrasında seçilir: Rayleigh için `/process/inactivate OpMieHG`,
Mie için `/process/inactivate OpRayleigh`.

## Çıktılar

Her koşu `<prefix>_<ad>.csv` dosyalarını üretir (çok thread'li koşuda parçalar sonda birleştirilir):

| Dosya | İçerik |
|---|---|
| `events.csv` | Olay başına: başlangıç/çıkış enerjisi, enerji kaybı (radyatif dahil), iz uzunluğu, foton/hit/algılama sayıları, başlangıç noktası ve yön |
| `sensor_summary.csv` | Olay × sensör: hit ve algılama sayısı, ilk ve ortalama varış zamanı |
| `sensor_hits.csv` | Sensöre ulaşan her foton (dalga boyu, zaman, algılandı mı) |
| `cherenkov_photons.csv` | Üretilen Cherenkov fotonları (konum, yön, dalga boyu, zaman) |
| `muon_energy_loss.csv` | Birincil müonun her adımı ve süreci (iyonizasyon, bremsstrahlung, çift üretimi…) |
| `sensors.csv`, `ice_properties.csv` | Geometri ve dalga boyuna göre buz optik özellikleri |

## Analiz

```bash
# Tek koşu: AGN rekonstrüksiyonu (6 panel) ve fizik figürü (8 panel)
python3 analysis/analyze.py build/data/1TeV

# Enerjileri karşılaştırma
python3 analysis/compare.py build/data/1TeV build/data/10TeV
```

- **Yön rekonstrüksiyonu:** önce IceCube LineFit ile ilk tahmin, ardından sensörlerdeki ilk
  varış zamanlarına Cherenkov konisi geometrisiyle uydurma; saçılma gecikmelerine karşı
  dayanıklı (Cauchy) bir maliyet fonksiyonu kullanılır (`analysis/common.py`).
- **Kaynak eşleştirme:** geri çatılan yön küçük bir nötrino adayı AGN kataloğuyla
  karşılaştırılır (TXS 0506+056, NGC 1068, Mrk 421, 3C 279 vb.).
- **Doğrulama:** simüle edilen dE/dx, Groom/PDG müon enerji kaybı tablosuyla
  (`analysis/ref/muE_water_liquid.txt`) karşılaştırılır.

## Tez çalışması

`run_thesis.sh` bütün koşuları sırayla çalıştırır (12 thread'de ~2.5–3 saat). Kapsamı:

- **Enerji taraması:** 0.1, 0.3, 1, 3, 10, 30, 100 TeV (Rayleigh buz, 6 m aralık)
- **Parametre çalışması (1 TeV):** 4 m / 6 m / 8 m string aralığı ve Rayleigh / Mie buz modeli
- **Ayrıntılı koşular:** her enerjide foton, hit ve müon adımı kaydı açık

```bash
bash macros/make_macros.sh   # makroları üretir
bash run_thesis.sh 12        # build/ içinde koşuları çalıştırır (tamamlananları atlar)
python3 analysis/thesis.py   # build/data/thesis/ altına figürler ve özet tablolar
```

Üretilen figürler: dE/dx doğrulaması, ışık verimi, açısal çözünürlük, enerji
rekonstrüksiyonu ve parametre çalışması.

`rapor/uretim/` altındaki betikler bu sonuçlardan Türkçe PDF raporları ve bitirme tezini
(`TEZ=1`) üretir. Proje yolu `rapor_olustur.py` içindeki `PROJ` değişkeninde sabittir;
kendi bilgisayarınızda çalıştırmadan önce güncelleyin.

## Dizin yapısı

```
sim.cc                 ana program (run manager, fizik listesi, optik parametreler)
include/, src/         Geant4 sınıfları: geometri, parçacık tabancası, sensör, çıktı yönetimi
macros/                tez koşularının makroları ve üreticisi (make_macros.sh)
*.mac                  görselleştirme, test ve örnek koşular
analysis/              Python analizi ve rekonstrüksiyon
rapor/uretim/          PDF rapor ve tez üreticileri
run_thesis.sh          bütün tez koşularını çalıştırır
```

## Yazar

**Yusuf Aydemir** — [@yusuf7301](https://github.com/yusuf7301)
