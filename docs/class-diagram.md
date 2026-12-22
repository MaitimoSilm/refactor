# Диаграмма классов обработки архива

В исходном коде `ProcessingConfig` хранит настройки и четыре координаты обрезки, а `ArchiveResult` — рассчитанное значение. Пара каналов и пиксельное окно передаются как позиционные кортежи. Функции находятся на уровне модуля.

```mermaid
classDiagram
    class ProcessingConfig {
        Path root_folder
        list band_patterns
        float left
        float right
        float bottom
        float top
        list index_pairs
    }
    class ArchiveResult {
        datetime date
        str archive_name
        str index_name
        float mean_value
    }
    class Dataset {
        <<GDAL>>
    }
    class ConverterModule {
        <<module>>
        process_one_archive()
        compute_window_from_coords()
        read_array_window()
    }
    ConverterModule ..> ProcessingConfig : параметры обработки
    ConverterModule ..> Dataset : открытие и чтение
    ConverterModule ..> ArchiveResult : результат обработки
```

После рефакторинга `Bounds` нормализует и пересекает границы. `PixelWindow` передаёт результат пересчёта в пиксели к `ReadAsArray`. `IndexBandPair` явно задаёт порядок операндов в формуле. Стрелки с подписями функций показывают зависимости по потоку данных в модуле.

```mermaid
classDiagram
    class ProcessingConfig {
        Path root_folder
        list band_patterns
        float left
        float right
        float bottom
        float top
        list index_pairs
    }
    class Bounds {
        float left
        float right
        float bottom
        float top
        from_edges() Bounds
        intersection(other) Bounds
        bool is_empty
    }
    class PixelWindow {
        int x_offset
        int y_offset
        int width
        int height
    }
    class IndexBandPair {
        int first_band_index
        int second_band_index
    }
    class ArchiveResult {
        datetime date
        str archive_name
        str index_name
        float mean_value
    }
    class Dataset {
        <<GDAL>>
    }
    class ConverterModule {
        <<module>>
        process_one_archive()
        compute_window_from_coords()
        read_array_window()
    }
    ConverterModule ..> ProcessingConfig : параметры обработки
    ConverterModule ..> Dataset : открытие и чтение
    ConverterModule ..> ArchiveResult : результат обработки
    ConverterModule ..> Bounds : пересечение границ
    ConverterModule ..> PixelWindow : чтение окна
    ProcessingConfig o-- "0..*" IndexBandPair : index_pairs
```

Вызов `ProcessingConfig(..., index_pairs=[(0, 1)])` и передача обычного кортежа в `read_array_window` поддерживаются для совместимости.
