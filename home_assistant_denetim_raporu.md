# Home Assistant Kapsamlı Sistem ve Kod Denetim Raporu

**Denetim Tarihi:** 1 Aralık 2026  
**Sunucu:** `http://192.168.1.10:8123` (`Evim` — Raspberry Pi 5, 64-bit)  
**Yazılım Sürümleri:** Home Assistant Core `2026.11.3` · Supervisor `2026.11.0` · HAOS `18.5` (Kernel `6.18.59`)

---

## 1. Genel Sistem Sağlık Özeti

| Katman | Durum | Özet Metrikler ve Bulgular |
| :--- | :--- | :--- |
| **Çekirdek & OS** | Sağlıklı | Core, Supervisor ve HAOS güncel (`supported: true`, `healthy: true`, `check_config: valid`). |
| **Depolama & DB** | Dikkat | 64 GB microSD (`SA64G`): **26.0 GB dolu / 28.0 GB boş**. `home-assistant_v2.db` boyutu **579.7 MB** (+7 MB WAL). |
| **Yedekleme** | **Kritik** | Supervisor `no_current_backup` uyarısı aktif. Tüm yedekler `partial` (kısmi) ve yalnızca **aynı SD kartta** (`.local`). |
| **Entegrasyonlar** | Uyarı | Toplam **254** girdi: 251 yüklü, **2 hata (`setup_retry`)**, **1 yüklenmedi (`not_loaded`)**. |
| **Varlıklar (Entities)** | **Sorunlu** | 3.609 kayıtlı varlık (1.861 aktif). **204 varlık `unavailable`** (116'sı SmartThings kopyası, 57'si yetim `restored`). |
| **Eklentiler (Add-ons)** | **Sorunlu** | 24 eklenti kurulu: **1 `error`** (`Advanced SSH`), **5 `stopped`**, `WatchYourLAN` her 2 dk'da bir çöküyor, mükerrer Samba/SSH/LAN eklentileri var. |
| **YAML & Otomasyonlar** | **Sorunlu** | `yerden_isitma.yaml` ve `automations.yaml` içinde kırık varlıklar, hafta sonu panjur çakışmaları, hatalı `event` tetikleyicisi ve birim hataları tespit edildi. |
| **Özel Bileşenler** | Uyarı | 8 `custom_components` kurulu fakat **HACS kurulu değil**. `dyson_local` ve `hikconnect` içinde HA 2027'de kırılacak eski sabitler var. |

```mermaid
flowchart TD
    HA["Home Assistant 2026.11.3 (192.168.1.10)"]
    HA --> BKP["Yedekleme: Tam yedek yok, hepsi microSD uzerinde"]
    HA --> YAML["Kod ve YAML: yerden_isitma.yaml + automations.yaml"]
    HA --> NET["Ag ve Cihazlar: DHCP IP Cakismalari ve SmartThings"]
    HA --> ADD["Eklentiler: 24 Add-on (Cakisan ve Hata Verenler)"]
    HA --> CC["Custom Components: HACS Eksik + 2027 Deprecation"]

    YAML --> Y1["Kat 3 sahte cati sensoru tekrari + m3/h birim hatasi"]
    YAML --> Y2["Calisma Odasi silinmis LED + Hafta sonu 08:00 panjur hatasi"]
    NET --> N1["2 Shelly Wall Display ayni IP'de (192.168.1.190)"]
    NET --> N2["nodemcu-02 IP'sini (192.168.1.6) TP-Link cihazi almis"]
    NET --> N3["SmartThings uzerinden 116 bozuk Shelly bulut kopyasi"]
    ADD --> A1["WatchYourLAN eth0 aradigi icin 2 dk'da bir cokuyor (end0 olmali)"]
    ADD --> A2["Advanced SSH error durumunda + 3 farkli Samba kurulu"]
```

---

## 2. Kritik Sistem, Donanım ve Yedekleme Sorunları

> [!CAUTION]
> **Tam Yedek (Full Backup) Bulunmuyor ve Tüm Yedekler Aynı microSD Kart Üzerinde (`no_current_backup`)**  
> Supervisor çözüm merkezinde aktif `no_current_backup` hatası mevcuttur. Sistemdeki en güncel yedek (`Automatic backup 2026.11.3`, 346 MB) dahil tüm yedekler **`partial` (kısmi)** tiptedir ve yalnızca **`.local` (Raspberry Pi üzerindeki `SA64G` microSD kart)** üzerinde saklanmaktadır. Kart bozulduğunda hem sistem hem tüm yedekler aynı anda kaybedilir.

