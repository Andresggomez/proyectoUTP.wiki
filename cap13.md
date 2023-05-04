## 13.2.7 Packet Tracer: utilice Ping y Traceroute para probar la conectividad de red Respuestas

Parte 1: Prueba y restauración de la conectividad IPv4

Asiendo uso de los comandos ```ipconfig /all``` se pude determinar la informacion de ip, puerta de enlace y mascara de los PC

DISPOSITIVO| INTERFAZ | Dirección IP | Máscara de subred | Puerta de enlace
-- | -- | -- | -- | --
PC1 | NIC | 10.10.1.98 | 255.255.255.224 | 10.10.1.97
PC2 | NIC | 2001:db8:1:1::2/64 | - | fe80::1
PC3 | NIC | 10.10.1.18 | 255.255.255.240 | 10.10.1.17
PC4 | NIC | 2001:db8:1:4::2/64 | - | fe80::1

### Paso 2: Localice el origen de la falla de conectividad
a. En la PC1, introduzca el comando necesario para rastrear la ruta a la PC3.

¿Cuál es la última dirección IPv4 a la que se llegó correctamente?
usando ```tracert 10.10.1.18``` se determina que la ultima ip fue ```10.10.1.97```

b. El rastreo finaliza después de 30 intentos. Presione Ctrl+C para detener el rastreo antes de los 30 intentos.

c. En la PC3, introduzca el comando necesario para rastrear la ruta a la PC1.

¿Cuál es la última dirección IPv4 a la que se llegó correctamente?
usando ```tracert 10.10.1.98``` se determina que la ultima ip fue ```10.10.1.17```

d. Presione Ctrl+C para detener el rastreo.

e. Haga clic en R1. Presione Enter e inicie sesión en el router.

f. Introduzca el comando ```show ip interface brief``` para obtener una lista de las interfaces y su estado. Hay dos direcciones IPv4 en el router. Una se debe haber registrado en el paso 2a.

¿Cuál es la otra?
la otra ip es : ```Serial0/0/1  10.10.1.6```

g. Introduzca el comando ```show ip route``` para obtener una lista de las redes a las que está conectado el router. Observe que hay dos redes conectadas a la interfaz serial 0/0/1.

¿Cuáles son?
conectadas a la interfaz serial 0/0/1 son : ``` 10.10.1.6/32, 10.10.1.4/30```

h. Repita los pasos 2e a 2g con el R3 y registre tus respuestas.
* La otra ip es : ```10.10.1.10```
* Conectadas a la interfaz serial 0/0/1 son: ```10.10.1.8/30, 10.10.1.10/32```

i. Haga clic en R2. Presione ENTER e inicie sesión en el router.

j. Ingrese el comando ```show ip interface brief``` y registre sus direcciones.
* Serial 0/0/0  ```10.10.1.2``` 
* Serial 0/0/1 ```10.10.1.9```

### Paso 3: Proponga una solución para resolver el problema
Compare sus respuestas del paso 2 con la documentación que tiene disponible para la red.

¿Cuál es el error?
La interfaz serial 0/0/0 del R2 está configurada con una dirección IP incorrecta.

¿Qué solución propondría para corregir el problema?
Configure la dirección IP correcta en la interfaz serial 0/0/0 del R2 ```10.10.1.5```

### Paso 4: Implemente el plan
Implemente la solución que propuso en el paso 3b.
Se configura la interdace serial 0/0/0 con la ip address ```10.10.1.5``` en R2

### Paso 5: Verifique que la conectividad esté restaurada
a. En la PC1, pruebe la conectividad a la PC3.

b. En la PC3, pruebe la conectividad a la PC1.

¿Se solucionó el problema?
Sí

## Parte 2: Pruebe y restaure la conectividad IPv6
### Paso 1: Utilice los comandos ```ipv6config``` y ```ping``` para verificar la conectividad
a. Haga clic en PC2 y abra el símbolo del sistema.

b. Introduzca el comando ```ipv6config /all``` para obtener la información de IPv6. Complete la tabla de direccionamiento con la dirección IPv6, el prefijo de subred y el gateway predeterminado.

c. Haga clic en PC4 y abra el símbolo del sistema.

d. Introduzca el comando ```ipv6config /all``` para obtener la información de IPv6. Complete la tabla de direccionamiento con la dirección IPv6, el prefijo de subred y el gateway predeterminado.

e. Pruebe la conectividad entre la PC2 y la PC4. El ping debe fallar.

### Paso 2: Localice el origen de la falla de conectividad
a. En la PC2, introduzca el comando necesario para rastrear la ruta a la PC4.

¿Cuál es la última dirección IPv6 a la que se llegó correctamente?
```2001:db 8:1:3: :2```

b. El rastreo finaliza después de 30 intentos. Presione Ctrl+C para detener el rastreo antes de los 30 intentos.

c. En la PC4, introduzca el comando necesario para rastrear la ruta a la PC2.

¿Cuál es la última dirección IPv6 a la que se llegó correctamente?
No se alcanzó la dirección IPv6.

d. Presione Ctrl+C para detener el rastreo.

e. Haga clic en R3. Presione Enter e inicie sesión en el router.

f. Introduzca el comando show ```ipv6 interface brief``` para obtener una lista de las interfaces y su estado. Hay dos direcciones IPv6 en el router. Una debe coincidir con la dirección de gateway registrada en el paso 1d.

¿Hay alguna discrepancia?
Sí

g. Ejecute más pruebas si eso permite visualizar el problema. Está disponible el modo de simulación.

### Paso 3: Proponga una solución para resolver el problema
Compare sus respuestas del paso 2 con la documentación que tiene disponible para la red.

¿Cuál es el error?
La PC4 está utilizando una configuración del gateway predeterminado errónea.

¿Qué solución propondría para corregir el problema?
Configure la PC4 con la dirección del gateway predeterminado correcta: ```FE80::3```

### Paso 4: Implemente el plan
Implemente la solución que propuso en el paso 3b.

### Paso 5: Verifique que la conectividad esté restaurada
a. En la PC2, pruebe la conectividad a la PC4.

b. En la PC4, pruebe la conectividad a la PC2.

¿Se solucionó el problema?
Sí
