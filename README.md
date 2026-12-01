# Лабораторна робота №5 — TCP/UDP, iperf

Дисципліна «Тестування та контроль якості (QA) вбудованих систем»
Овсяник Оксана, група ІС-33

Роботу виконано 1 грудня 2026 на власному комп'ютері: Ubuntu 26.04.1 LTS у WSL2, користувач `oksana`, хост `DESKTOP-523JC61`.

- PC1 — сервер iperf, 10.0.0.1 (veth-pc1)
- PC2 — клієнт iperf, 10.0.0.2 (network namespace `pc2`)

## Файли
| Файл | Вміст |
| --- | --- |
| `lab5_client.log`, `lab5_server.log` | Записи сеансів терміналу клієнта і сервера (команда `script`) |
| `history_lab5.txt` | Історія команд |
| `lab5_no_server.pcapng` | UDP і TCP без сервера (UDP шле дані, TCP — лише SYN/RST) |
| `lab5_tcp.pcapng` | TCP-тест: handshake, Seq/Ack, TCP Window Full (перші 5000 пакетів, Snaplen 128) |
| `lab5_udp.pcapng` | UDP-тести, у т.ч. датаграми 500 байт (`-l 500`) |
| `bashTCP`, `plotTCP.gpi` | MTBF-скрипт (120 с) і графік gnuplot |
| `tcp_pc2.txt` | Результати MTBF: середня 34 369 Мбіт/с |
| `udp_big.txt`, `vmstat_udp_big.txt` | UDP 65000 Б (навантаження RAM): 6.67 Гбіт/с, втрати 0.077% |
| `udp_small.txt`, `vmstat_udp_small.txt` | UDP 1000 Б (навантаження CPU): 1.27 Гбіт/с, втрати 0.023% |

## Тестова документація (у звіті)
- Test Plan
- Test Cases: TC-TCP-01…04, TC-UDP-01…03, LOAD-01, LOAD-02/03
- Defect Reports: BUG-01 UDP-клієнт проти TCP-сервера, BUG-02 Wireshark переповнює /tmp, BUG-03 зростання затримки під CPU-навантаженням, BUG-04 паралельний запуск клієнтів
