![GitHub Repo stars](https://img.shields.io/github/stars/qzeleza/kvas?color=orange) ![GitHub closed issues](https://img.shields.io/github/issues-closed/qzeleza/kvas?color=success) ![GitHub last commit](https://img.shields.io/github/last-commit/qzeleza/kvas) ![GitHub commit activity](https://img.shields.io/github/commit-activity/y/qzeleza/kvas) ![GitHub top language](https://img.shields.io/github/languages/top/qzeleza/kvas) ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/qzeleza/kvas) 
# [КВАС](https://forum.keenetic.com/topic/14415-пробуем-квас-shadowsocks-и-другие-vpn-клиенты) - защита ваших подключений #

#### Пакет представляет собой обвязку или интерфейс командной строки для работы доменами.

#### В пакете реализуется связка: **ipset** + один из вариантов связки DNS сервера:
- **dnsmasq (с поддержкой wildcard)** + **dnscrypt-proxy2** + блокировщик рекламы **adblock** или
- **AdGuardHome** (уже всключает в себя и шифрование **DNS** трафика и блокировщик рекламы).

> В связи с использованием в пакете утилиты dnsmasq с **wildcard**, можно работать с любыми доменными именами третьего и выше уровней. 
> Т.е. в белый список достаточно добавить ***domen.com** и маршрутизация трафика 
> будет идти как к **sub1.domen.com**, так и к любому другому поддоменному имени типа **subN.domen.com**.



## Возможности
1. **Квас** работает на всех платформах произведенных **Keenetic** устройств, ввиду легковесности задействованных пакетов: **mips, mipsel, aarch64**.
2. **Квас** использует **dnsmasq**, ***с поддержкой регулярных выражений***, а это в свою очередь дает одно, но большое преимущество: можно работать с соцсетями и прочими высоко-нагруженными сайтами, добавив лишь корневые домены по этим сайтам.
4. **Квас** позволяет **отображать статус/отключать/включать** блокировку рекламы (модуль **adblock** + **dnsmasq**);
5. **Квас** позволяет **отображать статус/отключать/включать** шифрование **DNS** (пакет **dnscrypt-proxy2**);
6. **Квас** позволяет тестировать и выводить отладочную информацию по всем элементам связки **ipset + vpn | shadowsocks + ( dnsmasq + dnscrypt-proxy2 ) | AdGuardHome**
7. **Квас** позволяет подключить **AdGuardHome** в качестве **DNS** сервера, вместо связки **dnsmasq + dnscrypt-proxy2 + adblock**.
9. **Квас** позволяет оперировать со списком исключений при блокировки рекламы, добавляет и удаляет домены в этом списке.


## Текущие ограничения 
1. Данный пакет использует возможности **[Entware/opkg](https://help.keenetic.com/hc/ru/articles/360000948719-OPKG)**. Без установленного **Entware** пакет **Квас** работать не будет.
2. В пакете используются функции **API** от **Keenetic**, потому **на устройствах иных компаний пакет не функционирует**.
3. Пакет работает пока только на **IPv4**.

## Установка пакета
Процедуру установки можно просмотреть по этой [ссылке](https://github.com/qzeleza/kvas/wiki/Установка-пакета) 

### Список изменений 
- Список последних изменений можно [посмотреть здесь](HISTORY.md)

### Новости о проекте и форум
- Последние новости о пакете, комментарии и пожелания можно узнать и обсудить в [группе в Телеграмм](https://t.me/kvas_pro) и на форуме компании Keenetic - [forum.keenetic.com](https://forum.keenetic.com/topic/14415-%D0%BF%D1%80%D0%BE%D0%B1%D1%83%D0%B5%D0%BC-%D0%BA%D0%B2%D0%B0%D1%81-shadowsocks-%D0%B8-%D0%B4%D1%80%D1%83%D0%B3%D0%B8%D0%B5-vpn-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D1%8B)

### Помощь проекту
Лучшей поддержкой проекта будет Ваше участие в нем. Заявку на участие отправляйте на **kvas собачка zeleza.ru**.
Если сейчас, нет возможности помочь своей энергией, то энергия денег принимается на [этот кошелек ЮМани](https://yoomoney.ru/to/4100117756734493).

### Используемые в проекте продукты
- Для проведения тестов, в проекте ранее использовался пакет [BATS](https://github.com/bats-core/bats-core/blob/master/LICENSE.md) от нескольких [АВТОРОВ](https://github.com/bats-core/bats-core/blob/master/AUTHORS).

## Навигация
- [ **-->> Установка**](https://github.com/qzeleza/kvas/wiki/Установка-пакета)