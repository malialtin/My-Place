# Home Assistant Otomasyon Denetim, Optimizasyon ve Tüm Ev Öneri Raporu

**Sunucu:** `http://192.168.1.10:8123` · **Yapı:** 4 Kat (`Kat 0–3`), 17 Alan, 449 Cihaz Kaydı, 1.420 Aktif Varlık  
**İncelenen Otomasyon & Senaryo:** 45 Otomasyon (`42 Aktif`, `3 Pasif`) + 1 Script + 1 Sahne + 3 Mevcut Blueprint

> [!CAUTION]
> **En Kritik Güvenlik Tespiti — Su Kaçağı Koruması Eksik:** Evinizde **7 adet Shelly Flood G4 su kaçak sensörü** ve Teknik Oda'da **motorlu ana su vanası** (`valve.teknik_oda_su_vanasi`) aktif olarak kurulu olmasına rağmen, kaçak anında vanayı kapatan veya bildirim gönderen **hiçbir Home Assistant otomasyonu bulunmuyor**. Hazırlanan yeni pakette bu otomasyon 1 numaralı öncelikle kullanıma hazırlandı.

---

## 1. Yönetici Özeti ve Hedef Mimari

Mevcut 45 otomasyon incelendiğinde sistemin zaman içinde deneme-yanılma ile büyüdüğü; aynı ışığı veya panjuru yöneten birden fazla otomasyonun birbiriyle çakıştığı, kriptik `device_id` karmaları ve `exclude` (hariç tutma) listeleri yüzünden okunabilirliğin düştüğü görülmüştür.

```mermaid
flowchart LR
    subgraph Mevcut["Mevcut Durum (45 Otomasyon + 1 Script)"]
        M1["9x Tekil Zamanla Kapatma"]
        M2["8x Çakışan Hareket / Kapı Işığı"]
        M3["6x Parçalı Buton Otomasyonu"]
        M4["6x Çakışan Panjur Zamanlaması"]
        M5["2x Çalışma Odası Varlık"]
        M6["11x Isıtma / Bildirim / Güvenlik"]
        M7["3x Pasif Eski Kopya + 1x Tetikleyicisiz"]
    end

    subgraph Blueprints["6 Yeni Özel Blueprint"]
        B1["01 - Zaman Pencereli Çoklu Oto-Kapatma"]
        B2["02 - Lux & Eşlikçi Lambalı Hareket"]
        B3["03 - Shelly Buton Çoklu Basım"]
        B4["04 - Tatil Duyarlı Panjur Planlayıcı"]
        B5["05 - Dinamik Banyo Nem Fanı"]
        B6["06 - Varlık & Hafızalı Oda"]
    end

    subgraph Hedef["Hedef Yapı (21 Net Otomasyon + 2 Script + 10 Yeni)"]
        H1["21 Optimize & Çakışmasız Otomasyon"]
        H2["2 Temiz Senaryo Scripti"]
        H3["10 Yeni Tüm Ev Otomasyonu"]
    end

    M1 --> B1 --> H1
    M2 --> B2 --> H1
    M3 --> B3 --> H1
    M4 --> B4 --> H1
    M5 --> B6 --> H1
    M6 --> B5 --> H1
    M7 --> H2
    B3 --> H3
    B5 --> H3
```

### Üretilen Dosyalar (Kullanıma Hazır Paket)
Tüm dosyalar `C:\Users\mehme\.gemini\antigravity\scratch\ha-otomasyon-analiz` dizinine oluşturulmuştur:
- **6 Özel Blueprint:**
  - [01_zaman_pencereli_oto_kapatma.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/blueprints/01_zaman_pencereli_oto_kapatma.yaml)
  - [02_lux_korumali_hareket_aydinlatma.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/blueprints/02_lux_korumali_hareket_aydinlatma.yaml)
  - [03_shelly_buton_coklu_islev.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/blueprints/03_shelly_buton_coklu_islev.yaml)
  - [04_akilli_panjur_planlayici.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/blueprints/04_akilli_panjur_planlayici.yaml)
  - [05_dinamik_banyo_nem_fani.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/blueprints/05_dinamik_banyo_nem_fani.yaml)
  - [06_varlik_ve_hafizali_oda.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/blueprints/06_varlik_ve_hafizali_oda.yaml)
- **Optimize Edilmiş Mevcut Otomasyonlar:** [optimized_automations.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/optimized_automations.yaml) (`45 -> 21 otomasyon`)
- **Optimize Edilmiş Script'ler:** [optimized_scripts.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/optimized_scripts.yaml)
- **Mevcut Donanımlarla 10 Yeni Ev Otomasyonu:** [new_recommended_automations.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/new_recommended_automations.yaml)

---

## 2. Mevcut Otomasyonlarda Tespit Edilen 10 Kritik Hata ve Çakışma

Canlı yapılandırma ve çalışma izleri (`trace`) incelendiğinde günlük kullanımda aksaklığa yol açan **10 somut teknik sorun** saptanmıştır:

