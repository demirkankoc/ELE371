# ELE 371 – Ses Sinyali Analizi ve Filtreleme Projesi
**241201046 Mehmet Demirkan Koç | 241201044 Mehmet Alper Yıldırım**

---

## Klasör Yapısı

```
Proje.zip
│
├── README.md               ← Bu dosya
├── 241201046_241201044_MehmetDemirkanKoc_MehmetAlperYildirim_ProjeRaporu.pdf       ← Proje raporu
│
├── Bolum 1/
│   ├── Bolum1.m
│   └── kendi_sesim.wav
│
├── Bolum 2/
│   ├── Bolum2.m
│   ├── muzik.wav
│   ├── ses_down.wav        ← Kod tarafından üretilir
│   └── ses_up.wav          ← Kod tarafından üretilir
│
├── Bolum 3/
│   ├── Bolum3.m
│   ├── muzik.wav
│   ├── kuant_256.wav       ← Kod tarafından üretilir
│   ├── kuant_32.wav        ← Kod tarafından üretilir
│   └── kuant_4.wav         ← Kod tarafından üretilir
│
└── Bolum 4/
    ├── Bolum4.m
    ├── bozuk_ses.wav
    ├── bozuk_ses_mono.wav  ← Kod tarafından üretilir
    └── duzeltilmis_ses.wav ← Kod tarafından üretilir
```

---

## Gereksinimler

### MATLAB Sürümü
MATLAB R2019b veya daha yeni bir sürüm önerilir.

### Gerekli Toolbox'lar

| Bölüm | Gereken Toolbox | Kullanılan Fonksiyonlar |
|-------|----------------|------------------------|
| Bölüm 1 | *(Yok – sadece temel MATLAB)* | `fft`, `fftshift`, `abs`, `audioread`, `sound` |
| Bölüm 2 | **Signal Processing Toolbox** | `fir1`, `filter` |
| Bölüm 3 | *(Yok – sadece temel MATLAB)* | `fft`, `fftshift`, `abs`, `audioread`, `audiowrite` |
| Bölüm 4 | **Signal Processing Toolbox** | `medfilt1` |

> **Not:** Signal Processing Toolbox kurulu değilse MATLAB şu hatayı verir:
> `Undefined function 'fir1' for input arguments of type 'double'`
> veya
> `Undefined function 'medfilt1' for input arguments of type 'double'`
>
> Toolbox kurulumunu kontrol etmek için MATLAB komut satırına şunu yazın:
> ```matlab
> ver('signal')
> ```
> Eğer çıktı boş geliyorsa Signal Processing Toolbox kurulu değildir.
> **Add-On Explorer** üzerinden (Home → Add-Ons → Get Add-Ons) kurulabilir.

---

## Kodların Çalıştırılması

### ÖNEMLİ: Her bölüm kendi klasöründen çalıştırılmalıdır

Her `.m` dosyası, ses dosyalarını bulunduğu klasörden okur. Bu nedenle:

1. MATLAB'ı açın.
2. **Current Folder** (Geçerli Klasör) panelinden ilgili bölümün klasörüne gidin.
   - Örneğin Bölüm 1 için `Bolum1/` klasörünü açın.
3. `Bolum1.m` dosyasına çift tıklayın veya MATLAB editöründe açın.
4. **Run** butonuna basın (▶) veya klavyeden **F5** tuşuna basın.

> **Uyarı:** Kodu klasörün dışından çalıştırırsanız MATLAB ses dosyasını bulamaz ve şu hatayı verir:
> `Error using audioread: File not found.`

### Alternatif yöntem (MATLAB komut satırı ile):
```matlab
cd('C:\...\Proje\Bolum1')   % Windows
cd('/Users/.../Proje/Bolum1') % Mac/Linux
run('Bolum1.m')
```

---

## Bölüm Bölüm Çalıştırma Kılavuzu

