---
date: 2026-12-14
description: Aprenda a definir o calendário no MS Project, definir horas de trabalho
  diárias e adicionar dias de trabalho no fim de semana usando Aspose.Tasks for Java.
  Salve o projeto como XML em apenas algumas linhas de código.
images:
- /java/calendars/define-weekdays/og-image.png
keywords:
- how to set calendar
- set non working days
- ms project xml export
- set daily hours
- define weekdays ms project
lastmod: 2026-12-14
linktitle: Como definir o calendário no MS Project e especificar dias úteis
og_description: Aprenda a definir o calendário no MS Project, definir dias úteis e
  adicionar dias de trabalho no fim de semana usando Aspose.Tasks for Java. Siga o
  guia passo a passo e salve como XML.
og_image_alt: Screenshot of Java code configuring MS Project calendar with Aspose.Tasks
og_title: Como definir o calendário no MS Project – Guia Java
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
title: Como definir o calendário no MS Project e especificar dias úteis
url: /pt/java/calendars/define-weekdays/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como definir calendário no MS Project e definir dias úteis

Neste tutorial você aprenderá **como definir calendário** em um arquivo MS Project programaticamente, definir dias úteis e configurar dias de trabalho personalizados usando a biblioteca Aspose.Tasks para Java. Seja construindo um mecanismo de agendamento, integrando com sistemas ERP ou precisando gerar um plano de projeto sem abrir o Microsoft Project, os passos abaixo mostram como criar um calendário, definir horas de trabalho diárias e adicionar dias úteis nos fins de semana em apenas algumas linhas de código.

## Respostas rápidas
- **Qual biblioteca é necessária?** Aspose.Tasks for Java.  
- **Posso adicionar dias úteis nos fins de semana?** Sim – basta marcar sábado e domingo como dias de trabalho.  
- **Como salvo o projeto?** Chame `prj.save(..., SaveFileFormat.Xml)`.  
- **É necessária uma licença?** Um teste gratuito funciona para avaliação; uma licença é necessária para uso em produção.  
- **Qual versão do Java é suportada?** Java 8 ou superior.

## O que é definir calendário no MS Project?
Definir o calendário no MS Project determina quais dias são considerados dias úteis, quantas horas cada dia contém e quaisquer exceções especiais, como feriados. Essas informações orientam o agendamento de tarefas, a alocação de recursos e os cronogramas gerais do projeto, garantindo que os cálculos respeitem os padrões reais de trabalho da organização.

## Por que usar Aspose.Tasks para manipulação de calendário?
Aspose.Tasks oferece controle programático sobre calendários sem abrir a interface do Microsoft Project. Funciona em qualquer sistema operacional que suporte Java, suporta **mais de 50 formatos de entrada e saída** e pode processar **projetos com centenas de páginas sem carregar todo o arquivo na memória**, tornando‑a ideal para automação no lado do servidor.

