# Overview / Обзор

`dive` — инструмент для анализа Docker/OCI-образов, который позволяет просматривать содержимое каждого слоя, сравнивать изменения по слоям и оценивать, где в образе появляется лишний объём. Проект предназначен для работы как с интерактивным интерфейсом, так и в CI-режиме для проверки эффективности образа. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

## Upstream project

Upstream-проект: `wagoodman/dive`. В официальном репозитории проект описан как инструмент для изучения слоёв Docker-образа и поиска способов уменьшить размер Docker/OCI image. Для него указана лицензия MIT. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

Типичные сценарии использования:

- интерактивный разбор слоёв образа;
- поиск файлов и изменений, которые увеличивают размер образа;
- запуск анализа в CI, чтобы контролировать wasted space и image efficiency. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

Типичные пользователи:

- сопровождающие контейнерных пакетов;
- разработчики Dockerfile и OCI-образов;
- CI/CD-инженеры, которым нужен автоматический контроль качества контейнерного образа. Это практическое назначение следует из описания проекта и его CI-режима. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

## What this repository contains

Это dist-git репозиторий `rpms/dive` для NiceOS. Он содержит упаковку upstream-пакета в RPM-форме и организован по следующим каталогам:

- `SPECS/` — spec-файлы и упаковочная логика;
- `SOURCES/` — манифесты и метаданные источников;
- `METADATA/` — служебные метаданные репозитория;
- `SBOM/` — материалы для состава поставки и связанной верификации.

Большие upstream-архивы намеренно не хранятся прямо в этом Git-репозитории; вместо этого используется политика хранения integrity-метаданных в `SOURCES`-манифестах. Это помогает держать репозиторий компактным и делает проверку источников воспроизводимой на стороне сопровождения.

## Source and integrity policy

Для этого пакета источником истины является upstream-проект `wagoodman/dive` и материалы упаковки в dist-git. При обновлениях сопровождающие должны:

1. проверять, что источники соответствуют upstream-репозиторию;
2. сверять ссылки и манифесты в `SOURCES/`;
3. подтверждать, что собранный пакет использует ожидаемый upstream source tree;
4. не добавлять в README динамические поля, которые меняются при каждом обновлении версии, такие как EVR, Release, контрольные суммы конкретных архивов и даты генерации.

Если какие-либо детали источника или схемы верификации неясны, их следует отдельно проверить по spec-файлам и манифестам репозитория.

## NiceOS maintenance notes

- Этот пакет сопровождается как RPM-пакет для NiceOS branch `niceos-5.2`.
- При обновлении spec-файла важно сохранять отделение между upstream-материалами и метаданными dist-git.
- Если upstream меняет формат релиза, структуру тегов или схему публикации артефактов, сопровождающим нужно проверить spec и `SOURCES` перед merge.
- Любые изменения в SBOM или метаданных сборки должны соответствовать политике репозитория и не подменять собой проверку исходников.
- Если пакет используется в CI, полезно прогонять его в том же режиме, который рекомендует upstream: `CI=true dive <image>`. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

## Build and verification checklist

Перед сборкой и отправкой изменений проверьте следующее:

- spec-файл корректно описывает upstream-источник и способ сборки;
- все ссылки на источники и манифесты актуальны;
- в `SOURCES/` лежат только ожидаемые манифесты и integrity-метаданные;
- `SBOM/` и `METADATA/` согласованы с текущим состоянием пакета;
- пакет собирается без обращения к неразрешённым сетевым ресурсам, если для этого не предусмотрено отдельное правило;
- установка и запуск пакета проверены на целевой платформе NiceOS;
- базовый сценарий использования работает: запуск анализа образа и, при необходимости, CI-режим. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

Recommended verification steps for maintainers:

```bash
# Example checks; adapt to NiceOS build tooling
rpmbuild -ba SPECS/dive.spec
rpm -qpl <built-rpm>
```

If the package provides a CLI binary, verify the basic upstream usage with a local container image:

```bash
CI=true dive <image>
```

## References

- Upstream project repository: `wagoodman/dive` on GitHub. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))
- Upstream releases page. ([github.com](https://github.com/wagoodman/dive/releases?utm_source=openai))
- License information in the upstream repository: MIT. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

## Dist-git repository notes

- Package repository: `rpms/dive`
- NiceOS branch: `niceos-5.2`
- This README is intentionally stable and does not include EVR, source archive checksums or lock hashes.
