# Niş Avcısı: çalışma notları

Bu depoda çalışan tüm yapay zekâ ajanları için. Kullanıcı Türkçe ve sade dil ister; değişikliğin kullanıcıya etkisini teknik ayrıntıdan önce söyle.

## Ne bu
Yapay zekâ ile YouTube içeriği üretecek kullanıcı için ücretsiz niş bulucu. YouTube Data API v3 ile nişleri Türkçe/İngilizce ve uzun/kısa video olarak ölçer, `out/<koşu>/rapor.md` yazar. Kullanıcı komut yazmaz: Claude `.claude/skills/nis-tara/SKILL.md` ile çalıştırıp özetler. Ayrıntı: `README.md`, `docs/tasarim.md` (modüller arası sözleşme), `docs/arastirma-2026-11-18.md` (kaynaklar).

## Çalıştırma / test
- `node src/cli.mjs durum` / `tara [--nisler a,b] [--dil tr,en] [--format uzun,kisa] [--gun 180]` / `kesfet "<tohum>" [--dil tr,en]`.
- Test: `npm test` (node:test, ağsız, `test/helpers/fake-fetch.mjs`). Örnek rapor: `node test/ornek-rapor.mjs <klasör>` (sahte veri, gerçek kotaya dokunmaz).
- Node 24, bağımlılık yok. Çıkış kodu: 0 başarı (erken durma dahil), 1 hata, 2 anahtar yok/geçersiz.

## Kurallar
- `.env`'i okuma, yazdırma, sohbete yapıştırma. Anahtar yalnız `X-Goog-Api-Key` başlığıyla googleapis.com'a gider; URL/log/hata/raporda görünmez.
- YouTube politikası (doğrulandı 2026-11-18): API verisi 30 günde silinir (`out/` her komutta temizlenir); türetilmiş metrik (oran, medyan, puan, gelir tahmini) yalnız `turetilmisMetrikEkiKabulEdildi: true` iken. Ham modda Claude da oran hesaplamaz, niş sıralamaz.
- Kota: günde 100 arama (ayrı kova), 10.000 birim; pay 95/9000. Gerçek taramayı gereksiz tekrarlama; test için sahte veri kullan.
- RPM bantları tahmin; raporda ve özette hep "üçüncü taraf tahmini".
- Fikir/niş önerisi veriden gelir (kesif + tarama); klişe liste verme.
- Kullanıcı açıkça istemeden git commit/push yok.

