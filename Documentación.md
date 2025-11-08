## GitFlow 

### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|[MISW4201-202514-Frontend-Grupo10| https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202514-Frontend-Grupo10  |Contener todo el código asociado al frontend del proyecto  |
|MISW4201-202514-Backend-Grupo10|https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202514-Backend-Grupo10 |Contener todo el código asociado al backend del proyecto   |

  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Desarrollo/Develop   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Flujo
---

<img width="614" height="320" alt="image" src="https://github.com/user-attachments/assets/0df91192-fda5-4972-aed0-4ef53fa60e09" />
  
### Acuerdos
---
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creaciónn y clonación de repositorios, actualizaciones e integraciones (mezclas).

|Acciónn   |Quién   |Cuándo   |Dónde   |
|---|---|---|---|
|Clonación del repositorio   |Todos los desarrolladores   |Al iniciar desarrollo o nuevas configuraciones de entorno   |Máquinas locales |
|Creación de ramas `feature`   |Desarrolladores responsables de cada HU   |Al iniciar la implementación de una nueva funcionalidad   |A partir de `develop` |
|Actualización de rama local (`pull`)   |Todos los desarrolladores   |Antes de iniciar trabajo y antes de hacer un `push`   |Rama en la que se está trabajando |
|Integración de cambios (`merge` / `pull request`)   |Desarrolladores y revisores   |Al finalizar el desarrollo de una HU   |De `feature` → `develop` |
|Pruebas unitarias y de integración   | Desarrolladores   | Cuando se actualiza `develop` se deben incluir pruebas unitarias de los nuevos cambios   |Rama `develop` |
|Corrección de errores menores en `release`   |Desarrolladores    |Durante pruebas de preparación de entrega   |Rama `release` |
|Merge a `main` (entrega)   |Product Owner   |Cuando el release pasa todas las pruebas   |De `release` → `main` |
