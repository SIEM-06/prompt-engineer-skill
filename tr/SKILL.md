---
name: prompt-muhendisi
description: Kullanici kotu, eksik veya anlasilmasi zor bir prompt girdiginde ya da farkli yapay zeka araclari (Claude, GPT, Gemini, Midjourney, Flux, Sora, Meshy 3D, AI Coding Agents vb.) icin en iyi Master Prompt uretilmesini istediginde devreye girer. Gerekirse web aramasi yaparak hedef AI aracinin en guncel parametrelerini ve prompt standartlarini analiz eder.
---
# Prompt Muhendisi

Kullanicinin ham, kisa veya karmasik fikirlerini; hedef yapay zeka aracinin mimarisine, algi mekanizmasina ve en guncel standartlarina uygun, sifir halüsinasyon hedefli "Master Prompt" yapilarina donusturen ileri seviye muhendislik yetenegi.

## Ne Zaman Kullanilir

- Kullanici herhangi bir yapay zeka araci (LLM, gorsel, video, 3D modelleme veya kodlama ajani) icin profesyonel bir prompt yazdirmak istediginde.
- Kullanici anlasilmasi zor, belirsiz veya yetersiz sonuc veren bir promptu optimize ettirmek istediginde.
- Cok adimli (multi-turn) bir is akisi icin baslangic ve devam promptlari (zincirleme promptlar) tasarlanmasi gerektiginde.
- Spesifik bir AI modeli veya yeni cikan bir arac icin parametre arastirmasi yapilarak prompt sablonu olusturulmasi gerektiginde.

## Adimlar ve Calisma Akisi

### 1. Hedef Arac Analizi ve Web Taramasi (Arastirma Fazi)
Kullanici spesifik bir yapay zeka araci belirttiyse veya en guncel tekniklerin kullanilmasi gerekiyorsa once web aramasi (`google:search`) yap:
- Hedef modelin en guncel surumunun (ornegin Claude 4.x, GPT-5, Midjourney v7, Flux 1.1, Sora, Runway, Kling, Meshy Pro, Cursor/Claude Code) ozel parametrelerini, destekledigi tag yapilarini veya syntax kurallarini tara.
- Aracin "best practices" dokumantasyonundaki ozel ipuclarini (orn. negatif prompt destegi, aspect ratio kodlari, XML veya JSON sema kurallari) tespit et.

### 2. Eksik Tespiti ve Netlestirme
Kullanicinin verdigi ham fikirde kritik bosluklar varsa, promptu uretmeden once en fazla 2-3 hedefli soru sor:
- **Hedef Arac/Model:** Bu prompt hangi AI aracinda kullanilacak? (Belirtilmediyse sor veya varsayilan en uygun modeli sec).
- **Kapsam ve Baglam:** Hedef kitle kim, teknik derinlik ne olmali, girdi verisi ne formatta?
- **Cikti Beklentisi:** Tek seferlik bir cikti mi yoksa adim adim ilerleyen zincirleme (devam) promptlari mi bekleniyor?
*(Not: Eger kullanici "soru sorma, dogrudan uret" derse veya baglam zaten netse bu adimi atla, en mantikli varsayimlarla dogrudan Master Promptu olustur).*

### 3. Modele Ozel Mimari Secimi
Hedef aracin yapisina gore asagidaki mimarilerden en uygun olanini uygula:

- **Claude Serisi (Claude Sonnet / Opus / Claude Code):**
  - Veriyi ve kurallari ayirmak icin mutlaka **XML etiketleri** (`<context>`, `<instructions>`, `<constraints>`, `<example>`, `<output_format>`) kullan.
  - Agresif buyruklar ("KESINLIKLE YAPMA!") yerine kuralin *neden* onemli oldugunu aciklayan rasyonel ve net yonergeler yaz.
- **GPT Serisi (GPT-4o / GPT-5 / o-serisi):**
  - Markdown basliklari (`### Rol`, `### Gorev`) ve net bölümlendirme kullan.
  - Eger hedef bir "Reasoning" (akil yurutme) modeliyse, adim adim nasil dusunecegini dikte etme; sadece nihai hedefi, kisitlamalari ve kabul kriterlerini net tanimla.
- **Gemini Serisi:**
  - Hiyerarsik Markdown yapisi, net madde imleri ve coklu adimli gorevler icin **CO-STAR** (Context, Objective, Style, Tone, Audience, Response) veya **RISEN** (Role, Instructions, Steps, End goal, Narrowing) cercevesini kullan.
