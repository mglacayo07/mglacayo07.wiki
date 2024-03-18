### Crear un servidor en AWS

1. Crear una nueva instancia en AWS de Ubuntu y crear su llave .pem 
2. Crear una IP elástica y asignarla a nuestra instancia.
3. Conectarnos a la instancia con el comando <code>ssh -i archivo.pem ubuntu@IPelástica</code>. Debemos estar en la carpeta donde esta nuestro .pem
4. Creamos un nuevo superusuario
```
sudo -i
```
