# Оценка модели DeepVK на GQA-ru

Проект сделан для задания VK про визуально-языковые модели.

## Описание

В проекте используется визуально-языковая модель `deepvk/llava-gemma-2b-lora`. Модель оценивается на датасете `deepvk/GQA-ru`, потом дообучается через LoRA и оценивается ещё раз, чтобы сравнить результат до и после. Подробное описание того, что и как делалось, находится в файле `report.md`.

## Результаты

| Модель | Strict accuracy | Soft accuracy |
|---|---:|---:|
| Baseline `deepvk/llava-gemma-2b-lora` | 46.0% | 52.5% |
| После LoRA-дообучения | 47.0% | 53.5% |

## Как запустить

Весь код находится в ноутбуке `vk-vlm-project.ipynb`. Нужно открыть его в Google Colab, подключить GPU (T4) и выполнить ячейки по порядку сверху вниз. Основные зависимости ставятся прямо в первых ячейках ноутбука, но полный список также есть в `requirements.txt`.

## Структура проекта

```text
vk-vlm-gqa-ru/
├── README.md
├── report.md
├── requirements.txt
├── vk-vlm-project.ipynb
├── presentation.pptx
├── results/
```

## Данные и модель

- Датасет: deepvk/GQA-ru - https://huggingface.co/datasets/deepvk/GQA-ru
- Модель: deepvk/llava-gemma-2b-lora - https://huggingface.co/deepvk/llava-gemma-2b-lora
