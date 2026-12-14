---
date: 2026-12-14
description: Apprenez comment ajouter un calendrier à MS Project de manière programmatique
  avec Aspose.Tasks for Java, personnaliser les plannings et exporter le projet au
  format XML.
images:
- /java/calendars/create/og-image.png
keywords:
- how to add calendar
- create ms project calendar
- save project as xml
- ms project calendar tutorial
- export ms project xml
lastmod: 2026-12-14
linktitle: Ajouter un calendrier à Project avec Aspose.Tasks
og_description: Apprenez comment ajouter un calendrier à MS Project de manière programmatique
  avec Aspose.Tasks for Java, personnaliser les plannings et exporter le projet au
  format XML.
og_image_alt: Guide to creating MS Project calendar with Aspose.Tasks Java API
og_title: Comment ajouter un calendrier à MS Project avec Aspose.Tasks for Java
schemas:
- author: Aspose
  dateModified: '2026-12-14'
  description: Learn how to add calendar to MS Project programmatically with Aspose.Tasks
    for Java, customize schedules, and export the project as XML.
  headline: How to add calendar to MS Project with Aspose.Tasks for Java
  type: TechArticle
- description: Learn how to add calendar to MS Project programmatically with Aspose.Tasks
    for Java, customize schedules, and export the project as XML.
  name: How to add calendar to MS Project with Aspose.Tasks for Java
  steps:
  - name: import the required Aspose.Tasks package
    text: First, bring the Aspose.Tasks classes into scope so you can work with projects
      and calendars.
  - name: set the data directory path
    text: Define where the generated project file will be written. Replace the placeholder
      with an absolute or relative path on your machine.
  - name: create a new Project instance
    text: '`Project` is the core object that represents a Microsoft Project file in
      memory.'
  - name: define the calendars you want to add
    text: '`Calendar` defines a schedule with working days, exceptions, and working
      times for a project. > **Pro tip:** After adding a calendar, you can customize
      its working days with `cal1.getWeekDays().add(...)` and set daily work hours
      using `cal1.getBaseCalendar().setWorkingTime(...)`.'
  - name: save the project (save project as XML)
    text: '`SaveFileFormat.Xml` tells Aspose.Tasks to write the project in XML format.'
  - name: display a completion message
    text: Let the user know the operation finished successfully. By following these
      six concise steps, you have successfully **added a calendar to a project** and
      saved the result as an XML file.
  type: HowTo
