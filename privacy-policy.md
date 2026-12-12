# SHAOSE — File & Virus Security Center (v3.3.1.0)

SHAOSE is a 100% offline, native Windows 10 and Windows 11 security station, file/folder lock unlocker, local virus scanner, photo privacy cleaner, program uninstaller, and damaged file repair suite built with .NET 10 LTS and WPF.

## Publisher & Architecture Overview
- **Publisher / Developer:** ALLAHVERDİ CAN
- **Microsoft Store Package Identity:** `ALLAHVERDCAN.SHAOSE`
- **Publisher ID:** `CN=80F86ABB-4ABB-4524-A032-0CE77FF05712`
- **Package Version:** `3.3.1.0`
- **Architecture:** Windows 10 / Windows 11 x64 Native Desktop Application (`.NET 10 LTS`, `UseWPF=true`)
- **Official YouTube Channel:** https://www.youtube.com/@ALLAHVERDICAN

## Core Features
- **Simple Mode Security Station:** 2-column drag-and-drop file/folder triage, command-line "Open With" support, one-click Quick System Scan, and one-click Downloads folder virus scan.
- **Module 1 — Locked File & Folder Unlocker:** Detects apps holding files or folders via Windows Restart Manager (`rstrtmgr.dll`), safely unlocks handles, schedules stubborn system locks for deletion on restart (`MoveFileExW`), removes 260+ char paths (`\\?\`), and provides transparent full-file or fast 32 MB 3-pass shredding.
- **Module 2 — Virus & Security Scanner:** Runs Quick System Scans (`-ScanType 1` / `Start-MpScan`), Downloads scans, and single-file checks via local Windows Defender (`MpCmdRun.exe`) with full cancellation support, verifies X.509 digital publishers, and catches hidden double-extension / RTLO spoofing.
- **Module 3 — Program Uninstaller & Leftover Cleaner:** Side-by-side 64-bit/32-bit app uninstaller and system-protected orphan leftover cleaner (`AppData`, `LocalAppData`, `ProgramData`) moving folders safely to the Windows Recycle Bin.
- **Module 4 — Photo Privacy & Damaged File Repair:** Strips hidden GPS/EXIF/XMP metadata from JPEG, PNG, and WebP photos non-destructively, repairs damaged JPEG/PNG/MP4 headers, and rescues intact files from damaged ZIP/Office archives.

## Privacy Policy / Gizlilik Politikası
- **Effective Date / Yürürlük Tarihi:** December 2026 / Aralık 2026
- **Application Name / Uygulama Adı:** SHAOSE (`ALLAHVERDCAN.SHAOSE`)
- **Publisher / Yayıncı:** ALLAHVERDİ CAN (`CN=80F86ABB-4ABB-4524-A032-0CE77FF05712`)

### 1. Zero Data Collection & 100% Local Processing (English)
- **No Personal Data Collected:** SHAOSE does not collect, transmit, store, rent, or share any personal information, files, file names, cryptographic hashes, directory structures, hardware identifiers, IP addresses, or usage telemetry.
- **100% Offline Execution:** All file handle unlocking (`rstrtmgr.dll`), scheduled reboot deletion (`MoveFileExW`), file shredding, cryptographic hashing, local Windows Defender scanning (`MpCmdRun.exe`), photo metadata stripping, program uninstallation, and Recycle Bin operations run 100% locally on the user's Windows device.
- **No Cloud or Third-Party SDKs:** SHAOSE contains zero third-party analytics SDKs, zero advertising trackers, and zero background network services. The only external link opens the developer's official YouTube channel (`https://www.youtube.com/@ALLAHVERDICAN`) when explicitly clicked by the user.
- **Local Diagnostic Logs:** Recoverable diagnostic events are written exclusively to `%LOCALAPPDATA%\SHAOSE_Data\shaose_diagnostics.log` (capped at 512 KB with automatic rotation), with user profile paths sanitized as `%USERPROFILE%`. These logs never leave your device.

### 2. Sıfır Veri Toplama ve %100 Yerel Çalışma İlkeleri (Türkçe)
- **Kişisel Veri Toplanmaz:** SHAOSE hiçbir kişisel veriyi, dosya içeriğini, dosya adını, kriptografik özeti, klasör yapısını, donanım kimliğini veya kullanım istatistiğini toplamaz, saklamaz, uzak bir sunucuya göndermez ve üçüncü taraflarla paylaşmaz.
- **%100 Çevrimdışı (Offline) Mimari:** Kilit açma (`rstrtmgr.dll`), yeniden başlatmada silme (`MoveFileExW`), güvenli parçalama, kriptografik özet hesaplama, yerel Windows Defender taraması (`MpCmdRun.exe`), fotoğraf gizlilik temizliği, program kaldırma ve Geri Dönüşüm Kutusu işlemleri tamamen %100 yerel olarak kullanıcının kendi bilgisayarında gerçekleşir.
- **Üçüncü Taraf İzleyici Yoktur:** Uygulama içinde hiçbir reklam ağı, analitik kütüphanesi veya arka plan internet bağlantısı bulunmaz. Yalnızca kullanıcı kendi isteğiyle üst bardaki YouTube butonuna tıkladığında varsayılan tarayıcıda geliştiricinin resmi YouTube kanalı (`https://www.youtube.com/@ALLAHVERDICAN`) açılır.
- **Yerel Hata Günlüğü:** Olası uygulama içi tanı kayıtları `%USERPROFILE%` maskelemesiyle yalnızca kullanıcının bilgisayarındaki `%LOCALAPPDATA%\SHAOSE_Data\shaose_diagnostics.log` dosyasında (512 KB sınırıyla) tutulur ve cihaz dışına asla çıkmaz.

## Contact / İletişim
- **Publisher / Yayıncı:** ALLAHVERDİ CAN
- **Official Channel / Resmi Kanal:** https://www.youtube.com/@ALLAHVERDICAN
