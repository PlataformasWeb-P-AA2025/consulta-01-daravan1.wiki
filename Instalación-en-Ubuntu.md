# Paso a paso de instalación en Ubuntu

Paso 1: Actualizar el sistema con el comando  
`sudo apt update`  
`sudo apt upgrade -y`

Paso 2: Importar la clave GPG oficial  
`curl -fsSL https://pgp.mongodb.com/server-7.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
  --dearmor
`

Paso 3: Agregar el repositorio a tu lista de fuentes  
`echo "deb [ signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
`

Paso 4: Actualizar e instalar MongoDB
`sudo apt update`  
`sudo apt install -y mongodb-org`

Paso 5: Iniciar el servicio MongoDB  
`sudo systemctl start mongod`

Paso 6: Verificar que está funcionando  
`sudo systemctl status mongod`

## Consideraciones importantes 

* Crear un usuario administrador (root) y asignar una contraseña segura, ya que por defecto MongoDB no viene con autenticación activada.
* Realizar respaldos periódicos utilizando herramientas como `mongodump` para evitar pérdida de datos.
* Revisar que no haya conflictos con el puerto 27017 (MongoDB lo usa por defecto).
