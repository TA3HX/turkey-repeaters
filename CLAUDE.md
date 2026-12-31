# turkey-repeaters

Türkçe konuş. Kullanıcı Türkçe çalışıyor.

Türkiye amatör telsiz röle veritabanı — statik site. Canlı adres 2026-12-28'den beri GitHub Pages'te
değil, projenin kendi sunucusunda; `master`'a push edilen sürümü en geç ~10 dakikada kendisi çeker.
Canlı: <https://repeaters.aprsagent.com/> · Depo: `TA3HX/turkey-repeaters`

## Yapı

```
docs/            # site kökü — yayınlanan her şey burada
├── index.html   # tüm site tek dosyada
├── data/        # repeaters.json + repeaters.min.json (site bunu yükler)
├── sw.js        # service worker (PWA)
└── manifest.json
scripts/         # Python araçları
data/            # overrides.json (elle düzeltmeler), location_aliases_draft.json
.github/workflows/update-data.yml
```

## Veri hattı

```bash
python scripts/scrape.py           # repeaters.json'u yeniden üret + override uygula
python scripts/build_compact.py    # repeaters.min.json'u tek başına yeniden üret
python scripts/merge_repeaterbook.py path/to/export.csv
```

`build_compact.py` sitenin gerçekte yüklediği dosyayı üretir — veri değiştiyse bunu çalıştırmadan
yayın eksik kalır. `scrape.py` ve elle tetiklenen workflow da bunu çağırıyor.

## Veri elle bakılıyor — otomatik çekme yok

`scripts/scrape.py` adına rağmen dışarıdan veri çekmiyor; dosyada tek bir ağ çağrısı yok.
Yaptığı iş, mevcut `repeaters.json`'ı okuyup `data/overrides.json`'daki elle düzeltmeleri
uygulayarak yeniden yazmak. Kendi docstring'i de bunu söylüyor: *"External scraping has been
disabled. The database is now manually maintained."*

`.github/workflows/update-data.yml` yalnızca `workflow_dispatch` ile çalışıyor — **zamanlanmış
tetikleyici yok**, yani kendiliğinden hiçbir şey güncellenmiyor. Elle tetiklendiğinde
`build_compact.py` çalıştırıp değişiklik varsa commit'liyor.

README bir süre bunun tersini iddia ediyordu ("weekly automated data refresh", "aggregated from
multiple Turkish amateur radio sources", "refreshes automatically every Monday") ve düzeltildi.
İleride gerçek bir otomatik çekme eklenirse README'nin de birlikte güncellenmesi gerekir.

## Dış kaynaklardan veri alma

- `amatortelsizcilik.com.tr`'ye istek atılmaz: toplu çekim, tek sayfa, betik, `curl` ya da alt ajan
  fark etmez. Kullanım koşulları kazımayı ve yeniden yayımlamayı yasaklıyor; site sahibinin izni gerekir.
- Başka bir siteden veri okumadan önce kullanım koşullarına bakılır; betikli ya da toplu erişim için
  önce onay alınır.

## Konvansiyonlar

- Elle düzeltmeler koda değil `data/overrides.json`'a yazılır — böylece yeniden üretimde kaybolmaz.
- Şüpheli kayıtlar için `find_suspicious.py`, konum takma adları için `find_similar_locations.py`
  ve `apply_location_aliases.py` var; elle JSON düzenlemeden önce bunlara bak.
- `.claude/settings.local.json` kişisel yerel ayardır, `.gitignore`'da; commit'leme.
  `.claude/launch.json` (yerel önizleme sunucusu) depoda takip edilir.

## Oturum sonu

Anlamlı bir iş yaptıysan — bir karar verildi, bir şey kırılıp düzeldi, bir varsayım ölçüldü —
bitirmeden önce `docs/HANDOFF.md`'yi güncelle: nerede kalındı, ne açık kaldı, hangi tuzağa
düşüldü ve neden. Dosya yoksa oluştur.

Sohbet geçmişi kalıcı değildir. Repoda yazılı olmayan her şey oturumla birlikte gider.

## Git kimliği

Bu depoda kimlik **yerel** olarak ayarlı (`.git/config`); makinede global `.gitconfig` yok
ve olmamalı:

```
user.name  = TA3HX
user.email = 136229226+TA3HRJ@users.noreply.github.com
```

Yerel olması kasıtlı — klasör başka bir makineye taşındığında commit atmak için hiçbir
kurulum gerekmiyor. Özel e-posta adresi kullanma; noreply adresi hem gerçek adresi gizler
hem de commit'lerin GitHub hesabına düzgün atfedilmesini sağlar.
