# 📝 Daily Meetings

---

## 🎥 Daily Meeting 1  
🔗 [Ver video](https://www.youtube.com/watch?v=oC_0SMP5Nlo)

## 🎥 Daily Meeting 2  
🔗 [Ver video](https://www.youtube.com/watch?v=5uUXr0BUQwE)

## 🎥 Daily Meeting 3  
🔗 [Ver video](https://youtu.be/DTi3naSq_yk)

## 🎥 Daily Meeting 4  
🔗 [Ver video](https://youtu.be/Y0jcYh3_0Bc)

---

# 🔄 Reunión retrospectiva  
🔗 [Ver video](https://youtu.be/arORhN55CsU)

Presentación con los resultados de la retrospectiva:

[Retrospectiva Sprint 2.pptx](https://github.com/user-attachments/files/22449667/Retrospectiva.Sprint.2.pptx)


---
# 🐞 Bad Smells

En nuestro trabajo de desarrollo identificamos que los **bad smells** son señales de posibles problemas en el diseño del código que, aunque no generan errores inmediatos en la ejecución, sí afectan su claridad, mantenibilidad y escalabilidad. Como equipo coincidimos en que reconocerlos a tiempo es fundamental para aplicar técnicas de refactorización que mejoren la calidad del sistema y reduzcan el riesgo de errores futuros.

En conjunto detectamos tres bad smells principales en el código:

* **Mysterious Name**, cuando variables o métodos tienen nombres poco claros que dificultan entender su propósito.
* **Long Function**, cuando un método concentra demasiadas responsabilidades y se vuelve complejo de leer y mantener.
* **Data Clumps**, cuando varias variables aparecen siempre juntas y deberían agruparse en una entidad propia.

Para cada uno de estos casos decidimos aplicar refactorizaciones específicas —**Rename Variable, Extract Method y Extract Class**— que nos permitieron obtener un código más claro, modular y coherente con el dominio.

🔗 [badsmellsRefactoring.pptx](https://github.com/user-attachments/files/22398665/badsmellsRefactoring.pptx)

Las evidencias de los cambios realizados a los bad smells se encuentran en la siguiente rama del repositorio:

🔗 [Branch](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202514-Backend-Grupo10/tree/feature/refactoring-badsmells)

Evidencia de la creación de las tareas/actividades de corrección de las bads smells al tablero de tareas en jira:

🔗 [Bad Smells](https://misw4201-g10.atlassian.net/browse/MG-26)



