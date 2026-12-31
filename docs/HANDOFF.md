# HANDOFF

Projenin güncel durumu, açık işler ve bilinen tuzaklar. Sürüm geçmişi `CHANGELOG.md`'de.

## Durum — 2026-12-31

- Site: https://repeaters.aprsagent.com, depo `TA3HX/turkey-repeaters`. Eski `TA3HRJ` adresi
  yönlendiriyor.
- Barındırma 2026-12-28'den beri projenin kendi sunucusunda: push edilen sürüm en geç ~10 dakikada
  çekiliyor. GitHub Pages yedek; "built" durumu canlı sitenin güncellendiğini göstermez. Yayın,
  canlıdaki `sw.js` sürümüne ve `data/repeaters.min.json` içindeki `count` değerine bakılarak
  doğrulanır. `docs/CNAME` ve Pages ayarları değiştirilmez.
- Veri: 523 kayıt. `repeaters.json` ile `repeaters.min.json` alan alan aynı.
- Service worker önbelleği `v7`.
- Repodaki `firestore.rules` yayındaki kural (2026-10-23'te canlıda denendi).

### 2026-12-31 kontrolünde değişenler

- **Veri:** AT_425 ve AT_468'in bandı frekansıyla çelişiyordu (145.725 "UHF", 439.275 "VHF"); kayma
  da banda göre atandığı için gönderme frekansı amatör bandın dışına ya da yanlış yere düşüyordu.
  Band ve kayma frekansa göre düzeltildi (`data/overrides.json`). Frekansların kendisi birincil
  kaynaktan doğrulanmadı. Dört konum adının sonundaki boşluk silindi.
- **Çift kayıtlar:** iki kaynaktan birebir aynı ad ve frekansla gelen 7 röle birleştirildi (574 → 567).
  Kesin koordinatlı AT kaydı kaldı; AK kaydındaki çağrı işareti ve locator ona taşındı. Eşleşmeler
  `overrides.json`'da (`"remove": true, "merged_into"`). Silinen kayıtlarda oy yoktu.
- **Farklı adlarla yazılmış çiftler:** 44 kayıt daha birleştirildi (567 → 523): 39'u iki kaynakta ayrı
  yazımla geçen röleler, 5'i aynı kaynaktaki ya da komşu ildeki tekrarlar. 10 eksik çağrı işareti
  taşındı. Bunlardan AK_191'in frekansı 144.8 yerine 144800 yazılmıştı. AK_88 ve AK_89'daki 3 oy
  taşınmadı. AT_20 ve AT_264'ün tonu boş bırakıldı: kaynaklar çelişiyor (100.0 / 88.5 ya da tonsuz).
- **Service worker:** `data/*.json` artık network-first (4 sn içinde yanıt yoksa ya da çevrimdışıysa
  önbellek). Veri güncellemesi ilk açılışta görünüyor.
- **Sihirbaz:** hiçbir bant seçili değilken her şeyi dışa aktarıyordu; GPX/KML'de yazılan sayı dosyaya
  girenden fazlaydı; bölgesi olmayan RepeaterBook satırları hiç dışa aktarılamıyordu. Dışa
  aktarılacak kayıt yoksa düğme kapalı.
- **Arayüz:** dil değişince tablo satırları da yenileniyor; şehirler Türkçe alfabe sırasında; sonuç
  yoksa açıklama satırı; Esc ile pencere kapanıyor; sütun başlıkları klavyeyle sıralanıyor
  (`aria-sort`); ilk açılışta dil tarayıcı dilinden seçiliyor.
- **Güvenlik:** tabloya ve harita balonuna yazılan metinler `esc()` ile kaçışlanıyor; içe aktarılan
  CSV'deki HTML çalışmıyor.

## Açık kalanlar

- **AT_345 (Zonguldak Ereğli, 145.600) durumu belirsiz:** kaynakların biri pasif, diğeri aktif diyordu.
  Kalan kayıttaki "pasif" korundu; doğrulanmadı.
- **Kesinleşmeyen eşleşmeler** (iki kayıt da duruyor):
  - AK_280 / AT_430 (Kahramanmaraş 439.2375): yer Ahır Dağı mı, dernek adresi mi.
  - AK_345 / AT_513 (Tokat 439.175): "Bakırköy" büyük olasılıkla Zile Bayırköy.
  - AK_356 / AT_338 (Şanlıurfa 439.150): Atatürk Ormanı mı, Kaşmer Dağı mı.
  - AK_281 / AT_448 (Kahramanmaraş 439.2625): Başkonuş Dağı adı yalnızca AK kaydında.
  - AK_7 / AT_436 (Adana 433.400): çağrı işaretleri farklı, ayrı kayıt sayıldı.
- **AT_143 (Espiye İmamtepe) koordinatı şüpheli:** AT_141'deki İmam Tepe'den 58 km uzakta.
- **EchoLink "-R" kayıtları** aynı rölenin EchoLink girişi; ayrı kayıt olarak bırakıldı.
- **Aynı kanal adları:** aynı yerdeki VHF ve UHF röleler 10 karakterlik adda çakışıyor (76 ad).
- **family.css bir kopya:** 1.0 + 1.1'in `.legal` düzeltmesi. Standarttaki 1.2 paleti harita ve rozet
  renklerini değiştirirdi. Eşitlemek için: `wrap bar` → `wrap fam-row`, renkleri gözle kontrol et,
  dosyayı kopyala, SW sürümünü artır. Yerinde düzenleme yapılmaz.
- **Betikle tekrar tekrar ±1 oy** kuralla engellenemiyor; Cloud Function gerekir.
- 2026-10-10'dan önceki oy sayaçları şişmiş olabilir: o tarihe kadar değiştirilen oyun eskisi
  düşülmüyordu. Ayıklanamaz.

## Standarttan bilinçli sapmalar

- İçerik genişliği 1440px (standart 1040px): tablo 17 sütunlu.
- EchoLink, RepeaterBook, CHIRP, AnyTone için ® yok; sahiplerinin belgesiyle doğrulanmadı, genel
  "olabilir" cümlesi kapsıyor. Kanıt bulunursa `lgTm2` (EN/TR) ve README'ye eklenir.
- Alt bilgide ve yasal metinde kaynak sitelerin adı geçmiyor (b216ea1); metin "Türk amatör telsiz
  kaynakları" diyor.

## Oylama (Firestore)

- Tek belge: `aggregates/votes`. `castVote` `set(…, {merge:true})` ile yazıyor; `set()` noktayı yol
  saymadığı için alanlar düz ve noktalı: `"AT_1.wy"`. Okurken `unflattenVotes()` bunları nesneye
  katlıyor. Yazma biçimi değişecekse (`update()` ya da iç içe nesne) önce veri taşınmalı; iki biçim
  aynı rölede birlikte bulunursa biri diğerinin üstüne yazılır.
- Her yazma `_last: "AT_1.w"` gönderiyor. Kural, değişebilecek iki sayacın adını bundan kuruyor:
  her biri en çok ±1, 0'ın altına inmez, alan silinemez, kimlik `^A[TK]_[0-9]+$`.
- Kuralda `affectedKeys().toList()` kullanılmamalı: bunu kullanan ilk sürüm bütün oyları
  `permission-denied` ile reddetti (2026-10-23). Yalnızca `get`, `hasOnly`, `removedKeys`, `matches`
  ve `+` kullanılıyor.
- Kural değişince canlıda denenecekler: +1 ve ardından −1 geçmeli; sayacı 5 yapmak, desen dışı alan ve
  alan silme reddedilmeli. Belgeyi merge'süz yazan deneme yapılmaz; kural bozuksa bütün oyları siler.
  Rules Playground bu belgede "unknown error" veriyor.
- `castVote`, `user_votes` okunmadan (`myVotesLoaded`) hiçbir şey yazmıyor. Yalnızca veritabanındaki
  rölelerde oy düğmesi var (`isVotableId`).

## Dışa aktarma

- CHIRP ve Anytone analog FM kanal yazıyor: DMR / NXDN / D-STAR ve çapraz bant (CROSS) dışarıda.
  CROSS kayıtlarında diğer banttaki giriş frekansı veride yok. C4FM kalıyor; çoğu analog da geçiriyor.
- Anytone: CTCSS decode "Off", encode ton.
- Yalnızca genel CSV UTF-8 BOM ile başlıyor. CHIRP/Anytone içe aktarıcıları ilk başlığı adıyla eşliyor.

## Tuzaklar

- **Firebase hataları sessizce yutuluyor** (`.catch(()=>{})`). Konsolda `firebaseReady`, `fbUid`,
  `voteAggregates`'e bak.
- **Gizli sekmede Firebase yüklenmez:** `requestIdleCallback` orada çalışmıyor. Testte
  `loadFirebase()` elle çağrılır.
- **Tablo:** `.table-scroll` ekran yüksekliğiyle sınırlı, başlık ve Topluluk sütunu sabit. Sütun
  eklenirse `renderTable`'daki `cells[i]` indeksleri (`loc-cell`) ve `colspan` 17 değerleri kontrol
  edilmeli. Sabit başlıkta `border-collapse` kenarlığı yapışmaz; çizgi `box-shadow` ile.
- **`.wrap` padding'i `main`'i ezer:** `main.wrap{…}` kullan.
- **`stateToURL()` adresi her filtrede yeniden yazıyor;** Hakkında sekmesinde `#legal` korunuyor.
- **`toLowerCase()` "İ"yi iki karaktere çevirir.** Metin karşılaştırmada `foldSearch()`, sıralamada
  `localeCompare(…, "tr")`.
- **Service worker sürümü:** sayfadan `fetch('sw.js')` önbellekten eski sürümü döndürebilir. Canlı
  sürüm `curl` ile ya da `caches.keys()` ile ölçülür.
- **`docs/assets/vendor/` `-text`:** leaflet.css CRLF ile geliyor; satır sonu değişirse SRI özeti bozulur.
- **Unicode kaçışları:** bazı düzenleme araçları ters eğik çizgili kaçışı gerçek (görünmez) karaktere
  çeviriyor. Bu tür satırlardan sonra bayt düzeyinde kontrol et.
- **`scrape.py` ağ çağrısı yapmaz** ve `updated` tarihini çalıştığı güne çeker.
