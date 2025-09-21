# EcoTrack - Historias de Usuario

## Introducción
En este documento se recopilan las historias del usuario del proyecto **EcoTrack**, la cual es una plataforma destinada a medir, entender y reducir el impacto ambiental persona y comunitario.

Las historias se elaboraron siguiendo el formato estándar con el rol, la acción y beneficio, con criterios claros, las cuales están organizadas en épicas que representan los módulos claves del sistema.

---

## Épica 1: Gestión de usuario

### Historia 1: Registro de usuario
**Como** usuario de la empresa EcoTrack  
**Deseo** registrarme con mis datos básicos los cuales son: nombre, email, ubicación, tamaño del hogar y contraseña  
**Con el fin de** poder acceder a la plataforma y personalizar mi perfil  

**Criterios de aceptación:**  
- El nombre debe tener mínimo 3 caracteres.  
- El email debe ser único y validarse con formato correcto.  
- La contraseña debe tener mínimo 8 caracteres, incluyendo letras y números.  
- El sistema debe confirmar el registro exitoso o informar errores.  

### Historia 2: Gestión de perfil
**Como** usuaria de EcoTrack  
**Quiero** poder actualizar mi perfil como el nombre, ubicación, tamaño del hogar y contraseña  
**Para** mantener mi información al día  

**Criterios de aceptación:**  
- El email no puede modificarse.  
- La contraseña debe cumplir nuevamente con las reglas de seguridad.  
- El sistema debe guardar cambios y mostrar mensaje de confirmación.  

---

## Épica 2: Seguimiento y análisis

### Historia 3: Seguimiento de actividades diarias
**Como** usuaria de EcoTrack  
**Quiero** registrar mis hábitos diarios como energía, transporte, residuos, consumo y agua  
**Para** calcular y monitorear mi huella en el ambiente  

**Criterios de aceptación:**  
- Los datos deben ingresarse mediante formularios con validación de números positivos.  
- El sistema debe guardar un registro por día.  
- Debe generarse un resumen diario con métricas visuales.  

### Historia 4: Panel de analytics
**Como** usuario  
**Quiero** visualizar estadísticas y reportes de mi impacto ambiental  
**Para** analizar mi progreso y tomar mejores decisiones  

**Criterios de aceptación:**  
- Debe mostrar métricas de energía, residuos, agua y transporte en gráficas.  
- Permitir la comparación entre periodos.  
- Generar reportes que sean descargables en PDF.  

---

## Épica 3: Motivación y retos

### Historia 5: Retos y metas personales
**Como** usuaria  
**Deseo** establecer metas personales y participar en retos mensuales  
**Para** motivarme a mejorar mis hábitos sostenibles  

**Criterios de aceptación:**  
- El usuario puede elegir entre retos sugeridos o crear metas propias.  
- El sistema debe mostrar el progreso en porcentajes.  
- Al culminar el reto, debe indicar si fue cumplida o no.  

### Historia 6: Gamificación y recompensas
**Como** usuaria de EcoTrack  
**Quiero** recibir puntos, insignias y aparecer en rankings  

**Criterios de aceptación:**  
- Cada actividad positiva debe sumar puntos.  
- Las insignias se otorgan al cumplir metas específicas.  
- Los rankings deben actualizarse mensualmente.  

---

## Épica 4: Comunidades y colaboración

### Historia 7: Creación y gestión de comunidades
**Como** líder de grupo  
**Quiero** crear comunidades e invitar miembros  
**Para** trabajar de forma colaborativa en la reducción de la huella ambiental  

**Criterios de aceptación:**  
- Cada comunidad debe tener nombre único y que sea descriptivo.  
- El líder puede invitar usuarios mediante email.  
- Debe mostrarse la lista de miembros activos.  

---

## Épica 5: Recursos educativos

### Historia 8: Biblioteca de recursos
**Como** usuario  
**Deseo** acceder a guías, tips y una calculadora de huella de carbono  
**Para** aprender mejores prácticas y mejorar mis hábitos  

**Criterios de aceptación:**  
- Los tips deben estar categorizados por temas.  
- La calculadora debe estimar la huella según los datos ingresados.  
- Los contenidos deben actualizarse periódicamente.  

---

## Requerimientos no funcionales y consideraciones técnicas
- La plataforma debe adaptarse a móvil y escritorio.  
- Soportar al menos 10.000 usuarios concurrentes.  
- Integración con APIS públicas de servicios climáticos.  
- Notificaciones por email y push.  
- Debe estar disponible 24/7.  
- Generar reportes descargables en PDF.  
- Cumplir con las regulaciones de privacidad de datos.  
- Ser intuitiva, escalable y motivadora.  

---

## Conclusión
El organizar las historias de usuarios en épicas nos permite facilitar la planificación y el desarrollo incremental del sistema de EcoTrack, por lo que se logra abordar las principales funciones, como lo que es la gestión de usuario, el seguimiento y análisis, motivación y retos, comunidades y recursos educativos cumpliendo con los lineamientos planteados. Adicional, las consideraciones técnicas y requerimientos no funcionales garantizan que la solución sea escalable, segura y alineada con los objetivos de sostenibilidad del proyecto.
