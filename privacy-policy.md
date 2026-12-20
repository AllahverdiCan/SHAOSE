# Gizlilik Politikası / Privacy Policy — SHAOSE

| Parametre / Field | Değer / Value |
| :--- | :--- |
| **Uygulama Adı / Application Name** | SHAOSE |
| **Package/Identity/Name** | `ALLAHVERDCAN.SHAOSE` |
| **Package/Identity/Publisher** | `CN=80F86ABB-4ABB-4524-A032-0CE77FF05712` |
| **Package/Properties/PublisherDisplayName** | `ALLAHVERDİ CAN` |
| **Yayıncı / Publisher** | ALLAHVERDİ CAN |
| **Yürürlük Tarihi / Effective Date** | Aralık 2026 / December 2026 |

## 1. TÜRKÇE — Gizlilik ve Kişisel Verilerin Korunması Politikası

### 1.1. Temel İlke
**SHAOSE**, hiçbir kişisel veriyi, dosya içeriğini, dosya adını, kriptografik özeti, klasör yapısını, donanım kimliğini, IP adresini veya kullanım telemetrisini toplamaz, kaydetmez, izlemez ya da herhangi bir uzak sunucuya aktarmaz[cite: 63, 99].

### 1.2. %100 Yerel ve Çevrimdışı İşleme
Tüm işlemler doğrudan kullanıcının kendi Windows cihazında çalışır:
* **Kilit Açma ve Yok Etme:** Dosya/klasör kilit tespiti (`rstrtmgr.dll`), Geri Dönüşüm Kutusu'na taşıma, yeniden başlatmada silme (`MoveFileExW`) ve 3 aşamalı güvenli parçalama yerel olarak yürütülür[cite: 63, 99].
* **Virüs ve İmza Denetimi:** Yerel Windows Defender (`MpCmdRun.exe`) taramaları, X.509 / Authenticode doğrulamaları, hash (MD5/SHA-1/SHA-256) ve entropi analizleri cihaz dışına veri çıkarmadan yapılır[cite: 58, 63, 99].
* **Program ve Artık Temizliği:** Yüklü uygulama listesi ve korumalı artık klasör taraması/temizliği yerel olarak gerçekleştirilir[cite: 59, 63, 99].
* **Gizlilik ve Dosya Kurtarma:** JPEG, PNG ve WebP fotoğraflardaki GPS/EXIF/XMP meta verilerinin temizlenmesi, medya başlık onarımı ve bozuk arşiv kurtarma işlemleri yerel kopyalar üzerinde çalışır[cite: 57, 63, 99].

### 1.3. Üçüncü Taraf İzleyiciler ve Dış Bağlantılar
Uygulama içinde reklam SDK'sı, analitik izleyici veya arka plan ağ servisi bulunmaz[cite: 63, 99]. Tek dış bağlantı, yalnızca kullanıcı açıkça tıkladığında varsayılan tarayıcıda açılan resmi YouTube kanalıdır (`[https://www.youtube.com/@ALLAHVERDICAN](https://www.youtube.com/@ALLAHVERDICAN)`)[cite: 63, 99].

### 1.4. Yerel Tanı Günlüğü ve İletişim
Olası tanı kayıtları `%USERPROFILE%` ve `%USERNAME%` maskelemesiyle yalnızca `%LOCALAPPDATA%\SHAOSE_Data\shaose_diagnostics.log` dosyasında (512 KB sınırıyla, otomatik döndürmeli) tutulur[cite: 62, 63, 99].
* **Yayıncı:** ALLAHVERDİ CAN (`CN=80F86ABB-4ABB-4524-A032-0CE77FF05712`)[cite: 63, 99]
* **Resmi Kanal:** [https://www.youtube.com/@ALLAHVERDICAN](https://www.youtube.com/@ALLAHVERDICAN)[cite: 63, 99]

## 2. ENGLISH — Privacy & Data Protection Policy

### 2.1. Core Commitment
**SHAOSE** does not collect, store, transmit, rent, track, or share any personal data, file contents, file names, cryptographic hashes, directory trees, hardware identifiers, IP addresses, or telemetry with external servers or third parties[cite: 63, 99].

### 2.2. 100% Local & Offline Execution
All capabilities run strictly on the user's Windows device:
* **Handle Unlocking & Shredding:** Restart Manager (`rstrtmgr.dll`) lock detection, Recycle Bin moves, reboot deletion (`MoveFileExW`), and 3-pass shredding execute locally[cite: 63, 99].
* **Threat & Signature Checks:** Local Windows Defender (`MpCmdRun.exe`) scans, X.509 / Authenticode checks, MD5/SHA-1/SHA-256 hashing, and entropy analysis never leave the machine[cite: 58, 63, 99].
* **Uninstaller & Leftover Cleanup:** Program removal and protected leftover scanning/cleanup operate strictly locally[cite: 59, 63, 99].
* **Privacy & File Rescue:** GPS/EXIF/XMP metadata stripping (JPEG, PNG, WebP), streaming media header repair, and archive recovery operate on local copies[cite: 57, 63, 99].

### 2.3. Zero Trackers & External Links
There are no third-party analytics SDKs, ad trackers, or background network services[cite: 63, 99]. The only external link opens the official YouTube channel (`[https://www.youtube.com/@ALLAHVERDICAN](https://www.youtube.com/@ALLAHVERDICAN)`) when explicitly clicked by the user[cite: 63, 99].

### 2.4. Local Diagnostics & Contact
Recoverable diagnostic logs are written solely to `%LOCALAPPDATA%\SHAOSE_Data\shaose_diagnostics.log` (512 KB cap with automatic rotation and `%USERPROFILE%` / `%USERNAME%` redaction)[cite: 62, 63, 99].
* **Publisher:** ALLAHVERDİ CAN (`CN=80F86ABB-4ABB-4524-A032-0CE77FF05712`)[cite: 63, 99]
* **Official Channel:** [https://www.youtube.com/@ALLAHVERDICAN](https://www.youtube.com/@ALLAHVERDICAN)[cite: 63, 99]
