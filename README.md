# Documentación de configuración de Ubuntu Server

En este documento se describe la configuracion utilizada para el maestro **Pako** en la materia de  **Bakend II** manteniendo su previlegios de sudo pero limitando sus recursos para un trabajo colaborativo en un servidor Ubuntu Server 24.04.4 LTS

---

## 1. Creacion del usuario Pako

```bash
# se crea a pako dentro del grupo sudo
sudo adduser pako sudo
#se le crea una contraseña especificada por el maestro
sudo passwd pako
```

## 2. Limiar acceso a carpetas de otros usuarios

```bash
sudo chown -R pako:pako /home/pako
sudo chmod 700 /home/pako
```

## 3. Límites de Recursos y Conexiones

Se le limita recursos a pako y la cantidadd de conexiones maximas simultaneas

```bash
sudo nano /etc/security/limits.conf
```

| Recurso   | Tipo | Límite  | Descripción                                                                 |
|-----------|------|---------|-----------------------------------------------------------------------------|
| nproc     | Hard | 50      | Máximo total de procesos/hilos.                                             |
| nproc     | Soft | 30      | Límite preventivo. El sistema avisa antes de llegar al límite "Hard".       |
| fsize     | soft | 51200   | Limite preventivo dee tamaño de archivo                                     |
| fsize     | Hard | 102400  | Tamaño máximo por archivo individual.                                       |
| maxlogins | Hard | 4       | Número máximo de sesiones SSH simultáneas que pako puede tener abiertas.    |
| as        | Hard | 1048576 | Limita la memoria virtual a 1GB para evitar que consuma toda la RAM.        |

## 4. Restricciónes sudo para pako

Se recomienda editar usando:

```bash
sudo visudo
```

```bash
# Permitir gestión básica de paquetes
pako ALL=(root) NOPASSWD: \
/usr/bin/apt, \
/usr/bin/apt-get, \
/usr/bin/apt-cache, \
/usr/bin/lsb_release, \
/usr/bin/gpg, \
/usr/bin/chmod, \
/usr/bin/tee

# Permitir control limitado de servicios
pako ALL=(root) NOPASSWD: \
/bin/systemctl status apache2, \
/bin/systemctl restart apache2, \
/usr/bin/journalctl

# Permitir eliminación controlada de archivos propios
pako ALL=(root) NOPASSWD: /usr/bin/rm -rf /home/pako/*

# Permitir uso de nano pero restringiendo rutas sensibles
pako ALL=(ALL) NOPASSWD: /usr/bin/nano
pako ALL=(ALL) !/usr/bin/nano /etc/*
pako ALL=(ALL) !/usr/bin/nano /var/*
pako ALL=(ALL) !/usr/bin/nano /usr/*

# Restringir acceso a comandos críticos
pako ALL=(ALL) !/bin/su, !/usr/bin/sudo -i, !/bin/bash, !/bin/sh
pako ALL=(ALL) !/usr/sbin/visudo, !/usr/bin/passwd

# Bloquear uso general de rm con sudo (solo permitido el controlado)
pako ALL=(ALL) !/usr/bin/rm
```

## 5. Configuracion de Couta

Se limito el uso de almacenamiento de pako mediante Quota, dandole un tamaño maxximo de 10G de almacenamiento

```bash
sudo apt install quota               # Instalar el sistema de cuotas
```

Configuracion del acthivo fstab

```bash
sudo nano /etc/fstab                 # Añadir 'usrquota' a la partición raíz

#Oriignal
UUID=xxxx-xxxx  /  ext4  defaults  0  1

#Modificado se agrega srquota,grpquota
UUID=xxxx-xxxx  /  ext4  defaults,usrquota,grpquota  0  1
```

Se remontan y se activa quota

```bash
sudo mount -o remount /              # Remontar para reconocer la opción de cuota
sudo quotacheck -cum /               # Crear base de datos de cuotas
sudo quotaon /                       # Activar las cuotas
```

Se le asigna a pako un limite de 20GB de espacio

```bash

sudo edquota -u pako

#sin restricciones
Filesystem                         blocks   soft   hard
/dev/mapper/ubuntu--vg-ubuntu--lv  102400   0      0

#asinacion de 20GB
Filesystem                         blocks    soft        hard
/dev/mapper/ubuntu--vg-ubuntu--lv  102400   20971520    20971520
```