### Çözüm Adımları
1. **Harici Yedek Konumu Bağlayın:** Sisteminizde `Google Drive` entegrasyonu ve `Samba NAS2` eklentisi halihazırda yüklüdür. **Ayarlar → Sistem → Yedeklemeler → Yedekleme Ayarları (Sağ üst üç nokta / Yapılandır)** menüsünden **Google Drive** veya ağdaki bir NAS paylaşımını birincil/ikincil yedek hedefi olarak seçin.
2. **Otomatik Tam Yedek Planlayın:** Güncelleme öncesi alınan kısmi yedeklere ek olarak haftalık otomatik **Tam Yedek (Full Backup)** planını etkinleştirin ve hemen şimdi manuel bir tam yedek oluşturun.
3. **microSD Ömrü ve Veritabanı (`579.7 MB`):** Raspberry Pi 5 üzerinde 1.861 aktif varlığın durumu microSD karta sürekli yazılmaktadır. Uzun vadede M.2 NVMe HAT + SSD'ye geçiş yapmanız önerilir. Geçici olarak `configuration.yaml` içine `recorder:` bloğu ekleyip yüksek frekanslı güç/voltaj sensörlerini hariç tutarak veya `auto_purge` süresini (`purge_keep_days: 10`) sınırlandırarak yazma yükünü azaltabilirsiniz.

---

## 3. Kod Düzeyi YAML ve Otomasyon Denetimi

### 3.1. `packages/yerden_isitma.yaml` İçindeki Hatalar

Dosya satır satır incelendiğinde **4 somut sorun** tespit edilmiştir:

#### A) Satır 155–158: `Kat 3 Referans Sicaklik` İçinde Aynı Sensör İki Kez Yazılmış
```yaml
  - platform: min_max
    name: "Kat 3 Referans Sicaklik"
    type: mean
    round_digits: 1
    entity_ids:
      - sensor.kaya_ht_kaya_sicaklik #Kaya (19.1 °C)
      - sensor.sbht_3c59cb_59cb_sicaklik #Ana Banyo (20.2 °C)
      - sensor.sbht_3c59cb_59cb_sicaklik # Çatı  <-- HATA: Ana Banyo sensörü tekrar yazılmış!
```
* **Etki:** Ana Banyo sıcaklığı ortalamaya **2 kat ağırlıkla (%66.7)** katılırken Kaya odası %33.3 ağırlıkta kalmaktadır (`19.65 °C` yerine `19.8 °C` hesaplanıyor).
* **Nasıl Düzeltilmeli?** Sistemde gerçek çatı sensörü `sensor.cati_arasi_ht_cati_arasi_sicaklik` (`14.3 °C`) olarak mevcuttur; ancak çatı arası ısıtılmayan soğuk bir hacimse ortalamaya dahil etmek 3. kat vanasını sürekli açık tutacaktır. Çatı katı yaşam alanı değilse **158. satırı tamamen silin**.

#### B) Satır 278–282: `Kombi Anlık Gaz Tüketim Hızı` Geçersiz `device_class: gas` Hatası
Sistem günlüklerinde (Core Logs) her açılışta şu uyarıyı üretmektedir:
`Entity sensor.kombi_anlik_gaz_tuketim_hizi is using native unit of measurement 'm³/h' which is not a valid unit for the device class ('gas')`
* **Neden:** Home Assistant'ta `device_class: gas` yalnızca kümülatif hacim birimlerini (`m³`, `L`, `ft³`) kabul eder; saatlik debi (`m³/h`) için doğru sınıf `volume_flow_rate` olmalıdır.
* **Düzeltilmiş Kod (`packages/yerden_isitma.yaml`, Satır 278–288):**
```yaml
      - name: "Kombi Anlık Gaz Tüketim Hızı"
        unique_id: kombi_anlik_gaz_tuketim_hizi
        unit_of_measurement: "m³/h"
        device_class: volume_flow_rate
        state_class: measurement
        state: >-
          {% if is_state('switch.teknik_oda_kombi_role', 'on') %}
            {{ states('input_number.kombi_saatlik_gaz_tuketimi') | float(1.2) }}
          {% else %}
            0.0
          {% endif %}
```

