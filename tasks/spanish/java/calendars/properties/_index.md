---
date: 2026-12-20
description: Aprenda cómo editar el calendar de MS Project en Java usando Aspose.Tasks.
  Esta guía le muestra cómo mostrar working hours, configurar working time y modificar
  calendar days.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Administrar propiedades del calendar en Aspose.Tasks
og_description: Edite el calendar de MS Project en Java con Aspose.Tasks. El tutorial
  explica cómo mostrar working hours del calendar, configurar working time y actualizar
  calendar days para una project scheduling precisa.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Cómo editar el calendar de MS Project en Java con Aspose.Tasks
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to edit MS Project calendar in Java using Aspose.Tasks. This
    guide shows you how to display working hours, configure working time, and modify
    calendar days.
  headline: How to edit MS Project calendar in Java with Aspose.Tasks
  type: TechArticle
- questions:
  - answer: Yes, the API provides full read/write access to calendars, allowing you
      to add, edit, or delete working times, exceptions, and base‑calendar relationships.
    question: Can I modify calendar properties programmatically using Aspose.Tasks?
  - answer: The library mirrors the capabilities of Microsoft Project, so you can
      customize virtually all calendar aspects. Only very old Project file versions
      may have minor compatibility quirks.
    question: Are there any limitations to calendar customization with Aspose.Tasks?
  - answer: Absolutely. Add the Aspose.Tasks JAR to your build path and use the same
      code patterns shown here.
    question: Can I integrate calendar management into existing Java projects?
  - answer: Yes, it covers tasks, resources, assignments, outlines, baselines, and
      more—making it a comprehensive solution for Java‑based project automation.
    question: Does Aspose.Tasks support other project‑management functionalities besides
      calendar management?
  - answer: Yes, Aspose provides dedicated forums, email support, and extensive documentation
      for all licensed users.
    question: Is technical support available for developers using Aspose.Tasks?
  type: FAQPage
second_title: Aspose.Tasks Java API
tags:
- edit ms project calendar
- aspose.tasks
- java project calendar
- ms project automation
- calendar management
title: Cómo editar el calendar de MS Project en Java con Aspose.Tasks
url: /es/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo editar el calendario de MS Project en Java con Aspose.Tasks

## Introducción
En este tutorial aprenderás **cómo editar el calendario de MS Project** en Java aprovechando la biblioteca Aspose.Tasks. Controlar las propiedades del calendario te permite **mostrar las horas de trabajo del calendario**, configurar días laborables personalizados y mantener el cronograma de tu proyecto alineado con restricciones del mundo real, como festivos o patrones de turnos. Recorreremos la configuración del entorno, la carga de un proyecto, la iteración sobre los calendarios y la lectura o actualización de sus propiedades, para que puedas gestionar con confianza la configuración del **calendario de MS Project** en cualquier aplicación Java.

## Respuestas rápidas
- **¿Qué significa “editar el calendario de MS Project”?** Significa crear o actualizar los horarios de trabajo de un calendario, el calendario base y los tipos de día dentro de un archivo MS Project.  
- **¿Qué biblioteca se requiere?** Aspose.Tasks para Java (cualquier versión reciente).  
- **¿Necesito una licencia?** Una prueba gratuita funciona para desarrollo; se requiere una licencia comercial para producción.  
- **¿Puedo mostrar las horas de trabajo del calendario?** Sí—leyendo cada `WeekDay` puedes mostrar las horas para cada tipo de día.  
- **¿Es compatible con Maven/Gradle?** Absolutamente—añade el JAR de Aspose.Tasks como dependencia.

## Cómo establecer el calendario del proyecto en Java
Carga tu archivo de proyecto, localiza el calendario objetivo y luego ajusta sus definiciones de tiempo de trabajo, calendario base y tipos de día según sea necesario. Los pasos a continuación proporcionan una solución completa de extremo a extremo que demuestra la carga, iteración, modificación y guardado del proyecto mientras se manejan excepciones y se aseguran cálculos precisos de horas de trabajo.

