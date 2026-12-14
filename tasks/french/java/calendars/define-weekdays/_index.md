---
date: 2026-12-14
description: Apprenez à configurer le calendrier dans MS Project, définir les heures
  de travail quotidiennes et ajouter des jours de travail le week‑end à l’aide d’Aspose.Tasks
  for Java. Enregistrez le projet au format XML en quelques lignes de code.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: Comment configurer le calendrier MS Project et définir les jours de la
  semaine
og_description: Apprenez à configurer le calendrier dans MS Project, définir les jours
  de la semaine et ajouter des jours de travail le week‑end à l’aide d’Aspose.Tasks
  for Java. Suivez le guide étape par étape et enregistrez au format XML.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: Comment configurer le calendrier dans MS Project – Guide Java
schemas:
- author: Aspose
  dateModified: '2026-12-14'
  description: Learn how to set calendar in MS Project, set daily working hours, and
    add weekend working days using Aspose.Tasks for Java. Save the project as XML
    in just a few lines of code.
  headline: How to set calendar ms project and define weekdays
  type: TechArticle
- description: Learn how to set calendar in MS Project, set daily working hours, and
    add weekend working days using Aspose.Tasks for Java. Save the project as XML
    in just a few lines of code.
  name: How to set calendar ms project and define weekdays
  steps:
  - name: create a project instance
    text: Instantiate a `Project` object, which represents the MS Project file you
      will manipulate.
  - name: define a new calendar
    text: '`Calendar` represents a set of working times, exceptions, and holidays
      for a project.'
  - name: add standard working days (Monday‑Thursday)
    text: '`WeekDay` defines the working time for a specific day of the week.'
  - name: add weekend working days
    text: If your project runs on weekends, add Saturday and Sunday as regular working
      days. This demonstrates **add weekend working days**.
  - name: set a custom short working day (Friday)
    text: Configure Friday with a morning shift (9 am‑12 pm) and an afternoon shift
      (1 pm‑4 pm) to illustrate **set daily working hours** and a custom short workday.
  - name: save the project as XML
    text: '`SaveFileFormat` enumerates the supported file formats when saving a project,
      such as XML or MPP.'
  type: HowTo
- questions:
  - answer: Yes. Set the `DayWorking` property to `false` for any `WeekDay` you want
      to treat as a non‑working day.
    question: Can I define custom non‑working days using Aspose.Tasks for Java?
  - answer: Create `CalendarException` objects, specify the exception dates, and add
      them to `cal.getExceptions()`.
    question: How can I add holidays or company‑wide exceptions?
  - answer: Absolutely. Aspose.Tasks supports MPP, MPT, and XML formats across multiple
      Project versions.
    question: Is the library compatible with older MS Project versions?
  - answer: Load the project with `new Project("existing.mpp")`, retrieve the desired
      calendar, make changes, and save.
    question: Can I modify an existing calendar in an imported project?
  - answer: Yes, you can create and edit recurring tasks using the `RecurringTask`
      class.
    question: Does Aspose.Tasks handle recurring tasks as well?
  type: FAQPage
second_title: Aspose.Tasks Java API
tags:
- set calendar ms project
- aspose.tasks
- java project management
title: Comment configurer le calendrier MS Project et définir les jours de la semaine
url: /fr/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment définir le calendrier MS Project et les jours de semaine

Dans ce tutoriel, vous apprendrez **comment définir le calendrier** dans un fichier MS Project de façon programmatique, définir les jours de semaine et configurer des jours ouvrables personnalisés à l'aide de la bibliothèque Aspose.Tasks pour Java. Que vous construisiez un moteur de planification, intégriez avec des systèmes ERP, ou ayez besoin de générer un plan de projet sans ouvrir Microsoft Project, les étapes ci‑dessous montrent comment créer un calendrier, définir les heures de travail quotidiennes et ajouter des jours ouvrables le week‑end en quelques lignes de code seulement.

## Réponses rapides
- **Quelle bibliothèque est requise ?** Aspose.Tasks pour Java.  
- **Puis‑je ajouter des jours ouvrables le week‑end ?** Oui – il suffit de marquer le samedi et le dimanche comme jours ouvrables.  
- **Comment enregistrer le projet ?** Appelez `prj.save(..., SaveFileFormat.Xml)`.  
- **Une licence est‑elle nécessaire ?** Un essai gratuit suffit pour l’évaluation ; une licence est requise pour une utilisation en production.  
- **Quelle version de Java est prise en charge ?** Java 8 ou supérieur.

## Qu'est‑ce que le réglage du calendrier MS Project ?
Définir le calendrier dans MS Project détermine quels jours sont considérés comme ouvrables, combien d'heures chaque jour contient, et les exceptions spéciales telles que les jours fériés. Ces informations pilotent la planification des tâches, l’allocation des ressources et les échéanciers globaux du projet, en veillant à ce que les calculs respectent les véritables modèles de travail de l’organisation.

## Pourquoi utiliser Aspose.Tasks pour la manipulation de calendrier ?
Aspose.Tasks vous donne un contrôle programmatique sur les calendriers sans lancer l’interface Microsoft Project. Il fonctionne sur tout système d’exploitation supportant Java, prend en charge **plus de 50 formats d’entrée et de sortie**, et peut traiter **des projets de plusieurs centaines de pages sans charger le fichier complet en mémoire**, ce qui le rend idéal pour l’automatisation côté serveur.