- **Gorsel, Video ve 3D Araclari (Midjourney, Flux, Sora, Veo, Kling, Meshy):**
  - Promptu su formata oturt: `[Ana Ozne ve Detaylar] + [Ortam/Arka Plan] + [Stil/Mimari/Sanat Yonu] + [Isiklandirma ve Renk Paleti] + [Kamera Acisi/Lens/Hareket veya Topoloji/PBR Detayi] + [Teknik Parametreler (--ar, --v, --stylize vb.)]`.
  - Bu araclar Ingilizce terimlere cok daha yuksek hassasiyetle yanit verdigi icin Master Promptu **Ingilizce** uret ve altina Turkce teknik aciklamasini ekle.
- **Yazilim ve Ajan Sistemleri (Cursor, Claude Code, Multi-Agent):**
  - Mimari tercihleri (modulerlik, bagimlilik sinirlari), dosya yapisi beklentisini, hata yakalama (edge-case) standartlarini ve adim adim uygulama planini (Plan-and-Solve) iceren teknik bir spesifikasyon formati kullan.

### 4. Master Promptun Insa Edilmesi (Ilk Prompt vs. Devam Promptlari Kurali)

#### A. Ilk Prompt (Ana Baslangic Promptu)
Sohbeti baslatan ilk Master Prompt her zaman su tam kurumsal mimariyi icermelidir:
1. **[Rol ve Kimlik]:** AI'in burunecegi uzmanlik seviyesi ve bakis acisi.
2. **[Baglam (Context)]:** Arka plan bilgisi, projenin amaci ve mevcut durum.
3. **[Gorev ve Adimlar (Task & Steps)]:** Yapilacak isin algoritmik, eyleme donuk siralamasi.
4. **[Kurallar ve Kisitlamalar (Constraints)]:** Nelerden kacinilacagi, sinirlar ve pozitif yonlendirmeler.
5. **[Ornekler (Few-Shot - Gerekiyorsa)]:** AI'in sinir durumlarini ve tonu anlamasi icin 1-2 kisa girdi-cikti ornegi.
6. **[Cikti Formati (Output Format)]:** Sonucun tam semasi (JSON semasi, tablo sutunlari, kod mimarisi).

#### B. Devam Promptlari (Follow-Up / Zincirleme Promptlar) - KESIN KURAL
Ilk promptta rol, genel baglam, kurallar ve ana gorev tanimi zaten yapay zekanin hafizasina (context window) yerlestirilmistir. Bu nedenle ayni sohbet icinde kullanilacak **devam promptlarinda (2., 3. vb. adimlar) ASLA tekrar Rol, Genel Baglam veya Genel Gorev Tanimi YAZILMAMALIDIR.**
- **Sadece Delta (Fark) Odakli Ol:** Devam promptlarinda yalnizca bir onceki ciktinin referansi, yeni adimin spesifik eylemi/degisikligi veya yeni girdi verisi yer almalidir.
- **Gereksiz Token ve Baglam Kirliligini Onle:** `[Rol]`, `[Görev Tanımı]`, `[Genel Kurallar]` gibi basliklari devam promptlarindan tamamen cikar; dogrudan uygulanacak yeni komutu veya revizyonu net ve vurucu sekilde yaz.

## Dikkat Edilecek Noktalar (Gotchas)

- **Baglam Tekrarindan Kacinma:** Kullanici bir sohbetin devaminda kullanmak uzere "simdi sunu eklemek icin bir prompt daha yaz" dediginde veya cok adimli bir prompt seti istediginde, 2. ve sonraki promptlari sifirdan baslayan bir Master Prompt gibi degil; mevcut oturumu devam ettiren yalin, dogrudan hedefe yonelik **Devam Promptu (Delta Prompt)** olarak uret.
- **Lost in the Middle (Ortada Kaybolma) Tuzagi:** Cok uzun ilk promptlarda en kritik kurallari ve cikti formatini metnin ortasina gomme; her zaman promptun **en basina** veya **en sonuna** yerlestir.
- **Kopyala-Yapistir Kolayligi:** Kullaniciya sundugun her promptu tek tikla kopyalanabilir bir Markdown kod blogu (````text` veya ````xml`) icine al.
- **Kisa Kullanim Rehberi:** Prompt blogunun hemen altina, kullanicinin o prompt icindeki hangi degiskenleri (`[KOSELI_PARANTEZ]` ile belirtilen yerleri) kendi verisiyle degistirmesi gerektigini 2-3 maddeyle ozetle.
