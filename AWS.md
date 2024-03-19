### Crear un servidor en AWS

1. Crear una nueva instancia en AWS de Ubuntu y crear su llave .pem 
2. Crear una IP elástica y asignarla a nuestra instancia.
3. Conectarnos a la instancia con el comando <code>ssh -i archivo.pem ubuntu@IPelástica</code>. Debemos estar en la carpeta donde esta nuestro .pem

### Crear usuario en Ubuntu 22.04
4. Creamos un nuevo superusuario
```python
sudo -i
sudo adduser NOMBREUSUARIO
sudo usermod -aG sudo NOMBREUSUARIO
```
5. Validamos que en el archivo sshd_config la linea <code>PasswordAuthentication yes</code> este descomentada
```python
cd /etc/ssh
sudo nano sshd_config
sudo systemctl restart ssh
```
