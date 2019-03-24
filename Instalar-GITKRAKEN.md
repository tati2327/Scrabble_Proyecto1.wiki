GitKraken tiene un paquete simple disponible para distribuciones basadas en Debian.

           > wget https://release.gitkraken.com/linux/gitkraken-amd64.deb

           > dpkg -i gitkraken-amd64.deb

Se corren esos comandos en la terminal, primero uno y luego el otro, si hay problemas como este al correr el segundo comando:
![Error1](https://github.com/tati2327/Scrabble_Proyecto1/blob/master/Imagenes/imgErrorGitkraken.jpg)

Se resuelve con el siguiente comando en la terminal:

           > sudo apt --fix-broken install

***
Despues se inicia sesión en github y se le dan los permisos necesarios para que gitkraken pueda acceder a github, esta parte es como por _"instinto"_