<div align="center">

# 🌱 Samsung S931B (Galaxy S25) · One UI 7
### Ядра KernelSU Next + SUSFS + **KPM** · новые билды каждый месяц

![Platform](https://img.shields.io/badge/platform-sun%20(SM--S931B)-blue) ![Android](https://img.shields.io/badge/One%20UI%207-android%2015-green) ![Kernel](https://img.shields.io/badge/kernel-6.6.30--4k-orange)

**Форк-проект [WildKernels/Samsung_KernelSU_SUSFS](https://github.com/WildKernels/Samsung_KernelSU_SUSFS), заточенный под SM-S931B (Galaxy S25, не-Ultra) с полноценным KPM.**

**1-го числа каждого месяца** выходят новые билды: свежие фиксы Wild (susfs и т.д.) → сборка для S931B One UI 7 → вшивание KPM-движка → новый релиз в [Releases](https://github.com/fenzyway-dev/Samsung-S25-S931B-One-UI-7-KernelSU-Next-SUSFS/releases).

</div>

## 📱 Совместимость

| Параметр | Значение |
|---|---|
| Устройство | **SM-S931B** (Galaxy S25, не-Ultra) |
| Прошивка | **S931BXXS5AYG4** (One UI 7, Android 15) |
| Код сборки прошивки | **AYG4** |

## 📥 Скачать

**[→ Скачать последнюю сборку с KPM](https://github.com/fenzyway-dev/Samsung-S25-S931B-One-UI-7-KernelSU-Next-SUSFS/releases)** — открывает вкладку Releases, самый новый билд всегда сверху списка

## 📲 Установка

1. Прошейте зип через **Horizon Kernel Flasher** (или любой AK3-флешер) → перезагрузка
2. Для управления KPM: модуль [KPatch-Next](https://github.com/KernelSU-Next/KPatch-Next-Module/releases) → WebUI → загрузка ваших **.kpm** (либо CLI `kpatch kpm load x.kpm`)
3. Проверка движка: `kpatch hello`

## 🔑 Superkey (пароль KPM)

**Ключ по умолчанию: `changeme`** — публичный, одинаковый для всех сборок.

> ⚠️ **Смените ключ для своей безопасности:** до прошивки — `kptools -r -i Image -o Image_new` (сброс), затем `kptools -p -i Image_new -k kpimg -s ВАШ_КЛЮЧ -o Image`.

Управление после прошивки: `kpatch kpm load x.kpm` (вводить ключ не нужно) или WebUI [KPatch-Next](https://github.com/KernelSU-Next/KPatch-Next-Module/releases).

## ✨ Что в ядрах

| | |
|---|---|
| Root | KernelSU Next (dev-susfs ветка) |
| Скрытие | SUSFS v2.4.0 полный набор + NoMount |
| Защита | BaseBand Guard (BBG) |
| Сеть | BBRv3 · NTSync · IPv6_NAT/IP-SET · set-TTL |
| Прочее | Droidspaces · UnicodeFix · optimizations |
| **KPM** | **движок встроен в ядро — модули .kpm в реальном времени, прямые вызовы** |

## ↩️ Откат

Любой предыдущий AK3-зип (в т.ч. официальный Wild) прошивается поверх тем же флешером. Данные не затрагиваются.

## 🙏 Кредиты

[WildKernels](https://github.com/WildKernels) · [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) · [susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) · [SukiSU-Ultra](https://github.com/SukiSU-Ultra) · [APatch/KernelPatch](https://github.com/bmax121/KernelPatch) · [KPatch-Next](https://github.com/KernelSU-Next/KPatch-Next-Module)

<div align="center">

*Не является официальным проектом Samsung. Всё на свой риск.*

</div>
