# Задание 2. Динамическое масштабирование контейнеров


## Состояние без нагрузки

[get_pods](img/get_pods_normal.jpg)

![get_pods](img/get_pods_normal.jpg)

[get_hpa](img/get_hpa_normal.jpg)
![get_hpa](img/get_hpa_normal.jpg)

[dashboards](img/dashboards_normal.jpg)
![dashboards](img/dashboards_normal.jpg)

[dashboards_repl_set](img/dashboards_set_normal.jpg)
![dashboards_repl_set](img/dashboards_set_normal.jpg)

## Даём нагрузку через locust
[locust](img/locust.png)
![locust](img/locust.png)

## Состояние под нагрузкой (автоматическое масштабирование)

[get_pods](img/get_pods_highload.jpg)

![get_pods](img/get_pods_highload.jpg)

[get_hpa](img/get_hpa_highload.jpg)
![get_hpa](img/get_hpa_highload.jpg)

[dashboards](img/dashboards_highload.jpg)
![dashboards](img/dashboards_highload.jpg)

[dashboards_repl_set](img/dashboards_set_highload.jpg)
![dashboards_repl_set](img/dashboards_set_highload.jpg)
