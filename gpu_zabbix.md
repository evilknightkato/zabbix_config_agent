## 1. Требования на целевом сервере
1. Установлен Docker и docker-compose.  
2. Установлен NVIDIA драйвер и NVIDIA Container Toolkit: чтобы команда

   ```bash
   docker run --rm --gpus all nvidia/cuda:12.1.0-base-ubuntu22.04 nvidia-smi
   ```

   показывала список GPU без ошибок.

## 2. Структура файлов на новом сервере

Внутри должны быть такие файлы:

- `docker-compose.yml`  
- `zabbix_agent2.conf`  
- `userparameter_nvidia-smi.conf`  
- `scripts/get_gpus_info.sh`


Нужно:

- поправить `ZBX_HOSTNAME`

***

## 3. Запуск и проверка на новом сервере

Из каталога с compose:
```bash
docker-compose up -d
```

Проверки:

```bash
docker exec -it zabbix-agent nvidia-smi
docker exec -it zabbix-agent zabbix_agent2 -t gpu.number
docker exec -it zabbix-agent zabbix_agent2 -t gpu.discovery
docker exec -it zabbix-agent zabbix_agent2 -t gpu.utilization[0]
```

Ожидается:

- `nvidia-smi` показывает все GPU;  
- `gpu.number` → количество карт;  
- `gpu.discovery` → JSON с `{#GPUINDEX}`;  
- `gpu.utilization[0/1]` → числовые проценты загрузки.[5][4]

***

## 4. Привязка шаблона к новому хосту

1. Меню **Data collection → Hosts**.  
2. Найти новый хост (с именем `Server_XX`), кликнуть по имени
3. В поле **Templates**:
   - раскрыть нужную группу (например, `Templates/Server hardware` или `Templates` — зависит от YAML);[10]
   - выбрать импортированный шаблон plambe.  
4. Нажать **Update**.
 (см как на 61 настроено)


## 5. Настройка дашбордов
1. Monitoring → Dashboards → выбрать или создать дашборд.  
2. **Edit → Add widget → Graph (classic)**.
3. В настройках:
   - Host: `Server_XX`;  
   - Graph: выбрать один из графиков, созданных шаблоном (например, `GPU Utilization GPU 0`, потом для GPU 1 и т.д.).  
4. Сохранить и разложить виджеты по сетке (utilization, memory, temperature/power).

