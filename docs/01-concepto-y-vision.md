# Open Transit Audit Protocol

## Concepto
OTAP es un protocolo descentralizado de auditoría que genera evidencia criptograficamente verificable de viajes en transporte de pasajeros.

El sistema está diseñado para operar principalmente de forma offline, utilizando firmas digitales en dispositivos móviles tanto de usuarios como operadores. Cada viaje se trata como un canal de estado temporal (state channel) en el que múltiples participants registran y firman eventos de embarque, desembarque, trayecto y condiciones del servicio.

A diferencia de las plataformas tradicionales, OTAP no actúa como intermediario de pagos ni gestiona transacciones financieras. Su único objetivo es proporcionar una capa independiente de verificación y auditoria, permitiendo que las organizaciones puedan validar objetivamente que los recursos destinados al transporte se están utilizando de manera adecuada.

El protocolo combina tecnologías como Bluetooth Low Energy, sensores móviles, firmas criptográficas y una blockchain de consorcio (red permisionada), creando un sistema híbrido que prioriza la operación sin conexión constante a internet y la preservación de la privacidad de los usuarios.

## Visión
Establecer un nuevo estándar de transparencia en la auditoría de servicios de movilidad mediante el uso responsable de tecnologías de la información.

Busco crear una herramienta abierta y accesible que permita a universidades, empresas, organizaciones civiles y otras instituciones verificar de forma confiable que los viajes que están pagando efectivamente se están realizando.


Al liberar el proyecto como software open source y fomentar la particiación de multiples nodos en una red de consorcio, se pretende distribuir la confianza entre diferentes actores reduciendo la dependencia de una única entidad central. De esta forma, OTAP busca contribuir a la construcción de sistemas de movilidad más transparentes, auditables y basados en evidencia verificable, todo ello manteniendo un bajo costo de implementación y sin requerir conectividad constante.