## Pré-requisitos
- **Java Development Kit (JDK) 8+** – faça o download no [site da Oracle](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).  
- **Aspose.Tasks for Java** – obtenha o JAR mais recente na [página de download do Aspose.Tasks](https://releases.aspose.com/tasks/java/).  
- Uma IDE ou ferramenta de build (Maven/Gradle) para adicionar o JAR do Aspose.Tasks ao seu classpath.

## Importar pacotes
`Project`, `Calendar`, `WeekDay` e classes relacionadas vivem no namespace `com.aspose.tasks`. Importe‑as antes de começar a codificar. A classe `Project` representa um arquivo MS Project, enquanto `Calendar` define as regras de horário de trabalho e `WeekDay` especifica os períodos de trabalho diários.

```java
import com.aspose.tasks.*;
import java.util.GregorianCalendar;
```

## Guia passo a passo

### Etapa 1: criar uma instância de projeto
A classe `Project` é o objeto de nível superior que contém todos os dados do projeto, incluindo calendários e tarefas.

```java
// The path to the documents directory.
String dataDir = "Your Data Directory";
Project prj = new Project();
```

### Etapa 2: definir um novo calendário
O objeto `Calendar` armazena horários de trabalho, exceções e feriados para o projeto.

```java
Calendar cal = prj.getCalendars().add("Calendar1");
```

### Etapa 3: adicionar dias úteis padrão (segunda‑quinta)
Um `WeekDay` define as horas de trabalho para um dia específico da semana.

```java
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Monday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Tuesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Wednesday));
cal.getWeekDays().add(WeekDay.createDefaultWorkingDay(DayType.Thursday));
```

### Etapa 4: adicionar dias úteis nos fins de semana
Se seu projeto funciona nos fins de semana, adicione sábado e domingo como dias de trabalho regulares. Isso demonstra **adicionar dias úteis nos fins de semana**.

```java
cal.getWeekDays().add(new WeekDay(DayType.Saturday));
cal.getWeekDays().add(new WeekDay(DayType.Sunday));
```

### Etapa 5: definir um dia de trabalho curto personalizado (sexta-feira)
Configure a sexta-feira com um turno matinal (9 h‑12 h) e um turno vespertino (13 h‑16 h) para ilustrar **definir horas de trabalho diárias** e um dia de trabalho curto personalizado.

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

### Etapa 6: salvar o projeto como XML
O enum `SaveFileFormat` especifica o formato de arquivo usado ao salvar um projeto.

```java
prj.save(dataDir + "project.xml", SaveFileFormat.Xml);
```

## Problemas comuns e soluções
| Problema | Solução |
|----------|---------|
| **Horários de trabalho não aplicados** | Certifique-se de que `setDayWorking(true)` seja chamado em cada `WeekDay` personalizado. |
| **Arquivo não encontrado ao salvar** | Verifique se `dataDir` aponta para uma pasta existente e se a aplicação tem permissões de gravação. |
| **Calendário não refletido nas tarefas** | Atribua o calendário recém‑criado a recursos ou tarefas usando `task.setCalendar(cal)`. |

## Perguntas frequentes

**Q: Posso definir dias não‑úteis personalizados usando Aspose.Tasks para Java?**  
A: Sim. Defina a propriedade `DayWorking` como `false` para qualquer `WeekDay` que você queira tratar como dia não‑útil.

**Q: Como posso adicionar feriados ou exceções em toda a empresa?**  
A: Crie objetos `CalendarException`, especifique as datas de exceção e adicione‑os a `cal.getExceptions()`.

**Q: A biblioteca é compatível com versões mais antigas do MS Project?**  
A: Absolutamente. Aspose.Tasks suporta os formatos MPP, MPT e XML em várias versões do Project.

**Q: Posso modificar um calendário existente em um projeto importado?**  
A: Carregue o projeto com `new Project("existing.mpp")`, recupere o calendário desejado, faça as alterações e salve.

**Q: Aspose.Tasks lida com tarefas recorrentes também?**  
A: Sim, você pode criar e editar tarefas recorrentes usando a classe `RecurringTask`.

## Conclusão
Agora você sabe **como definir calendário** no MS Project, definir dias úteis, adicionar dias úteis nos fins de semana e configurar um horário curto na sexta-feira — tudo com Aspose.Tasks para Java. Salve o resultado como XML e integre a lógica de calendário em qualquer solução de gerenciamento de projetos baseada em Java.

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Tasks for Java 24.11  
**Author:** Aspose

## Tutoriais relacionados

- [Adicionar calendário ao projeto com Aspose.Tasks para Java](/tasks/java/calendars/create/)
- [Determinar dias úteis e horas de trabalho com Aspose.Tasks](/tasks/java/calendars/working-hours/)
- [Adicionar feriados ao calendário e salvar como MPP com Aspose.Tasks](/tasks/java/calendars/update-to-mpp/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}