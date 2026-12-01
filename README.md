# Sevr'den Doğan Trabzon — Hearts of Iron IV Modu

**Sèvres**'te doğan bir Trabzon / alternatif Türkiye senaryosu — **alternatif tarih** modu, Paradox **Hearts of Iron IV**. Harita, ülke etiketi (country tag), bayrak ve yeni odaklar içerir.

- **Oyun içi ad:** `Sevr'den Doğan Trabzon`
- **Mod sürümü:** `0.1.0` (`descriptor.mod`) / `0.1` (eski dış `.mod`)
- **Desteklenen oyun sürümü:** `1.19.*`
- **Kategoriler (tags, `descriptor.mod`):** Alternative History, Events, National Focuses, Gameplay, Map, Military
  *(Not: eski dış `.mod` bunun yerine `Ideologies` içeriyordu; asıl oyun `descriptor.mod`'unu okur.)*
- **Dil:** `localisation/english` (`l_english`)
- **Küçük resim:** `thumbnail.png`
- **Yapay zeka destekli:** Evet; bu mod yapay zeka desteğiyle hazırlanmıştır. İçerik kapsamlı oyun içi testten geçmemiş olabilir; hatalar çıkabilir.

## İçerik

Repo kökü = mod klasörü. Varsa klasörler:

- `common/` — `ai_strategy`, `ai_strategy_plans`, `bookmarks`, `bop`, `characters`, `countries`, `country_leader`, `country_tags`, `decisions`, `ideas`, `military_industrial_organization`, `names`, `national_focus`, `on_actions`, `opinion_modifiers`, `scripted_effects`, `scripted_guis`, `scripted_localisation`, `scripted_triggers`
- `events/` — `TRB_events.txt`, `Turkey.txt`
- `gfx/` — `flags`, `interface`, `super_events`
- `map/` — harita değişiklikleri
- `history/`, `interface/`
- `localisation/english/`
- `descriptor.mod`, `thumbnail.png`

**Not:** Repo klasör adı `SevrdenDoganTrabzon` (GitHub adında apostrof olmaz); oyun içi `name=` değişmedi.

## Kurulum (Hearts of Iron IV)

1. Bu repo'nun **içindeki dosyaları** şu klasöre kopyala/clone'la:
   `.../Hearts of Iron IV/mod/SevrdenDoganTrabzon`
   *(İstersen klasörü `Sevr'denDoganTrabzon` diye de adlandırabilirsin; `path=`'i ona göre ayarla.)*
2. `.../Hearts of Iron IV/mod/` dizininde bir `.mod` dosyası oluştur; içine repo'daki `descriptor.mod` içeriğini koyup `path` satırını ekle:

   ```
   name="Sevr'den Doğan Trabzon"
   path="mod/SevrdenDoganTrabzon"
   supported_version="1.19.*"
   ```

3. Başlatıcıda (Launcher) modu etkinleştir, **yeni oyun** başlat.

## Lisans

MIT — bkz. `LICENSE`. Vanilla HOI4 / Paradox içeriği kendi şartlarına tabidir.
