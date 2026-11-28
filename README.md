<p align="center"><img src="docs/release/5.0.0/banner.svg" width="100%" alt="AxiOm — VPN на своём ядре: работает при белых списках, сам переключает серверы, режет рекламу"></p>

<p align="center">
  <a href="https://github.com/AxiOm-Labs-Dev/AxiOm-v2/releases/latest"><img alt="Последняя версия" src="https://img.shields.io/github/v/release/AxiOm-Labs-Dev/AxiOm-v2?style=flat-square&label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=5B8DEF"></a>
  <img alt="Платформы" src="https://img.shields.io/badge/Android%20%C2%B7%20Windows%20%C2%B7%20Linux-2B2A28?style=flat-square">
  <a href="https://t.me/AxiOm_freedom"><img alt="Канал в Telegram" src="https://img.shields.io/badge/Telegram-%D0%BA%D0%B0%D0%BD%D0%B0%D0%BB-43B581?style=flat-square&logo=telegram&logoColor=white"></a>
</p>

**AxiOm** — VPN-клиент для Android, Windows и Linux на своём ядре, сделанном под российские сети. Одно нажатие на глобус — и вы защищены; дальше приложение само следит, чтобы интернет работал.

## ✨ Что умеет

- **⚙️ Своё ядро.** Провайдер не видит, какие зарубежные сайты вы открываете, и не может подсунуть вместо них заглушку. Страницы открываются быстрее.
- **🧱 Работает при белых списках.** AxiOm замечает их и пишет прямо: «Похоже, белые списки». На Android одним нажатием включается **AxiOm Telemost** — запасной канал через разрешённые сервисы.
- **🔄 Сам переключает серверы.** Сервер перестал отвечать — AxiOm перейдёт на самый быстрый из рабочих и скажет куда. Если не отвечает ничего, объяснит почему.
- **🇷🇺 Российские сайты — напрямую.** Банки, Госуслуги, маркетплейсы работают с обычного адреса, выключать VPN ради них не нужно.
- **🚫 Без рекламы и опасных сайтов** — во всех приложениях и браузерах сразу, без расширений.
- **💬 Поддержка прямо в приложении** — с фото, видео и голосовыми; ответ придёт туда же и в Telegram.
- **📱 Виджеты, плитка в шторке и ярлык** на Android; **обновления ставятся сами** на Android и Windows.

<p align="center"><img src="docs/release/5.0.0/switch.svg" width="100%" alt="Автопереключение: сервер перестал отвечать, AxiOm проверил связь и сам перешёл на рабочий"></p>

## 🧭 Как выглядит

| Главная | Серверы | Поддержка |
| :---: | :---: | :---: |
| <img src="docs/release/5.0.0/home.png" width="240" alt="Главный экран: «Защищено», глобус, скорость и сервер"> | <img src="docs/release/5.0.0/servers.png" width="240" alt="Серверы: страны с флагами, протоколы и задержка"> | <img src="docs/release/5.0.0/support.png" width="240" alt="Поддержка: обращения и ответы"> |

<p align="center"><img src="docs/release/5.0.0/desktop.png" width="100%" alt="AxiOm на компьютере: главная и серверы в одном окне"></p>

## 🚀 Установка

Файлы — на странице [последнего релиза](https://github.com/AxiOm-Labs-Dev/AxiOm-v2/releases/latest).

| Платформа | Файл | Как |
| :--- | :--- | :--- |
| **Android** | `AxiOm-v…-arm64.apk` | Скачайте и установите. Дальше обновления ставятся сами. |
| **Windows** | `AxiOm-v…-Setup.exe` | Запустите и разрешите права администратора — они нужны для режима VPN. |
| **Ubuntu, Debian, Mint** | `AxiOm-v…-amd64.deb` | `sudo apt install ./AxiOm-v…-amd64.deb` |
| **Другой Linux** | `AxiOm-v…-linux-x64.tar.gz` | Распакуйте и запустите `sudo ./AxiOm/install.sh`. |

Подписку можно купить на [axiomlabs.club](https://axiomlabs.club): там же тарифы и пробный период.

### ⌨️ AxiOm CLI

VPN из терминала для Linux и Windows — отдельная загрузка, [релиз CLI](https://github.com/AxiOm-Labs-Dev/AxiOm-v2/releases/tag/cli-v1.4.1).

```text
axiom import <ссылка на подписку>
axiom connect
```

## 💬 Помощь

- В приложении: «Поддержка» → новое обращение.
- На сайте: [axiomlabs.club/support](https://axiomlabs.club/support).
- Новости и обновления — в [Telegram-канале](https://t.me/AxiOm_freedom).

<details>
<summary><b>🌐 English</b></summary>

<br>

**AxiOm** is a VPN client for Android, Windows and Linux running on its own core, built for Russian networks.

- **Own core:** your ISP can't see which foreign sites you open or swap them for block pages.
- **Works under carrier allow-lists:** AxiOm detects them and, on Android, offers **AxiOm Telemost**, a backup channel through allowed services.
- **Self-healing:** if a server stops responding, AxiOm moves to the fastest working one; if nothing responds, it tells you why.
- **Russian sites go direct**, everything else through the VPN; **ads and dangerous sites are blocked** for every app.
- **In-app support**, home-screen widgets, automatic updates on Android and Windows.

Downloads are on the [latest release](https://github.com/AxiOm-Labs-Dev/AxiOm-v2/releases/latest) page; subscriptions at [axiomlabs.club](https://axiomlabs.club).

</details>

## Лицензия

[GPL v3 с дополнительными условиями](LICENSE.md).
