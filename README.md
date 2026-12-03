# SCADA

Материалы по модернизации верхнего уровня BMS (вентустановки на Johnson Controls Metasys N30, переход на контроллеры ОВЕН).

| Дата | Документ | Содержание |
|---|---|---|
| 20.11.2026 | [2026-11-20-scada-n2-modbus-bacnet.md](2026-11-20-scada-n2-modbus-bacnet.md) | Обзор SCADA с поддержкой N2, Modbus TCP, BACnet; наличие в РФ, РБ, Казахстане, Азербайджане |
| 22.11.2026 | [2026-11-22-bms-cost-scada-vs-own.md](2026-11-22-bms-cost-scada-vs-own.md) | Стоимость: А — готовая SCADA, Б — покупной OPC + своя разработка (5 регионов, 10 лет) |
| 25.11.2026 | [2026-11-25-bms-own-opcua-server.md](2026-11-25-bms-own-opcua-server.md) | Вариант В: свой сервер сбора данных на OPC UA — архитектура, стек, стоимость |
| 03.12.2026 | [2026-12-03-plc-hvac-vendors.md](2026-12-03-plc-hvac-vendors.md), [.xlsx](2026-12-03-plc-hvac-vendors.xlsx) | ПЛК для ОВК: 27 мировых и локальных производителей — среды разработки, протоколы для SCADA, цены, доступность, оценка |

## Разработка (вариант «всё своё», Node.js)

- [server/](server/) — сервер: сбор данных (Modbus TCP, BACnet/IP), OPC UA, архив, тревоги, WebSocket для клиента. Правила — [server/rules.md](server/rules.md), план — [server/PLAN.md](server/PLAN.md).
- [client/](client/) — интерфейс диспетчера.
