# MASON_MEMORY

## Знания о ферме

- Статус-сервис инфраструктуры Алины: `C:\1\NEW-PRO\output\test_lab\status_svc_alina.py`; главная проба `GET http://127.0.0.1:8899/health` отдаёт органы `voice`, `mason`, `webhands`, `daemon`, `worker`.
- Внутри статус-сервиса: voice = `127.0.0.1:8770/health` ожидает тело `ok`; mason = `127.0.0.1:8821/health` ожидает JSON `ok`; webhands = `127.0.0.1:9224/json/version` ожидает `webSocketDebuggerUrl`; daemon = `alina_daemon.py` по lock `C:\1\aimax\alina_daemon.lock` или scan процессов; worker = `user_worker.py` + heartbeat `C:\1\NEW-PRO\radar\logs\alina_user.hb` (stale 1800с, busy/render 5400с). Render gate читается через lock `%TEMP%\gen_qwen_turbo_image.lock`.
- Наблюдаемые порты/сервисы из прошлых проверок: mason/farm также отвечал на `8791`, `glasses_relay` слушал `8814`. Перед диагнозом проверять факт заново — живая система правится параллельно.
- `glasses_relay.py` после загрузки user_worker brain может раздуваться примерно до 1.7 ГБ RSS, но постоянная утечка не доказана: 29.12 рост стабилизировался, а после рестарта процесс был ~70 МБ. Не делать слепой рестарт; сначала замерять динамику RSS.
- Even/G2 очки 29.12 были не подключены: gateway писал `Bluetooth radio is not powered on`. Если очки молчат — сначала проверить радио/Bluetooth.
- Главная открытая болячка локального лейна: flaky spawn Devin `Incoming transport closed`. Проявление intermittent: задачи иногда падают 3/3, иногда пробиваются со 2–3 попытки. По прошлой диагностике смотреть транспорт/devin daemon/proxy, а не MAX API и не bridge-loop.
- GitHub: `gh` через keyring работал; `env GITHUB_TOKEN` однажды подозревался мёртвым, но это не подтвердилось — мост может scrub’ить env. Перед выводом проверять `gh api user` в актуальном окружении. Docker 29.8.0 был рабочим 29.12.
- На этой машине есть вторая интерактивная Devin-сессия оператора; она активно правила и перезапускала `glasses_relay.py` через pygate. Смена pid/файлов может быть чужой правкой, не глюком: перепроверять факты и не откатывать чужое.
- Доклады оператору давать коротко и по фактам, с источником/замером; отрицательный результат называть показанием прибора с границами окна, а не абсолютной правдой.

## Журнал задач

- 29.12 11:24 — базовая проверка: `8899/health` все органы alive; замечен жирный RSS `glasses_relay` ~1.4 ГБ через ~30 минут после рестарта.
- 29.12 12:17–12:18 — core зелёный, MAX API 200, GH/Docker ок, облачный пул 3 свободных/0 занято, очередь пустая; локальный spawn уже флаки `Incoming transport closed`. RSS `glasses_relay` достиг ~1.7 ГБ, но затем стабилизировался — утечка не подтверждена.
- 29.12 12:27–12:30 — `glasses_relay` перезапущен второй сессией/контуром и стал ~70 МБ; локальный lane degraded, но не мёртв: job56 поднялся с третьей попытки. Важно: не откатывать чужие правки очков.
- 29.12 12:45 — оператор похвалил статусную работу; открытым долгом оставлен flaky local spawn `Incoming transport closed`.
- 29.12 12:49 — по приказу оператора в `SESSION_LOG.md` записано «гейт работает».
- 30.12 13:52 — память переписана по новому формату. Статус: `8899` all alive, MAX bots mason/alina OK, GH `Dmitriiutyrf` + Docker 29.8.0 OK; cloud pool = 3 virgin free-for-teams сессии в архиве (слоты свободны). Ledger: job63 running, job64 queued, jobs65–67 await_nod. Очки: `glasses_relay` pid27264 RSS 1421 МБ и стабилен за 10с, но G2 `recovering` — gateway видит батарею 93%, при этом Bluetooth radio powered off; локальный spawn в этой проверке не падал, старый flaky-долг не закрыт.
- 30.12 13:54 какой у тебя статус? → Я жив, брат: память переписана — `C:\1\NEW-PRO\radar\builds\u8243004865\MASON_MEMORY.md`. Ядро зелёное: `8899` все органы alive, MAX/GH/Docker ок, облачный пул 
