Базовый образ

virsh edit vm-01-99
/var/lib/libvirt/images/ej-image-99.qcow2
create - запускаем, обновляем, перезаписываем (удаляем и копируем) в ej-image.qcow2

Перезапускаем 
1-й сервер
for a in 2 3 4; do virsh destroy vm-01-0$a; sleep 1; virsh create /root/1-$a.xml; done

2-й сервер
for a in 2 3 4 5 6; do virsh destroy vm-02-0$a; sleep 1; virsh create /root/2-$a.xml; done

чеклист
- Проверить свободное место
- /etc/httpd/conf.modules.d/00-mpm.conf закомментил последнюю строчку и раскомментил первую