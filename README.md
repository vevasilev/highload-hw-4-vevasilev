# Домашнее задание 4. WEB. High Performance WEB и CDN

## Задание 1. Создание Server Pool для backend

Создадим в home dir 2 папки ~/backend1 и ~/backend2 b

```
mkdir ~/backend1 ~/backend2
```

В каждой папке создадим 1 index.html

```
cat > ~/backend1/index.html <<'END'
<h1>Response from Backend Server 1</h1>
END
```

```
cat > ~/backend2/index.html <<'END'
<h2>*** Response from Backend Server 2 ***</h2>
END
```

Результат:

![screenshot_1.png](screenshots/screenshot_1.png)

Внутри созданных папок запустим python HTTP-сервер на портах 8081 и 8082 в двух отдельных терминалах

```
cd ~/backend1
python3 -m http.server 8081
```

```
cd ~/backend2
python3 -m http.server 8082
```

Результат:

![screenshot_2.png](screenshots/screenshot_2.png)

Отправим запрос на каждый сервер:

```
curl http://localhost:8081
```

```
curl http://localhost:8082
```

Результат:

![screenshot_3.png](screenshots/screenshot_3.png)

Серверы запущены и отвечают корректно.

## Задание 2. DNS Load Balancing с помощью dnsmasq

Создадим конфигурацию dnsmasq

```
sudo mkdir /etc/dnsmasq.d/
```

```
sudo bash -c 'cat > /etc/dnsmasq.d/highload.conf' <<'END'
address=/my-awesome-highload-app.local/127.0.0.1
address=/my-awesome-highload-app.local/127.0.0.2
END
```

Результат:

![screenshot_4.png](screenshots/screenshot_4.png)

Перезапустим dnsmasq

```
sudo systemctl restart dnsmasq
```

При помощи dig обратимся к 127.0.0.1 для резолва my-awesome-highload-app.local

```
dig @127.0.0.1 my-awesome-highload-app.local +short
```

Результат:

![screenshot_5.png](screenshots/screenshot_5.png)

Проанализируйте вывод, что произойдет с DNS записями если backend2 сервер сломается? 

dnsmasq не проверяет доступность серверов, он просто раздаёт заранее заданные IP-адреса.
Если один из бэкендов (например, 127.0.0.2) перестанет работать, то dnsmasq продолжит выдавать оба IP-адреса в ответах DNS. 
Клиент может попытаться подключиться к 127.0.0.2 и получит ошибку соединения.
Только клиенты, которым DNS выдал 127.0.0.1 и которые успешно подключились, будут работать.

## Задание 3. DNS Load Balancing с помощью dnsmasq

Создадим dummy1 интерфейс с адресом 192.168.100.1/32 и проверим результат:

```
sudo modprobe dummy
sudo ip link add dummy1 type dummy
sudo ip addr add 192.168.100.1/32 dev dummy1
sudo ip link set dummy1 up
ip addr show dummy1
```

Результат:

![screenshot_6.png](screenshots/screenshot_6.png)

Используя ipvsadm создадим VS для TCP порта 80 ведущего в 127.0.0.1:8081 и 127.0.0.1:8082 использующего round-robin
тип балансировки.

```
sudo modprobe ip_vs ip_vs_rr nf_conntrack
sudo ipvsadm -C
sudo ipvsadm -A -t 192.168.100.1:80 -s rr
sudo ipvsadm -a -t 192.168.100.1:80 -r 127.0.0.1:8081 -m
sudo ipvsadm -a -t 192.168.100.1:80 -r 127.0.0.1:8082 -m
sudo ipvsadm -L -n --stats
```

Результат:

![screenshot_7.png](screenshots/screenshot_7.png)

Используя curl сходим в http://192.168.100.1 и продемонстрируем счетчики на ipvs, чтобы убедиться, что балансировка
происходит. 

```
curl http://192.168.100.1
```

```
sudo ipvsadm -L -n --stats
```

Результат:

![screenshot_8.png](screenshots/screenshot_8.png)

Запросы распределились по двум серверам, следовательно, балансировка происходит успешно.