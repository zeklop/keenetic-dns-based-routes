# keenetic-dns-based-routes

Курированные списки доменов для вкладки **DNS-Based Routes** в KeeneticOS 5.0+.

Формат: один домен в строке, lowercase, без `*`, комментариев и приветствий. Поддомены Keenetic ловит автоматически по родительской записи.

## Списки

| Файл | Сервис |
|---|---|
| `cdn.list` | CDN-провайдеры (Amazon CloudFront/AWS, Akamai, Cloudflare, Fastly, Azure CDN, Imperva и др.), обычно используемые финансовыми приложениями |
| `facebook.list` | Facebook / Messenger |
| `imessage.list` | Apple iMessage / FaceTime / APNs / iCloud |
| `instagram.list` | Instagram + блок Facebook |
| `meta.list` | Meta / Threads |
| `perplexity.list` | Perplexity |
| `speedtest.list` | Ookla Speedtest |
| `telegram.list` | Telegram |
| `whatsapp.list` | WhatsApp |
| `youtube.list` | YouTube |

`imessage.list` включает Apple-exclusive домены APNs/FaceTime/iCloud (`apple.com`, `apple-dns.net`, `icloud.com`, `icloud-content.com`, `me.com`, `*.akadns.net`, `*.edgekey.net` и др.), чтобы iMessage работал даже при импорте только этого списка.

**Перекрытия CDN:** широкие корни из `cdn.list` (`akadns.net`, `edgekey.net`, `akamaihd.net`, `cloudflare.net`, `amazonaws.com` и т.п.) при дедупликации Keenetic/AWG Manager перекрывают узкие домены сервисных списков: например, `fbcdn-a.akamaihd.net` → `cdn.list`, `www.speedtest.net.cdn.cloudflare.net` → `cdn.list`, `ppl-ai-file-upload.s3.amazonaws.com` → `cdn.list`, а также Apple-exclusive `*.akadns.net` / `*.edgekey.net` из `imessage.list`. При разведении политик туннелей это надо учитывать.

## Как обновляется

Списки сверяются с источниками и дополняются только официальными доменами и эндпоинтами сервисов:

- `v2fly/domain-list-community`
- `itdoginfo/allow-domains`
- `Ground-Zerro/DomainMapper`
- `iamletenkov/keenetic_domains`
- `AKEB/domain_list_for_router`
- `vitalygashkov/rucens`

Опечатки и сквоттеры (`faceboook.com`, `achat-followers-instagram.com` и т.п.), широкие Google-домены и поддомены, уже покрытые родителем в том же списке, не добавляются.

Последнее обновление: 2026-12-23 (срез `v2fly/domain-list-community@eed93f0`, `DomainMapper@124e975`, `roscomvpn-geosite@aa059fc`).
