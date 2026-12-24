<div align="center">

<img src="docs/assets/logo.svg" alt="" width="88" height="88">

# tr-app-hukuk

**Kodunuzdaki hukuki riski, dosya ve satır numarasıyla gösterir.**

KVKK, tüketici, e-ticaret, telif ve internet mevzuatı için<br>yapay zeka asistanı yeteneği, komut satırı aracı ve GitHub Action.

[![CI](https://github.com/AtaCanYmc/tr-app-hukuk/actions/workflows/ci.yml/badge.svg)](https://github.com/AtaCanYmc/tr-app-hukuk/actions/workflows/ci.yml)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-PR%20Bot-1D4ED8?logo=github)](https://github.com/marketplace/actions/tr-app-hukuk-pr-bot)
[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-1D4ED8)](LICENSE)

[Web sitesi](https://atacanymc.github.io/tr-app-hukuk/) | [Kurulum](docs/kurulum.md) | [Komut satırı](docs/cli.md) | [GitHub Action](docs/github-action.md)

</div>

![Üç kod parçasında işaretlenmiş satırlar ve yanlarında ilgili KVKK maddeleri](docs/assets/ornek-denetim.png)

## Hızlı başlangıç

Yeteneği projenize ekleyin:

```bash
npx skills add AtaCanYmc/tr-app-hukuk
```

Asistanınıza yazın:

```text
Projemi hukuki olarak tara
```

Claude Code, Cursor, Google Antigravity, Gemini, GitHub Copilot ve Windsurf için kurulum dizinleri hazırdır. Diğer yollar [kurulum kılavuzunda](docs/kurulum.md).

## Üç kullanım biçimi

| | Asistan yeteneği | Komut satırı | GitHub Action |
| :--- | :--- | :--- | :--- |
| **Ne zaman?** | Yayın öncesi kapsamlı inceleme | Hızlı yerel kontrol | Her pull request |
| **Nasıl çalışır?** | Asistan kodu okur ve yorumlar | 8 düzenli ifade kuralı | Aynı 8 kural, isteğe bağlı LLM yorumu |
| **Kapsam** | 7 başlığın tümü | [Kural listesi](docs/cli.md#kurallar) | [Kural listesi](docs/cli.md#kurallar) |
| **Kod nereye gider?** | Asistanınızın model sağlayıcısına | Makinenizde kalır | Runner'da kalır; LLM açıksa bulgular sağlayıcıya gider |

Komut satırından denemek için kurulum gerekmez:

```bash
npx github:AtaCanYmc/tr-app-hukuk --check
```

Pull request'lere eklemek için:

```yaml
- uses: AtaCanYmc/tr-app-hukuk@v1
```

İzinleri de içeren tam iş akışı [GitHub Action kılavuzunda](docs/github-action.md#hızlı-başlangıç).

## Neleri inceler?

Tutarlar, deponun 2026 referans dosyasındaki üst sınırlardır ve yüzde 25,49 yeniden değerleme oranını esas alır.

| Başlık | Dayanak | Ne aranır? | Üst sınır (2026) |
| :--- | :--- | :--- | ---: |
| Ödeme ve abonelik | 6502 | Ön bilgilendirme, mesafeli satış sözleşmesi, otomatik yenileme, cayma hakkı | 10.837.065 TL |
| Ticari ileti | 6563, İYS | E-posta ve SMS onayı, ret hakkı, gönderici kimliği | 42.930 TL |
| Telif | 5846 | Kullanıcı yüklemeleri için uyar-kaldır yolu | 365.000 TL |
| Yer sağlayıcı | 5651 | Tanıtıcı bilgiler, şikâyet kanalı, trafik kaydı | 1.000.000 TL |
| Aydınlatma ve açık rıza | KVKK m.5, m.10 | Formlarda aydınlatma bağlantısı, ayrı ve boş rıza kutusu | 1.709.200 TL |
| Yurt dışı aktarım | KVKK m.9 | Google Fonts, CDN, analitik ve telemetri istekleri | 17.092.242 TL |
| Veri güvenliği | KVKK m.12 | Supabase RLS, sızan anahtarlar, 72 saatlik ihlal bildirimi hazırlığı | 17.092.242 TL |

İhlal türüne göre ayrıntı: [ceza sınırları](skills/tr-app-hukuk/references/ceza-limitleri-2026.md), [kanun maddeleri](skills/tr-app-hukuk/references/kanun-maddeleri.md), [emsal kararlar](skills/tr-app-hukuk/references/emsal-kararlar.md).

## Asistana neler sorabilirsiniz?

| Amaç | Komut |
| :--- | :--- |
| Genel tarama | `Projemi hukuki olarak tara` |
| Veritabanı ve anahtarlar | `Supabase RLS politikalarını ve sızan gizli anahtarları denetle` |
| Yurt dışı istekler | `KVKK m.9 kapsamında yurt dışına giden istekleri listele` |
| Kampanya iletileri | `E-posta ve SMS gönderimlerinde İYS onayını kontrol et` |
| Formlar | `Formlarda aydınlatma ve açık rıza ayrımını incele` |
| Ödeme akışı | `Ön bilgilendirme ve mesafeli satış sözleşmesi onaylarını denetle` |

Yetenek, asistana taramayı salt okunur yapmasını söyler. Tarama bitince raporu `hukuk-denetim-raporu.md` olarak kaydetmek ve düzeltme yazmak için önce size sorar.

## Sınırlar

> [!IMPORTANT]
> tr-app-hukuk hukuki danışmanlık vermez. Temiz bir rapor, uygulamanızın mevzuata uygun olduğunu göstermez.

- Asistan yanıtları modele göre değişir ve hatalı olabilir. Emin olunamayan başlıkların `Doğrulanamadı` olarak işaretlenmesi istenir.
- Ceza tutarlarını ve karar numaralarını bir belgede kullanmadan önce [mevzuat.gov.tr](https://www.mevzuat.gov.tr) ve [Yargıtay Karar Arama](https://karararama.yargitay.gov.tr) üzerinden teyit edin.
- Komut satırı ve Action yalnızca kod kalıbı arar; [taramadığı dosya türleri ve başlıklar](docs/cli.md#taramanın-sınırları) vardır.

## Katkı

Yeni kural, mevzuat güncellemesi ve yanlış bulgu bildirimleri için [katkı kılavuzuna](CONTRIBUTING.md) bakın. Güvenlik açıklarını [güvenlik politikasındaki](SECURITY.md) özel kanaldan iletin. Planlar [yol haritasında](ROADMAP.md), sürümler [değişiklik günlüğünde](CHANGELOG.md).

## Lisans

[MIT](LICENSE)
