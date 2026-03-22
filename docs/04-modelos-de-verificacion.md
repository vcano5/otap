Para generar evidencia confiable de que un pasajero realmente viajó en una unidad específica, el sistema utiliza un enfoque multimodal de verificación. Se evaluaron tres enfoques principales: **QR Dinámico**, **Bluetooth Low Energy (BLE)** y una **combinación de ambos**.

### Comparativa de Métodos de Verificación

| Método                  | Experiencia de Usuario | Resistencia a Fraude | Consumo de Batería | Complejidad Técnica | Facilidad de Adopción | Recomendación |
|-------------------------|------------------------|----------------------|--------------------|---------------------|-----------------------|---------------|
| QR Dinámico             | Baja-Media             | Media                | Muy Bajo           | Baja                | Alta                  | Secundario    |
| BLE Beacon              | Alta                   | Alta                 | Bajo               | Media               | Media-Alta            | Principal     |
| Combinación (BLE + QR)  | Alta                   | Muy Alta             | Bajo               | Media-Alta          | Media                 | Recomendado   |

### 4.1 QR Dinámico

El chófer genera un código QR que cambia cada cierto tiempo (ej. cada 30–60 segundos). Los usuarios escanean el código al subir y al bajar de la unidad.

**Ventajas:**
- Fácil de implementar.
- No requiere hardware adicional.
- El escaneo explícito genera una firma criptográfica clara de intención.

**Desventajas:**
- Requiere acción manual del usuario (fricción).
- Vulnerable a que usuarios compartan el QR o lo escaneen fuera del vehículo.
- Poco práctico en horas pico o cuando el usuario lleva bolsas.

### 4.2 Bluetooth Low Energy (BLE)

El dispositivo del conductor (o un pequeño beacon dedicado) emite una baliza BLE con un identificador de viaje que rota periódicamente. La aplicación del usuario detecta esta baliza de forma pasiva cuando se encuentra cerca del vehículo.

**Ventajas:**
- Experiencia de usuario superior (casi automática).
- Bajo consumo de batería.
- Difícil de falsificar presencia fuera del rango físico del vehículo.
- Permite verificación continua durante el trayecto.

**Desventajas:**
- Requiere que la aplicación esté corriendo en segundo plano.
- Algunos teléfonos económicos tienen soporte limitado o inestable de BLE.
- Necesita un algoritmo robusto para filtrar balizas cercanas (falsos positivos).

### 4.3 Modelo Recomendado: Combinación BLE + QR

El sistema utilizará **BLE como método primario** y **QR Dinámico como respaldo y verificación explícita**.

**Flujo propuesto:**

1. El chofer inicia el viaje en la aplicación → se genera un ID de viaje y comienza a transmitir la baliza BLE.
2. La aplicación del usuario detecta automáticamente la baliza BLE y registra “posible embarque”.
3. El usuario puede confirmar el embarque escaneando el QR del chófer (opcional pero recomendado).
4. Durante el viaje se registran lecturas periódicas de acelerómetro, giroscopio y GPS.
5. Al bajar, la aplicación registra automáticamente el “desembarque” mediante pérdida de señal BLE + geofencing.
6. Al final del viaje, se genera un paquete firmado con todas las evidencias.

Esta aproximación combina la **usabilidad** del BLE con la **intención explícita** del QR, logrando un alto nivel de confianza sin generar demasiada fricción para el usuario.

### 4.4 Proof of Motion

Adicionalmente, se registrarán datos de sensores del teléfono (acelerómetro y giroscopio) para validar que el vehículo siguió un patrón de movimiento coherente con una ruta real y no se trató de una simulación estática. Estos datos serán anonimizados y asociados al hash institucional del usuario.

### 4.5 Comparación de patrones (Telemetría)
Para validar que dos usuarios compartireron el mismo viaje fisico (incluso si abordaron en distintos puntos), el sistema contempla a futuro la comparación de series de tiempo de la telemetría. De manera similar a como algoritmos de reconocimiento de audio identifican canciones buscando picos de frecuencia, OTAP puede superponer los picos de fuerza G (aceleración, frenado, giros) registrados por el dispositivo del operador y el del pasajero a partir del momento de abordaje. Si los patrones coinciden estructuralmente, se genera una prueba sólida de presencia física en el vehiculo.