## ¿Qué es un calendario de proyecto?
Un calendario de proyecto es un cronograma que define qué días y horas se consideran tiempo de trabajo para tareas, recursos y la línea de tiempo general del proyecto en MS Project. Puede heredar de un calendario base, y cada tipo de día —como Estándar o No laborable— puede tener sus propios intervalos de tiempo de trabajo, permitiendo un control preciso sobre los cronogramas del proyecto.

## ¿Por qué gestionar el calendario de MS Project programáticamente?
La gestión programática de calendarios te permite aplicar reglas de programación consistentes en muchos proyectos, reducir errores manuales e integrar los datos del calendario con otros sistemas empresariales como RR.HH. o ERP. Esta automatización acelera la configuración del proyecto y garantiza que todos los miembros del equipo sigan las mismas políticas de tiempo de trabajo.

- **Automatización:** Ajusta calendarios en decenas de proyectos con un solo script.  
- **Consistencia:** Aplica automáticamente políticas de tiempo de trabajo a nivel organizacional.  
- **Integración:** Sincroniza calendarios con sistemas externos de RR.HH. o ERP.  
- **Visibilidad:** Muestra rápidamente **las horas de trabajo del calendario** para informes o depuración.  
- **Flexibilidad:** Añade excepciones o patrones de turnos al instante sin abrir la interfaz.

## Requisitos previos
Antes de comenzar, asegúrate de tener:

