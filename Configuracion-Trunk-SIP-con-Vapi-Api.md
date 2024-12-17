## Introducción

Este proyecto busca integrar el gateway Yeastar TG800 con la plataforma **VAPI.AI** utilizando el protocolo SIP para el manejo de llamadas. A través de esta configuración, se establecerá una conexión confiable y persistente que permita gestionar las llamadas mediante las configuraciones definidas en los archivos del dispositivo.

![image](https://github.com/user-attachments/assets/b110e9ce-638c-4239-9aeb-eee648bba45b)



## Requisitos Previos

1. **Hardware y Software**:
   - Gateway **Yeastar TG800**.
   - Acceso SSH habilitado en el dispositivo.
   - Conexión a internet estable para acceso a **sip.vapi.ai**.
   
2. **Datos de Configuración**:
   - **Host SIP**: `sip.vapi.ai`.
   - **User**: `{USUARIO_DE_VAPI}`.
   - **Puerto**: `5060`.
   - **Protocolos soportados**: `UDP`.
   - **Códecs**: `alaw`, `ulaw`, `gsm`.

3. **Accesos y Herramientas**:
   - Acceso al TG800 vía SSH.
   - Herramienta de conexión SSH (como `ssh` o `scp`).
   - Editor de texto (como `vim` o `nano`).
   - Cliente http (como `curl` o `postman`)

## Configuración VAPI ai

#### Url: [https://vapi.ai/](https://vapi.ai/)

![image](https://github.com/user-attachments/assets/46756d09-ec5b-4315-add9-73685a7511d8)

![image](https://github.com/user-attachments/assets/d45e4768-3e22-466f-af8a-dd9c79c32908)


Una vez registrado tienes que obtener tu API_KEY



```bash
# Reemplaza aqui tu apikey

API_KEY="XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"

curl -X POST https://api.vapi.ai/credential \
-H "Content-Type: application/json" \
-H "Authorization: Bearer $API_KEY" \
-d '{
    "provider": "byo-sip-trunk",
    "name": "servisofts",
    "gateways": [
        {
            "ip": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
        }
    ]
}'



```

El resultado de esto seria al siguiente

```json
{
    "id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
    "orgId": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
    "provider": "byo-sip-trunk",
    "createdAt": "2024-11-21T22:16:21.774Z",
    "updatedAt": "2024-11-21T22:16:21.774Z",
    "gateways": [
        {
            "ip": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
        }
    ],
    "name": "servisofts"
}
```

Con la resuesta anterior arma el siguiente curl

```bash
# Reemplaza aqui tu apikey

API_KEY=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX

curl -X POST https://api.vapi.ai/phone-number \
     -H "Authorization: Bearer $API_KEY" \
     -H "Content-Type: application/json" \
     -d '{
            "provider": "vapi",
            "sipUri": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
        }'

```

El resultado de esto seria al siguiente

```json
{
    "id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
    "orgId": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
    "createdAt": "2024-11-21T22:25:18.634Z",
    "updatedAt": "2024-11-21T22:25:18.634Z",
    "sipUri": "sip:servisofts123@sip.vapi.ai",
    "provider": "vapi"
}
```


## Configuración en el Yeastar TG800

#### 1. Configuración del TG800

Entramos a `System` -> `LAN Settings` para habilitar el acceso por `SSH` y configuramos la IP del dispositivo.

![image](https://github.com/user-attachments/assets/6529d317-6054-4997-925d-339a09cdd4c8)

Ahora vamos a `Gateway` -> `VoIP Trunk`.
![image](https://github.com/user-attachments/assets/69e7667c-5bf1-4e5b-81cf-0ac2262459bb)


Agregamos el trunk con las siguientes configuraciones:  
(El *Provider Name* es importante para la configuración).  
![image](https://github.com/user-attachments/assets/282b651e-817a-4852-a747-4afb61df92bf)


Ahora nos conectamos por SSH al TG800.

```bash
ssh -o HostKeyAlgorithms=+ssh-rsa \
    -o KexAlgorithms=+diffie-hellman-group1-sha1 \
    -o PubkeyAcceptedAlgorithms=+ssh-rsa \
   root@192.168.5.150 

# user: root
# pass: ys123456
```

Creamos el archivo de Configuración Personalizado.

Para garantizar que la configuración persista incluso después de reinicios, los cambios se realizan en archivos personalizados dentro del directorio `/persistent/custom-cfg/`.

Creamos el archivo: `users_custom.conf` con el siguiente contenido.  
(El TG800 ya viene con el editor `vi` instalado).

```sh
vi /persistent/custom-cfg/users_custom.conf
```

Presionamos la tecla `i` para poder escribir.

Escribimos el siguiente contenido reemplazando `{USUARIO_DE_VAPI}` por el `usuario` proporcionado por la SIP de `vapi`.  
(Se recomienda colocar un nombre de usuario largo por seguridad, ya que es el único medio de autenticación para llamar a nuestro VAPI).

```conf
[trunk-sps-vapi]
defaultuser={USUARIO_DE_VAPI}
```

Presionamos la tecla `Esc` seguido de `:wq`, y luego presionamos `Enter` para guardar.

- Reiniciamos el dispositivo y ya estaríamos con la SIP Trunk conectada.
- Creamos la ruta desde el SIM hasta las SIP.
- Probamos una llamada.


## Costo de la integración

|Pago|fecha|descripcion|precio|estado|
|-|-|-|-|-|
|1|16/11/2024|Primer Inicial|Bs. 2700|✅|
|2|21/11/2024|Pago Final|Bs. 6300|✅|




![inicial](https://github.com/user-attachments/assets/112a3558-e608-406e-ab77-7bee4234990e)
![final](https://github.com/user-attachments/assets/6265a052-583d-4cd6-a569-76a578440cc9)


## Se apago la llamada entrante.

Para apagarla lo cambiamos a GSM8 por el momento. Porfavor cuando alguien lo modifique cambie aqui.


![image](https://github.com/user-attachments/assets/50d03718-9c35-451b-babc-31344ee74fd8)


**Servisofts SRL**,  