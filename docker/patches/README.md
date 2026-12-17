# PHP 7.4: происхождение патчей

## Выпуск 17 декабря 2026 года

Идентификатор `php74-20261217`. В series 166 патчей. Первые 149 сохранены
без изменений, файлы 0223–0239 переименованы для сквозной нумерации.
SHA256SUMS фиксирует содержимое файлов и порядок в series.

Первые шесть дополнений взяты из [индекса Surý](https://packages.sury.org/php/dists/bookworm/main/source/Sources.xz).
Архив `php7.4_7.4.33-42+debsuryorg12.1+1.debian.tar.xz` имеет SHA-256
`805d9656ea2eb0a153201cf8025b76d7550a898161a4b557b2eb0b5a5b161c38`.
Архив и индекс получены по HTTPS, подпись Release отдельно не проверялась.
Журнал сохранён в upstream-changelog-42. Файл copyright совпал с ноябрьским.
Эта версия Surý предшествует [выпуску PHP 8.2.37](https://www.php.net/ChangeLog-8.php#8.2.37).

Оставшиеся 11 патчей взяты из сторонней ветки PHP-7.4-security-backports.
Файлы 0230–0239 ссылаются на 13 исходных коммитов php/php-src из выпуска
8.2.37. Патч 0229 дополнительно исправляет утечку памяти в HTTP wrapper.
В PHP 7.4 отсутствуют JIT и цикл вычисления дальних переходов POSIX
в timezone_transitions_get, изменённый [патчем Date](https://github.com/php/php-src/commit/97e7c79e9acf8658abbdc719d534e69662a22d1d).
Исправления этих двух участков из 8.2 не переносились.

- `0223-soap-dtd.patch` — Surý 0220-ext-soap-fix-DTD-node-being-matched-as-an-element.patch
- `0224-sapi-cli.patch` — Surý 0223-Fix-GHSA-m8rr-4c36-8gq4-cast-the-d-value-check-to-un.patch
- `0225-pgsql.patch` — Surý 0224-Fix-GHSA-hrwm-9436-5mv3-release-the-escaped-string-w.patch
- `0226-test-expectation.patch` — Surý 0225-Fix-the-expected-output-of-the-GHSA-g665-fm4p-vhff-t.patch
- `0227-date-period.patch` — Surý 0226-DatePeriod-restore-error-handling-when-the-DateInter.patch
- `0228-opcache-inference.patch` — Surý 0227-Ensure-that-type-widening-converges.patch
- `0229-http-location.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/9608f3152844986efc1ce94e9a4a603e252f58de)
- `0230-temp-cleanup.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/2cd6ce711cf356e1c49256cde909404751a8bfe5)
- `0231-shell-escaping.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/bf39d97ee9c5e01dee80bdaecdc09d922845f182)
- `0232-firebird.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/dc12e93250d58297a658d3d839598da7a7c63005)
- `0233-fpm-status.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/2dab2c35bc9775dc10c8db8db363638fe4f753e6)
- `0234-soap-schema.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/b91c8b6a8afa128e8ecd2942e95d2220349c8253)
- `0235-apache.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/98660b45c801f8ae1ec43ec48b78240de9299651)
- `0236-session.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/9ec4f996e1f2661e7f445dbaad0f5db58f52bd5a)
- `0237-opcache-atomic.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/cf65d588cc13e571f071272d8892de12068a0e04)
- `0238-mysqlnd-charset.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/22caada20bb5773600e07a0e8ed88e907752a9f8)
- `0239-mysqlnd-parser.patch` — [PHP 7.4](https://github.com/shivammathur/php-src-backports/commit/6961226b4bbd84e1531043beb03c505c5d6cdcde)

## Ноябрьская основа

Проверено 20.11.2026 (Europe/Minsk). Идентификатор набора:
`sury-7.4.33-37-20261119`. Это отобранные патчи исходников, а не установка
готовых PHP-пакетов Surý или обещание полной поддержки PHP 7.4.

Источник: [packages.sury.org](https://packages.sury.org/php/pool/main/p/php7.4/),
пакет `1:7.4.33-37+debsuryorg12.1+php+1`, архив
`php7.4_7.4.33-37+debsuryorg12.1+php+1.debian.tar.xz`.
SHA-256 архива из опубликованного индекса `bookworm/main/source/Sources.xz`:
`56360570ece3981c5842871b7f6ed1006cdb60af5e7887a6d5ed63a49d271164`.
Индекс и архив получены по HTTPS; подпись APT Release отдельно не проверялась.

Первые 149 патчей в `series` взяты без изменений из этого архива.
`SHA256SUMS` фиксирует содержимое и порядок. `upstream-changelog` и
`upstream-copyright` сохраняют журнал поставщика и сведения о лицензировании.
Исходный PHP 7.4.33:
`924846abf93bc613815c55dd3f5809377813ac62a9ec4eb3778675b82a27b927`.

Взяты номера 0047–0222, кроме 0051, 0052 (документация поставщика),
0127, 0197 (DNS telemetry), 0171–0192 (адаптация тестов под Debian packaging)
и 0196 (alias для изменённого Debian enchant). Патчи 0001–0046 меняют
пакетирование/пути Debian и не нужны для установки в `/usr/local`.
Существующий одиночный октябрьский патч заменён патчем 0163 в общей серии;
он применяется после более ранних исправлений multipart.

Ноябрьские исправления находятся в 0203–0222, включая CVE-2026-129538,
129496, 129289, 129292, 129291, 128090, 126714, 115560, 15353,
129506, 128064, 127960 (все с префиксом CVE-2026-).
Точные изменения и предшествующие исправления — в `upstream-changelog`.
Включены исправления OpenSSL 3, ICU и libxml для новой базовой ОС.

Ограничения: журнал поставщика помечает старый mysqlnd backport
CVE-2025-1218 как частичный; это не полный аудит PHP и всех библиотек.
Нет оснований заявлять «все уязвимости устранены». Бинарная сборка,
регрессионные тесты upstream, сканирование и приложения локально не запускались.
Проверено только применение всей серии к чистым исходникам с `--fuzz=0`.
После успешного CI нужны тесты приложений и проверка отчёта сканера.

Официальные сведения:

- [Релизы PHP за 2026 год](https://www.php.net/archive/2026.php)
- [Журнал PHP 8.2.37](https://www.php.net/ChangeLog-8.php#8.2.37)
- [Бюллетени PHP](https://github.com/php/php-src/security/advisories)