## Prérequis
- **Kit de développement Java (JDK) 8+** – téléchargez depuis le [Oracle website](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks pour Java** – obtenez le dernier JAR depuis la [Aspose.Tasks download page](https://releases.aspose.com/tasks/java/).  
- Un IDE ou un outil de construction (Maven/Gradle) pour ajouter le JAR Aspose.Tasks à votre classpath.

## Importer les packages
`Project`, `Calendar`, `WeekDay` et les classes associées se trouvent dans l’espace de noms `com.aspose.tasks`. Importez‑les avant de commencer à coder. La classe `Project` représente un fichier MS Project, tandis que `Calendar` définit les règles de temps de travail, et `WeekDay` spécifie les périodes de travail quotidiennes.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## Guide étape par étape

### Étape 1 : créer une instance de projet
La classe `Project` est l’objet de niveau supérieur qui contient toutes les données du projet, y compris les calendriers et les tâches.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### Étape 2 : définir un nouveau calendrier
L’objet `Calendar` stocke les heures de travail, les exceptions et les jours fériés du projet.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### Étape 3 : ajouter les jours ouvrables standards (lundi‑jeudi)
Un `WeekDay` définit les heures de travail pour un jour spécifique de la semaine.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### Étape 4 : ajouter des jours ouvrables le week‑end
Si votre projet fonctionne le week‑end, ajoutez le samedi et le dimanche comme jours ouvrables réguliers. Cela illustre **l'ajout de jours ouvrables le week‑end**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### Étape 5 : définir une journée de travail courte personnalisée (vendredi)
Configurez le vendredi avec une plage matinale (9 h‑12 h) et une plage de l’après‑midi (13 h‑16 h) pour illustrer **la définition des heures de travail quotidiennes** et une journée de travail courte personnalisée.

```java
WeekDay myWeekDay = new WeekDay(DayType.Friday);
WorkingTime wt1 = new WorkingTime(
    new GregorianCalendar(1, java.util.Calendar.JANUARY, 1, 9, 0, 0).getTime(),
    new GregorianCalendar(1, java.util.Calendar.JANUARY, 1, 12, 0, 0).getTime()
);
WorkingTime wt2 = new WorkingTime(
    new GregorianCalendar(1, java.util.Calendar.JANUARY, 1, 13, 0, 0).getTime(),
    new GregorianCalendar(1, java.util.Calendar.JANUARY, 1, 16, 0, 0).getTime()
);
myWeekDay.getWorkingTimes().add(wt1);
myWeekDay.getWorkingTimes().add(wt2);
myWeekDay.setDayWorking(true);
cal.getWeekDays().add(myWeekDay);
```

### Étape 6 : enregistrer le projet au format XML
L’énumération `SaveFileFormat` indique le format de fichier utilisé lors de l’enregistrement d’un projet.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## Problèmes courants et solutions
| Problème | Solution |
|----------|----------|
| **Les heures de travail ne sont pas appliquées** | Assurez‑vous que `setDayWorking(true)` est appelé sur chaque `WeekDay` personnalisé. |
| **Fichier introuvable lors de l'enregistrement** | Vérifiez que `dataDir` pointe vers un dossier existant et que l'application dispose des permissions d'écriture. |
| **Le calendrier n'est pas reflété dans les tâches** | Attribuez le calendrier nouvellement créé aux ressources ou aux tâches en utilisant `task.setCalendar(cal)`. |

## Questions fréquemment posées

**Q : Puis‑je définir des jours non ouvrables personnalisés avec Aspose.Tasks pour Java ?**  
R : Oui. Définissez la propriété `DayWorking` à `false` pour tout `WeekDay` que vous souhaitez traiter comme jour non ouvrable.

**Q : Comment ajouter des jours fériés ou des exceptions à l'échelle de l'entreprise ?**  
R : Créez des objets `CalendarException`, spécifiez les dates d'exception et ajoutez‑les à `cal.getExceptions()`.

**Q : La bibliothèque est‑elle compatible avec les anciennes versions de MS Project ?**  
R : Absolument. Aspose.Tasks prend en charge les formats MPP, MPT et XML sur plusieurs versions de Project.

**Q : Puis‑je modifier un calendrier existant dans un projet importé ?**  
R : Chargez le projet avec `new Project("existing.mpp")`, récupérez le calendrier souhaité, apportez les modifications et enregistrez.

**Q : Aspose.Tasks gère‑t‑il également les tâches récurrentes ?**  
R : Oui, vous pouvez créer et modifier des tâches récurrentes en utilisant la classe `RecurringTask`.

## Conclusion
Vous savez maintenant **comment définir le calendrier** dans MS Project, définir les jours de semaine, ajouter des jours ouvrables le week‑end et configurer un horaire court le vendredi — le tout avec Aspose.Tasks pour Java. Enregistrez le résultat au format XML et intégrez la logique du calendrier dans n’importe quelle solution de gestion de projet basée sur Java.

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Tasks for Java 24.11  
**Author:** Aspose

## Tutoriels associés

- [Ajouter un calendrier au projet avec Aspose.Tasks pour Java](/tasks/java/calendars/create/)
- [Déterminer les jours ouvrables et les heures de travail avec Aspose.Tasks](/tasks/java/calendars/working-hours/)
- [Ajouter des jours fériés au calendrier et enregistrer en MPP avec Aspose.Tasks](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}