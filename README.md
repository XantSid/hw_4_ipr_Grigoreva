# Домашнее задание 4. Yandex Cloud
 
В работе выполнены задания на 4 и 6 баллов, а также бонус за Terraform.
 
## 4 балла: регистрация в облаке
 
Зарегистрировалась в Yandex Cloud и вошла в консоль управления.
 
![Консоль Yandex Cloud после входа](screenshots/yandex_cloud.png)
 
## 6 баллов: виртуальная сеть и ВМ
 
В каталоге `default` создано:
 
1. Виртуальную сеть `my-network` в Yandex Virtual Private Cloud.
2. Подсеть `my-subnet` в этой сети.
3. Linux-ВМ `my-vm` в Yandex Compute Cloud, подключённую к подсети `my-subnet`.
 
Параметры ВМ: Ubuntu 26.04 LTS, платформа Intel Ice Lake, 2 vCPU с гарантированной долей 20%, 2 ГБ RAM, диск 10 ГБ, публичный IP назначен автоматически.
 
### Скриншоты
 
Сеть:
 
![Сеть my-network](screenshots/network.png)
 
Подсеть:
 
![Подсеть my-subnet](screenshots/subnet.png)
 
ВМ с видимой привязкой к подсети:
 
![ВМ my-vm](screenshots/vm.png)
 
### Подключение по SSH и выполнение команд
 
Подключение: `ssh ubuntu@153.51.170.52`, затем выполнены команды `hostname` и `ip -brief address`.
 
![Подключение по SSH и вывод команд](screenshots/connection.png)
 
### Основные параметры
 
| Параметр | Значение |
|---|---|
| Диапазон подсети | `10.0.1.0/24` |
| Внутренний IP ВМ | `10.0.1.21` |
| Внешний IP ВМ | `153.51.170.52` (динамический) |
| Зона доступности | `ru-central1-d` |
