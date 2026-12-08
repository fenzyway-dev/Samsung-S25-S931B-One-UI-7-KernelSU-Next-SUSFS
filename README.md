<div align="center">

# 🌱 Samsung S931B (Galaxy S25) · One UI 7
### Ядра KernelSU Next + SUSFS + **KPM** · новые билды каждый месяц

![Platform](https://img.shields.io/badge/platform-sun%20(SM--S931B)-blue) ![Android](https://img.shields.io/badge/One%20UI%207-android%2015-green) ![Kernel](https://img.shields.io/badge/kernel-6.6.30--4k-orange)

**Форк-проект [WildKernels/Samsung_KernelSU_SUSFS](https://github.com/WildKernels/Samsung_KernelSU_SUSFS), заточенный под SM-S931B (Galaxy S25, не-Ultra) с полноценным KPM.**

**1-го числа каждого месяца** выходят новые билды: свежие фиксы Wild (susfs и т.д.) → сборка для S931B One UI 7 → вшивание KPM-движка → новый релиз в [Releases](https://github.com/fenzyway-dev/Samsung-S25-S931B-One-UI-7-KernelSU-Next-SUSFS/releases).

</div>

## Совместимость

| | |
|---|---|
| Устройство | SM-S931B (Galaxy S25, не-Ultra) |
| Прошивка | **S931BXXS5AYG4** (One UI 7) |

## Скачать

**[→ Скачать последнюю сборку с KPM](https://github.com/fenzyway-dev/Samsung-S25-S931B-One-UI-7-KernelSU-Next-SUSFS/releases)** — открывает вкладку Releases, самый новый билд всегда сверху списка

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

## Откат

Прошейте любой предыдущий AK3-зип тем же флешером. Данные не затрагиваются.

---

*Не является официальным проектом Samsung. Всё на свой риск.*
