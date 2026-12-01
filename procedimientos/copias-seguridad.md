# Procedimiento de copias de seguridad
## 1. Objetivo
Procedimiento para realizar y gestionar las copias de seguridad del sistema.

## 2. Responsables
El servicio responsable de la ejecución es el servicio de Explotación y Sistemas

## 3. Frecuencia o momento.
- Este procedimiento deberá realizarse de forma automática cada día a las 3:00 horas para las copias de seguridad del sistema de ficheros. 
- Las copias de las BBDD de plan director se realizará cada día.
- La copia de seguridad de la BBDD de portafirmas se realizará cada semana. 

## 4. Pasos
1. Copia de seguridad de los archivos de las unidades de red que han sido modificados en las últimas 24 horas.
2. Copia cada día de la BBDD de Plan Director. 
3. Copia de seguridad de la BBDD de portafirmas. 


## 5. Registro
El sistema creará un log de cada una de las operaciones ejecutadas de copia de seguridad.

## 6. Comprobaciones
1. Comprobar logs de la copia de seguridad.
2. Para verificar que se ha realizado el proceso correctamente habrá que acceder a cada uno de los sistemas y comprobar que el sistema responde.

## 7. Prueba.
Cada mes se hará una prueba periódica de restauración.