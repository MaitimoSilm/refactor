# Проверки конвертера

Нужны Python 3.11 или новее, NumPy, Matplotlib и Python-привязки GDAL.

```sh
MPLBACKEND=Agg python -B -m unittest discover -s tests -v
```

- В `test_pixel_window.py` восемь проверок типичных, граничных и вырожденных окон и один мок-тест аргументов чтения GDAL.
- В `test_archive_processing.py` восемь проверок обработки архива и один мок-тест числа вызовов, аргументов и передачи одного окна для обоих каналов.
