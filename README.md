<h2 align="center">
  <a href="https://github.com/linyaDev/Rim-Onlain/releases/latest">⬇ Скачать лаунчер</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/linyaDev/Rim-Onlain/releases/latest">⬇ Download the launcher</a>
</h2>

<p align="center">
  Нужен / requires <a href="https://dotnet.microsoft.com/download/dotnet/8.0/runtime">.NET 8 Desktop Runtime</a>
</p>

# Rim Online

Онлайн для сборки [Hardcore SK](https://github.com/HardcoreSK/Hardcore-SK) на RimWorld 1.7: своя
колония, наёмники к друзьям и рейды на других игроков.

## Установка через лаунчер (рекомендуется)

**[Скачать лаунчер](../../releases/latest)**

Нужен [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0/runtime) — без него
лаунчер не запустится.

1. Распакуйте архив и запустите `RimOnlineLauncher.exe`.
2. Укажите свою установку RimWorld (`RimWorld.exe`) — лаунчер проверит версию и DLC.
3. Выберите папку для отдельной копии игры под онлайн.
4. Нажмите установку, дождитесь конца и нажмите «Играть».

Лаунчер ставит сборку, аддоны и наш мод ровно тех версий, что ждёт сервер, и сам предлагает
обновления — и сборки, и себя.

**Вашу установку Steam он не трогает.** Сборка живёт в отдельной копии, ваниль можно обновлять и
играть как раньше.

## Как играть с другом

Один создаёт колонию: карточка «Колония» → «Новая колония». Второй, когда хост уже в игре,
нажимает «Наёмник» и «Подключиться» у колонии друга в списке справа. Та же подсказка есть в лобби —
кнопка «Как играть с другом?».

## Установка вручную

Только если лаунчер не подходит. Сервер сверяет моды побайтно, поэтому версии должны быть ровно те,
что ставит лаунчер; ниже — актуальные на момент написания.

1. **Игра.** RimWorld **1.7** и пять DLC: Royalty, Ideology, Biotech, Anomaly, Odyssey. Ставьте в
   копию папки игры, не поверх Steam. Запускайте с отдельной папкой данных:
   `RimWorld.exe -savedatafolder=SaveData` — дальше пути `SaveData/...` даны от неё.
2. **Сборка Hardcore SK** (коммит `23cd818`):
   [архив](https://github.com/HardcoreSK/Hardcore-SK/archive/23cd8187f5b1b81e3e0c9001b5eb2275c17d5b1f.zip).
   Содержимое его папки `Mods` — в `Mods` копии, содержимое `Config` — в `SaveData/Config`.
3. **Аддоны.** Каждый — архивом репозитория, в `Mods/<название>`:
   [CEQuickLoadout](https://github.com/linyaDev/CEQuickLoadout),
   [HSKDietTracker](https://github.com/linyaDev/HSKDietTracker),
   [HSKFaith](https://github.com/linyaDev/HSKFaith),
   [HSKFoodTracker](https://github.com/linyaDev/HSKFoodTracker),
   [HSKMoreBalanceEconomy](https://github.com/linyaDev/HSKMoreBalanceEconomy),
   [HSKMoreBalanceQuests](https://github.com/linyaDev/HSKMoreBalanceQuests),
   [HSKTpsBooster](https://github.com/linyaDev/HSKTPSBooster),
   [HSKWealthDelta](https://github.com/linyaDev/HSKWealthDelta),
   [RimHUDSubmodRussian](https://github.com/dodther/RimHUDSubmodRussian).
4. **Наш мод.** Самый новый архив в
   [RimOnlain-Release](https://github.com/linyaDev/RimOnlain-Release/releases) (сверху). Распакуйте прямо в `Mods`: внутри несколько папок, нужны все.
5. **Порядок модов.** Скопируйте `Mods/HSKMultiplayer/ModsConfig.xml` в `SaveData/Config`.
6. **Настройки модов.** Скопируйте содержимое `Mods/HSKMultiplayer/Settings/Config/` в
   `SaveData/Config` поверх настроек сборки.

## Если моды не совпали

Лобби покажет, каких модов не хватает, какие лишние и какие отличаются, и запишет полный отчёт
`RimOnline-mods.txt` в папку с логом игры. Кнопка «Открыть папку с логом» открывает её — пришлите
этот файл вместе с логом игры. Обычно помогает переустановка через лаунчер.

## Лицензия

Все права защищены, см. [LICENSE](LICENSE). Пользоваться можно; изменять, перезаливать,
распространять, включать в сборки и публиковать производные — только с разрешения автора.

---

# Rim Online

Online play for the [Hardcore SK](https://github.com/HardcoreSK/Hardcore-SK) pack on RimWorld 1.7:
your own colony, mercenaries to your friends, raids on other players.

## Install with the launcher (recommended)

**[Download the launcher](../../releases/latest)**

It needs the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0/runtime).

1. Unpack the archive and run `RimOnlineLauncher.exe`.
2. Point it at your RimWorld install (`RimWorld.exe`) — it checks the version and the DLCs.
3. Choose a folder for a separate copy of the game.
4. Press install, wait, then press Play.

The launcher installs the pack, the add-ons and our mod at exactly the versions the server expects,
and offers updates on its own — for the pack and for itself.

**Your Steam install is left alone** — the pack lives in a separate copy.

## Playing with a friend

One player creates a colony: the "Colony" card → "New colony". Once the host is in the game, the
other presses "Mercenary" and then "Join" next to the friend's colony in the list on the right. The
lobby has the same hint behind the "How to play with a friend?" button.

## Installing by hand

Only if the launcher does not suit you. The server compares mods byte for byte, so the versions must
be exactly those the launcher installs; the ones below are current as of writing.

1. **The game.** RimWorld **1.7** with all five DLCs: Royalty, Ideology, Biotech, Anomaly, Odyssey.
   Use a copy of the game folder, not your Steam install. Run it with its own data folder:
   `RimWorld.exe -savedatafolder=SaveData` — the `SaveData/...` paths below are relative to it.
2. **The Hardcore SK pack** (commit `23cd818`):
   [archive](https://github.com/HardcoreSK/Hardcore-SK/archive/23cd8187f5b1b81e3e0c9001b5eb2275c17d5b1f.zip).
   Its `Mods` folder goes into your copy's `Mods`, its `Config` folder into `SaveData/Config`.
3. **Add-ons.** Each one as a repository archive, into `Mods/<name>`: the nine repositories
   listed in the Russian section above.
4. **Our mod.** The newest archive in
   [RimOnlain-Release](https://github.com/linyaDev/RimOnlain-Release/releases) (on top).
   Unpack it straight into `Mods`: it holds several folders, all of them are needed.
5. **Mod order.** Copy `Mods/HSKMultiplayer/ModsConfig.xml` into `SaveData/Config`.
6. **Mod settings.** Copy the contents of `Mods/HSKMultiplayer/Settings/Config/` into
   `SaveData/Config`, over the pack's settings.

## If the mods do not match

The lobby shows which mods are missing, extra or different, and writes a full report,
`RimOnline-mods.txt`, into the game's log folder. The "Open log folder" button opens it — send that
file together with the game log. Reinstalling with the launcher usually fixes it.

## License

All rights reserved, see [LICENSE](LICENSE). Use is fine; modifying, re-uploading, redistributing,
bundling it or publishing derivatives needs the author's permission.
