[← Ana sayfa](../README.md)

# GitHub Action

Her pull request'te depoyu [sekiz statik kurala](cli.md#kurallar) göre tarar, bulguları PR'a yorum olarak yazar ve yüksek riskli bulgu varsa kontrolü başarısız sayar. [GitHub Marketplace sayfası](https://github.com/marketplace/actions/tr-app-hukuk-pr-bot).

## Hızlı başlangıç

`.github/workflows/hukuk.yml` dosyasını oluşturun. API anahtarı gerekmez.

```yaml
name: Hukuki Denetim

on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  pull-requests: write

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
      - uses: AtaCanYmc/tr-app-hukuk@v1
```

`@v1` etiketi 1.x sürümlerini izler. Sabit bir sürüm için `@v1.3.0`, değişmez bir referans için commit SHA'sı kullanın.

## Nasıl çalışır?

```mermaid
flowchart TD
    A["Pull request"] --> B["Tüm depoda statik tarama"]
    B --> C{"Bulgu var mı?"}
    C -->|"Hayır"| D["Temiz raporu yorumla"]
    C -->|"Evet"| E{"LLM anahtarı var mı?"}
    E -->|"Hayır"| F["Statik raporu yorumla"]
    E -->|"Evet"| G["LLM değerlendirmesini rapora ekle"]
    G --> F
    F --> H{"Yüksek risk ve fail-on-risk açık mı?"}
    H -->|"Evet"| I["Kontrol başarısız"]
    H -->|"Hayır"| J["Kontrol başarılı"]
```

- **Yalnızca PR'da değişen satırları değil, tüm depoyu tarar.** Eski kodunuzdaki yüksek riskli bir bulgu da kontrolü başarısız yapar. Mevcut bir projeye eklerken önce `fail-on-risk: 'false'` ile başlayın.
- Yeni commit'lerde yeni yorum açmaz, önceki raporunu günceller.

## LLM değerlendirmesi

İsteğe bağlıdır ve yalnızca bulgu varsa çalışır. Bir sağlayıcının anahtarını ve o sağlayıcıya ait bir modeli birlikte verin:

```yaml
      - uses: AtaCanYmc/tr-app-hukuk@v1
        with:
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          model: claude-haiku-5-5
```

| Sağlayıcı | Anahtar girdisi | `model` |
| :--- | :--- | :--- |
| Google Gemini | `gemini-api-key` | Belirtilmezse `gemini-2.5-flash` |
| Anthropic Claude | `anthropic-api-key` | Zorunlu, örneğin `claude-haiku-5-5` |
| OpenAI | `openai-api-key` | Zorunlu, hesabınızda açık bir model |

`model` girdisinin varsayılanı bir Gemini modelidir. Claude veya OpenAI anahtarını modelsiz verirseniz çağrı hata alır ve rapor yalnızca statik bulgularla yayımlanır. Birden fazla anahtar verilirse sıra Gemini, Claude, OpenAI'dır.

> [!WARNING]
> Statik tarama runner üzerinde kalır. LLM anahtarı verdiğinizde ise bulgular, dosya yolları ve eşleşen kod satırlarıyla (en çok 120 karakter) birlikte seçtiğiniz sağlayıcıya gönderilir. Eşleşen satırlar PR yorumunda da görünür. Koda gömülü bir anahtar bulunursa anahtarın bir kısmı bu yolla açığa çıkabilir; böyle bir anahtarı hemen iptal edip yenileyin.

## Girdiler

Hiçbiri zorunlu değildir.

| Girdi | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `github-token` | `${{ github.token }}` | PR yorumu yazmak için kullanılır |
| `gemini-api-key` | boş | Google Gemini anahtarı |
| `anthropic-api-key` | boş | Anthropic Claude anahtarı |
| `openai-api-key` | boş | OpenAI anahtarı |
| `model` | `gemini-2.5-flash` | LLM değerlendirmesinde kullanılacak model |
| `fail-on-risk` | `'true'` | Yüksek riskli bulguda kontrolü başarısız sayar; orta riskli bulgular etkilemez |
| `pr-comment` | `'true'` | Raporu PR'a yazar; `'false'` ise rapor iş günlüğüne yazılır |

## Birleştirmeyi engelleme

Action tek başına birleştirmeyi durdurmaz. Deponuzda `main` için dal koruması veya ruleset tanımlayıp `audit` işini zorunlu kontrol olarak seçin.

## Sorun giderme

| Belirti | Neden ve çözüm |
| :--- | :--- |
| PR'da yorum yok | İş akışında `pull-requests: write` izni olduğunu kontrol edin. |
| Fork'tan gelen PR'da yorum yok | GitHub bu PR'lara salt okunur token verir ve gizli anahtarları aktarmaz. Raporu günlükte görmek için `pr-comment: 'false'` kullanın. |
| Raporda LLM bölümü yok | İş günlüğünde `LLM analizi sırasında uyarı` satırını arayın. En sık neden, anahtar ile modelin farklı sağlayıcılara ait olmasıdır. |
| Eski koddan bulgu geliyor | Tarama tüm depoyu kapsar. Bulguları temizleyene kadar `fail-on-risk: 'false'` kullanın. |
