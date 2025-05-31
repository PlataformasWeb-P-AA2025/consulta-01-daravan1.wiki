# Paso a paso de instalación en Ubuntu

Paso 1: Actualizar el sistema con el comando  
`sudo apt update`  
`sudo apt upgrade -y`

Paso 2: Importar la clave GPG oficial  
`curl https://couchdb.apache.org/repo/bintray-pubkey.asc | gpg --dearmor | sudo tee /usr/share/keyrings/couchdb-archive-keyring.gpg > /dev/null`  
`source /etc/os-release`

Paso 3: Agregar el repositorio a tu lista de fuentes  
`echo "deb [signed-by=/usr/share/keyrings/couchdb-archive-keyring.gpg] https://apache.jfrog.io/artifactory/couchdb-deb/ jammy main" | sudo tee /etc/apt sources.list.d/couchdb.list > /dev/null`  

Paso 4: Actualizar e instalar CouchDB  
`sudo apt update`  
`sudo apt install couchdb -y`

Paso 5: Verificar que la instalación ingresando en un navegador  http://127.0.0.1:5984/_utils/

## Consideraciones importantes 

* Cambiar el usuario y contraseña predeterminados si no lo hizo en la instalación para mayor seguridad.  
* Después de modificar local.ini o configuraciones clave se debe reiniciar el servicio: `sudo systemctl restart couchdb`
* Revisar que no haya conflictos con el puerto 5984 (CouchDB lo usa por defecto).