| # | İlgili Otomasyon(lar) | Tespit Edilen Hata / Çakışma | Çözüm |
| :--- | :--- | :--- | :--- |
| **1** | `automation.sundurma_hareketle_dis_aydinlatma` (`#38`) | **Devre dışı sensör referansı:** Tetikleyici olarak `binary_sensor.giris_motion_sundurma_hareket_2` seçilmiş ancak bu varlık cihaz düzeyinde **devre dışı (`disabled_by: device`)**. Gerçek aktif sensör `_2` soneki olmayan `binary_sensor.giris_motion_sundurma_hareket`. | Aktif sensöre bağlandı ve pasif kopya (`#05`) silinmek üzere birleştirildi. |
| **2** | `automation.motion_2_deneme` (`#27`) & `automation.motion_activated_light_2` (`#29`) & `automation.giris_kapisi_acilinca_isigi_yak` (`#10`) | **Üçlü Giriş Tavan çakışması:** `#27` yanlışlıkla sadece Giriş'i değil tüm **`floor_id: kat_0`** hareketlerini dinliyor (Çalışma Odası radarı hareket ettikçe Giriş'i tetikliyor, son izlerde art arda `failed_conditions` üretiyor) ve ışığı **hiç kapatmıyor**. `#29` ise aynı lambayı lux kontrolü olmadan gündüz (`180 lx`) bile yakıyor. `#10` ise `area_id: giris` içindeki **iki aktif kapı sensörünü de `exclude` ettiği için** hiçbir zaman tetiklenemiyor. | Üçü tek bir `[Giriş] - Aydınlatma : Giriş Holü Hareket veya Kapı Açılışı (Lux Korumalı)` otomasyonunda birleştirildi. |
| **3** | `automation.motion_4_1_kat_merdiven` (`#28`) & `automation.merdiven_isigi_gecikmeli_kapat` (`#26`) | **Haftada 845 kez savaşan iki otomasyon:** `#28` hareketle Merdiven ışığını açtığı anda `#26` (`light.turned_on`, `mode: single`) tetiklenip `3. Kat Hol` ışığını açıyor ve **hareket devam etse bile** sabit 2 dakika sonra her ikisini zorla kapatıyor. | Blueprint `#02`'ye **Eşlikçi Lamba (`companion_lights`)** özelliği eklendi; Merdiven + 3. Kat Hol tek otomasyondan yönetiliyor. |
| **4** | `automation.yeni_otomasyon` (`#45` - Teknik Oda Tavan) | **60 Saniye vs 60 Dakika birim hatası:** Açıklamada *"60 saniye sonra kapanır"* yazıyor ancak kullanılan `Zamanla-lamba-kapat.yaml` şablonu değeri **dakika** olarak alıyor (`delay.minutes: 60`). Işık 1 dakika yerine **1 saat** açık kalıyor. | Yeni Blueprint `#01`'de `HH:MM:SS` (`duration`) seçiciye geçildi (`00:05:00`). |
| **5** | `WC Tavan` (`#40`), `Melisa Banyo Tavan` (`#25`), `Ana Banyo Tavan` (`#03`) | **Akşam saatlerinde çalışmayan oto-kapatma:** `#40` yalnızca `02:00–18:00`, `#25` yalnızca `08:00–17:00`, `#03` yalnızca `00:00–08:00` aralığına kısıtlanmış. Bu akşam `22:05`'te WC ışığı açıldığında otomasyon `failed_conditions` ile iptal olmuş. Ayrıca `delay` kullanıldığı için HA yeniden başlarsa sayaçlar sıfırlanıyor. | 7/24 aktif, `for:` + `homeassistant: start` korumalı grup otomasyonuna taşındı. |
| **6** | `Hafta içi 8.00 panjur` (`#14`), `Sabah 7.20 Melisa` (`#34`), `Hafta sonu 9 da panjur %25` (`#15`) | **Hafta sonu sabah çakışması:** `#14`'ün adı *"Hafta içi 8.00"* olmasına rağmen gün listesinde **Cumartesi ve Pazar (`sat`, `sun`) seçili**! `#34` ise Melisa'nın panjurlarını Pazar günü bile **07:20'de %100 açıyor**, ardından `#15` saat **09:00'da açık panjuru %25'e geri kapatıyor**. | Blueprint `#04` ile Hafta İçi / Hafta Sonu + **Resmi Tatil Takvimi (`calendar.turkiye_deki_tatiller`)** ayrımı netleştirildi. |
| **7** | `Calisma Odasi - Cikinca` (`#06`) & `Gelince` (`#07`) | **Silinmiş cihaz ve HA restart kaybı:** `#06` sistemden kaldırılmış `light.nodemcu_04_serit_led` varlığını çağırıyor. Ayrıca HA yeniden başlarsa bellekteki `scene.calisma_odasi_hafiza` silindiği için `#07` odaya girildiğinde hata verip karanlıkta bırakıyor. | Blueprint `#06` çevrimdışı varlıkları otomatik eliyor ve hafıza yoksa varsayılan tavan lambasını yakıyor. |
| **8** | `Yatak Odası ışıkları söndür` (`#44`) | **Bozuk `from: ["press"]` tetikleyicisi ve Dyson yan etkisi:** `event` varlığında tek basımdan sonra `event_type` niteliği hep `press` kalır; `from: press` yalnızca başka bir basım tipine geçerken veya HA yeniden başlarken (`press -> unavailable`) tetiklenir! Üstelik `floor_id: kat_2` üzerindeki tüm fanları kapattığı için **Dyson Hava Temizleyiciyi de kapatıyor**. | Blueprint `#03` ile doğru `event` tetikleyicisine geçirildi ve yalnızca banyo fanı hedeflendi. |
| **9** | `Salon LED aç-kapa` (`#36`) | **4 ayrı `light.toggle` ile senkron bozulması:** 4 RGBW kanalına art arda `toggle` gönderildiği için kanallardan biri farklı durumdaysa **3'ü açılıp 1'i kapanıyor** ve bir daha eşitlenmiyor. | Blueprint `#03` içindeki **Senkronize Grup Aç/Kapat** (`biri bile açıksa tümünü kapat, değilse tümünü aç`) ile çözüldü. |
| **10** | `Giriş kapısı ding dong` (`#12`) & `Giriş kapısı çevre aydınlatma` (`#11`) | **Çevrimdışı ekran blokajı ve açık ışığı söndürme:** `#12`'de `Yatak Odası Wall Display` şu an `unavailable` olduğu için sıralı akış hata riski taşıyor ve gece yarısı kapı açılırsa bile çalıyor. `#11` ise akşam zaten açık olan `Çevre Aydınlatma`'yı kapı açıldıktan 2 dk sonra **kapatıyor**. | `#12`'ye `parallel` + `continue_on_error: true` + uyku saati filtresi eklendi; `#11`'e *"sadece kapalıysa yak ve kapat"* koşulu kondu. |

