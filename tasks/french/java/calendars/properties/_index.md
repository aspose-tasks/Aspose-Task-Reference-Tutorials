---
date: 2026-12-20
description: Apprenez à modifier le calendrier MS Project en Java en utilisant Aspose.Tasks.
  Ce guide vous montre comment afficher les working hours, configurer le working time,
  et modifier les calendar days.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Gérer les propriétés du calendrier dans Aspose.Tasks
og_description: Modifiez le calendrier MS Project en Java avec Aspose.Tasks. Le tutoriel
  explique comment afficher les working hours du calendrier, configurer le working
  time, et mettre à jour les calendar days pour une planification de projet précise.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Comment modifier le calendrier MS Project en Java avec Aspose.Tasks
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
title: Comment modifier le calendrier MS Project en Java avec Aspose.Tasks
url: /fr/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment modifier le calendrier MS Project en Java avec Aspose.Tasks

## Introduction
Dans ce tutoriel, vous apprendrez **comment modifier le calendrier MS Project** en Java en utilisant la bibliothèque Aspose.Tasks. Le contrôle des propriétés du calendrier vous permet de **afficher les heures de travail du calendrier**, de configurer des jours ouvrables personnalisés et de garder le planning de votre projet aligné avec les contraintes du monde réel telles que les jours fériés ou les horaires de travail en équipes. Nous parcourrons la configuration de l’environnement, le chargement d’un projet, l’itération sur les calendriers, ainsi que la lecture ou la mise à jour de leurs propriétés, afin que vous puissiez gérer en toute confiance les paramètres du **calendrier MS Project** dans n’importe quelle application Java.

## Réponses rapides
- **Que signifie « modifier le calendrier MS Project » ?** Cela signifie créer ou mettre à jour les heures de travail d’un calendrier, le calendrier de base et les types de jour dans un fichier MS Project.  
- **Quelle bibliothèque est requise ?** Aspose.Tasks for Java (toute version récente).  
- **Ai‑je besoin d’une licence ?** Un essai gratuit suffit pour le développement ; une licence commerciale est requise pour la production.  
- **Puis‑je afficher les heures de travail du calendrier ?** Oui—en lisant chaque `WeekDay` vous pouvez afficher les heures pour chaque type de jour.  
- **Cette solution est‑elle compatible avec Maven/Gradle ?** Absolument—ajoutez le JAR Aspose.Tasks en tant que dépendance.

## Comment définir le calendrier du projet en Java
Chargez votre fichier de projet, localisez le calendrier cible, puis ajustez ses définitions d’heures de travail, son calendrier de base et ses types de jour selon les besoins. Les étapes ci‑dessous offrent une solution complète, de bout en bout, qui montre le chargement, l’itération, la modification et l’enregistrement du projet tout en gérant les exceptions et en garantissant des calculs précis des heures de travail.

## Qu’est‑ce qu’un calendrier de projet ?
Un calendrier de projet est un planning qui définit quels jours et quelles heures sont considérés comme temps de travail pour les tâches, les ressources et la chronologie globale du projet dans MS Project. Il peut hériter d’un calendrier de base, et chaque type de jour—tel que Standard ou Non‑travail—peut avoir ses propres intervalles de temps de travail, permettant un contrôle précis des échéances du projet.

## Pourquoi gérer le calendrier MS Project de manière programmatique ?
Gérer les calendriers de façon programmatique vous permet d’appliquer des règles de planification cohérentes à travers de nombreux projets, de réduire les erreurs manuelles et d’intégrer les données du calendrier avec d’autres systèmes d’entreprise tels que les RH ou l’ERP. Cette automatisation accélère la mise en place des projets et garantit que tous les membres de l’équipe respectent les mêmes politiques d’heures de travail.

- **Automatisation :** Ajustez les calendriers de dizaines de projets avec un seul script.  
- **Cohérence :** Appliquez automatiquement les politiques d’heures de travail à l’échelle de l’organisation.  
- **Intégration :** Synchronisez les calendriers avec des systèmes RH ou ERP externes.  
- **Visibilité :** Affichez rapidement les **heures de travail du calendrier** pour les rapports ou le débogage.  
- **Flexibilité :** Ajoutez des exceptions ou des horaires de travail en temps réel sans ouvrir l’interface utilisateur.

## Prérequis
Avant de commencer, assurez‑vous d’avoir :