## Kararlar
- 2026-11-18: Proje açıldı. Kullanıcı: platform YouTube uzun video ağırlıklı ama karşılaştırmayı sistem yapsın; dil Türkçe ve İngilizce karşılaştırmalı; kullanım "Claude çalıştırsın, ben okuyayım". Yığın Node 24 bağımlılıksız.
- 2026-11-18: Tasarım v2 (iki egm incelemesinden sonra): fırsat = küçük/yeni kanal + izlenme/abone ≥ 3 + en az 2 kanal; puan yalnız grup içi sıralama, karşılaştırma mutlak sayılarla; arama süre filtresiz; veritabanı yok. Gerekçe `docs/tasarim.md` sonu.
- 2026-11-18: TikTok/Instagram ölçülmez (ücretsiz meşru veri yok, Türkiye'den doğrudan gelir kanıtı yok). Türkiye'den doğrulanmış tek doğrudan reklam geliri YouTube YPP.
- 2026-11-18: Depo herkese açık (YouTube denetimi https erişim + gizlilik adresi istiyor). Bu depoda commit e-postası GitHub noreply (yerel `git config`), iletişim e-posta değil Issues; `.env`/`out`/`data` git dışı. Gizliye çevirmek: `gh repo edit ertugrulunal9-ui/nis-avcisi --visibility private --accept-visibility-change-consequences` (form adresleri o zaman açılmaz).
- 2026-11-18: Türetilmiş metrikler raporun en üstünde TR+EN etiketle gösterilir; README'de resmî "Developed with YouTube" rozeti (YouTube marka şartı; uygulama adının yanında değil).
- 2026-11-19: Türetilmiş metrik eki başvurusu gönderildi; kabul gelene kadar ham mod. Formdaki taahhüt: kullanım amacı değişirse (aracı başkalarına açmak, satmak, sonuçları yayımlamak) önce YouTube'a yazılı bildirim ve onay.

## Güncel durum
- Tarih: 2026-12-03
- Son yapılan:
  - **2026-12-03: YouTube yanıt verdi, ret değil, ek bilgi istedi:** "analiz edilen verinin nasıl sunulduğunu gösteren örnek rapor", süre 7 iş günü (2026-12-14). Hazırlandı: `out/2026-11-18-2248/nis-avcisi-sample-report.pdf` (20 sayfa: İngilizce özet + gerçek ham rapor + sentetik türetilmiş rapor, İngilizce çeviri ve sütun kaynak etiketleriyle). Yanıt metni `docs/youtube-form-metni.md` → "Takip 1". Kod değişmedi, API çağrısı yapılmadı. **Kullanıcı PDF'i ve yanıtı 2026-12-03 ~23:30 TR aynı e-posta zincirinden gönderdi.** (19 Kasım 22:37 e-postası yalnız alındı bildirimiydi: proje numarası ve ekler görüldü.)
  - v1 yazıldı ve herkese açık: https://github.com/ertugrulunal9-ui/nis-avcisi (`main`). `src/` 11 modül, `test/` 10 dosya (82 test). Son gönderilen 95498b5; 1f899ca (not) yalnız yerelde.
  - İlk gerçek tarama 2026-11-18 22:48 TR (koşu `2026-11-18-2248`, ham mod, `--nisler osmanli,uzay`, tr+en): 8 arama + 14 birim, 8/8 hücre dolu, hücre başına 19–63 video, dil filtresi doğru. EN "universe explained" Marvel/oyun evreni getirdi → "space explained".
  - YouTube API uyum denetimi formu (türetilmiş metrik eki, "Analiz ve Raporlama") **2026-11-19 ~00:00 TR kullanıcı tarafından gönderildi.** Rehber `docs/youtube-form-metni.md`; 6 kanıt `out/form-ekleri/` (git dışı, `out/` temizliği 30 günde siler).
  - Denetim için: `PRIVACY.md`, `TERMS.md`, README'de İngilizce özet + "Developed with YouTube" rozeti; raporun en üstünde TR+EN "türetilmiş metrik YouTube verisi değildir" etiketi ve YouTube kaynak satırı (ff6d075).
  - İlk kesif ipucu (ölçülmedi): TR "osmanlı tarihi" önerilerinin çoğu KPSS; iki dilde "uyku belgeseli / for sleep".
- Doğrulandı mı: `npm test` 82/82. Gerçek uçta `durum`, `tara` (ham), `kesfet` çalıştı. GitHub sayfaları oturumsuz 200; uzak depoda `.env`/`out`/`data` yok; commit e-postaları noreply. **Türetilmiş mod gerçek veride denenmedi** (yalnız sentetik veriyle `node test/ornek-rapor.mjs`).
- Açık sorunlar:
  - Örnek rapor gönderildi; YouTube'un yeni yanıtı bekleniyor. PDF gerçek veri içerir, koşu klasörüyle 2026-12-18 sonrası silinir; sonra yeniden istenirse yeni ham tarama gerekir. Raporda türetilmiş sütunlar aracın kendi çıktısında tek tek işaretli değil (yalnız en üstte ve Yöntem'de toplu etiket); PDF'teki sütun etiketleri inceleme notu.
  - YouTube yanıtı bekleniyor; süre ve sonuç belirsiz. Form "YouTube ekosistemine bağımsız değer" şartı koyuyor; tek kişilik araç için ret olası. Kabul gelene kadar ham mod (Claude da oran hesaplamaz, niş sıralamaz).
  - Uzak depoya gönderilmemiş (push yok): 1f899ca ve 2026-12-03 not commit'i.
  - Tuzaklar: GitHub depo sayfası birkaç dakika önbellekten gelebilir (görüntüde `?nocache=<zaman>` + 3 sn bekle); bu PC'de Edge `--headless --screenshot` dosya yazmıyor → playwright-core (oyunfirsat `node_modules`'ünden, `createRequire`); form görüntü betikleri oturumun geçici klasöründeydi, kalıcı değil. Depo sayfasında katkıcı olarak "claude" görünüyor (Co-Authored-By satırı).
- Sıradaki adım:
  1. YouTube'un yanıtını bekle (aynı e-posta zinciri). Yeni bilgi isterse aynı zincirden yanıtla; 2026-12-18'den sonra örnek rapor istenirse PDF silinmiş olur, yeni ham tarama gerekir. YouTube kabul ederse `config/ayarlar.json`'da `turetilmisMetrikEkiKabulEdildi: true` → `node src/cli.mjs durum` → `node src/cli.mjs tara` (80 arama, günde bir) → `.claude/skills/nis-tara/SKILL.md`'ye göre özet.
  2. Ret gelirse gerekçeyi oku; ham modda kalmak ya da yeniden başvurmak kullanıcının kararı.
  3. Beklerken isteğe bağlı: `node src/cli.mjs kesfet "<konu>" --dil tr` (API kotası harcamaz) ile alt niş ipuçları.
