# Procedimiento de acceso remoto por VPN

## 1. Objetivo
Conceder acceso remoto seguro por VPN a la red corporativa a una persona autorizada.

## 2. Responsables
Técnico de sistemas; supervisa el responsable del departamento y, en accesos a sistemas críticos, el responsable de seguridad.

## 3. Frecuencia o momento
Cada solicitud de acceso, con al menos dos días de antelación. Revisión periódica de los accesos activos cada seis meses.

## 4. Pasos

### 4.1 Alta
1. Recibir la solicitud de acceso VPN firmada por la unidad, indicando motivo, recursos necesarios y duración (permanente o temporal).
2. Comprobar que la persona tiene cuenta activa en el directorio y que su responsable ha autorizado el acceso.
3. Añadir la cuenta al grupo de acceso VPN con el perfil mínimo necesario para su puesto (segmentos de red y servicios permitidos).
4. Activar el segundo factor de autenticación (MFA) para la cuenta.
5. Entregar el cliente VPN y la guía de configuración por un canal seguro, y comunicar por separado el método de registro del segundo factor.
6. Verificar con la persona usuaria que la conexión funciona y que solo accede a los recursos autorizados.
7. Informar a la persona usuaria de las normas de uso: equipo autorizado y actualizado, no compartir credenciales, desconectar al terminar.

### 4.2 Baja o cambio de puesto
1. Recibir la comunicación de baja o cambio de puesto (del responsable del departamento o de Recursos Humanos) y, si la baja es por salida de la organización, tramitarla con carácter urgente.
2. Retirar la cuenta del grupo VPN. Si cambia de puesto y sigue necesitando acceso, sustituir el perfil por el que corresponda al nuevo puesto, previa nueva solicitud firmada.
3. Revocar el segundo factor: eliminar los dispositivos y métodos de autenticación registrados.
4. Cerrar las sesiones VPN activas de la cuenta y revocar los certificados o claves asociados, si los hubiera.
5. Solicitar la devolución o desinstalación del cliente VPN y de cualquier dispositivo o token entregado.
6. Comprobar que la cuenta ya no puede conectarse.
7. Anotar la baja en el registro de accesos VPN.

## 5. Registro
Anotar el acceso en el registro de accesos VPN con fecha, técnico, persona usuaria, perfil concedido, fecha de caducidad (si procede) y autorizante. Registrar también las revisiones y las bajas o revocaciones.

## 6. Comprobaciones
- La solicitud está firmada y autorizada por el responsable del departamento.
- La cuenta pertenece únicamente al grupo VPN que corresponde a su perfil, sin permisos adicionales.
- El segundo factor de autenticación está activo y probado.
- La conexión funciona y se accede solo a los recursos autorizados; el acceso a los demás queda bloqueado.
- El equipo desde el que se conecta es el autorizado y cumple los requisitos (sistema actualizado, antivirus activo).
- Las credenciales y el método de registro del segundo factor se han entregado por canales distintos.
- El acceso queda anotado en el registro con todos sus datos y, si es temporal, con fecha de caducidad.
- En las revisiones semestrales, se revocan los accesos caducados, sin uso o de personas que ya no los necesitan.