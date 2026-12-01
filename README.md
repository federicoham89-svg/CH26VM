# Pre-Entrega 6: Auditoría de una Conexión Insegura

## Introducción

El objetivo de esta actividad fue analizar una conexión web sin cifrado para comprender qué información puede quedar expuesta durante la navegación en redes públicas.

Para ello se utilizó el sitio NeverSSL y las herramientas de desarrollador del navegador, observando los datos transmitidos en una solicitud HTTP y evaluando los riesgos asociados a este tipo de comunicación.

---

## Sitio Analizado

**Sitio web:** http://neverssl.com

**Herramienta utilizada:**
- Microsoft Edge
- Herramientas de Desarrollador (F12)
- Pestaña Network / Red

---

## Evidencia Observada

### Protocolo utilizado

La comunicación utiliza el protocolo **HTTP**, el cual no cifra la información transmitida entre el navegador y el servidor.

Esto significa que los datos viajan en texto legible y podrían ser interceptados por terceros conectados a la misma red.

### Datos identificados

Durante el análisis de la solicitud se observaron los siguientes elementos:

- URL solicitada:
  `http://finesplendidshinyrain.neverssl.com/online`

- Método HTTP:
  `GET`

- Código de estado:
  `301 Moved Permanently`

- Dirección remota:
  `34.223.124.45:80`

- Host:
  `finesplendidshinyrain.neverssl.com`

### Encabezados observados

#### Headers de solicitud

- Accept
- Accept-Encoding
- Accept-Language
- Connection
- Host
- Referer
- Upgrade-Insecure-Requests
- User-Agent

#### Headers de respuesta

- Connection
- Content-Length
- Content-Type
- Date
- Keep-Alive
- Location
- Server

### Captura de Evidencia


<img width="1894" height="961" alt="image png" src="https://github.com/user-attachments/assets/fc3bb8f4-037a-4ff2-ab88-c35c8eaead20" />

**Figura 1.** Solicitud HTTP analizada mediante las herramientas de desarrollador del navegador.

<img width="1272" height="865" alt="image png (1)" src="https://github.com/user-attachments/assets/b2365cec-a1ce-493e-8f2d-06adc04233cf" />

**Figura 2.** Se visualiza el método GET, el código de estado, URL de solicitud completa. En la sección de Request Headers, podemos encontrar
el campo User Agent, donde se indica los distintos motores de busqueda que soporta la URL solicitada.

---

## Riesgos Identificados

La utilización de HTTP en una red pública presenta varios riesgos de seguridad:

### Sniffing

Un atacante conectado a la misma red puede capturar y analizar el tráfico intercambiado entre el usuario y el servidor.

### Ataque Man-in-the-Middle (MITM)

Un tercero puede interceptar la comunicación haciéndose pasar por el router o por el servidor legítimo.

### Red Gemela (Evil Twin)

Un atacante puede crear una red Wi-Fi falsa con apariencia legítima para engañar a los usuarios y capturar su información.

### Exposición de Información

Al no existir cifrado, pueden quedar visibles:

- URLs visitadas.
- Cabeceras HTTP.
- Datos de navegación.
- Información del navegador y sistema operativo.
- Contenido transmitido por aplicaciones mal configuradas.

---

## Uso de una VPN

Una VPN (Virtual Private Network) crea un túnel cifrado entre el dispositivo y un servidor remoto.

### Beneficios

- Protege el tráfico frente a usuarios conectados a la misma red.
- Oculta la dirección IP pública real.
- Reduce el riesgo de espionaje en redes Wi-Fi públicas.
- Impide que terceros puedan inspeccionar fácilmente el contenido de las comunicaciones.

### Limitaciones

- No proporciona anonimato absoluto.
- Si el usuario inicia sesión en una cuenta personal, sigue siendo identificable.
- La seguridad depende de la confiabilidad del proveedor VPN.

---

## HTTP vs HTTPS

| HTTP | HTTPS |
|--------|--------|
| No cifra la información | Cifra la información |
| Mayor exposición a ataques | Mayor protección |
| Permite inspección del tráfico | Protege los datos en tránsito |
| Utiliza puerto 80 | Utiliza puerto 443 |

HTTPS reduce significativamente los riesgos de interceptación al proteger la información mediante cifrado TLS.

---

## Tres Reglas de Oro para Redes Wi‑Fi Públicas

1. Utilizar una VPN al conectarse a redes abiertas.
2. Verificar siempre que los sitios utilicen HTTPS antes de introducir información sensible.
3. Evitar realizar operaciones bancarias o compartir datos personales en redes públicas sin protección adicional.

---

## Conclusión

La práctica permitió comprobar que una conexión HTTP expone información relevante sobre la navegación del usuario. A través de las herramientas de desarrollador fue posible observar datos como la URL, el host, los encabezados y otros metadatos de la comunicación.

Asimismo, se evidenció la importancia de utilizar HTTPS y VPN para proteger la confidencialidad de la información cuando se navega en redes Wi‑Fi públicas, reduciendo el riesgo de interceptación y ataques por parte de terceros.

---

**Alumno:** Federico Javier Ham  
**Curso:** Ciberseguridad  
**Módulo:** Seguridad en la Web y Conectividad  
**Actividad:** Pre-Entrega 6 - Auditoría de una Conexión Insegura
