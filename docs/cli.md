[← Ana sayfa](../README.md)

# Komut satırı taraması

Asistan kullanmadan, bulunduğunuz dizini sekiz kurala göre tarar. Node.js dışında bağımlılığı yoktur ve tarama sırasında ağ isteği yapmaz.

```bash
npx github:AtaCanYmc/tr-app-hukuk --check
```

Örnek çıktı (kısaltılmış):

```text
🔍 tr-app-hukuk Headless Denetim Raporu (v1.3.0)
Taranan Dosya: 3 | Toplam Bulgu: 3
Risk Dağılımı: 2 Yüksek | 1 Orta | 0 Düşük

● [Yüksek] İstemciye Sızan Supabase service_role veya Gizli Anahtar (6698 sayılı KVKK m. 12 (Veri Güvenliği))
  Dosya: src/db.ts:3
  Kod:   process.env.NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY,
  Ceza:  17.092.242 TL (KVKK m.12)
```

## Seçenekler

| Seçenek | Ne yapar? | Çıkış kodu |
| :--- | :--- | :--- |
| `--check` | Bulguları terminale yazar | Risk düzeyi ne olursa olsun bulgu varsa `1`, yoksa `0` |
| `--json` | Raporu JSON olarak yazar | Bulgu olsa da `0` |
| `--print` | `SKILL.md` içeriğini yazar | `0` |
| `--dry-run` | Kurulumu dosya yazmadan gösterir | `0` |

JSON alanları [`rapor-semasi.json`](../skills/tr-app-hukuk/references/rapor-semasi.json) dosyasında tanımlıdır. Yalnızca yüksek riskli bulguları almak için:

```bash
npx github:AtaCanYmc/tr-app-hukuk --json | jq '.findings[] | select(.risk == "Yüksek")'
```

## Kurallar

| Kural | Ne arar? | Dayanak | Risk |
| :--- | :--- | :--- | :---: |
| `TR-LAW-001` | Otomatik yenilenen abonelik | 6502 m.48, m.62 | Yüksek |
| `TR-LAW-002` | Kart saklama ayarları | KVKK m.12, 6502 | Orta |
| `TR-LAW-003` | E-posta gönderim çağrıları | 6563 m.6, m.8 | Yüksek |
| `TR-LAW-004` | Sentry, Mixpanel, Datadog, Firebase ve Segment içe aktarımları | KVKK m.9, m.12 | Orta |
| `TR-LAW-005` | İstemciye açılan `service_role` anahtarı | KVKK m.12 | Yüksek |
| `TR-LAW-006` | SMS sağlayıcıları ve gönderim çağrıları | 6563, İYS | Yüksek |
| `TR-LAW-007` | Google Fonts CDN adresleri | KVKK m.9 | Orta |
| `TR-LAW-008` | Aydınlatma ile açık rızayı birleştiren onay metni | KVKK m.5, m.10 | Yüksek |

## Taramanın sınırları

- Kurallar satır satır çalışan düzenli ifadelerdir. Örneğin her e-posta gönderimi işaretlenir; iletinin ticari olup olmadığına siz karar verirsiniz.
- Yalnızca `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.py` ve `.html` dosyaları okunur. Swift, Kotlin, Dart, Vue ve SQL dosyaları okunmaz.
- `node_modules`, `dist`, `build`, `references` ve noktayla başlayan dizinler atlanır.
- Telif (5846), yer sağlayıcı (5651), sözleşme onayı ve RLS eksikliği için kural yoktur. Bu başlıkları asistan taraması inceler.
- Bulgu çıkmaması, uygulamanın mevzuata uygun olduğunu göstermez.