- questions:
  - answer: Yes – after adding a calendar you can define exceptions, working hours,
      and non‑working days using the `WeekDay` class (represents a single day of the
      week with its working time) and the `Exception` class (represents a date‑specific
      calendar exception).
    question: Can Aspose.Tasks handle complex calendars with multiple exceptions?
  - answer: Absolutely. Retrieve a task via `prj.getRootTask().getChildren().add("Task
      Name")` and set `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` is a task property
      key that assigns a calendar to a task.
    question: Is it possible to assign the new calendar to specific tasks?
  - answer: Yes. Replace `SaveFileFormat.Xml` with `SaveFileFormat.Mpp` or `SaveFileFormat.P6`
      as needed; Aspose.Tasks supports **12** output formats.
    question: Does the library support saving in other formats like MPP?
  - answer: A temporary evaluation license is sufficient for testing; a full license
      is required for production deployments.
    question: Do I need a license for development builds?
  - answer: 'The Aspose.Tasks community forum is an excellent resource: [Aspose.Tasks
      forum](https://forum.aspose.com/c/tasks/15).'
    question: Where can I get help if I run into issues?
  type: FAQPage
second_title: Aspose.Tasks Java API
tags:
- add calendar
- Aspose.Tasks
- Java project management
title: Comment ajouter un calendrier à MS Project avec Aspose.Tasks for Java
url: /fr/java/calendars/create/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment ajouter un calendrier à MS Project avec Aspose.Tasks pour Java

## Introduction
Dans les flux de travail modernes de gestion de projet, **comment ajouter un calendrier** par programme est une exigence fréquente qui peut éliminer des heures de modification manuelle. Aspose.Tasks for Java propose une API propre et sûre qui vous permet de manipuler les fichiers Microsoft Project sans jamais lancer le client de bureau. Dans ce tutoriel, vous apprendrez comment ajouter un calendrier, personnaliser ses jours ouvrés et enregistrer le projet au format XML — le tout avec quelques instructions Java simples.

## Réponses rapides
- **Que signifie « add calendar » dans MS Project ?**  
  Cela signifie insérer une nouvelle définition de temps de travail (calendrier) dans un fichier Microsoft Project via du code.  
- **Quelle bibliothèque fournit cette capacité ?**  
  Aspose.Tasks for Java fournit la classe `Calendar` et le conteneur `Project` pour gérer les calendriers.  
- **Ai-je besoin d’une licence pour le développement ?**  
  Une licence d’évaluation temporaire suffit pour les tests ; une licence complète est requise pour la production.  
- **Puis-je exporter le résultat au format XML ?**  
  Oui — utilisez `SaveFileFormat.Xml` pour générer une représentation XML du projet.  
- **Quelles sont les prérequis de base ?**  
  Java JDK 8+ et le JAR Aspose.Tasks for Java dans votre classpath.

## Qu’est‑ce qu’un calendrier MS Project ?
Créer un calendrier MS Project signifie ajouter programmétiquement une nouvelle définition de calendrier à un fichier Project, en spécifiant les jours ouvrés, les exceptions et les heures de travail quotidiennes, puis en affectant ce calendrier aux tâches, aux ressources ou à l’ensemble du projet afin que les calculs d’échéancier respectent le temps de travail défini.

## Pourquoi utiliser Aspose.Tasks for Java pour ajouter un calendrier à un projet ?
Aspose.Tasks for Java vous permet d’ajouter un calendrier sans installer Microsoft Project, prend en charge toutes les versions de Project de 2007 à 2021 (plus de 5 versions), et peut exporter vers **12** formats différents — y compris XML, MPP et P6 — rendant l’automatisation massive de calendriers réalisable sur n’importe quel serveur. Il fournit également un ensemble complet d’API pour gérer les ressources, les tâches et les champs personnalisés, permettant aux développeurs de créer des solutions de gestion de projet de bout en bout sans intervention manuelle.

## Prérequis
- **Java Development Kit (JDK) 8 ou plus récent** installé et configuré.  
- **Aspose.Tasks for Java** library – téléchargez depuis le [official website](https://releases.aspose.com/tasks/java/) et ajoutez le JAR à votre classpath.  
- Un IDE ou un outil de construction (Maven/Gradle) de votre choix.

## Guide étape par étape

### Étape 1 : importer le package Aspose.Tasks requis
`import com.aspose.tasks.*;` importe les classes Aspose.Tasks dans le scope afin que vous puissiez travailler avec des projets et des calendriers.

```java
import com.aspose.tasks.*;
```

### Étape 2 : définir le chemin du répertoire de données
Définissez où le fichier de projet généré sera écrit. Remplacez le texte de substitution par un chemin absolu ou relatif sur votre machine.

```java
String dataDir = "Your Data Directory";
```

### Étape 3 : créer une nouvelle instance de Project
La classe `Project` est l’objet principal qui représente un fichier Microsoft Project en mémoire.

```java
Project prj = new Project();
```

### Étape 4 : définir les calendriers que vous souhaitez ajouter
La classe `Calendar` définit un planning avec des jours ouvrés, des exceptions et des heures de travail pour un projet.

```java
Calendar cal1 = prj.getCalendars().add("no info");
Calendar cal2 = prj.getCalendars().add("no name");
Calendar cal3 = prj.getCalendars().add("cal3");
```

> **Conseil pro :** Après avoir ajouté un calendrier, vous pouvez personnaliser ses jours ouvrés avec `cal1.getWeekDays().add(...)` et définir les heures de travail quotidiennes en utilisant `cal1.getBaseCalendar().setWorkingTime(...)`.

### Étape 5 : enregistrer le projet (enregistrer le projet au format XML)
`SaveFileFormat.Xml` indique à Aspose.Tasks d’écrire le projet au format XML.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

### Étape 6 : afficher un message de fin
Informez l’utilisateur que l’opération s’est terminée avec succès.

```java
System.out.println("Process completed Successfully");
```

En suivant ces six étapes concises, vous avez réussi à **ajouter un calendrier à un projet** et à enregistrer le résultat sous forme de fichier XML.

## Problèmes courants et solutions

| Problème | Raison | Solution |
|----------|--------|----------|
| **`NullPointerException` on `prj.getCalendars()`** | Objet Project non initialisé correctement. | Assurez‑vous que `new Project()` est appelé avant d’accéder aux calendriers. |
| **Fichier non trouvé lors de l’enregistrement** | `dataDir` pointe vers un dossier inexistant. | Créez d’abord le répertoire ou utilisez un chemin absolu. |
| **Le nom du calendrier apparaît comme « no info »** | Des noms de substitution ont été utilisés dans l’exemple. | Remplacez-les par des noms significatifs reflétant le planning (par ex., « US Holiday Calendar »). |
| **Le XML enregistré ne peut pas être ouvert dans MS Project** | Utilisation d’une version obsolète d’Aspose.Tasks. | Mettez à jour vers la dernière version d’Aspose.Tasks for Java. |

## Questions fréquemment posées

**Q : Aspose.Tasks peut‑il gérer des calendriers complexes avec plusieurs exceptions ?**  
A : Oui — après avoir ajouté un calendrier, vous pouvez définir des exceptions, des heures de travail et des jours non ouvrés en utilisant la classe `WeekDay` (représente un jour de la semaine avec son temps de travail) et la classe `Exception` (représente une exception de calendrier spécifique à une date).

**Q : Est‑il possible d’attribuer le nouveau calendrier à des tâches spécifiques ?**  
A : Absolument. Récupérez une tâche via `prj.getRootTask().getChildren().add("Task Name")` et définissez `task.set(Tsk.CALENDAR, cal3);`. `Tsk.CALENDAR` est une clé de propriété de tâche qui assigne un calendrier à une tâche.

**Q : La bibliothèque prend‑elle en charge l’enregistrement dans d’autres formats comme MPP ?**  
A : Oui. Remplacez `SaveFileFormat.Xml` par `SaveFileFormat.Mpp` ou `SaveFileFormat.P6` selon les besoins ; Aspose.Tasks prend en charge **12** formats de sortie.

**Q : Ai‑je besoin d’une licence pour les builds de développement ?**  
A : Une licence d’évaluation temporaire suffit pour les tests ; une licence complète est requise pour les déploiements en production.

**Q : Où puis‑je obtenir de l’aide si je rencontre des problèmes ?**  
A : Le forum communautaire Aspose.Tasks est une excellente ressource : [Aspose.Tasks forum](https://forum.aspose.com/c/tasks/15).

---

**Dernière mise à jour :** 2026-12-14  
**Testé avec :** Aspose.Tasks for Java 24.12 (latest at time of writing)  
**Auteur :** Aspose  

## Tutoriels associés

- [How to Define Weekdays in MS Project Calendars – Aspose.Tasks Java](/tasks/java/calendars/)
- [How to Set Project Calendar Java with Aspose.Tasks](/tasks/java/calendars/properties/)
- [Create Custom Calendar Exceptions with Aspose.Tasks for Java](/tasks/java/calendar-exceptions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}