#### C) Satır 289–298: `Isıtma Günlük Gaz Tüketimi` (`total_increasing`) Sıçrama Riski
`sensor.isitma_gunluk_gaz_tuketimi` şablonunda `saat * input_number.kombi_saatlik_gaz_tuketimi` çarpımı `state_class: total_increasing` ile işaretlenmiştir. Gün içinde kalibrasyon sürgüsünü (`kombi_saatlik_gaz_tuketimi`) düşürürseniz Home Assistant değerin azalmasını "sayaç sıfırlandı" olarak yorumlayıp Enerji Panosuna çift tüketim yazar.
* **Çözüm:** Zaten **Satır 206–212**'de tanımladığınız Riemann integrali sensörünü (`sensor.kombi_toplam_kumulatif_gaz_tuketimi`) `unit_prefix` olmadan doğrudan `Utility Meter` (Yardımcı Sayaç — günlük/aylık döngülü) yardımcısına bağlamak matematiksel olarak çok daha doğru sonuç verir.

#### D) Satır 414–442 & Eski Yardımcılar: Başlangıç Senkronizasyonu ve 4 Yetim Varlık
* `kombi_termal_vana_koordinasyonu` otomasyonunun `trigger:` listesine `- platform: homeassistant` / `event: start` eklenmelidir; aksi halde ısı talebi varken HA yeniden başlarsa kombi rölesi bir sonraki durum değişimine kadar tetiklenmeyebilir.
* Paketin eski sürümünden kalan şu **4 yetim (`restored=True`, `unavailable`) yardımcı** artık kodda kullanılmamaktadır; **Ayarlar → Cihazlar ve Hizmetler → Varlıklar** menüsünden silinebilir:
  * `input_number.isitma_gunduz_hedef_sicaklik`
  * `input_number.isitma_gece_hedef_sicaklik`
  * `input_boolean.isitma_pompa_koruma_aktif`
  * `input_text.isitma_pompa_koruma_acilan_vana`

---

### 3.2. `automations.yaml` İçindeki Kırık Varlıklar ve Mantık Hataları

> [!WARNING]
> **Gizlenmiş (Ignored) Spook Onarım Uyarısı Çalışma Odası Otomasyonunu Bozuyor**  
> **Ayarlar → Sistem → Onarımlar** bölümünde `2026.9.4` sürümünde "Yoksay (Ignore)" edilmiş bir uyarı bulunmaktadır: `Calisma Odasi - Cikinca Hafizaya Al ve Kapat` otomasyonu artık sistemde olmayan `light.nodemcu_04_serit_led` varlığını çağırmaktadır (`nodemcu_04` LED kontrolcüsü kullanıcı tarafından devre dışı bırakılıp yerine `Shelly Plus RGBW PM` eklenmiş).

