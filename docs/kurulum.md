[← Ana sayfa](../README.md)

# Kurulum

Üç yol var. Hangisini seçerseniz seçin sonuç aynıdır: `SKILL.md` ve `references/` klasörü asistanınızın yetenek dizinine kopyalanır.

| Yol | Nereye kurar? | Ne zaman seçmeli? |
| :--- | :--- | :--- |
| [Skills CLI](#skills-cli) | Proje veya kullanıcı dizini | Çoğu durumda |
| [Depo betiği](#depo-betiği) | Yalnızca bulunduğunuz proje | Yeteneği ekiple birlikte depoda tutmak için |
| [Kabuk betiği](#kabuk-betiği) | Yalnızca kullanıcı dizini | Node.js olmayan makinelerde |

## Skills CLI

```bash
# Bulunduğunuz projeye
npx skills add AtaCanYmc/tr-app-hukuk

# Kullanıcı dizinine, tüm projeler için
npx skills add AtaCanYmc/tr-app-hukuk -g

# Soru sormadan, seçtiğiniz asistanlara
npx skills add AtaCanYmc/tr-app-hukuk --agent claude-code cursor antigravity -y
```

## Depo betiği

Node.js gerekir. Hedef belirtmezseniz Claude Code için kurar.

```bash
npx github:AtaCanYmc/tr-app-hukuk --target=cursor
```

| Hedef | Proje içindeki dizin |
| :--- | :--- |
| `claude` (varsayılan) | `.claude/skills/tr-app-hukuk/` |
| `cursor` | `.cursor/skills/tr-app-hukuk/` |
| `gemini` | `.gemini/skills/tr-app-hukuk/` |
| `copilot` | `.github/skills/tr-app-hukuk/` |
| `windsurf` | `.windsurf/skills/tr-app-hukuk/` |
| `all` | Yukarıdakilerin tümü |

Ne yazılacağını önceden görmek için `--dry-run` ekleyin.

## Kabuk betiği

Betikleri çalıştırmadan önce okuyabilirsiniz: [`install.sh`](../install.sh), [`install.ps1`](../install.ps1).

macOS ve Linux:

```bash
# Makinede bulunan asistanlara
curl -fsSL https://raw.githubusercontent.com/AtaCanYmc/tr-app-hukuk/main/install.sh | sh

# Tek bir asistana
curl -fsSL https://raw.githubusercontent.com/AtaCanYmc/tr-app-hukuk/main/install.sh | sh -s -- --claude
```

Windows PowerShell:

```powershell
# Makinede bulunan asistanlara
irm https://raw.githubusercontent.com/AtaCanYmc/tr-app-hukuk/main/install.ps1 | iex

# Tek bir asistana (depoyu klonladıktan sonra)
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Claude
```

| Asistan | `install.sh` | `install.ps1` | Kullanıcı dizini |
| :--- | :--- | :--- | :--- |
| Claude Code | `--claude` | `-Claude` | `~/.claude/skills/` |
| Cursor | `--cursor` | `-Cursor` | `~/.cursor/skills/` |
| Google Antigravity, Gemini | `--gemini` | `-Gemini` | `~/.gemini/antigravity/skills/` |
| GitHub Copilot, Codex | `--copilot` | `-Copilot` | `~/.codex/skills/` |
| Windsurf | `--windsurf` | `-Windsurf` | `~/.windsurf/skills/` |
| Tümü | `--all` | `-All` | Yukarıdakilerin tümü |

Bilinen bir asistan bulunamazsa betikler `~/.skills/tr-app-hukuk/` dizinine kurar.

## Elle kurulum

```bash
git clone --depth 1 https://github.com/AtaCanYmc/tr-app-hukuk.git
mkdir -p .claude/skills
cp -R tr-app-hukuk/skills/tr-app-hukuk .claude/skills/
```

Başka bir asistan için `.claude/skills` yerine yukarıdaki tablodan ilgili dizini yazın.

## Kurulumu doğrulama

Asistanınızda yeni bir oturum açıp şunu yazın:

```text
Projemi hukuki olarak tara
```

Yanıt, yedi başlığı içeren bir tablo ve `dosya:satır` referansları içermelidir.

## Güncelleme ve kaldırma

Güncellemek için kurulum komutunu yeniden çalıştırın. Kaldırmak için `tr-app-hukuk` yetenek dizinini silin; başka bir yere dosya yazılmaz.
