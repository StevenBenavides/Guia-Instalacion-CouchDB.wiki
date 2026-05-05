# Instalación y Despliegue de Apache CouchDB con Docker

Este repositorio documenta el proceso de configuración y despliegue de una base de datos NoSQL **Apache CouchDB** utilizando contenedores en un entorno Windows. El despliegue se realizó mediante la terminal para asegurar un proceso automatizado y replicable.

##  Requisitos Previos
* **Docker Desktop**: Instalado y con el motor (Engine) en ejecución.
* **Terminal**: PowerShell o CMD con permisos de administrador.
* **WSL 2**: Subsistema de Windows para Linux configurado.

##  Proceso de Instalación

### 1. Verificación del Entorno
Antes de iniciar, se confirmó que el motor de Docker estuviera activo para permitir la comunicación con el Daemon:
```powershell
docker --version

docker info

```
### 2. Despliegue Del Contenedor 

Se ejecutó el siguiente comando para levantar la instancia de CouchDB. Se seleccionó el puerto 5985 para el host para evitar conflictos con el puerto del Docker

<img width="1471" height="752" alt="image" src="https://github.com/user-attachments/assets/9b52ccc1-08b4-45b4-a20e-fa4b5dcd9c25" />

Detalle de los parámetros:

 * --name: Nombre asignado al contenedor para facilitar su gestión.

 * -p 5985:5984: Mapeo del puerto externo (5985) al puerto nativo de CouchDB (5984).

 * -e: Variables de entorno para definir las credenciales de administración.

### 3. Configuración del Nodo Único (Fauxton)
Tras el levantamiento, se procedió a la inicialización del nodo mediante la interfaz web:

URL de acceso: http://127.0.0.1:5985/_utils/

Setup: Se utilizó la opción "Configure Single Node".

Parámetros Finales:

Bind Address: 0.0.0.0

Puerto: 5984 (interno).

<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/aa9c0b17-d7e8-4cfe-8de7-fbbbd3f1d815" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/fd87dd9c-334b-4184-8e24-4a8e05897d15" />

### 4. Verificar que este operativo
Con el siguiente comando en el cmd podremos saber si todo esta funcionando de manera correcta.
Si nos da un resultado en formato JSON el cual diga ("couchdb": "Welcome") funciona todo de manera correcta.

```powershell
curl.exe "http://admin:1234@127.0.0.1:5985/"
```

<img width="1451" height="162" alt="image" src="https://github.com/user-attachments/assets/4bb31e9b-a7fe-4dd5-9c8a-7966cabe6a84" />
