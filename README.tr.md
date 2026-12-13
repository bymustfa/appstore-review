# appstore-review

[English](README.md) | **Türkçe**

[![skills.sh](https://skills.sh/b/bymustfa/appstore-review)](https://skills.sh/bymustfa/appstore-review) [![installs](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbymustfa%2Fappstore-review%2Fbadges%2Finstalls.json)](https://skills.sh/bymustfa/appstore-review/appstore-review)

Bir iOS uygulamasını Apple App Review'a göndermeden önce inceleyen bir agent skill'i. Xcode projesini sık görülen ret
nedenleri için tarar, her bulguyu kodla karşılaştırarak yanlış alarmları eler ve kısa bir rapor verir:

- tek satırlık bir sonuç: `READY`, `BLOCKED` veya `READY, manual checks open`;
- gerçek bulgular: ilgili App Review Guideline maddesi, `dosya:satır` ve düzeltme;
- yanlış alarmlar: her birinin neden sorun olmadığıyla birlikte;
- hiçbir taramanın göremeyeceği App Store Connect kontrolleri (gizlilik etiketleri, yaş derecelendirmesi, demo hesap,
  ekran görüntüleri).

Projeyi okur; düzeltmelere sen "evet" diyene kadar hiçbir şeyi değiştirmez.

## Kurulum

```bash
npx skills add bymustfa/appstore-review
```

Ardından agent'ında (Claude Code, Codex, Cursor ve skill destekleyen diğerleri):

```text
/appstore-review            # bulunduğun klasör
/appstore-review path/to/app
```

Ya da sadece "bu uygulama App Store'a hazır mı?" diye sor.

## İsteğe bağlı: uyumluluk playbook'u

Skill tek başına projeyi [yerleşik kontrol listesine](references/checklist.md) göre inceler. Daha derin, otomatik bir
tarama için üçüncü taraf [app-store-compliance](https://github.com/mjmirza/app-store-compliance) playbook'unu ve guard
script'ini o projenin README'sindeki adımlarla kur. Bu repo onu içermez ve dağıtmaz; kendi lisansı vardır.

Skill playbook'u `$APP_STORE_COMPLIANCE_DIR`, `~/.claude/skills/app-store-compliance` veya
`~/.agents/skills/app-store-compliance` konumlarında arar.

## İsteğe bağlı: proje kuralları

Projeye özel kurallar eklemek için uygulamanın kök klasörüne bir `APPSTORE-REVIEW.md` koy: yasal URL'lerin, metin
kuralların, kabul edilmiş istisnalar, bilinen yanlış alarmlar. Skill önce bu dosyayı okur ve o projede varsayılanların
yerine bu kurallar geçerli olur.

## Repoda neler var

```text
SKILL.md                    agent'ın yüklediği giriş noktası
references/procedure.md     inceleme adımları
references/checklist.md     iOS App Review kuralları, guideline'a göre
```

Script yok, ağ çağrısı yok, hook yok.

## Katkı

Katkı kuralları [CONTRIBUTING.md](CONTRIBUTING.md) dosyasında, güvenlik açığı bildirimi [SECURITY.md](SECURITY.md)
dosyasında, davranış kuralları [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) dosyasında (hepsi İngilizce).

## Lisans

[MIT](LICENSE)