### Bölüm 1 – Kendi Ses Kaydının Analizi
- **Klasör:** `Bolum1/`
- **Giriş dosyası:** `kendi_sesim.wav`
- **Çıkış:** 2 grafik penceresi açılır, ses hoparlörden çalınır.
- **Beklenen süre:** ~15 saniye (ses çalma süresi dahil)

### Bölüm 2 – Örnekleme İşlemleri
- **Klasör:** `Bolum2/`
- **Giriş dosyası:** `muzik.wav`
- **Çıkış:** 2 grafik penceresi açılır; `ses_down.wav` ve `ses_up.wav` üretilir.
- **Beklenen süre:** ~3 dakika (3 × 30 saniyelik ses çalma süresi dahil)
- **⚠ Signal Processing Toolbox gereklidir** (`fir1`, `filter`)
- Konsola `MSE (Orijinal vs Upsampled): 0.032288` çıktısı görünür.

### Bölüm 3 – Kuantizasyon Analizi
- **Klasör:** `Bolum3/`
- **Giriş dosyası:** `muzik.wav`
- **Çıkış:** 3 grafik penceresi açılır; `kuant_256.wav`, `kuant_32.wav`, `kuant_4.wav` üretilir.
- **Beklened süre:** ~2 dakika (3 × 30 saniyelik ses çalma süresi dahil)
- Konsola şu çıktı görünür:
  ```
  Orijinal sinyal - Max: 0.9550, Min: -0.9926
  Normalize sinyal - Max: 1.0000, Min: 0.0000
  --- Kuantizasyon MSE Karşılaştırması ---
  256 seviye (8-bit) MSE: 0.000001
   32 seviye (5-bit) MSE: 0.000087
    4 seviye (2-bit) MSE: 0.013336
  ```

### Bölüm 4 – Bozuk Ses Sinyalinin Düzeltilmesi
- **Klasör:** `Bolum4/`
- **Giriş dosyası:** `bozuk_ses.wav`
- **Çıkış:** 4 grafik penceresi açılır; `bozuk_ses_mono.wav` ve `duzeltilmis_ses.wav` üretilir.
- **Beklenen süre:** ~5 dakika (spike tespiti döngüsü + 2 × 60 saniyelik ses çalma süresi dahil)
- **⚠ Signal Processing Toolbox gereklidir** (`medfilt1`)
- Konsola şu çıktılar görünür:
  ```
  Ses dosyası bilgileri:
    Örnekleme frekansı : 44100 Hz
    Toplam örnek sayısı: 1323000
    Süre               : 60.00 saniye
  
  Tespit edilen bozuk örnek sayısı: (değişkendir)
  Medyan filtre uygulandı (pencere boyutu: 5).
  Düzeltme tamamlandı.
  ```

---

## Sık Karşılaşılan Hatalar

| Hata Mesajı | Sebebi | Çözümü |
|-------------|--------|--------|
| `Error using audioread: File not found` | Kod yanlış klasörden çalıştırılıyor | Current Folder'ı ilgili bölüm klasörüne alın |
| `Undefined function 'fir1'` | Signal Processing Toolbox kurulu değil | Toolbox'ı MATLAB Add-Ons'dan kurun |
| `Undefined function 'medfilt1'` | Signal Processing Toolbox kurulu değil | Toolbox'ı MATLAB Add-Ons'dan kurun |
| Grafik penceresi açılmıyor | Önceki çalıştırmadan kalan figürler | `close all` komutunu çalıştırın |
| Ses çıkmıyor | Sistem ses ayarı | Bilgisayarın ses seviyesini kontrol edin |

---

## Notlar

- Her `.m` dosyasının başında `clc; clear; close all;` komutu bulunmaktadır. Bu komut önceki değişkenleri ve grafikleri temizler. Bölümler birbirinden bağımsız çalışır.
- Bölüm 2 ve Bölüm 3, `muzik.wav` dosyasını bağımsız olarak okur; iki klasörde de ayrı kopyası bulunmaktadır.
- Ses çalma komutları (`sound`, `pause`) kod içinde sıralıdır; bir ses bitmeden diğeri başlamaz. Bu kasıtlıdır.
