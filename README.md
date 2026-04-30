# dive

## Русский

### Обзор
`dive` — это инструмент для анализа образов Docker/OCI по слоям. Он помогает просматривать содержимое слоёв, понимать, какие файлы были добавлены или изменены, и оценивать, где в образе может возникать лишнее место. Это подтверждается upstream-описанием проекта на GitHub. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

### Назначение и типовые сценарии использования
Типовые сценарии использования:
- локальный разбор Docker/OCI-образа по слоям;
- проверка того, какие изменения вносятся каждым слоем;
- анализ избыточного использования места в образе;
- использование в CI для контроля эффективности образа и выявления регрессий по размеру или структуре слоёв. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

Типичные пользователи:
- системные администраторы, которые анализируют контейнерные образы перед внедрением;
- разработчики, которые проверяют результат сборки образа;
- инженеры по безопасности, которые просматривают состав образа и изменения по слоям;
- CI/CD-администраторы, которые подключают анализ к пайплайнам;
- другие пользователи, работающие с контейнерными образами и их оптимизацией. Последнюю группу и границы использования мейнтейнер должен при необходимости проверить вручную. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

### Upstream-проект
Официальный upstream проекта — репозиторий `wagoodman/dive` на GitHub. В upstream он описан как инструмент для исследования каждого слоя Docker-образа и для поиска способов уменьшить размер Docker/OCI-образа. Лицензия upstream — MIT. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

### Содержимое dist-git репозитория
Этот dist-git репозиторий пакета обычно содержит:
- `SPECS/` — RPM spec-файлы и связанные с ними метаданные упаковки;
- `SOURCES/` — манифесты и служебные файлы для контроля исходных материалов;
- `METADATA/` — дополнительные данные о пакете и репозитории;
- `SBOM/` — материалы программной инвентаризации, если они ведутся в репозитории.

Конкретный состав файлов внутри этих каталогов может отличаться, поэтому мейнтейнер должен сверять фактическое содержимое при каждом обновлении.

### Политика хранения исходных файлов и контроля целостности
Большие исходные архивы upstream намеренно не хранятся в этом Git-репозитории. Вместо этого в `SOURCES/` ведутся манифесты и сопроводительные файлы, по которым контролируется целостность исходных материалов и воспроизводимость загрузки. Конкретные значения хэшей в README не приводятся; если требуется сверка, мейнтейнер должен проверять их в рабочих файлах репозитория.

### Замечания по сопровождению в НАЙС.ОС
Перед обновлением пакета мейнтейнеру следует проверить:
- не изменился ли upstream-проект так, что требуется корректировка spec-файла;
- не нужно ли обновить или пересоздать файлы в `SOURCES/`;
- не изменились ли правила сборки, тестирования или установки;
- не затронуты ли пути установки, сервисные файлы, десктопные записи или дополнительные артефакты упаковки;
- не требуется ли пересмотреть SBOM-материалы, если они ведутся в репозитории.

Риски, которые следует учитывать:
- изменение интерфейса CLI или конфигурационных файлов upstream;
- несовместимость с текущей системой сборки или зависимостями в целевой ветке;
- необходимость ручной проверки интеграции с контейнерным окружением и CI;
- изменения в upstream, которые могут потребовать корректировки патчей или дополнительных файлов упаковки.

### Контрольный список сборки и проверки
Для сопровождения RPM-пакета рекомендуется:
- проверить актуальность upstream-источника и ссылок;
- убедиться, что `spec` соответствует текущей схеме сборки;
- пересобрать пакет в чистом окружении;
- проверить успешность установки, удаления и обновления пакета;
- выполнить базовый запуск `dive` на тестовом образе, если это возможно в среде сборки или QA;
- проверить, что собранные артефакты не содержат лишних файлов и что метаданные пакета согласованы;
- при наличии патчей убедиться, что они по-прежнему применимы и минимальны.

### Ссылки
- Upstream repository: https://github.com/wagoodman/dive

## English

### Overview
`dive` is a tool for analyzing Docker/OCI images layer by layer. It helps inspect layer contents, understand which files were added or changed, and identify where wasted space may appear in an image. This is stated in the upstream project description on GitHub. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

### Purpose and typical use cases
Typical use cases include:
- local layer-by-layer inspection of Docker/OCI images;
- reviewing what each layer changes;
- analyzing wasted space in images;
- using the tool in CI to track image efficiency and detect size or layer-structure regressions. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

Typical users:
- system administrators reviewing container images before deployment;
- developers checking image build results;
- security engineers inspecting image contents and layer changes;
- CI/CD maintainers integrating image analysis into pipelines;
- other users working with container images and optimization. For the last group and the exact scope of use, NiceOS maintainers should verify the details manually if needed. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

### Upstream project
The official upstream project is the `wagoodman/dive` repository on GitHub. Upstream describes it as a tool for exploring each Docker image layer and finding ways to shrink Docker/OCI image size. The upstream license is MIT. ([github.com](https://github.com/wagoodman/dive?utm_source=openai))

### Dist-git repository contents
This dist-git repository for the package normally contains:
- `SPECS/` — RPM spec files and related packaging metadata;
- `SOURCES/` — manifests and helper files used to track source materials;
- `METADATA/` — additional package and repository data;
- `SBOM/` — software bill of materials artifacts, if maintained in the repository.

The exact file set inside these directories may vary, so maintainers should verify the actual contents for each update.

### Source storage and integrity policy
Large upstream source archives are intentionally not stored in this Git repository. Instead, `SOURCES/` contains manifests and supporting files used to track source integrity and reproducible retrieval of upstream materials. Concrete hash values are not listed in this README; if verification is needed, maintainers should check the working repository files.

### NiceOS maintenance notes
Before updating the package, maintainers should check:
- whether upstream changes require spec-file adjustments;
- whether files in `SOURCES/` must be regenerated or refreshed;
- whether build, test, or install rules changed;
- whether install paths, desktop entries, service files, or other packaging artifacts are affected;
- whether SBOM artifacts need to be updated, if they are maintained for this repository.

Risks to consider:
- upstream CLI or configuration changes;
- incompatibility with the build system or dependencies in the target branch;
- the need to verify container-runtime and CI integration manually;
- upstream changes that may require patch refreshes or packaging-file adjustments.

### Build and verification checklist
Recommended RPM maintainer checklist:
- verify the upstream source and references;
- confirm that the spec file matches the current build scheme;
- rebuild in a clean environment;
- check install, uninstall, and upgrade behavior;
- run a basic `dive` invocation against a test image, if the build or QA environment allows it;
- verify that the resulting artifacts do not include unintended files and that package metadata is consistent;
- if patches are present, confirm that they still apply cleanly and remain minimal.

### References
- Upstream repository: https://github.com/wagoodman/dive

## Dist-git repository notes

- Package repository: `rpms/dive`
- NiceOS branch: `niceos-5.2`
- This README is intentionally stable and does not include EVR, source archive checksums or lock hashes.