| Otomasyon Adı (`automations.yaml` Satırı) | Tespit Edilen Kod / Mantık Hatası | Çözüm Yolu |
| :--- | :--- | :--- |
| **Calisma Odasi - Cikinca Hafizaya Al ve Kapat** (`Satır 608–652`) & **Gelince Eski Duzende Ac** (`Satır 653–667`) | 1) Satır `623`, `635` ve `647`'de silinmiş `light.nodemcu_04_serit_led` var.<br>2) HA yeniden başlatıldıktan sonra odaya ilk girişte henüz `scene.calisma_odasi_hafiza` oluşturulmadığı için `Gelince Eski Duzende Ac` hata veriyor (`ENTITY MISSING`). | Satır `623`, `635`, `647`'den `light.nodemcu_04_serit_led` satırını silin. `Gelince Eski Duzende Ac` içine `{{ states('scene.calisma_odasi_hafiza') not in ['unknown', 'unavailable'] }}` koşulu ekleyin. |
| **Hafta içi 8.00 panjur konumlandır** (`Satır 208–230`) | Adı "Hafta içi" olmasına rağmen `weekday:` listesinde **`sat` ve `sun` da seçili** (`Satır 220–221`)! Hafta sonları saat 09:00 otomasyonunu beklemeden sabah **08:00'de** yatak odası panjurlarını %25 açıyor. | `Satır 220–221`'deki `- sat` ve `- sun` satırlarını kaldırın. |
| **Sabah 7.20 Melisa panjur aç** (`Satır 851–863`) | Gün filtresi (`weekday`) hiç konulmamış. Cumartesi–Pazar sabah **07:20'de** Melisa'nın panjurunu %100 açıyor; ardından saat **09:00'da** çalışan *"Hafta sonu 9 da panjur %25 up"* otomasyonu açık panjuru %25'e geri indiriyor! | Sadece okul/iş günleri çalışması isteniyorsa `weekday: [mon, tue, wed, thu, fri]` ekleyin. |
| **Yatak Odası ışıkları söndür** (`Satır 1–23`) | `event.yatak_odasi_rc_blu_button_button_1` için `trigger: state`, `attribute: event_type`, **`from: press`** kullanılmış. Butona art arda tek basıldığında `event_type` hep `press` kaldığı için (`press → press`) otomasyon tetiklenmez! | Diğer RC buton otomasyonlarınızdaki gibi (`Satır 28`) `trigger: event.received` ve `event_type: [press]` yapısına çevirin. |
| **Motion 2 Giriş on** (`Satır 332–357`) & **Giriş holü hareketle ışık** (`Satır 359–366`) | 1) *"Motion 2 Giriş on"* açıklamasında *"2 dakika yanacak"* yazmasına rağmen kapatma (`delay` + `light.turn_off`) adımı yok; üstelik `floor_id: kat_0` seçildiği için Çalışma Odası veya Küçük Mutfak'taki hareket de Giriş ışığını yakıyor!<br>2) Altındaki *"Giriş holü hareketle ışık"* aynı lambayı lux kontrolsüz yönetiyor. | İki otomasyonu tek bir otomasyonda birleştirin; tetikleyici olarak yalnızca giriş hareket sensörünü (`binary_sensor.bthome_sensor_e04d_motion`) ve 2 dk kapatma gecikmesini kullanın. |
| **Giriş kapısı açılınca ışığı yak ve zamanla kapat** (`Satır 815–849`) & **Giriş kapısı açılınca ışığı yak** (`Satır 865–890`) | Aynı bölge (`area_id: giris`) kapı açılışını dinleyen iki ayrı otomasyon var. `865.` satırdaki otomasyonda ne gece (`sun.is_set`) koşulu ne de otomatik kapatma var; gündüz de giriş ışıklarını açık bırakıyor. | İhtiyaca göre `865.` satırdaki mükerrer otomasyonu devre dışı bırakın veya `815.` satırdaki otomasyonla birleştirin. |
| **Tum Isiklar Hafiza ve Kapat** (`Satır 392–421`) | HA yeniden başladığında `input_boolean.isiklar_hafizada` `on` kalmışsa `scene.lights_snapshot` uçucu (in-memory) sahnesi silindiği için `else` kolu çalışamaz. | `else` koluna sahne kontrolü ekleyin veya HA başlangıcında `isiklar_hafizada` yardımcısını `off` konumuna sıfırlayın. |
| **Kırmızı blu button 1 press merdiven on off** (`Satır 599–600`) | `conditions:` altında `- condition: []` şeklinde boş/hatalı bir koşul dizisi bulunuyor. | `conditions: []` olarak temizleyin. |
| **Banyo Fanı - Dinamik Nem Kontrolü** (`Satır 261–269`) | Şablonda `\| float` filtrelerine varsayılan değer verilmemiş (`\| float(0)` olmalı). Sensör geçici `unavailable` olduğunda şablon hatası üretir. | `\| float` ifadelerini `\| float(0)` olarak güncelleyin. |

---

## 4. Entegrasyonlar, Ağ IP Çakışmaları ve 204 `Unavailable` Varlık

### 4.1. Yerel Ağda DHCP IP Kayması / Çakışması Yaşayan Cihazlar

Sistem günlükleri ve cihaz kayıtları çapraz kontrol edildiğinde statik IP (DHCP rezervasyonu) eksikliğinden kaynaklanan **doğrudan IP çakışmaları** tespit edilmiştir:

