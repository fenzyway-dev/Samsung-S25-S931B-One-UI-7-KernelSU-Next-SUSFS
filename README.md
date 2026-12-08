# Samsung S931B (Galaxy S25) · One UI 7

Ядра **KernelSU Next + SUSFS + KPM** для Galaxy S25 (не-Ultra). Новые билды — 1-го числа каждого месяца на базе фиксов [WildKernels](https://github.com/WildKernels/Samsung_KernelSU_SUSFS).

## Совместимость

| | |
|---|---|
| Устройство | SM-S931B (Galaxy S25, не-Ultra) |
| Прошивка | **S931BXXS5AYG4** (One UI 7) |

> ⚠️ Сборки делаются строго под прошивку **S931BXXS5AYG4**. Если Samsung выпустит обновление (AYH1 и новее) — не прошивайте старый билд, дождитесь сборки под новую прошивку.

## Скачать

**[→ Releases](https://github.com/fenzyway-dev/Samsung-S25-S931B-One-UI-7-KernelSU-Next-SUSFS/releases)** — самый новый билд всегда сверху.

## Установка

1. Прошейте зип через **Horizon Kernel Flasher** → перезагрузка.
2. Готово: root и модули работают как прежде, KPM-движок уже встроен в ядро.

## KPM

```sh
kpatch hello              # проверка движка
kpatch kpm load x.kpm     # загрузить модуль
kpatch kpm list           # список модулей
```

Ключ по умолчанию: `changeme` — публичный. Смените для своей безопасности: до прошивки выполните `kptools -r -i Image -o Image_new` (сброс), затем `kptools -p -i Image_new -k kpimg -s ВАШ_КЛЮЧ -o Image`.

Управление модулями в WebUI: [KPatch-Next](https://github.com/KernelSU-Next/KPatch-Next-Module/releases).

## Авто-билды

1-го числа каждого месяца: свежие фиксы Wild → сборка для S931B → новый релиз с русским описанием изменений.

## Откат

Прошейте любой предыдущий AK3-зип тем же флешером. Данные не затрагиваются.

---

*Не является официальным проектом Samsung. Всё на свой риск.*
