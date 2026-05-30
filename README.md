<div align="center">

<img src="https://i.ibb.co/fwQrFP7/06bf7656-7aa1-4c50-a4b6-a8663c9015ea.png" alt="Tamag LM's Banner" width="75%"/>

<br/>

![Version](https://img.shields.io/badge/version-5.0.0-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows-cyan?style=for-the-badge&logo=windows)
![Free](https://img.shields.io/badge/free-forever-brightgreen?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-offline-orange?style=for-the-badge)
![Privacy](https://img.shields.io/badge/privacy-first-purple?style=for-the-badge)

<br/>

# 🧠 Tamag LM's — v5.0.0

### *The local AI assistant that belongs entirely to you.*
### *Tamamen size ait yerel yapay zeka asistanı.*

<br/>

**Your data. Your machine. Your rules.**  
*Verileriniz. Bilgisayarınız. Kurallarınız.*

<br/>

---

</div>

## 🇬🇧 English

> **Run state-of-the-art AI language models directly on your own computer — completely offline, with zero cloud dependency, zero subscriptions, and zero compromise on privacy.**

Tamag LM's is a fully self-contained, portable desktop application that lets you have intelligent, context-aware conversations with the world's best open-source language models — without sending a single byte of your data to any server, anywhere.

No API keys. No monthly fees. No surveillance. Just pure, local AI power.

---

### ✨ What's New in v5.0.0

Version 5 is the most significant release yet — a complete overhaul of the experience from the ground up.

| 🆕 Feature | Description |
|---|---|
| 🎬 **Animated Splash Screen** | Polished startup experience with smooth progress animation |
| 🤗 **HuggingFace Hub Integration** | Browse, search, and download GGUF models directly inside the app |
| ⬇️ **Smart Download Manager** | Pause, resume, and cancel downloads with real-time speed & ETA display |
| 💬 **Multi-Session Chat** | Manage multiple named conversations per model — like browser tabs |
| 🎨 **4 Premium Themes** | Dark Blue, Dark Green, Dark Purple, and Charcoal — all carefully crafted |
| 🌍 **Full i18n Support** | Complete Turkish & English interface, switchable in settings |
| 📊 **Advanced Statistics** | Token/s history chart, response log table, model & system info panels |
| ♻️ **Regenerate Responses** | Not happy with an answer? Regenerate with one click |
| 📋 **One-Click Copy** | Copy any message instantly from the chat |
| 🔄 **Adaptive Download Chunks** | Download speed optimizes automatically based on your connection |

---

### 🚀 Getting Started

Tamag LM's is designed to be **ready in seconds**. There is no installer, no setup wizard, no dependencies to manage.

**Just double-click and run.**

> ⚠️ **Windows SmartScreen Notice:** On first launch, Windows may display a security warning because the application is not signed with a commercial certificate. This is expected behavior for independent software. Click **"More info"** → **"Run anyway"** to proceed. The application contains no telemetry, no network calls except HuggingFace downloads you explicitly initiate, and no background processes.

---

### 📦 How to Use

**Step 1 — Get a Model**

You need a GGUF model file to chat with. You have two options:

- **From inside the app:** Click **🤗 Download Model** in the top bar. Browse or search hundreds of models directly from HuggingFace and download with a single click.
- **From your files:** If you already have a `.gguf` file, click **＋ Add GGUF** in the left panel and select it.

> 💡 **New to GGUF models?** Start with one of these crowd favorites:
> - `Llama-3.2-3B-Instruct-Q4_K_M` — Fast, lightweight, great for everyday use (1.9 GB)
> - `Mistral-7B-Instruct-v0.2-Q4_K_M` — High quality, very capable (4.4 GB)
> - `Phi-3.5-mini-instruct-Q4_K_M` — Microsoft's efficient powerhouse (2.4 GB)
>
> `Q4_K_M` quantization is the sweet spot: excellent quality with a small footprint.

**Step 2 — Load the Model**

Select your model from the left sidebar and click **▶ Load**. A progress bar will appear while the model loads into memory. This takes a few seconds depending on your hardware.

**Step 3 — Start Chatting**

Type your message and press **Enter** (or **Shift+Enter** for a new line). Watch the response stream in real time.

---

### ✨ Feature Highlights

#### 🤗 HuggingFace Hub — Built Right In
No need to open a browser. Search any model by name, browse curated popular models, view file sizes and quantization types, and download — all without leaving the app. Downloads support pause & resume, so slow connections are no problem.

#### 💬 Multi-Session Chat Management
Create unlimited named chat sessions per model. Rename them, switch between them, delete old ones. Your full conversation history is saved automatically and restored when you return.

#### 📊 Live Statistics Dashboard
Switch to the Statistics tab to see a live bar chart of tokens per second, a full log of every response with timing data, detailed model information, and real-time system resource info.

#### 🎨 Four Distinct Themes
Every pixel of the UI has been tuned for each theme. Dark Blue is the classic Tamag look. Dark Green for a terminal feel. Dark Purple for the aesthetics crowd. Charcoal for a clean, minimal workspace.

#### 🧠 System Prompt Presets
Eight built-in presets transform the assistant's personality instantly — Default, Code Assistant, Creative Writer, Concise, Teacher, Analyst, Translator, and Roleplay. Or write your own.

---

### ⚙️ Settings Reference

**Model Tab**

| Setting | Description |
|---|---|
| Context Length | How many tokens the model can hold in memory at once. Larger = better recall, more RAM. |
| CPU Threads | Threads used for inference. `-1` = automatic (recommended). |
| GPU Layers | Layers offloaded to GPU. `0` = CPU only, `-1` = full GPU, or set a number. |
| Temperature | Controls creativity. `0.0` = deterministic, `0.7` = balanced, `1.2+` = wild. |
| Top-P / Top-K | Sampling parameters. Defaults work well for most use cases. |
| Repeat Penalty | Penalizes the model for repeating itself. `1.1` is a good default. |
| Max Tokens | Maximum length of a single response. |
| Chat Format | Usually `auto` detects correctly. Change if output looks garbled. |

**Interface Tab**

| Setting | Description |
|---|---|
| Theme | Choose from 4 dark themes. Applied instantly. |
| Font Size | Adjust chat text size. |
| Stream Mode | See tokens appear one by one as they generate. |
| Auto Scroll | Automatically scroll to the latest message. |
| Show Token Count | Display token & speed stats after each response. |
| Language | Switch between Turkish and English instantly. |

---

### 💻 System Requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit | Windows 10 / 11 64-bit |
| **RAM** | 4 GB | 16 GB+ |
| **Storage** | 500 MB + model size | SSD strongly recommended |
| **CPU** | Any modern x64 | Multi-core (8+ threads) |
| **GPU** | Not required | NVIDIA CUDA for 5–10× speed boost |

> 💡 Most modern laptops handle 3B–7B models comfortably. For 13B+ models, 16 GB RAM or a dedicated GPU is recommended.

---

### 💾 Portable Mode

Tamag LM's is **fully portable**. All settings, chat histories, and downloaded models are stored in a `TamagLM_Data` folder next to the executable. Move the folder anywhere — USB drive, external disk, another PC — and everything comes with it.

---

<br/>

---

## 🇹🇷 Türkçe

> **En gelişmiş yapay zeka dil modellerini doğrudan kendi bilgisayarınızda çalıştırın — tamamen çevrimdışı, sıfır bulut bağımlılığı, sıfır abonelik, gizlilikten sıfır ödün.**

Tamag LM's, dünyanın en iyi açık kaynaklı dil modelleriyle akıllı, bağlam odaklı sohbetler yapmanızı sağlayan, tamamen bağımsız ve taşınabilir bir masaüstü uygulamasıdır — verilerinizin tek bir baytını bile herhangi bir sunucuya göndermeden.

API anahtarı yok. Aylık ücret yok. Gözetim yok. Sadece saf, yerel yapay zeka gücü.

---

### ✨ v5.0.0'daki Yenilikler

Versiyon 5, şimdiye kadarki en kapsamlı sürüm — deneyimin baştan sona eksiksiz yeniden tasarımı.

| 🆕 Özellik | Açıklama |
|---|---|
| 🎬 **Animasyonlu Açılış Ekranı** | Akıcı ilerleme animasyonuyla gösterişli başlangıç deneyimi |
| 🤗 **HuggingFace Hub Entegrasyonu** | GGUF modellerini doğrudan uygulama içinden göz atın, arayın ve indirin |
| ⬇️ **Akıllı İndirme Yöneticisi** | Gerçek zamanlı hız ve süre göstergesiyle indirmeleri duraklatın, devam ettirin, iptal edin |
| 💬 **Çok Oturumlu Sohbet** | Model başına birden fazla adlandırılmış konuşma yönetin — tarayıcı sekmesi gibi |
| 🎨 **4 Premium Tema** | Koyu Mavi, Koyu Yeşil, Koyu Mor ve Antrasit — hepsi özenle tasarlandı |
| 🌍 **Tam i18n Desteği** | Ayarlardan anında geçiş yapılabilen eksiksiz Türkçe ve İngilizce arayüz |
| 📊 **Gelişmiş İstatistikler** | Token/s geçmiş grafiği, yanıt kayıt tablosu, model ve sistem bilgisi panelleri |
| ♻️ **Yanıtı Yeniden Üret** | Yanıttan memnun değil misiniz? Tek tıklamayla yeniden üretin |
| 📋 **Tek Tıkla Kopyala** | Herhangi bir mesajı sohbetten anında kopyalayın |
| 🔄 **Uyarlanabilir İndirme Parçaları** | İndirme hızı bağlantınıza göre otomatik optimize olur |

---

### 🚀 Başlarken

Tamag LM's **saniyeler içinde hazır** olacak şekilde tasarlanmıştır. Kurulum yok, kurulum sihirbazı yok, yönetilecek bağımlılık yok.

**Sadece çift tıklayıp çalıştırın.**

> ⚠️ **Windows SmartScreen Bildirimi:** İlk başlatmada, uygulama ticari bir sertifikayla imzalanmadığı için Windows bir güvenlik uyarısı gösterebilir. Bu bağımsız yazılımlar için beklenen bir davranıştır. Devam etmek için **"Daha fazla bilgi"** → **"Yine de çalıştır"** seçeneğine tıklayın. Uygulama hiçbir telemetri, sizin açıkça başlattığınız HuggingFace indirmeleri dışında ağ çağrısı ve arka plan işlemi içermez.

---

### 📦 Nasıl Kullanılır

**1. Adım — Model Edinin**

Sohbet etmek için bir GGUF model dosyasına ihtiyacınız var. İki seçeneğiniz var:

- **Uygulama içinden:** Üst çubukta **🤗 Model İndir**'e tıklayın. HuggingFace'den yüzlerce modele doğrudan göz atın veya aratın, tek tıklamayla indirin.
- **Dosyalarınızdan:** Zaten bir `.gguf` dosyanız varsa sol panelde **＋ GGUF Ekle**'ye tıklayın ve seçin.

> 💡 **GGUF modellerine yeni misiniz?** Bu popüler modellerle başlayın:
> - `Llama-3.2-3B-Instruct-Q4_K_M` — Hızlı, hafif, günlük kullanım için harika (1,9 GB)
> - `Mistral-7B-Instruct-v0.2-Q4_K_M` — Yüksek kaliteli, çok yetenekli (4,4 GB)
> - `Phi-3.5-mini-instruct-Q4_K_M` — Microsoft'un verimli güç merkezi (2,4 GB)
>
> `Q4_K_M` quantizasyonu en ideal nokta: küçük bir ayak izi ile mükemmel kalite.

**2. Adım — Modeli Yükleyin**

Sol kenar çubuğundan modelinizi seçin ve **▶ Yükle**'ye tıklayın. Model belleğe yüklenirken bir ilerleme çubuğu görünecektir. Bu, donanımınıza bağlı olarak birkaç saniye sürer.

**3. Adım — Sohbete Başlayın**

Mesajınızı yazın ve **Enter**'a basın (yeni satır için **Shift+Enter**). Yanıtın gerçek zamanlı olarak akmasını izleyin.

---

### ✨ Özellik Öne Çıkanları

#### 🤗 HuggingFace Hub — Uygulama İçine Gömülü
Tarayıcı açmanıza gerek yok. Herhangi bir modeli isimle aratın, özenle seçilmiş popüler modellere göz atın, dosya boyutlarını ve quantizasyon türlerini görün ve indirin — uygulamadan çıkmadan. İndirmeler duraklatma ve devam ettirmeyi destekler, yani yavaş bağlantılar hiç sorun değil.

#### 💬 Çok Oturumlu Sohbet Yönetimi
Model başına sınırsız adlandırılmış sohbet oturumu oluşturun. Yeniden adlandırın, aralarında geçiş yapın, eskileri silin. Tüm konuşma geçmişiniz otomatik olarak kaydedilir ve geri döndüğünüzde geri yüklenir.

#### 📊 Canlı İstatistik Paneli
Canlı bir saniye başına token çubuğu grafiği, zamanlama verileriyle her yanıtın tam kaydı, ayrıntılı model bilgisi ve gerçek zamanlı sistem kaynak bilgisi görmek için İstatistikler sekmesine geçin.

#### 🎨 Dört Farklı Tema
Kullanıcı arayüzünün her pikseli her tema için ayarlandı. Koyu Mavi klasik Tamag görünümü. Koyu Yeşil terminal hissi için. Koyu Mor estetik meraklıları için. Antrasit temiz, minimal bir çalışma alanı için.

#### 🧠 Sistem Promptu Presetleri
Sekiz yerleşik preset asistanın kişiliğini anında dönüştürür — Varsayılan, Kod Asistanı, Yaratıcı Yazar, Kısa & Net, Öğretmen, Analist, Çevirmen ve Rol Yapma. Ya da kendinizinkini yazın.

---

### ⚙️ Ayarlar Referansı

**Model Sekmesi**

| Ayar | Açıklama |
|---|---|
| Bağlam Uzunluğu | Modelin aynı anda bellekte tutabileceği token sayısı. Büyük = daha iyi hafıza, daha fazla RAM. |
| CPU Thread | Çıkarım için kullanılan thread sayısı. `-1` = otomatik (önerilir). |
| GPU Katmanları | GPU'ya aktarılan katmanlar. `0` = yalnızca CPU, `-1` = tam GPU veya bir sayı girin. |
| Temperature | Yaratıcılığı kontrol eder. `0.0` = deterministik, `0.7` = dengeli, `1.2+` = yaratıcı. |
| Top-P / Top-K | Örnekleme parametreleri. Varsayılanlar çoğu kullanım durumu için uygundur. |
| Tekrar Cezası | Modelin kendini tekrar etmesini cezalandırır. `1.1` iyi bir varsayılandır. |
| Maks. Token | Tek bir yanıtın maksimum uzunluğu. |
| Sohbet Formatı | Genellikle `auto` doğru algılar. Çıktı bozuksa değiştirin. |

**Arayüz Sekmesi**

| Ayar | Açıklama |
|---|---|
| Tema | 4 koyu tema arasından seçin. Anında uygulanır. |
| Font Boyutu | Sohbet metin boyutunu ayarlayın. |
| Akış Modu | Tokenların oluşturulurken birer birer belirdiğini görün. |
| Otomatik Kaydır | En son mesaja otomatik olarak kaydırır. |
| Token Sayısını Göster | Her yanıttan sonra token ve hız istatistiklerini göster. |
| Dil | Türkçe ve İngilizce arasında anında geçiş yapın. |

---

### 💻 Sistem Gereksinimleri

| | Minimum | Önerilen |
|---|---|---|
| **İşletim Sistemi** | Windows 10 64-bit | Windows 10 / 11 64-bit |
| **RAM** | 4 GB | 16 GB+ |
| **Depolama** | 500 MB + model boyutu | SSD güçlü tavsiye edilir |
| **İşlemci** | Herhangi bir modern x64 | Çok çekirdekli (8+ thread) |
| **GPU** | Gerekli değil | NVIDIA CUDA ile 5–10× hız artışı |

> 💡 Modern dizüstü bilgisayarların çoğu 3B–7B modelleri rahatça çalıştırır. 13B+ modeller için 16 GB RAM veya özel GPU önerilir.

---

### 💾 Taşınabilir Mod

Tamag LM's **tamamen taşınabilir**. Tüm ayarlar, sohbet geçmişleri ve indirilen modeller, yürütülebilir dosyanın yanındaki bir `TamagLM_Data` klasöründe saklanır. Klasörü istediğiniz yere taşıyın — USB sürücü, harici disk, başka bir PC — ve her şey beraberinde gelir.

---

<br/>

<div align="center">

---

*Made with ❤️ by* **Ugur Turker Kebeci** *from* **Tamag Union**

*Privacy-first AI, running on your terms.*  
*Gizliliğinize saygılı yapay zeka, sizin koşullarınızda çalışır.*

---

</div>
