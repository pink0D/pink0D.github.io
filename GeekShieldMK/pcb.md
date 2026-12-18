---
title: Как сделать GeekShield MK
---

# Как сделать GeekShield MK

Список компонентов, необходимых для изготовления [GeekShield MK](index.md)

1. Плата GeekShield MK (файлы для изготовления платы [PCB](https://github.com/pink0D/GeekShield/tree/main/extras/geekshield_mk/pcb), толщина 1.5мм, медь 35 мкм)
2. ESP32 DEVKIT V1 (обязательно в варианте 30 pin)
3. 2x 15-pin разъемы на плату
4. Угловые контакты для серво 3x6 pin
5. FDC-06 разъем ([DS1018-062BX](https://www.chipdip.ru/product/ds1018-062bx-fdc-06-fdc-razem-dlya-shleyfa-na-platu-connfly-8030878421))
6. Кнопка угловая h=7мм KLS7-TS6606-7.0-180 ([TC-0206](https://www.chipdip.ru/product/kls7-ts6606-7.0-180-tc-0206-knopka-taktovaya-uglovaya-9000336828)) 
7. RGB-светодиод WS2812D D=5mm, обязательно с выводами в порядке DIN-GND-VCC-DOUT
8. Провод Power Functions

[![Alt text](assets/pcb/p1.jpg)](assets/pcb/pcb1.jpg)

# Порядок сборки платы

## Шаг 1. Подготовка компонентов

1. Выводы светодиода WS2812D должны обязательно соответствовать обозначениям на плате. DOUT не используется и его лучше вообще откусить, а оставшиеся выводы загнуть сразу под 90 градусов
2. В FDC разъеме для зажима провода Power Functions достаточно только двух контактов, остальные нужно аккуратно вытащить маленькими плоскогубцами
3. На кабеле Power Functions вырезать два внутренних провода, оставить только два внешних

[![Alt text](assets/pcb/p2.jpg)](assets/pcb/pcb2.jpg)
[![Alt text](assets/pcb/p3.jpg)](assets/pcb/pcb3.jpg)
[![Alt text](assets/pcb/p4.jpg)](assets/pcb/pcb4.jpg)

## Шаг 2. Припаять компоненты на плату

Маркировка выводов на плате находится с верхней стороны, надпись GeekShield MK - с нижней.

Рекомендуемая последовательность пайки:

1. Разъемы для ESP32
2. Контакты для серво
3. Разъем FDC для питания
4. Кнопка
5. Светодиод

После пайки отрезать лишнюю длину выводов светодиода и FDC разъема.

[![Alt text](assets/pcb/p7.jpg)](assets/pcb/pcb7.jpg)

## Шаг 3. Подсоединить питание через кабель Power Functions

Провод Power Functions зажимается в контактах внутри FDC-разъема и закрепляется сверху клипсой. Перед креплением убедиться, что провода + и - находятся на своих местах.

[![Alt text](assets/pcb/PFPort.png)](assets/pcb/PFPort.png)
[![Alt text](assets/pcb/p5.jpg)](assets/pcb/pcb5.jpg)
[![Alt text](assets/pcb/p6.jpg)](assets/pcb/pcb6.jpg)

# Крепление

На плате предусмотрены отверстия для крепления на оси

[![Alt text](assets/pcb/p9.jpg)](assets/pcb/pcb9.jpg)
[![Alt text](assets/pcb/p10.jpg)](assets/pcb/pcb10.jpg)

ESP32 ставится сверху на плату GeekShield MK с соблюдением маркировки пинов. USB-порт должен оказаться с той же стороны, с которой расположены кнопка и светодиод.

[![Alt text](assets/pcb/p11.jpg)](assets/pcb/pcb11.jpg)


# Корпус

Дополнительно можно сделать корпус для контроллера. Файлы для 3D-печати выложены в формате [STL](https://github.com/pink0D/GeekShield/tree/main/extras/geekshield_mk/stl). Качество и точность печати сильно зависят от конкретного принтера и возможно потребуется подгонка моделей из файлов по размерам креплений, чтобы получился хороший результат. 

Собранная плата вместе с ESP32 вставляется в нижнюю часть корпуса с соблюдением сторон (корпус несимметричный). Далее наносится суперклей на торцы верхней части, после чего корпус склеивается. Для прочности рекомендуется оставить корпус под грузом на какое-то время.

На финальном этапе маркерами наносится обозначение GVS-контактов серво.

[![Alt text](assets/pcb/p12.jpg)](assets/pcb/pcb12.jpg)
[![Alt text](assets/pcb/p14.jpg)](assets/pcb/pcb14.jpg)
[![Alt text](assets/pcb/p8.jpg)](assets/pcb/pcb8.jpg)

# Прошивка

[Инструкция по загрузке прошивки](firmware.md)