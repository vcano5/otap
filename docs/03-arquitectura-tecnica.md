El sistema está diseñado bajo un **modelo de confianza híbrido** que minimiza la dependencia de una autoridad central, maximizando la auditabilidad y la resistencia a manipulación incluso en entornos de alta corrupción.

### State Channels y Operación Offline

El sistema operará principalmente de forma offline. Cada viaje funcionará como un **state channel** temporal entre el chofer y los pasajeros presentes.

Todas las evidencias del viaje: abordos, descensos, lecturas de sensores y conexión a la baliza BLE serán firmadas criptográficamente por los dispositivos de los usuarios y del chofer. Estas firmas se almacenan localmente hasta que se restablezca la conectividad a internet.

### Gossip Protocol y Reconstrucción de Viajes

¿Qué sucede si el conductor apaga su celular o intenta eliminar el registro del viaje?

Cada pasajero retiene fragmentos firmados del estado del viaje. Cuando cualquiera de estos dispositivos se conecta a internet, inicia un proceso de **gossip** (difusión epidémica) con la red.

Al recolectar un número suficiente de fragmentos firmados y anonimizados, la red puede reconstruir el viaje completo. Esto permite detectar anomalías tales como intentos de ocultamiento de viajes o manipulación de datos por parte del chofer.

### Anonimización y Hash Institucional

Los datos personales de los usuarios nunca serán compartidos con la plataforma. 

Las organizaciones participantes (universidades, empresas o dependencias gubernamentales) generarán un **hash criptográfico** por cada usuario. Este hash funciona como pseudónimo:

- La organización mantiene la relación entre el hash y la identidad real para fines internos de auditoría o resolución de disputas.
- La red y los nodos validadores únicamente observan el hash, sin acceso a información personal.

Todas las lecturas de sensores (acelerómetro, giroscopio, GPS), conexiones con la baliza BLE y eventos de embarque/desembarque quedan asociados a este hash anónimo, garantizando tanto **privacidad** como **trazabilidad**.

### Proof of Transit mediante Sensores

Para incrementar la confiabilidad de las evidencias, el sistema combina múltiples señales de verificación.  

Más detalles en [[04-modelos-de-verificacion]]

### Infraestructura de Consenso

Se utilizará una **blockchain de consorcio** (red permisionada), en la cual pueden participar nodos operados por universidades, empresas, organizaciones civiles y, de forma limitada, dependencias gubernamentales.

Adicionalmente, se contempla el uso de **firmas múltiples (multi-sig)** para operaciones críticas que requieran mayor nivel de consenso.

> **Nota:** El uso de contratos inteligentes queda pendiente de definición según la implementación final de la blockchain de consorcio.



# Visión de integración
A largo plazo, el objetivo no es depender de una aplicación standalone, sino empaquetar el protocolo OTAP como un SDK ligero. esto permitirá que empresas, universidades o PyMES integren la capacidad de auditoría directamente en sus aplicaciones existentes (como credenciales digitales o apps de nómina/asistencia). Al proporcionar solo el hash correspondiente al ID de empleado, el SDK se encargaría de la recolección de firmas y telemetría en segundo plano, reduciendo drásticamente la fricción de adopción.
