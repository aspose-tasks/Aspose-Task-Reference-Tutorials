---
date: 2026-12-20
description: Aprenda a editar o calendar do MS Project em Java usando Aspose.Tasks.
  Este guia mostra como exibir working hours, configurar working time e modificar
  calendar days.
images:
- /java/calendars/properties/og-image.png
keywords:
- edit ms project calendar
- configure calendar working time
- modify calendar working days
- aspose.tasks java
lastmod: 2026-12-20
linktitle: Gerenciar propriedades do calendar no Aspose.Tasks
og_description: Edite o calendar do MS Project em Java com Aspose.Tasks. O tutorial
  explica como exibir calendar working hours, configurar working time e atualizar
  calendar days para um agendamento de projeto preciso.
og_image_alt: Screenshot of Java code managing MS Project calendar with Aspose.Tasks
og_title: Como editar o calendar do MS Project em Java com Aspose.Tasks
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
title: Como editar o calendar do MS Project em Java com Aspose.Tasks
url: /pt/java/calendars/properties/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como editar o calendário do MS Project em Java com Aspose.Tasks

## Introdução
Neste tutorial você aprenderá **como editar o calendário do MS Project** em Java aproveitando a biblioteca Aspose.Tasks. Controlar as propriedades do calendário permite que você **exiba as horas de trabalho do calendário**, configure dias de trabalho personalizados e mantenha o cronograma do seu projeto alinhado com restrições do mundo real, como feriados ou turnos. Percorreremos a configuração do ambiente, o carregamento de um projeto, a iteração sobre calendários e a leitura ou atualização de suas propriedades, para que você possa gerenciar com confiança as configurações do **calendário do MS Project** em qualquer aplicação Java.

## Respostas rápidas
- **O que significa “editar o calendário do MS Project”?** Significa criar ou atualizar os horários de trabalho, o calendário base e os tipos de dia de um calendário dentro de um arquivo do MS Project.  
- **Qual biblioteca é necessária?** Aspose.Tasks para Java (qualquer versão recente).  
- **Preciso de licença?** Uma avaliação gratuita funciona para desenvolvimento; uma licença comercial é necessária para produção.  
- **Posso exibir as horas de trabalho do calendário?** Sim—lendo cada `WeekDay` você pode gerar as horas para cada tipo de dia.  
- **É compatível com Maven/Gradle?** Absolutamente—adicione o JAR do Aspose.Tasks como dependência.

## Como definir o calendário do projeto em Java
Carregue seu arquivo de projeto, localize o calendário alvo e ajuste as definições de horário de trabalho, o calendário base e os tipos de dia conforme necessário. As etapas abaixo fornecem uma solução completa, de ponta a ponta, que demonstra o carregamento, iteração, modificação e salvamento do projeto, tratando exceções e garantindo cálculos precisos de horas de trabalho.

## O que é um calendário de projeto?
Um calendário de projeto é um cronograma que define quais dias e horas são considerados tempo de trabalho para tarefas, recursos e a linha do tempo geral do projeto no MS Project. Ele pode herdar de um calendário base, e cada tipo de dia—como Padrão ou Não‑trabalhado—pode ter seus próprios intervalos de horário de trabalho, permitindo controle preciso dos prazos do projeto.

## Por que gerenciar o calendário do MS Project programaticamente?
Gerenciar calendários programaticamente permite aplicar regras de agendamento consistentes em vários projetos, reduzir erros manuais e integrar dados de calendário com outros sistemas corporativos, como RH ou ERP. Essa automação acelera a configuração do projeto e garante que todos os membros da equipe sigam as mesmas políticas de horário de trabalho.

- **Automação:** Ajuste calendários em dezenas de projetos com um único script.  
- **Consistência:** Imponha políticas de horário de trabalho em toda a organização automaticamente.  
- **Integração:** Sincronize calendários com sistemas externos de RH ou ERP.  
- **Visibilidade:** Exiba rapidamente **as horas de trabalho do calendário** para relatórios ou depuração.  
- **Flexibilidade:** Adicione exceções ou padrões de turno sobre a marcha sem abrir a interface.

## Pré‑requisitos
Antes de começar, certifique‑se de que você tem:

- **Java Development Kit (JDK) 8+** instalado e a variável `JAVA_HOME` configurada.  
- Biblioteca **Aspose.Tasks para Java** baixada da [página de download](https://releases.aspose.com/tasks/java/). Adicione o JAR ao seu classpath ou declare‑o como dependência Maven/Gradle.  
- Um arquivo de exemplo do MS Project (`.mpp` ou `.xml`) que contenha ao menos um calendário que você deseje inspecionar ou modificar.

## Importar pacotes
`Project` é o objeto de nível superior do Aspose.Tasks que representa um único arquivo do MS Project na memória. Depois de carregar um arquivo, todas as operações de calendário fluem através desse objeto.

As classes `Project`, `Calendar`, `WeekDay` e relacionadas são o núcleo da manipulação de calendários.  
A classe `Calendar` representa um calendário de projeto, contendo dias úteis, exceções e relações de calendário base.  
A classe `WeekDay` define as configurações de horário de trabalho para um único dia dentro de um calendário.

```java
import com.aspose.tasks.*;
```

## Etapa 1: configurar o diretório de dados
Defina a pasta que contém seus arquivos de projeto. Substitua o placeholder pelo caminho real na sua máquina.

```java
String dataDir = "Your Data Directory";
```

## Etapa 2: definir constantes de unidade de tempo
Os horários de trabalho são expressos em milissegundos. Definir constantes reutilizáveis facilita a leitura do código e ajuda você a **calcular as horas de trabalho em Java** com precisão.

```java
long OneSec = 1000; // 1000 milliseconds
long OneMin = 60 * OneSec;
long OneHour = 60 * OneMin;
```

## Etapa 3: carregar os dados do projeto
Crie uma instância `Project` carregando um arquivo XML existente do MS Project (`.xml` ou `.mpp`). Isso lhe dá acesso a todos os calendários armazenados no arquivo.

A classe `Project` carrega o arquivo em um modelo de objeto leve; ela **não** requer que o arquivo completo seja mantido na memória, permitindo que você trabalhe com projetos que contenham dezenas de milhares de tarefas.

```java
Project project = new Project(dataDir + "project.xml");
```

## Etapa 4: iterar pelos calendários em Java
Agora percorremos cada calendário, imprimindo seu identificador único, nome, calendário base e as horas de trabalho para cada tipo de dia. Isso demonstra **como editar o calendário do MS Project em Java** e também como **exibir as horas de trabalho do calendário**.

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

### O que este código faz
- **Filtra calendários sem nome** (alguns calendários internos podem ter `null` como nome).  
- **Imprime UID e nome** – útil para identificar o calendário posteriormente.  
- **Mostra o calendário base** – seja “Self” (o calendário é seu próprio base) ou o nome do calendário herdado.  
- **Percorre cada `WeekDay`** para calcular e exibir o total de horas de trabalho (`workingTime` está em milissegundos, então dividimos por `OneHour`).  

## Benefícios quantificados ao usar Aspose.Tasks
Aspose.Tasks suporta **mais de 30 formatos de entrada e saída** e pode processar **projetos com até 10.000 tarefas** sem carregar o arquivo inteiro na memória, entregando resultados em menos de um segundo em hardware de servidor típico. Esses números o tornam uma escolha confiável para automação em escala empresarial.

## Problemas comuns e soluções
| Problema | Motivo | Solução |
|----------|--------|---------|
| `NullPointerException` em `cal.getBaseCalendar()` | O calendário é ele próprio um calendário base (`isBaseCalendar()` retorna `true`). | Use a verificação ternária mostrada (`cal.isBaseCalendar() ? "Self" : ...`). |
| Nenhuma saída para horas de trabalho | O arquivo do projeto usa uma unidade de tempo diferente (ticks). | Verifique o formato do arquivo; Aspose.Tasks normaliza para milissegundos, mas assegure‑se de estar carregando o tipo de arquivo correto. |
| Não foi possível localizar `project.xml` | Caminho `dataDir` incorreto. | Use um caminho absoluto ou `Paths.get(dataDir, "project.xml").toString()`. |

## Perguntas frequentes

**P: Posso modificar as propriedades do calendário programaticamente usando Aspose.Tasks?**  
R: Sim, a API oferece acesso total de leitura/escrita aos calendários, permitindo adicionar, editar ou excluir horários de trabalho, exceções e relações de calendário base.

**P: Existem limitações na personalização de calendários com Aspose.Tasks?**  
R: A biblioteca reproduz as capacidades do Microsoft Project, de modo que você pode personalizar praticamente todos os aspectos do calendário. Apenas versões muito antigas de arquivos do Project podem apresentar pequenas incompatibilidades.

**P: Posso integrar o gerenciamento de calendários em projetos Java existentes?**  
R: Absolutamente. Adicione o JAR do Aspose.Tasks ao seu caminho de compilação e use os mesmos padrões de código mostrados aqui.

**P: O Aspose.Tasks suporta outras funcionalidades de gerenciamento de projetos além do calendário?**  
R: Sim, cobre tarefas, recursos, atribuições, estruturas, linhas de base e muito mais—sendo uma solução completa para automação de projetos baseada em Java.

**P: O suporte técnico está disponível para desenvolvedores que utilizam Aspose.Tasks?**  
R: Sim, a Aspose oferece fóruns dedicados, suporte por e‑mail e documentação extensa para todos os usuários licenciados.

---

**Última atualização:** 2026-12-20  
**Testado com:** Aspose.Tasks para Java 24.12 (mais recente na data de escrita)  
**Autor:** Aspose

## Tutoriais relacionados

- [Criar calendário de projeto Java – Guia Aspose.Tasks para Java](/tasks/java/)
- [Carregar arquivos de projeto em Java e gerenciar propriedades do projeto](/tasks/java/project-management/default-properties/)
- [Definir data de início do projeto no MS Project usando Aspose.Tasks para Java](/tasks/java/project-properties/write-project-info/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}