---

## 3. Düzenleme, İsimlendirme ve Organizasyon Standardı

### Mevcut Organizasyon Açıkları
- **Oda (Area) Ataması Eksikliği:** 45 otomasyonun **35 tanesinde (`%78`) hiçbir Oda (Area) atanmamış**.
- **Kategori Eksikliği ve Yazım Hatası:** 8 otomasyonda kategori yok. Mevcut kategorilerden `Medis` yazım hatalı (**`Medya & Bildirim`** olmalı), `Buzdolabı` kategorisinde **0 otomasyon** var; buna karşılık **`Güvenlik`**, **`Buton & Kumanda`** ve **`Su & Tesisat`** kategorileri eksik.
- **Kırılgan `entity_id` ve İsim Kalıntıları:**
  - Otomasyonlarda `automation.yeni_otomasyon`, `automation.motion_deneme`, `automation.motion_2_deneme`, `automation.motion_activated_light_2`, `automation.cevr3_aydinlatma_kapat` ve **evden çıkışı bildirdiği halde ID'si `automation.keiko_evde_bildirimi` olan** ters isimlendirmeler mevcut.
  - Cihaz/varlık tarafında dikkat çeken 5 temizlik noktası:
    1. `light.1_kat_hol_1_kat_hol` varlığı aslında **2. Kat Hol**'de (isim `2. Kat Hol`, ID `1_kat_hol`).
    2. `switch.mutfak_kettle` varlığı **Çalışma Odası elektronik masa** olarak yeniden adlandırılmış ama ID'si hala `mutfak_kettle`.
    3. `fan.salon_dyson_hava_temizleyici` şu an **Yatak Odası** alanına atanmış ama ID'si `salon_dyson`.
    4. `sensor.shellywalldisplay_00a90b9dc4b0_sicaklik` (**Giriş Wall Display**) sıcaklığı **`70.52 °F` (Fahrenheit)** olarak raporluyor; cihaz arayüzünden `°C` yapılmalı.
    5. `binary_sensor.shellyfloodg4_58e6c5087bf8_sel` (7. su kaçak sensörü) için henüz **isim ve oda atanmamış**.
    6. Cihaz kaydında aktif varlığı olmayan **217 adet boş/pasif cihaz kaydı** (çoğu Shelly'lerin ikincil Bluetooth MAC kayıtları ve silinmiş eski `Sundurma kapı` / `Giriş kapısı` kopyaları) bulunuyor; bu hayalet kayıtlar yüzünden otomasyonlarda `exclude` listeleri kullanmak zorunda kalmışsınız.

### Önerilen İsimlendirme ve Kategori Şeması
Her otomasyon listelendiğinde nerede ve ne iş yaptığı tek bakışta anlaşılmalıdır:

> [!TIP]
> **Standart Otomasyon İsim Şablonu:** `[Alan veya Kat] - [Sistem] : [Net İşlev]`  
> **Örnekler:**
> - `[Giriş] - Aydınlatma : Sundurma Hareketle Dış Lamba (Lux Korumalı)`
> - `[Kat 2-3] - Panjur : Yatak Odası ve Kaya Sabah Kademeli Panjur Planı`
> - `[Teknik Oda] - Isıtma : Kombi ve Termal Vana Koordinasyonu`
> - `[Teknik Oda] - Tesisat : Su Kaçağı Algılanınca Ana Su Vanasını Kapat ve Alarm Ver`

**Önerilen 8 Otomasyon Kategorisi:**
1. `Aydınlatma` (`mdi:lightbulb-group`)
2. `Panjur` (`mdi:window-shutter`)
3. `Isıtma & İklim` (`mdi:heating-coil`)
4. `Fan & Hava Kalitesi` (`mdi:fan-auto`)
5. `Buton & Kumanda` (`mdi:gesture-double-tap`)
6. `Güvenlik & Girişler` (`mdi:shield-home`)
7. `Su & Beyaz Eşya` (`mdi:water-alert`) *(Eski boş `Buzdolabı` kategorisini kapsar)*
8. `Medya & Bildirim` (`mdi:bell-ring`) *(`Medis` yazım hatası düzeltilerek)*

---

## 4. Önce / Sonra Optimizasyon Örneği (Anlaşılırlık Karşılaştırması)

````carousel
```yaml
# ❌ ÖNCE: Kırılgan exclude listeleri, kriptik device_id ve birbirini ezen 3 ayrı otomasyon
alias: "Giriş kapısı açılınca ışığı yak"
triggers:
  - trigger: door.opened
    target:
      area_id: giris
      exclude:
        device_id:
          - 9ecaaf29a19b91da118b1bd3a3f4b719
          - 1d002bc418a5fe6f4aaf3ebb5a52d282
          - e28389def9f5ebcff4943394e651908f # Giriş kapısının kendisi de hariç tutulmuş!
actions:
  - action: light.turn_on
    target:
      area_id: giris
      exclude:
        device_id:
          - 2db88182e192a0fe429bc8423488f546
          - cec0053bdfc1fc5e1ec350b257ae3c8f
# Kapatma adımı yok, lux kontrolü yok, hangi cihazın hedeflendiği okunamıyor.
```
<!-- slide -->
```yaml
# ✅ SONRA: Okunabilir entity_id, Türkçe adım açıklamaları (alias) ve birleşik mantık
alias: "[Giriş] - Aydınlatma : Giriş Holü Hareket veya Kapı Açılışı (Lux Korumalı)"
mode: restart
triggers:
  - trigger: state
    alias: "Giriş hareket sensörü veya kapı açıldığında"
    entity_id:
      - binary_sensor.bthome_sensor_e04d_motion
      - binary_sensor.giris_giris_kapisi_pencere
    to: "on"
    id: "aktif"
  - trigger: state
    alias: "Girişte 90 saniye boyunca hareket ve açık kapı kalmadığında"
    entity_id:
      - binary_sensor.bthome_sensor_e04d_motion
      - binary_sensor.giris_giris_kapisi_pencere
    to: "off"
    for: "00:01:30"
    id: "pasif"
# Trace ekranında her adım Türkçe cümle olarak görünür ve kendi ışığından etkilenmez.
```
<!-- slide -->
```yaml
# ❌ ÖNCE: 9 ayrı 'Zamanla Lamba Kapat' otomasyonu + Saniye/Dakika karışıklığı + Restart kaybı
alias: "Teknik oda tavan ışığını zamanla kapat" # entity_id: automation.yeni_otomasyon
description: "Teknik oda ışığı açıldıktan 60 saniye sonra otomatik olarak kapanır."
use_blueprint:
  path: Zamanla-lamba-kapat.yaml
  input:
    target_light: light.teknik_oda_teknik_oda_tavan
    wait_time: 60 # Şablon dakika aldığı için 60 sn yerine 60 DAKİKA bekliyor!
```
<!-- slide -->
```yaml
# ✅ SONRA: Çoklu lamba destekli, HH:MM:SS süreli ve HA Restart korumalı yeni Blueprint
alias: "[Genel] - Aydınlatma : Ayna, Giyinme ve Balkon Işıklarını 30 dk Sonra Kapat"
use_blueprint:
  path: evim/01_zaman_pencereli_oto_kapatma.yaml
  input:
    target_entities:
      - light.ana_banyo_ana_banyo_ayna
      - light.melisa_melisa_banyo_ayna
      - light.yatak_odasi_yatak_odasi_giyinme
      - light.melisa_melisa_balkon
      - light.mutfak_mutfak_balkon
    wait_duration:
      hours: 0
      minutes: 30
      seconds: 0
# 5 ayrı otomasyon tek bir temiz yapıya indi; HA yeniden başlasa bile açık kalanı yakalar.
```
````

---

## 5. Mevcut 45 Otomasyonun Tam Dönüşüm Tablosu (`45 -> 21 Otomasyon + 2 Script`)

| Mevcut Otomasyon(lar) | Durum / Sorun | Yeni Hedef Yapı / Blueprint | Önerilen Yeni Standart İsim | Oda & Kategori |
| :--- | :--- | :--- | :--- | :--- |
| `#05` BLU Motion Sundurma *(Kapalı)* + `#38` Sundurma dış aydınlatma | `#38` devre dışı `_2` sensöre bağlı, `#05` eski kopya | **Blueprint #02** (Birleştirildi) | `[Giriş] - Aydınlatma : Sundurma Hareketle Dış Lamba (Lux Korumalı)` | `Giriş` · `Aydınlatma` |
| `#10` Giriş kapısı ışık + `#27` Motion 2 Giriş + `#29` Giriş holü hareket | 3 otomasyon çakışıyor; `#27` tüm Kat 0'ı dinliyor, `#10` boş tetikleyici | **Tek Birleşik Otomasyon** | `[Giriş] - Aydınlatma : Giriş Holü Hareket veya Kapı Açılışı (Lux Korumalı)` | `Giriş` · `Aydınlatma` |
| `#11` Giriş kapısı açılınca ışığı yak ve zamanla kapat | Açık olan Çevre Aydınlatma'yı 2 dk sonra kapatıyordu | **Optimize Edildi** (`state: off` koşulu eklendi) | `[Bahçe] - Aydınlatma : Gece Giriş Kapısı Açılınca Çevre Aydınlatma Karşılama` | `Bahçe` · `Aydınlatma` |
| `#08` Çevre aydınlatma kapat *(Kapalı)* + `#09` Çevre aydınlatma on *(Kapalı)* | Ekim'den beri kapalı eski kopyalar | **Arşiv / Silinebilir** *(veya Yeni Eve Geliş ile entegre)* | *(Silinmesi önerilir — kalabalığı azaltır)* | `Bahçe` · `Aydınlatma` |
| `#28` Motion 4 1. Kat Merdiven + `#26` Merdiven gecikmeli kapat | Haftada 845 kez birbirini kesiyor | **Blueprint #02** (`companion_lights` ile birleştirildi) | `[1. Kat Hol] - Aydınlatma : Merdiven ve 3. Kat Hol Hareket Aydınlatması` | `1. Kat Hol` · `Aydınlatma` |
| `#30` Motion 1 2. Kat Hol (`automation.motion_deneme`) | Test ID'si kalmış, lux filtresi yoktu | **Blueprint #02** | `[2. Kat Hol] - Aydınlatma : Hareketle Hol Lambası` | `2. Kat Hol` · `Aydınlatma` |
| `#37` Shelly BLU Motion Küçük Mutfak | Sabit 1 dk `delay` hareket sürerken ışığı kapatıyordu | **Blueprint #02** | `[Küçük Mutfak] - Aydınlatma : Karanlıkta Hareketle Tavan Lambası` | `Küçük Mutfak` · `Aydınlatma` |
| `#06` Çalışma Odası Çıkınca + `#07` Çalışma Odası Gelince | Silinmiş `nodemcu_04` hatası + 2 ayrı otomasyon | **Blueprint #06** (Birleştirildi) | `[Çalışma Odası] - Aydınlatma : Varlık Sensörü ile Hafızalı Aç / Kapat` | `Çalışma Odası` · `Aydınlatma` |
| `#02` Ana Banyo Ayna + `#23` Melisa Balkon + `#24` Melisa Banyo Ayna + `#31` Mutfak Balkon + `#43` Y.O. Giyinme | Aynı 30 dk şablonundan 5 ayrı otomasyon | **Blueprint #01** (Tek grupta birleştirildi) | `[Genel] - Aydınlatma : Ayna, Giyinme ve Balkon Işıklarını 30 dk Sonra Kapat` | `Genel` · `Aydınlatma` |
| `#03` Ana Banyo Tavan + `#25` Melisa Banyo Tavan + `#40` WC Tavan | Akşam saatlerinde devre dışı kalıyordu | **Blueprint #01** (7/24 aktif tek grup) | `[Genel] - Aydınlatma : Banyo ve WC Tavan Işıklarını 45 dk Sonra Kapat` | `Genel` · `Aydınlatma` |
| `#45` Teknik oda tavan (`automation.yeni_otomasyon`) | 60 sn sanılarak 60 dk verilmiş | **Blueprint #01** (`00:05:00`) | `[Teknik Oda] - Aydınlatma : Tavan Lambasını 5 dk Sonra Kapat` | `Teknik Oda` · `Aydınlatma` |
| `#36` Salon LED aç-kapa | 4 ayrı `toggle` kanalları ters düşürüyordu | **Blueprint #03** (`sync_toggle_lights`) | `[Salon] - Buton : Giriş Düğmesi ile 4'lü LED Senkronize Aç/Kapat` | `Salon` · `Buton & Kumanda` |
| `#44` Yatak Odası ışıkları söndür | Bozuk `from: press` + Dyson'ı kapatıyordu | **Blueprint #03** (Tek: Kapat, Çift: Soft Sahne) | `[Yatak Odası] - Buton : RC Düğme 1 ile Oda Işıklarını Söndür / Soft Sahne` | `Yatak Odası` · `Buton & Kumanda` |
| `#41` Y.O. Banyo Kapat + `#42` Y.O. Fan Aç-Kapa | Aynı fiziksel `RC Button 2` için 2 ayrı otomasyon | **Blueprint #03** (Birleştirildi) | `[Yatak Odası] - Buton : RC Düğme 2 ile Banyo Kapat (Tek) / Fan Aç-Kapa (Çift)` | `Yatak Odası` · `Buton & Kumanda` |
| `#32` RC Button 3 Çift Bas + `#33` RCButton 3 Tek Bas | Aynı fiziksel `RC Button 3` için 2 ayrı otomasyon | **Blueprint #03** (Tek/Çift/Uzun %25) | `[Yatak Odası] - Buton : RC Düğme 3 Panjur Yönetimi` | `Yatak Odası` · `Panjur` |
| `#22` Kırmızı BLU Button Merdiven | Boş `condition: []` + `device_id` kullanımı | **Blueprint #03** | `[Yatak Odası] - Buton : Kırmızı BLU Düğme ile Merdiven Işığı Aç/Kapat` | `Yatak Odası` · `Buton & Kumanda` |
| `#35` Sabah 7.30 Zemin+1. Kat + `#16` Akşam Salon %20 | Hafta sonu/tatil ayrımı yoktu | **Birleşik Kat 0-1 Planı** | `[Kat 0-1] - Panjur : Zemin ve 1. Kat Günlük Panjur Planı` | `Salon` · `Panjur` |
| `#34` Sabah 7.20 Melisa panjur aç | Pazar günü 07:20'de açıp 09:00'da %25'e kapatıyordu | **Blueprint #04** (Tatil takvimi duyarlı) | `[Melisa] - Panjur : Okul Günü 07:20 Tam Açılış / Tatil Günü 09:00 %25` | `Melisa` · `Panjur` |
| `#13` Hafta içi 8:30 + `#14` 8.00 %25 + `#15` Hafta sonu 9:00 %25 | `#14`'te Cmt/Paz unutulmuş, 3 parçalı yapı | **Blueprint #04** (2 kademeli tek plan) | `[Kat 2-3] - Panjur : Yatak Odası ve Kaya Sabah Kademeli Panjur Planı` | `Yatak Odası` · `Panjur` |
| `#04` Banyo Fanı - Dinamik Nem Kontrolü | `float` korumasız, `switch` kullanıyor, süre sınırı yok | **Blueprint #05** | `[Yatak Odası] - Fan : Banyo Dinamik Nem Kontrolü` | `Yatak Odası` · `Fan & Hava Kalitesi` |
| `#17` Isıtma - Kombi ve Termal Vana Koordinasyonu | HA restart sonrası senkron doğrulaması eksikti | **Optimize Edildi** (`homeassistant: start` eklendi) | `[Teknik Oda] - Isıtma : Kombi ve Termal Vana Koordinasyonu` | `Teknik Oda` · `Isıtma & İklim` |
| `#18` Isıtma - Zaman ve Kat Bazlı Sıcaklık Planı | 4 tekrar eden uzun şablon bloğu | **Optimize Edildi** (`repeat.for_each` ile yarıya indi) | `[Genel] - Isıtma : Gündüz / Gece Kat Bazlı Sıcaklık Planını Uygula` | `Genel` · `Isıtma & İklim` |
| `#01` 23 sonra kapı bildirim + `#19` Gece 12 Alarm | Hangi kapının açıldığı yazmıyordu, ikiye bölünmüştü | **Birleştirildi** (Dinamik kapı adı + tüm dış girişler) | `[Genel] - Güvenlik : Gece (23:00-06:00) Dış Kapı ve Pencere Açılış Uyarısı` | `Genel` · `Güvenlik & Girişler` |
| `#12` Giriş kapısı açılırsa ding dong | Çevrimdışı ekran blokajı + gece çalma sorunu | **Optimize Edildi** (`parallel` + `07:30-23:00` + cooldown) | `[Giriş] - Medya : Giriş Kapısı Açılınca Wall Display Ding-Dong` | `Giriş` · `Medya & Bildirim` |
| `#20` Keiko eve giriş + `#21` Keiko evden çıkış | Giriş ve çıkış için 2 ayrı otomasyon | **Birleştirildi** (`trigger.id` ile tek otomasyon) | `[Genel] - Bildirim : Keiko Eve Giriş ve Evden Çıkış Bildirimi` | `Genel` · `Medya & Bildirim` |
| `#39` Tum Isiklar Hafiza ve Kapat | Tetikleyicisi yok (`triggers: []`), buzdolabı ışığını da kapatıyor | **Script'e Taşındı** ([optimized_scripts.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/optimized_scripts.yaml)) | `script.tum_isiklar_hafiza_ve_kapat` | `Genel` · `Script` |

---

## 6. Tüm Ev İçin Yeni Otomasyon Önerileri (Mevcut Cihazlarınızla Ek Donanımsız!)

Evinizdeki cihaz envanteri incelendiğinde yüksek katma değerli birçok sensör ve aktüatörün sistemde hazır olduğu ancak henüz hiçbir otomasyona bağlanmadığı görülmüştür. İlk **10 önerinin tam YAML kodları** [new_recommended_automations.yaml](file:///C:/Users/mehme/.gemini/antigravity/scratch/ha-otomasyon-analiz/new_recommended_automations.yaml) dosyasında kullanıma hazırdır:

### A. Güvenlik, Su Tesisatı ve Elektrik Koruması
1. **🚨 Acil Su Kaçağı -> Ana Su Vanası Kapatma & Bulaşık Makinesi Durdurma *(YAML Hazır #1)*:**
   - **Kullanılan Cihazlar:** 7x Shelly Flood G4 (`Mutfak`, `Küçük Mutfak`, `WC`, `Teknik Oda Kombi`, `Melisa`, `Yatak Odası Banyo`, `58e6c5087bf8`) + `valve.teknik_oda_su_vanasi` + `button.bulasik_makinesi_programi_durdur`.
   - **İşlev:** Tek damla su algılandığında ana su vanasını saniyesinde kapatır, bulaşık makinesini durdurur, Wall Display'lerde alarm çalar ve hangi odada kaçak olduğunu `S24` ile `iPhone`'a acil bildirim olarak yollar.
2. **🔔 Hikvision Kapı Zili Çaldığında Anlık Fotoğraflı Bildirim & LG TV Uyarı *(YAML Hazır #4)*:**
   - **Kullanılan Cihazlar:** `sensor.ev_kapi_call_status` / `sensor.kapi_call_state` + `button.kapi_take_snapshot` + `camera.kapi_2` + `notify.lg_webos_tv_55uf8507_zb`.
   - **İşlev:** Kapı zili çaldığında kameradan anlık görüntü alıp telefon bildirimine ekler; Salon TV açıksa ekranda bildirim gösterir. İstenirse bildirime **"Bahçe Kapısını Aç"** (`lock.bahce_kapi_door_1_relay`) aksiyon butonu eklenebilir.
3. **⚡ Shelly Röle Aşırı Isınma / Prob Kablosu Çıkma / Yedekleme Hatası Kalkanı *(YAML Hazır #10)*:**
   - **Neden Önemli:** Şu an `Çalışma Odası Tavan 2` Shelly 1PM Gen3 iç sıcaklığı **`62.3 °C`**, `Masa Altı RGBW` ise **`51.5 °C`** seviyesinde çalışıyor. Herhangi bir röle `75 °C` üstüne çıkarsa, su kaçak sensörlerinden birinin prob kablosu yerinden çıkarsa (`*_kablo_takili_degil`) veya `event.backup_automatic_backup` `failed` dönerse anında uyarır.
4. **🚗 Eve Yaklaşınca Otopark Kapısı Tek Dokunuş Bildirimi *(Ek Öneri)*:**
   - **Kullanılan Cihazlar:** `switch.shellyplusuni_a0a3b366fe80_output_0` (*Otopark Kapısı Mehmet*) & `output_1` (*Otopark Kapısı Keiko*) + `person.mehmet_ali_altin` / `person.keiko_altin`.
   - **İşlev:** Eve varıldığında ilgili kişinin telefonuna *"Otopark kapısı açılsın mı?"* şeklinde tek dokunuşlu aksiyon bildirimi düşürür (yanlışlıkla otomatik açılmayı önleyerek güvenli kontrol sağlar).

### B. Beyaz Eşya ve Mutfak Zekası (Kat 1)
5. **❄️ Buzdolabı & Dondurucu Açık Kapı / Sıcaklık Alarmı *(YAML Hazır #2)*:**
   - **Kullanılan Cihazlar:** `binary_sensor.buzdolabi_buzdolabi_kapisi`, `binary_sensor.buzdolabi_dondurucu_kapisi`, `sensor.buzdolabi_dondurucu_sicaklik_alarmi` + `Mutfak Wall Display`.
   - **İşlev:** Kapı 2 dakikadan fazla açık kalırsa veya dondurucu sıcaklık alarmı oluşursa Mutfak ekranında uyarı sesi çalar ve telefonlara bildirim atar (boş duran `Buzdolabı` kategorisini aktif hale getirir).
6. **🍽️ Bulaşık Makinesi Tamamlandı & Gece Ekonomik Tarife Başlatma *(YAML Hazır #3)*:**
   - **Kullanılan Cihazlar:** `sensor.bulasik_makinesi_calisma_durumu`, `binary_sensor.bulasik_makinesi_uzaktan_baslatma`.
   - **İşlev:** Yıkama bittiğinde (`run -> finished`) haber verir. Opsiyonel olarak makine kapağı kapatılıp *Uzaktan Başlatma* aktif bırakıldıysa gece `22:00` indirimli elektrik tarifesinde otomatik başlatabilir.

### C. İklimlendirme, Enerji Tasarrufu ve Konfor (Tüm Katlar)
7. **🚿 3. Kat Ana Banyo Dinamik Nem Fanı *(YAML Hazır #5)*:**
   - **Kullanılan Cihazlar:** `sensor.sbht_3c59cb_59cb_nem` (*HT Ana Banyo Nem*) + `sensor.kaya_ht_kaya_nem` (referans) + `fan.ana_banyo_ana_banyo_fan`.
   - **İşlev:** Yatak Odası banyosunda memnun kaldığınız duş buharı otomasyonunu yeni **Blueprint #05** ile 3. kattaki Ana Banyo'ya da kazandırır.
8. **🏠 "Evde Kimse Yok" (Tam Çıkış) Eko Modu ve Açık Kapı/Pencere Denetimi *(YAML Hazır #6)*:**
   - **Kullanılan Cihazlar:** `zone.home` (`Mehmet` + `Keiko`), 4x `climate.kat_0..3_termostat`, tüm iç ışıklar/fanlar, 5x dış kapı/pencere sensörü.
   - **İşlev:** Evde kimse kalmadığında (10 dk sonra) unutulan tüm iç ışıkları ve fanları kapatır, 4 katın termostatını `19.5 °C` Eko koruma sıcaklığına çeker ve açık unutulmuş kapı/pencere varsa hemen bildirir.
9. **🌟 "Eve İlk Gelen" Karşılama ve Normal Isıtmaya Dönüş *(YAML Hazır #7)*:**
   - **İşlev:** İlk kişi eve girdiğinde 4 katın termostatını tekrar normal gündüz/gece hedeflerine yükseltir; güneş batmışsa `Çevre Aydınlatma`, `Sundurma Lamba` ve `Giriş Tavan` ışıklarını yakarak karşılar.
10. **🪟 Soğuk Havada Açık Pencere / Kapı Isı Kaybı Koruması *(YAML Hazır #8)*:**
    - **Kullanılan Cihazlar:** `sensor.bahce_outside_home_temperature` (şu an `3.6 °C` / hissedilen `-2 °C` karlı!) + `Teknik Oda Pencere`, `Arka Bahçe Kapı`, `Çalışma Odası Kapı` + `climate.kat_0_termostat`.
    - **İşlev:** Dış hava `10 °C` altındayken kapı/pencere 10 dk açık kalırsa o katın ısıtmasını geçici olarak `16 °C`'ye düşürüp kombinin boşa çalışmasını önler; kapanınca eski plana döner.
11. **🌬️ Yatak Odası Dyson Gece Sessiz Mod & Hava Kalitesi Otomasyonu *(YAML Hazır #9)*:**
    - **Kullanılan Cihazlar:** `fan.salon_dyson_hava_temizleyici`, `switch.salon_dyson_hava_temizleyici_night_mode`, `VOC Index`.
    - **İşlev:** Evde biri varken `22:00`'de Dyson'ı sessiz `Night Mode` ile devreye alır, sabah `07:30`'da kapatır; gün içinde VOC yükselirse otomatik temizler. *(Not: Dyson `PM 2.5` ve `PM 10` sensörleri şu an sabit `999` okuyor; cihazın toz sensörü gözünü kuru pamuklu çubukla temizlemeniz önerilir.)*
12. **❄️ Çatı Arası Yoğuşma / Donma Erken Uyarısı *(Ek Öneri)*:**
    - **Kullanılan Cihazlar:** `sensor.cati_arasi_ht_cati_arasi_sicaklik` (`14.2 °C`) & `nem` (`%52`).
    - **İşlev:** Kış gecelerinde Çatı Arası sıcaklığı `5 °C` altına düşerse veya bağıl nem `%70` üzerine çıkarsa çatı izolasyonu/yoğuşma riski için bildirim gönderir.

### D. Atıl Duran Akıllı Düğmelerin ve Ekranların Değerlendirilmesi
13. **🎛️ Boştaki 6 Fiziksel Akıllı Düğmeye Görev Ataması (Blueprint #03 ile 2 dakikada kurulabilir):**
    - **`RC Button 4` (`Yatak Odası` - şu an boş):** Tek basım -> Evinizde zaten tanımlı olan ama hiçbir yere bağlı olmayan `scene.yatak_odasi_soft_aydinlatma` sahnesini aç/kapat; Uzun basım -> **"İyi Geceler Modu"** (tüm evin açık unutulan ışıklarını kapat, Salon panjurlarını tamamen kapat, kapı kilitlerini `lock.kapi_lock` kontrol et).
    - **`HT Ana Banyo Düğme` (`event.ana_banyo_ht_ana_banyo_dugme`):** Tek basım -> Ana Banyo Fan 15 dk boost; Çift basım -> Ana Banyo tüm ışıklar + fan kapat.
    - **`HT Melisa Düğme` & `HT Melisa Banyo Düğme`:** Tek basım -> Melisa gece/okuma modu; Çift basım -> Melisa odası tüm ışıklar ve panjurlar kapat.
    - **`HT Çalışma Odası Düğme`:** Tek basım -> `input_boolean.calisma_odasi_otomasyon_kilidi` kilidini aç/kapat (odada sabit çalışırken varlık otomasyonunu tek tuşla dondurmak için!).
14. **🖥️ 5x Shelly Wall Display Gece Ekran Parlaklığı Konforu:**
    - `Giriş`, `Mutfak`, `Çalışma Odası` ve `Melisa` Wall Display cihazlarında `Auto display brightness` anahtarı şu an **`off`** konumunda (yalnızca `Kaya` ekranında `on`). Tümünde `auto_display_brightness` özelliğini açarak gece koridor ve yatak odalarında ekran parlamasını önleyebilirsiniz.

---

## 7. Uygulama Yol Haritası ve Onayınıza Sunulan Adımlar

> [!IMPORTANT]
> Gece saatinde canlı akıllı ev sisteminizde (ışıklar, kombi, panjurlar) beklenmedik bir tetiklenme yaratmamak için **Home Assistant sunucunuzda hiçbir canlı değişiklik yapılmamış**, tüm okumalar salt-okunur (`read-only`) gerçekleştirilmiştir.

İsterseniz bir sonraki adımda aşağıdaki işlemleri sizin onayınıza göre doğrudan uygulayabilirim:
1. **Canlı Düzenleme (Güvenli Metadata Temizliği):** Mevcut otomasyonların hiçbir çalışma mantığına dokunmadan; eksik **Oda (Area)** atamalarını yapmak, `Medis` kategorisini **`Medya & Bildirim`** olarak düzeltip yeni kategorileri oluşturmak ve karmaşık isimleri standart `[Alan] - [Sistem] : [İşlev]` formatına kavuşturmak.
2. **Kritik Hataların & Yeni Otomasyonların Canlıya Alınması:**
   - **Acil Su Kaçağı -> Ana Su Vanası Kapatma** otomasyonunu canlı Home Assistant'a eklemek,
   - Devre dışı `_2` sensöre bağlı **Sundurma**, çakışan **Giriş Holü / Merdiven**, hafta sonu çakışan **Sabah Panjurları**, **Teknik Oda 60 dk/60 sn** ve **RC Button 1** hatalarını API üzerinden doğrudan güncellemek.
3. **Blueprint Kurulumu:** `blueprints/` klasöründeki 6 özel şablonu Home Assistant sunucunuzun `/config/blueprints/automation/evim/` dizinine (Samba / SSH / File Editor üzerinden) kopyalamanız için adım adım aktarım yapmak.
