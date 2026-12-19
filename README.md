# keenetic-dns-based-routes

Курированные списки доменов для вкладки **DNS-Based Routes** в KeeneticOS 5.0+.

Формат: один домен в строке, lowercase, без `*`, комментариев и приветствий. Поддомены Keenetic ловит автоматически по родительской записи.

## Списки

| Файл | Сервис |
|---|---|
| `facebook.list` | Facebook / Messenger |
| `instagram.list` | Instagram + блок Facebook |
| `meta.list` | Meta / Threads |
| `perplexity.list` | Perplexity |
| `speedtest.list` | Ookla Speedtest |
| `telegram.list` | Telegram |
| `whatsapp.list` | WhatsApp |
| `youtube.list` | YouTube |

## Как обновляется

Списки сверяются с источниками и дополняются только официальными доменами и эндпоинтами сервисов:

- `v2fly/domain-list-community`
- `itdoginfo/allow-domains`
- `Ground-Zerro/DomainMapper`
- `iamletenkov/keenetic_domains`
- `AKEB/domain_list_for_router`
- `vitalygashkov/rucens`

Опечатки и сквоттеры (`faceboook.com`, `achat-followers-instagram.com` и т.п.), широкие Google-домены и поддомены, уже покрытые родителем в том же списке, не добавляются.

Последнее обновление: 2026-12-19 (срез `v2fly/domain-list-community@eed93f0`).