1. **İki Shelly Wall Display Aynı IP'de (`192.168.1.190`):**
   * `ShellyWallDisplay-000822B6A55E` (*Çalışma Odası Wall Display*) → `http://192.168.1.190` (**Çalışıyor**, ancak logda `No PONG received after 27.5 seconds` kopması var).
   * `ShellyWallDisplay-000822A04555` (*Çalışma Odası masabaşı*) → `http://192.168.1.190` (**`setup_retry` hatasında!** HA bu IP'de `000822A04555` ararken `000822B6A55E` yanıt verdiği için bağlantıyı reddediyor).
   * `ShellyWallDisplay-0008220AFA33` (*ShellyWallDisplay yatak başı*) → `http://192.168.1.246` (**`setup_retry` hatasında!** Bu iki Wall Display toplam **25 yetim `unavailable` varlık** üretiyor).
   * **Çözüm:** Eğer `000822A04555` ve `0008220AFA33` eski/değiştirilmiş (X2i modeline geçilmiş) cihazlarsa **Ayarlar → Cihazlar ve Hizmetler → Shelly** altından bu iki eski girdiyi silin. Hâlâ kullanımdalarsa ekranları üzerinden yeni IP adreslerini kontrol edip **Yeniden Yapılandır (Reconfigure)** seçeneğiyle güncel IP'lerini girin ve modemden statik IP sabitlemesi yapın.
2. **ESPHome `nodemcu-02` (`192.168.1.6`) IP Çakışması ve Kapalı Kartlar:**
   * Home Assistant `nodemcu-02` kartına `192.168.1.6:6053` adresinden bağlanmaya çalışıyor (`Connect call failed`), fakat yerel ağ ARP tablosunda **`192.168.1.6` adresini şu an `00:EB:D8:C0:B4:7C` MAC adresli TP-Link ağ cihazı kullanıyor!**
   * `led-dimmer` (`192.168.1.110`) ve `calsma-odas` (`192.168.1.205` — anlık kopma) için de bağlantı uyarıları mevcut; ayrıca `shellyplug-s-977CB6` (`192.168.1.89` — *Çalışma Odası elektronik masa*) zaman zaman veri çekme hatası (`ERROR`) veriyor.
   * **Çözüm:** Modem DHCP tablosunda TP-Link AP/cihazlar, Shelly'ler ve ESPHome kartları için çakışmayan sabit IP aralıkları ayırın. Artık fişten çekilmiş olan `led-dimmer` ve `nodemcu-02` kartlarını kullanmıyorsanız ESPHome entegrasyonundan kaldırın.
3. **`homeassistant.local` mDNS / URL Ayarı:**
   * Yerel ağda `homeassistant.local` sorgusu IPv4 adresi (`192.168.1.10`) yerine yalnızca IPv6 (`fe80::...` / `fd89::...`) döndürmektedir ve Home Assistant içinde `internal_url` / `external_url` boştur (`None`). **Ayarlar → Sistem → Ağ → Home Assistant URL** altından Yerel Ağ URL'sini `http://192.168.1.10:8123` olarak açıkça tanımlamanız TTS (sesli bildirim) ve medya oynatıcılar (Cast / Wall Display) için bağlantı sorunlarını önler.

### 4.2. 204 `Unavailable` Varlığın Kaynak Dağılımı ve Temizliği

> [!IMPORTANT]
> **SmartThings Entegrasyonu Shelly Cihazlarınızı Buluttan İkinci Kez Çekerek 116 Bozuk Varlık Üretiyor!**  
> Sistemdeki 204 `unavailable` varlığın **%57'si (116 varlık)** tek başına `smartthings` entegrasyonundan gelmektedir. İncelemede SmartThings altındaki cihazların büyük çoğunluğunun Samsung cihazı değil (`SBDW-002C`, `SAWD-0A1XX10EU1`, `SNSW-102P16EU`), **Shelly Cloud → SmartThings → Home Assistant** üzerinden buluttan geri gelen mükerrer Shelly kopyaları (`12 Güç`, `2) 6 Güç`, `_2` uzantılı ikiz sensörler) olduğu görülmüştür.

| Platform / Kaynak | `Unavailable` Sayısı | Kök Neden | Yapılması Gereken İşlem |
| :--- | :---: | :--- | :--- |
| **`smartthings`** | **116** | Shelly cihazlarının SmartThings bulutu üzerinden ikinci kez HA'ya aktarılması ve eski bulut kayıtları. | SmartThings uygulamasından Shelly hesap bağlantısını kaldırın (yalnızca Samsung TV vb. gerçek SmartThings cihazları kalsın), ardından HA'da SmartThings entegrasyonunu yeniden yükleyip yetim cihazları silin. |
| **`shelly` (`restored`)** | **25** | `setup_retry` durumundaki 2 Wall Display (`0008220AFA33` ve `000822A04555`). | Eski kayıtları silin veya yeni IP adresleriyle yeniden yapılandırın. |
| **`ibeacon` (`restored`)** | **22** | Rastgele MAC adresi değiştiren 11 geçici BLE beacon (`CARe`, `Piston Animal`, `ESPresense` vb.). | **Ayarlar → Cihazlar ve Hizmetler → iBeacon Tracker** altından artık kullanılmayan geçici cihazları silin. |
| **`mqtt` (ESPresense)** | **10** | `ESPresense calisma_odasi` cihazı çevrimdışı (`connectivity: off`). | Çalışma odasında artık ESPHome LD2410 + Bluetooth Proxy kullanıldığı için eski MQTT `ESPresense calisma_odasi` cihaz kaydını MQTT entegrasyonundan silin. |
| **`esphome`** | **6** | `NodeMCU 02` (IP çakışması: `192.168.1.6`) ve sökülen `Led-dimmer` (`192.168.1.110`). | `NodeMCU 02`'ye yeni IP verip yeniden bağlayın; sökülen `Led-dimmer` cihazını kaldırın. |
| **`music_assistant`** | **7** | Kapalı istemciler (`Kaya MacBook Air`) ve 3 yetim (`restored`) oynatıcı (`Google Home Speaker 2`, `Samsung TV`). | Yetim (`restored`) medya oynatıcı varlıklarını Varlıklar listesinden temizleyin. |
| **`hikvision` & `hikconnect`** | **3** | Yerel `hikvision` ("Kapı") her 60 sn'de bir `Connection Failed` veriyor; `hikconnect` bulut sorgusu >3 sn sürüyor. | Kapı zili zaten `Hikvision Doorbell` eklentisiyle (`192.168.1.100:8000`) sağlıklı çalışıyor; çalışmayan klasik `hikvision` entegrasyonunu kaldırın veya ISAPI port/şifresini düzeltin. |
| **Diğer (`home_connect`, `webostv`, `wled`, yardımcılar)** | **15** | Bekleme modunda kapalı bulaşık makinesi ve LG TV (normal davranış) + 4 eski ısıtma yardımcısı. | Yalnızca 4 yetim `isitma_*` yardımcısını silin; kapalı ev aletleri açıldığında aktif olur. |

---

## 5. Eklentiler (Add-ons) Denetimi ve Çakışmalar

Kurulu **24 eklenti** incelendiğinde aktif çökme döngüleri, mükerrer eklentiler ve log kirliliği tespit edilmiştir:

1. **`WatchYourLAN` (`1e3acdba_watchyourlan`) — Her 2 Dakikada Bir `ERROR exit status 1`:**
   * **Kök Neden:** Eklenti yapılandırmasında `"ifaces": "docker0 eth0"` ve `"tz": "Europe/Paris"` ayarlıdır. Oysa Raspberry Pi 5 (HAOS 18.5) üzerinde Ethernet arayüzünün adı `eth0` değil **`end0`**'dır! Olmayan `eth0` arayüzünü taramaya çalıştığı için 2 dakikada bir hata verip çıkmaktadır.
   * **Çözüm:** Zaten aynı görevi yapan **`NetAlertX Full Access`** eklentiniz çalışmaktadır. İki ARP tarayıcısını aynı anda çalıştırmak ağ trafiğini ve CPU yükünü gereksiz artırır: `WatchYourLAN`'ı kaldırın (veya kullanacaksanız `ifaces: "end0"` ve `tz: "Europe/Istanbul"` yapın). Ayrıca `NetAlertX` ayarlarında `tailscale0` ve kapalı `wlan0` arayüzlerini tarama dışına alın.
2. **`Advanced SSH & Web Terminal` (`a0d7b954_ssh`) `error` Durumunda + Çift SSH Eklentisi:**
   * Sistemde resmi **`Terminal & SSH` (`core_ssh`)** zaten çalışır (`started`) durumdayken ikinci bir SSH eklentisi olan `Advanced SSH & Web Terminal` de kurulmuş ve hem `password` hem `authorized_keys` boş bırakıldığı için `state=error` durumuna düşmüştür. İkisinden yalnızca birini tutun, diğerini kaldırın.
3. **3 Farklı Samba Eklentisi ve Durdurulmuş Eklentilerin Log Hatası Üretmesi:**
   * Sistemde aynı anda **3 Samba eklentisi** (`Samba share` [stopped], `Samba NAS` [stopped], `Samba NAS2` [started]) ve ayrıca durdurulmuş `motionEye`, `Stirling PDF` ve tek seferlik kurulum aracı olan **`Get HACS` (`cb646a50_get`)** bulunmaktadır.
   * Home Assistant Core bu durdurulmuş 6 eklenti için düzenli olarak `/addons/<slug>/stats` çağrısı yapmakta ve hem Core hem Supervisor loglarına sürekli `ERROR [homeassistant.components.hassio] Failed to call /addons/.../stats - App is not running` hatası yazmaktadır.
   * **Çözüm:** Kullanılmayan `Samba share`, `Samba NAS`, `Get HACS` ve kullanmıyorsanız `motionEye` (entegrasyonuyla birlikte) ile `Stirling PDF` eklentilerini kaldırın.
4. **`Music Assistant` (`d5369777_music_assistant`) Başlangıç `502` Hatası:**
   * Eklenti loglarında Home Assistant yeniden başlatılırken `ws://supervisor/core/api/websocket` adresinden `502 Invalid response status` hatası aldığı görülmektedir (Core tam ayağa kalkmadan bağlanmaya çalıştığı için). Sonrasında yeniden bağlanmış olsa da eklentiyi bir kez yeniden başlatıp `Home Assistant` sağlayıcı durumunu kontrol etmeniz önerilir.

---

## 6. ESPHome, Özel Bileşenler (`custom_components`) ve Veritabanı İstatistikleri

### 6.1. ESPHome YAML Dosyaları (`/config/esphome/`)
* **`esphome/calsma-odas.yaml` (HA 2027.5 Kırılma Uyarısı):** LD2410 radar sensörüne ait 3 sayısal ayar varlığı (`number.calisma_odasi_maksimum_hareket_menzili_gate`, `maksimum_hareketsiz_menzili_gate` ve `isik_esik_degeri`) birim olarak `'None'` döndürdüğü için Core loglarında **HA 2027.5'te çalışmayı durduracak** uyarısı veriyor. Çözüm olarak `calsma-odas.yaml` içinde ilgili `ld2410` `number` tanımlarına açık birim (`light_threshold:` altına `unit_of_measurement: "lx"` veya `device_class: ""`) ekleyip ESPHome Device Builder `2026.11.1` ile OTA güncellemesi gönderin.
* **`esphome/nodemcu-04.yaml` (Taslak Halinde Kalmış Dosya):** Satır `714–715`'te `ssid: "WIFI_ADINIZ"`, `password: "WIFI_SIFRENIZ"`, şifresiz `api:` ve eski `ota: platform: esphome` (liste `-` işareti olmadan) sözdizimi bulunmaktadır. Cihaz kullanımda değilse dosyayı arşivleyin; kullanılacaksa `!secret wifi_ssid`, `api: encryption:` ve `- platform: esphome` yapısına güncelleyin.
* **`esphome/computer-thermo.yaml`:** Diğer kartlar `!secret wifi_ssid` kullanırken bu dosyada `ssid: "Shelly"` sabit metin olarak yazılmış (bakım kolaylığı için `secrets.yaml` ile standartlaştırılabilir).

### 6.2. Özel Bileşenler (`custom_components`) ve HACS Eksikliği

> [!TIP]
> **HACS Kurulu Değil, Ancak 8 Özel Entegrasyon ve 7 Topluluk Kartı Manuel Duruyor**  
> `Get HACS` eklentisi indirilmiş fakat `/config/custom_components/` içinde `hacs` klasörü bulunmamaktadır. Bu nedenle `better_thermostat`, `dyson_local`, `hikconnect`, `localtuya`, `neonplan3d`, `padspan_ha`, `spook`, `tuya_local` entegrasyonları ve `lovelace-auto-entities` (2023 sürümü) gibi 7 özel arayüz kartı otomatik güncelleme takibi dışındadır. HACS kurarak tamamını tek merkezden güncel tutabilirsiniz.

Ayrıca mevcut Python kodlarında Home Assistant **2027.5 / 2027.8** sürümlerinde entegrasyonların tamamen yüklenememesine yol açacak **eski sabit (deprecation) kullanımları** saptanmıştır:

1. **`/config/custom_components/dyson_local/sensor.py` (Satır 21–23, 277, 299, 383, 406):**
   * `CONCENTRATION_MICROGRAMS_PER_CUBIC_METER` → `UnitOfDensity.MICROGRAMS_PER_CUBIC_METER`
   * `CONCENTRATION_MILLIGRAMS_PER_CUBIC_METER` → `UnitOfDensity.MILLIGRAMS_PER_CUBIC_METER`
   * `CONCENTRATION_PARTS_PER_MILLION` → `UnitOfRatio.PARTS_PER_MILLION`
2. **`/config/custom_components/dyson_local/config_flow.py` (Satır 51) & `hikconnect/config_flow.py` (Satır 49):**
   * `CONNECTION_CLASS = config_entries.CONN_CLASS_...` satırları kaldırılmalıdır (her iki bileşenin `manifest.json` dosyasında `iot_class` zaten tanımlıdır).

### 6.3. Recorder (Veritabanı) Bozuk İstatistikler ve Gösterge Panelleri
* **16 Bozuk Uzun Vadeli İstatistik (`no_state`):** Silinmiş veya adı değişmiş 16 sensöre ait yetim istatistik kaydı veritabanında durmaktadır (`sensor.s24_bluetooth_connection`, `sensor.teknik_oda_merdiven_guc_2`, `sensor.calisma_odasi_rgbw_plus_guc`, `sensor.jenna_battery_level`, `sensor.shellyplusrgbwpm_30c922580bfc_light_2_voltaj` vb.).
  * **Çözüm:** **Geliştirici Araçları (Developer Tools) → İstatistikler (Statistics)** sekmesine girip sağında **"Sorunu Düzelt (Fix Issue)"** yazan 16 kaydı tek tıkla temizleyin.
* **Gösterge Panelleri (Dashboards):** 7 özel panel taranmış olup `Plan` (`dashboard-deneme`) panelindeki kapalı `media_player.lg_webos_tv_55uf8507_zb` dışında kırık kart veya silinmiş varlık referansı bulunmamaktadır.

---

## 7. Önerilen Eylem Sırası (Hızlı Yol Haritası)

1. **Hemen (5 dk):** Google Drive veya NAS hedefini bağlayıp ilk **Tam Yedeği (Full Backup)** alın.
2. **YAML Düzeltmeleri (10 dk):** `packages/yerden_isitma.yaml` (Kat 3 çift sensör + `volume_flow_rate` birimi) ve `automations.yaml` (Çalışma Odası silinmiş LED, hafta sonu 08:00 panjur günleri, Yatak Odası buton `event.received` tetikleyicisi, Giriş ışık çakışmaları) düzeltmelerini uygulayıp YAML'ları yeniden yükleyin.
3. **Eklenti & Entegrasyon Temizliği (15 dk):** Mükerrer `Samba` (`core_samba`, `sambanas`), `Advanced SSH`, `Get HACS` ve `WatchYourLAN` eklentilerini kaldırın (veya `WatchYourLAN` arayüzünü `end0` yapın); SmartThings içindeki mükerrer Shelly bulut bağlantısını ayırın; eski Wall Display ve iBeacon/ESPresense yetim kayıtlarını temizleyin.
4. **Ağ Sabitleme & Geleceğe Hazırlık:** Modemde Shelly/ESPHome cihazlarına sabit DHCP IP atayın (`192.168.1.6` ve `192.168.1.190` çakışmalarını giderin), Geliştirici Araçları → İstatistikler altındaki 16 yetim kaydı silin ve `dyson_local` / `hikconnect` Python dosyalarındaki 2027 uyumluluk güncellemelerini uygulayın.