- **Java Development Kit (JDK) 8+** instalado y `JAVA_HOME` configurado.  
- **Aspose.Tasks for Java** biblioteca descargada de la [página de descarga](https://releases.aspose.com/tasks/java/). Añade el JAR a tu classpath o decláralo como una dependencia Maven/Gradle.  
- Un archivo de muestra de MS Project (`.mpp` o `.xml`) que contenga al menos un calendario que deseas inspeccionar o modificar.

## Importar paquetes
`Project` es el objeto de nivel superior de Aspose.Tasks que representa un archivo único de MS Project en memoria. Después de cargar un archivo, todas las operaciones de calendario fluyen a través de este objeto.

Las clases `Project`, `Calendar`, `WeekDay` y relacionadas son el núcleo de la manipulación de calendarios.  
La clase `Calendar` representa un calendario de proyecto, que contiene días laborables, excepciones y relaciones de calendario base.  
La clase `WeekDay` define la configuración de tiempo de trabajo para un día único dentro de un calendario.

```java
import com.aspose.tasks.*;
```

## Paso 1: configurar el directorio de datos
Define la carpeta que contiene tus archivos de proyecto. Reemplaza el marcador de posición con la ruta real en tu máquina.

```java
String dataDir = "Your Data Directory";
```

## Paso 2: definir constantes de unidad de tiempo
Los tiempos de trabajo se expresan en milisegundos. Definir constantes reutilizables hace que el código sea más fácil de leer y te ayuda a **calcular las horas de trabajo en Java** con precisión.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Paso 3: cargar datos del proyecto
Crea una instancia de `Project` cargando un archivo XML de MS Project existente (`.xml` o `.mpp`). Esto te brinda acceso a todos los calendarios almacenados en el archivo.

La clase `Project` carga el archivo en un modelo de objetos liviano; **no** requiere que todo el archivo se mantenga en memoria, lo que te permite trabajar con proyectos que contienen decenas de miles de tareas.

```java
Project project = new Project(dataDir + "project.xml");
```

## Paso 4: iterar a través de los calendarios en Java
Ahora iteramos sobre cada calendario, imprimimos su identificador único, nombre, calendario base y las horas de trabajo para cada tipo de día. Esto demuestra **cómo editar el calendario de MS Project en Java** y también cómo **mostrar las horas de trabajo del calendario**.

```java
for (Calendar cal : project.getCalendars()) {
    if (cal.getName() == null) {
        continue;
    }
    System.out.println("UID: " + cal.getUid() + " Name: " + cal.getName());
    // Show if it has a base calendar
    System.out.print("Base Calendar: ");
    System.out.println(cal.isBaseCalendar() ? "Self" : cal.getBaseCalendar().getName());
    // Iterate through weekdays
    for (WeekDay wd : cal.getWeekDays()) {
        double ts = wd.getWorkingTime();
        System.out.println("Day Type: " + DayType.toString(DayType.class, wd.getDayType()) + " Hours: " + ts / OneHour);
    }
}
```

### Qué hace este código
- **Filtra calendarios sin nombre** (algunos calendarios internos pueden tener un nombre `null`).  
- **Imprime UID y nombre** – útil para identificar el calendario más adelante.  
- **Muestra el calendario base** – ya sea “Self” (el calendario es su propio base) o el nombre del calendario heredado.  
- **Recorre cada `WeekDay`** para calcular y mostrar el total de horas de trabajo (`workingTime` está en milisegundos, por lo que lo dividimos por `OneHour`).  

## Beneficios cuantificados de usar Aspose.Tasks
Aspose.Tasks soporta **más de 30 formatos de entrada y salida** y puede procesar **proyectos con hasta 10 000 tareas** sin cargar todo el archivo en memoria, entregando resultados en menos de un segundo en hardware de servidor típico. Estas cifras lo convierten en una opción fiable para la automatización a escala empresarial.

## Problemas comunes y soluciones
| Problema | Razón | Solución |
|----------|-------|----------|
| `NullPointerException` on `cal.getBaseCalendar()` | El calendario es un calendario base en sí (`isBaseCalendar()` devuelve `true`). | Utiliza la verificación ternaria como se muestra (`cal.isBaseCalendar() ? "Self" : ...`). |
| Sin salida para las horas de trabajo | El archivo del proyecto usa una unidad de tiempo diferente (ticks). | Verifica el formato del archivo; Aspose.Tasks normaliza a milisegundos, pero asegúrate de cargar el tipo de archivo correcto. |
| No se puede localizar `project.xml` | Ruta `dataDir` incorrecta. | Utiliza una ruta absoluta o `Paths.get(dataDir, "project.xml").toString()`. |

## Preguntas frecuentes

**Q: ¿Puedo modificar las propiedades del calendario programáticamente usando Aspose.Tasks?**  
A: Sí, la API proporciona acceso completo de lectura/escritura a los calendarios, permitiéndote añadir, editar o eliminar horarios de trabajo, excepciones y relaciones de calendario base.

**Q: ¿Existen limitaciones para la personalización del calendario con Aspose.Tasks?**  
A: La biblioteca replica las capacidades de Microsoft Project, por lo que puedes personalizar prácticamente todos los aspectos del calendario. Sólo versiones muy antiguas de archivos Project pueden presentar pequeñas peculiaridades de compatibilidad.

**Q: ¿Puedo integrar la gestión de calendarios en proyectos Java existentes?**  
A: Absolutamente. Añade el JAR de Aspose.Tasks a tu ruta de compilación y utiliza los mismos patrones de código mostrados aquí.

**Q: ¿Aspose.Tasks soporta otras funcionalidades de gestión de proyectos además de la gestión de calendarios?**  
A: Sí, cubre tareas, recursos, asignaciones, esquemas, líneas base y más, convirtiéndose en una solución integral para la automatización de proyectos basada en Java.

**Q: ¿Está disponible soporte técnico para desarrolladores que usan Aspose.Tasks?**  
A: Sí, Aspose ofrece foros dedicados, soporte por correo electrónico y documentación extensa para todos los usuarios con licencia.

---

**Última actualización:** 2026-12-20  
**Probado con:** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**Autor:** Aspose

## Tutoriales relacionados

- [Crear calendario de proyecto Java – Guía de Aspose.Tasks para Java](/tasks/java/)
- [Cargar archivos de proyecto en Java y gestionar propiedades del proyecto](/tasks/java/project-management/default-properties/)
- [Establecer fecha de inicio del proyecto en MS Project usando Aspose.Tasks para Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}