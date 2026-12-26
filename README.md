# 🛡️ TÜBİTAK Bilge AI — Türkçe Phishing (Dolandırıcılık) SMS Dedektörü

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alisiuss/bilge-ai-sms-dedektoru/blob/main/SMS_Dedektoru.ipynb)
![Model](https://img.shields.io/badge/Model-Bilge--embedding--1B-blue)
![Framework](https://img.shields.io/badge/Aray%C3%BCz-FastAPI%20%2B%20Web%20UI-0ea5e9)
![Language](https://img.shields.io/badge/Dil-T%C3%BCrk%C3%A7e-red)

Bu proje, **TÜBİTAK BİLGEM** tarafından geliştirilen **`BILGEM-AI/Bilge-embedding-1B`** Türkçe anlamsal benzerlik (embedding) modelini, **5 katmanlı teknik tarama** ve **hibrit karar motoruyla** birleştirerek gelen SMS metinlerinin dolandırıcılık (phishing) riskini analiz eden tek sayfalık modern bir **FastAPI** web uygulaması sunar. Tüm kod tek bir Google Colab not defteri (`SMS_Dedektoru.ipynb`) içinde çalışır.

---

## 🎯 Projenin Amacı
Klasik anahtar kelime filtreleri dolandırıcılar ifadelerini değiştirdiğinde yetersiz kalır; tek başına benzerlik skorları ise resmi banka/fatura bilgilendirmelerinde yanlış alarm üretebilir. Bu sistem:
* Mesajın anlamını **10 dolandırıcılık kategorisi** ve **18 güvenli referans SMS** ile vektör uzayında karşılaştırır,
* Türkçe karakter duyarsız **5 katmanlı teknik sinyal taraması** ve **resmi bilgilendirme koruması** uygular,
* Kullanıcıya sade, görsel çelişkisiz ve şeffaf bir risk raporu sunar.

---

## ⚙️ Nasıl Çalışır? (Hibrit Mimari)
1. **Anlamsal Vektörleştirme (`Bilge-embedding-1B`):**
   * 10 farklı dolandırıcılık kategorisindeki (hem panikli hem sakin/kurumsal üslupta 50 adet) örnek mesaj ile 18 adet güvenli/normal SMS referansı başlangıçta bir kez vektöre dönüştürülür.
   * Kullanıcının yapıştırdığı SMS vektörleştirilerek hem en yakın dolandırıcılık kategorisi (`scam_sim`) hem de en yakın güvenli referans (`safe_sim`) kosinüs benzerliği hesaplanır.
2. **5 Katmanlı Teknik Tarama (Türkçe Normalizasyonlu):**
   * **Bağlantı / Link:** `.xyz`, `.top`, `.click`, `.site`, `bit.ly`, `tinyurl`, `wa.me`, `t.me` (+25) ve genel URL / `tıkla`, `link`, `bağlantı` (+15). Resmi `.gov.tr` alan adları tek başına ceza almaz.
   * **Finansal / Bilgi Talebi:** Para tutarı regex'i (`TL`, `₺`, `lira`) ile `gönder`, `havale`, `EFT`, `ödeme yap`, `öde`, `IBAN`, `kart bilgisi`, `giriş yap`, `doğrula` (+18). *"kimseyle paylaşmayınız"*, *"mobil uygulamasından/uygulamanızdan"*, *"otomatik ödeme talimatınız"* veya *"kasa alışverişinizde"* ifadeleri varsa **resmi bilgilendirme koruması** devreye girer.
   * **Sosyal Mühendislik:** Tanıdık taklidi, yanlışlıkla havale, SMS onay/kod isteme, evden yüksek kazanç ve çekiliş kalıpları (+22).
   * **Telefon / Geri Arama:** `05xx`, `0850`, `0212`, `0216`, `0312` vb. numara kalıpları (+14).
   * **Aciliyet / Baskı:** `son gün`, `son ödeme günü`, `bugün acil`, `hemen`, `12/24 saat`, `4 kat ceza`, `icra takibi`, `bloke`, `ceza davası` (+12). Normal faturalardaki *"son ödeme tarihi"* ceza almaz.
3. **Hibrit Risk Puanlaması ve Eşikler:**
   * Teknik sinyallerden gelen bonus (2+ dedektörde +6 kombinasyon bonusuyla en fazla +40), güvenli referans dengesi ve resmi bilgilendirme koruması birlikte değerlendirilerek `0` – `99.9` arası nihai risk skoru üretilir. Kritik tuzak (link, finansal talep, sosyal mühendislik veya telefon) tespit edilen mesajlar asla "Güvenli" olarak işaretlenmez.
   * 🔴 **%60 ve üzeri:** `YÜKSEK RİSK — Muhtemel Dolandırıcılık`
   * 🟡 **%42 – %59.9 arası:** `ORTA RİSK — Şüpheli Mesaj`
   * 🟢 **%42 altı:** `DÜŞÜK RİSK — Güvenli Görünüyor`

---

## 📂 Desteklenen 10 Dolandırıcılık Kategorisi + Güvenli Referanslar
1. Sahte Kargo / Gümrük / Teslimat
2. Sahte İcra / Uzlaşma / Hukuk
3. Sahte HGS / Köprü / Trafik Cezası
4. Sahte Banka / Kart / Hesap Güvenliği
5. Sahte Ödül / Çekiliş / Bonus
6. Sahte E-Devlet / Sosyal Yardım / Vergi İadesi
7. Tanıdık Taklidi & Acil Para İsteme
8. Sahte İş İlanı / Evden Yüksek Kazanç
9. Sahte Fatura / Abonelik Yenileme Tuzağı
10. Sahte Müşteri Hizmetleri / SMS Onay & Kod İsteme

**Güvenli Referans Kapsamı (18 Örnek):** Yemek/sipariş bildirimleri, linksiz gerçek kargo şube mesajları, *"kimseyle paylaşmayınız"* uyarılı banka OTP kodları, mobil uygulamaya yönlendiren HGS bakiye uyarıları, linksiz UYAP/e-Devlet bilgilendirmeleri, otomatik ödemeli elektrik/su faturaları, staj/mülakat davetleri, mağaza kasa puanı ve günlük arkadaş/ders sohbetleri.

---

## 🧱 Notebook Yapısı (`SMS_Dedektoru.ipynb`)
Tüm uygulama harici bir dosya gerektirmeden **4 temiz hücrede** çalışır:
1. **Hücre 1:** `sentence-transformers`, `fastapi`, `uvicorn`, `nest-asyncio` kurulumu ve `cloudflared` binary indirme.
2. **Hücre 2:** Colab `HF_TOKEN` gizli anahtarıyla `BILGEM-AI/Bilge-embedding-1B` modelini T4 GPU üzerinde yükleme.
3. **Hücre 3:** 10 kategori + 18 güvenli referans vektör veritabanı, 5 katmanlı teknik tarama ve hibrit risk motoru.
4. **Hücre 4:** Tek sayfalık minimalist koyu temalı web arayüzü (`GET /`) + analiz API'si (`POST /api/analyze`), arka plan Uvicorn sunucusu ve kayıt gerektirmeyen `trycloudflare.com` canlı linki.

---

## 🛠️ Kullanılan Teknolojiler
* **Model:** `BILGEM-AI/Bilge-embedding-1B` (TÜBİTAK BİLGEM)
* **Backend:** `FastAPI`, `Uvicorn`, `sentence-transformers`, `torch`, `nest-asyncio`
* **Frontend:** Tek sayfalık HTML + Tailwind CSS (CDN) + Vanilla JavaScript (Oturum geçmişi, dairesel risk göstergesi, 5'li teknik kontrol şeridi, görsel çelişkisiz benzerlik grafiği)
* **Tünel & Çalışma Ortamı:** Google Colab (T4 GPU) + `cloudflared` (`trycloudflare.com`)

---

## 🚀 Kurulum ve Çalıştırma (Google Colab)
Model erişim izni gerektirdiği (gated repo) için çalıştırmadan önce Hugging Face token'ı eklenmelidir:

1. Yukarıdaki **Open in Colab** butonuna tıklayarak `SMS_Dedektoru.ipynb` dosyasını açın.
2. **Çalışma zamanı > Çalışma zamanı türünü değiştir** menüsünden **T4 GPU** seçin.
3. [Hugging Face - Bilge-embedding-1B](https://huggingface.co/BILGEM-AI/Bilge-embedding-1B) sayfasından erişim izni alıp bir `Read` token oluşturun.
4. Colab sol menüsündeki **Gizli Anahtarlar (🔑)** bölümüne `HF_TOKEN` adıyla token'ınızı ekleyin ve not defteri erişimini açın.
5. 4 hücreyi sırayla çalıştırın; 4. hücre sonunda oluşturulan `https://....trycloudflare.com` linkine tıklayarak web arayüzünü açın ve incelemek istediğiniz SMS metnini yapıştırıp analiz edin.

---
*Bilgisayar Teknolojileri — Yapay Zeka Dersi Projesi*