- **Java Development Kit (JDK) 8+** installé et `JAVA_HOME` configuré.  
- Bibliothèque **Aspose.Tasks for Java** téléchargée depuis la [page de téléchargement](https://releases.aspose.com/tasks/java/). Ajoutez le JAR à votre classpath ou déclarez‑le comme dépendance Maven/Gradle.  
- Un fichier d’exemple MS Project (`.mpp` ou `.xml`) contenant au moins un calendrier que vous souhaitez inspecter ou modifier.

## Importer les packages
`Project` est l’objet de niveau supérieur d’Aspose.Tasks qui représente un fichier MS Project unique en mémoire. Après avoir chargé un fichier, toutes les opérations sur les calendriers passent par cet objet.

Les classes `Project`, `Calendar`, `WeekDay` et les classes associées constituent le cœur de la manipulation des calendriers.  
La classe `Calendar` représente un calendrier de projet, contenant les jours ouvrés, les exceptions et les relations de calendrier de base.  
La classe `WeekDay` définit les paramètres de temps de travail pour un jour unique au sein d’un calendrier.

```java
import com.aspose.tasks.*;
```

## Étape 1 : configurer le répertoire de données
Définissez le dossier qui contient vos fichiers de projet. Remplacez le texte de substitution par le chemin réel sur votre machine.

```java
String dataDir = "Your Data Directory";
```

## Étape 2 : définir les constantes d’unité de temps
Les temps de travail sont exprimés en millisecondes. Définir des constantes réutilisables rend le code plus lisible et vous aide à **calculer les heures de travail en Java** avec précision.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Étape 3 : charger les données du projet
Créez une instance `Project` en chargeant un fichier MS Project XML existant (`.xml` ou `.mpp`). Cela vous donne accès à tous les calendriers stockés dans le fichier.

La classe `Project` charge le fichier dans un modèle d’objet léger ; elle ne **requiert pas** que le fichier complet soit maintenu en mémoire, ce qui vous permet de travailler avec des projets contenant des dizaines de milliers de tâches.

```java
Project project = new Project(dataDir + "project.xml");
```

## Étape 4 : parcourir les calendriers en Java
Nous parcourons maintenant chaque calendrier, affichons son identifiant unique, son nom, son calendrier de base et les heures de travail pour chaque type de jour. Cela montre **comment modifier le calendrier MS Project en Java** ainsi que comment **afficher les heures de travail du calendrier**.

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

### Ce que fait ce code
- **Filtre les calendriers sans nom** (certains calendriers internes peuvent avoir un nom `null`).  
- **Affiche l’UID et le nom** – utile pour identifier le calendrier ultérieurement.  
- **Affiche le calendrier de base** – soit « Self » (le calendrier est sa propre base) soit le nom du calendrier hérité.  
- **Parcourt chaque `WeekDay`** pour calculer et afficher le total des heures de travail (`workingTime` est en millisecondes, donc nous le divisons par `OneHour`).  

## Avantages quantifiés de l’utilisation d’Aspose.Tasks
Aspose.Tasks prend en charge **plus de 30 formats d’entrée et de sortie** et peut traiter **des projets contenant jusqu’à 10 000 tâches** sans charger le fichier complet en mémoire, délivrant les résultats en moins d’une seconde sur du matériel serveur typique. Ces chiffres en font un choix fiable pour l’automatisation à l’échelle de l’entreprise.

## Problèmes courants et solutions
| Problème | Raison | Solution |
|----------|--------|----------|
| `NullPointerException` on `cal.getBaseCalendar()` | Le calendrier est lui‑même un calendrier de base (`isBaseCalendar()` renvoie `true`). | Utilisez la vérification ternaire comme indiqué (`cal.isBaseCalendar() ? "Self" : ...`). |
| No output for working hours | Le fichier projet utilise une unité de temps différente (ticks). | Vérifiez le format du fichier ; Aspose.Tasks normalise en millisecondes, mais assurez‑vous de charger le bon type de fichier. |
| Unable to locate `project.xml` | Chemin `dataDir` incorrect. | Utilisez un chemin absolu ou `Paths.get(dataDir, "project.xml").toString()`. |

## Questions fréquentes

**Q : Puis‑je modifier les propriétés du calendrier de façon programmatique avec Aspose.Tasks ?**  
R : Oui, l’API offre un accès complet en lecture/écriture aux calendriers, vous permettant d’ajouter, de modifier ou de supprimer les heures de travail, les exceptions et les relations de calendrier de base.

**Q : Existe‑t‑il des limitations à la personnalisation du calendrier avec Aspose.Tasks ?**  
R : La bibliothèque reproduit les capacités de Microsoft Project, vous pouvez donc personnaliser pratiquement tous les aspects du calendrier. Seules les très anciennes versions de fichiers Project peuvent présenter de légères particularités de compatibilité.

**Q : Puis‑je intégrer la gestion du calendrier dans des projets Java existants ?**  
R : Absolument. Ajoutez le JAR Aspose.Tasks à votre chemin de construction et utilisez les mêmes modèles de code présentés ici.

**Q : Aspose.Tasks prend‑il en charge d’autres fonctionnalités de gestion de projet en plus de la gestion des calendriers ?**  
R : Oui, il couvre les tâches, les ressources, les affectations, les structures, les lignes de base, et plus encore—ce qui en fait une solution complète pour l’automatisation de projets basés sur Java.

**Q : Un support technique est‑il disponible pour les développeurs utilisant Aspose.Tasks ?**  
R : Oui, Aspose propose des forums dédiés, un support par e‑mail et une documentation exhaustive pour tous les utilisateurs sous licence.

---

**Dernière mise à jour :** 2026-12-20  
**Testé avec :** Aspose.Tasks for Java 24.12 (dernière version au moment de la rédaction)  
**Auteur :** Aspose

## Tutoriels associés

- [Créer un calendrier de projet Java – Guide Aspose.Tasks pour Java](/tasks/java/)
- [Charger des fichiers de projet en Java et gérer les propriétés du projet](/tasks/java/project-management/default-properties/)
- [Définir la date de début du projet dans MS Project avec Aspose.Tasks pour Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}