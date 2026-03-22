Uno de los objetivos centrales del proyecto es diseñar un sistema que pueda operar de manera efectiva en entornos de alta corrupción y baja confianza institucional.

### 5.1 No es Intermediario de Pagos

Esta plataforma **no gestiona ni procesa pagos** de ningún tipo. Su único propósito es auditar y generar evidencia cryptográficamente verificable de que un viaje ocurrió bajo las condiciones acordadas.

Los pagos entre la organización (universidad, empresa, etc.) y el chofer se realizan directamente fuera del sistema. La herramienta únicamente proporciona una prueba objetiva y auditada de:

- Cuántos usuarios válidos viajaron
- Qué ruta y horarios se cumplieron
- La calidad básica del servicio (tiempo, movimiento, etc.)

Esto elimina cualquier incentivo económico para comprometer el sistema y reduce significativamente la superficie de ataque.

### 5.2 Descentralización y Redes de Consorcio

El proyecto se libera como software open source con el objetivo de que múltiples actores puedan operar nodos dentro de una **blockchain de consorcio** (red permisionada).

Participantes posibles incluyen:
- Universidades públicas y privadas
- Empresas maquiladoras
- Organizaciones de la sociedad civil
- Dependencias gubernamentales (con roles limitados y auditables)

Al distribuir la validación entre múltiples nodos operados por actores diversos, se reduce drásticamente la posibilidad de que un solo proveedor de transporte o una sola entidad controle o manipule los registros. Un nodo corrupto puede ser detectado y descartado por la mayoría honesta de la red.

### 5.3 Validaciones Offline y Resiliencia

El sistema está diseñado para funcionar principalmente sin conexión a internet. Tanto los usuarios como los choferes pueden generar y firmar evidencias de viaje en modo completamente offline.

Las validaciones se sincronizan cuando cualquiera de los participantes recupera conectividad. Gracias al Gossip Protocol descrito anteriormente, incluso si un chofer intenta ocultar un viaje completo, los fragmentos firmados por los usuarios pueden reconstruir el registro de forma distribuida.

Esta capacidad offline es fundamental para su adopción en colonias populares, rutas periféricas y contextos donde la conectividad es inestable o costosa.

### 5.4 Modelo de Confianza Institucional

El sistema no pretende reemplazar por completo la confianza en las instituciones, sino **aumentarla** mediante transparencia radical.

Las organizaciones que contratan el servicio (por ejemplo, una universidad) pueden verificar de forma independiente que están pagando por viajes reales y no por asientos vacíos o rutas ficticias. De esta forma, se crea un círculo virtuoso: mayor transparencia genera mayor confianza, lo que a su vez facilita la adopción y el financiamiento de rutas.