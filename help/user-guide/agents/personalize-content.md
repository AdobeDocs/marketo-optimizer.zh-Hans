---
title: 按角色个性化电子邮件内容
description: 使用Marketo Optimizer中的Content Personalization技能将电子邮件转换为基于角色、基于数据的变体。 个性化或分析电子邮件。
TQID: 'https://experienceleague.adobe.com/9fa1wfsHH6h46jJ-slLxMpB6fud1VHgmiWxbao-bWvo'
product_v2:
  - id: a8deb403-4b0c-4f5a-95c6-5e5bedc292ed
    internal-label: Marketo Optimizer
feature_v2:
  - id: 1650dadf-b034-5ac9-a309-77ad1e2f5035
    internal-label: Chat Interface
  - id: 46e599c6-e20f-5f67-9824-93415016f66b
    internal-label: Audiences
  - id: 64b90904-e4f0-5c1b-a871-8c6a40b204a1
    internal-label: Journeys
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 2c26dd06e5aad24308b3220ab2e276fbe8773730
workflow-type: tm+mt
source-wordcount: '1440'
ht-degree: 0%
---

# 按角色个性化电子邮件内容

_Content Personalization_&#x200B;技能可将电子邮件转换为基于角色、基于数据的变体，因此您不必为每个受众构建单独的电子邮件。 该技能不是在活动后发送一条消息，而是将受众解析为[派生角色](../audiences/personas.md)同类群组，显示洞察并生成个性化的变体。 每个变体都会另存为一封电子邮件中的条件内容，因此在历程发送时，每个人都会自动收到与其角色匹配的版本。

* **技能** - `content-personalization`
* **调用** — 从[聊天界面](./chat-interface.md)描述新电子邮件的目标受众，或从程序树[&#128279;](../marketing/email-channel.md#personalize-analyze)中的电子邮件草稿的&#x200B;_更多_&#x200B;菜单中选择&#x200B;**[!UICONTROL 个性化电子邮件]**&#x200B;或&#x200B;**[!UICONTROL 分析电子邮件]**
* **从**&#x200B;读取/写入 — [!DNL Marketo Optimizer]

## 重要概念 {#key-concepts}

| 术语 | 定义 |
| --- | --- |
| **角色同类群组** | 一组共享[派生角色](../audiences/personas.md)的人员，如&#x200B;_CXO/EVP_&#x200B;或&#x200B;_个人参与者_。 |
| **区段** | 由任何标准（如角色、行业或参与层）定义的一组人员。 角色同类群组是由共享派生角色专门定义的区段。 |
| **目标组** | 您用自然语言描述的受众。 该技能将其解析为匹配的角色同类群组。 |
| **Insight** | 从您自己的数据中得出的关于消息传送、定位或基调的数据通知发现，最适合一个角色同类群组。 |
| **变体** | 您选择个性化的电子邮件部分的个性化版本，为一个角色同类群组生成。 |
| **AI个性化电子邮件** | 将每个变体捆绑为[条件内容](../content/conditional-content.md)块的单个已保存电子邮件。 |
| **电子邮件审核** | 针对每个目标组区段审查现有电子邮件，显示哪些内容能够引起共鸣，以及在您进行个性化之前需要为每个角色改进哪些内容。 |

## 先决条件 {#prerequisites}

* 已启用[!DNL CX Coworker]以访问[!DNL Marketo Optimizer]。
* 在您的数据中解析了[派生角色](../audiences/personas.md)。 该技能依赖这些分类来构建角色同类群组。 计划在未来的版本中提供自定义角色支持。
* 有足够多的历史数据用于见解。 如果某个角色同类群组没有洞察信息，则该技能会告知您数据不足，并回退到该角色的常规最佳实践。
* [电子邮件模板](../content/templates.md)或项目中现有的草稿[电子邮件](../marketing/email-channel.md)。
* 包含用于投放个性化电子邮件的&#x200B;_发送电子邮件_&#x200B;操作节点的[人员历程](../marketing/person-journeys.md)。

## 从模板创建和个性化电子邮件 {#create-personalize-from-template}

此流程会创建新的电子邮件，并在同一对话中对其进行个性化设置。

1. **在[!DNL Coworker]聊天界面中调用`/content-personalization`技能**。

1. **提供内容。**

   上传内容摘要，或以自然语言描述您想要的内容。

1. 从您的[template](../content/templates.md)库中&#x200B;**Select模板**。

1. **审阅草稿。**

   [!DNL Coworker]将您的内容映射到模板并生成草稿电子邮件。 您可以内联编辑基本文本。

   >[!WARNING]
   >
   >创作期间仅可在内联编辑基本文本。 若要进行高级编辑，请保存电子邮件并在[可视设计空间](../content/email-authoring.md)中将其打开。

1. **用自然语言描述目标组**。

1. **查看已解析的角色同类群组**。

   [!DNL Coworker]检查您的数据并返回与您的描述匹配的角色同类群组，并为每个同类群组指定一个计数。 修改目标组描述，并在需要时重试。

1. **确认目标组**。

   然后[!DNL Coworker]检索每个已解析角色同类群组的见解。

1. **Select要个性化的部分**，如主题行或正文部分，并查看生成的变体。

   如果变体不合适，请重新生成变体。 角色同类群组的数量不是固定的。 这取决于您的目标组和数据。

1. **保存电子邮件**。

   所有变体都存储在一封AI个性化电子邮件中，而不是作为单独的电子邮件进行。

<!-- screenshot: Coworker chat panel showing the resolved persona cohorts with counts, and the "Personalized variants" review grid -->

## 分析现有电子邮件 {#analyze-existing-email}

_分析_&#x200B;工具仅适用于草稿电子邮件。 电子邮件发布后，无法对其进行更改。 在程序树中，单击&#x200B;_更多_&#x200B;图标(**...**) 在草稿[电子邮件](../marketing/email-channel.md#manage-emails)旁边，然后选择&#x200B;**[!UICONTROL 分析电子邮件]**。

![程序树电子邮件更多菜单](../marketing/assets/email-tree-more-menu.png){width="400"}

要运行电子邮件审核：

1. **根据角色描述要个性化的目标组**。

   例如，_营销职位人员_&#x200B;或&#x200B;_领导职位人员_。

1. **查看电子邮件审核。**

   [!DNL Coworker]将您的描述解析为角色区段，并显示一个&#x200B;**电子邮件审核**&#x200B;卡片，其中列出了每个区段，然后针对每个区段查看电子邮件，以突出显示引起共鸣的内容和需要改进的内容。

1. [!DNL Coworker]询问下一步要做什么，包括&#x200B;**[!UICONTROL 查看逐节审核]**&#x200B;和&#x200B;**[!UICONTROL 个性化此电子邮件]**。

1. Select **[!UICONTROL 查看逐节审核]**&#x200B;以打开&#x200B;**_电子邮件分析_**&#x200B;视图，其中包含角色选择器和每个部分的特定建议。

   每个部分显示推荐的更改数，每个角色显示推荐计数，如`4 recommendations for SVP/VP`。 您也可以在聊天中输入&#x200B;_个性化_，直接应用推荐。

1. 从审核中，选择&#x200B;**[!UICONTROL 个性化此电子邮件]**&#x200B;以应用见解并生成变体。

   请参阅以下部分，[_个性化现有电子邮件_](#personalize-existing-email)。

<!-- screenshot: Email analysis view with persona selector, per-section "N changes" badges, and "what needs work" recommendations -->

## 将现有电子邮件个性化 {#personalize-existing-email}

Select **[!UICONTROL 通过程序树中草稿电子邮件的&#x200B;_更多_菜单对电子邮件]**&#x200B;进行个性化设置，或继续执行[电子邮件审核](#analyze-existing-email)，对已生成的电子邮件进行个性化设置。

1. **查看已解析的角色同类群组。**

   [!DNL Coworker]检查您的数据并返回与您的描述匹配的角色同类群组，并为每个同类群组指定一个计数。 修改目标组描述，并在需要时重试。

   如果您是通过电子邮件审核到达此步骤的，则[!DNL Coworker]将直接从审核见解继续。

1. **在电子邮件预览中Select要个性化的部分**，如主题行和特定内容部分，并进行确认。

1. **查看生成的变体。**

   不同行业也可能存在不同的变体，例如，医疗保健与金融服务领域的CXO。 [!DNL Coworker]显示&#x200B;**[!UICONTROL 个性化变体]**&#x200B;网格，每个角色同类群组一张卡片，主题行、标题、正文和&#x200B;**[!UICONTROL 预览]**&#x200B;选项。

   Select卡片上的&#x200B;_信息_&#x200B;图标以查看该变体的insight（它所基于的角色以及通知该角色的参与insight），并根据需要重新生成变体。

   您可以按角色筛选网格。

1. **保存集。**

   单击&#x200B;**[!UICONTROL 保存]**&#x200B;并确认。 [!DNL Coworker]确认电子邮件现在在AI库中可用，然后询问是否将更改同时应用于原始电子邮件，以就地更新原始电子邮件。

<!-- screenshot: "Personalized variants" grid showing persona cards with subject, headline, body, Preview, and the info-icon insight tooltip -->

## 已保存输出并在历程中使用 {#saved-output}

无论您从哪个流程开始，个性化都会生成一个存储在AI库中的&#x200B;_AI个性化电子邮件_。 该电子邮件包含[条件内容](../content/conditional-content.md)个由角色键入的块。 若要编辑节，请在[可视化设计空间](../content/email-authoring.md)中打开它，并预览每个角色键控块的解析方式，请使用&#x200B;**[!UICONTROL 模拟内容]**。

该系统将AI个性化电子邮件添加到历程的方式不同于来自程序树的电子邮件。 您可以从&#x200B;_发送电子邮件_&#x200B;节点内的AI库中选择它，设置渠道配置，并在发布历程时发布它。

1. 在历程画布中，选择或添加&#x200B;[_执行操作_&#x200B;节点](../marketing/action-nodes.md#add-an-action-node)并将&#x200B;**[!UICONTROL Select操作]**&#x200B;设置为&#x200B;**[!UICONTROL 发送电子邮件]**。

1. 在&#x200B;_[!UICONTROL 电子邮件源]_&#x200B;下，选择&#x200B;**[!UICONTROL 使用人工智能个性化电子邮件]**，然后单击&#x200B;**[!UICONTROL Select电子邮件]**。

   ![执行操作 — 发送电子邮件 — 使用AI个性化电子邮件](../marketing/assets/person-action-node-email-source-personalized.png){width="450"}

1. 在&#x200B;_[!UICONTROL Select人工智能生成的电子邮件]_&#x200B;对话框中，选中所需电子邮件的复选框，然后单击&#x200B;**[!UICONTROL Select]**。

   该对话框列出了保存在AI库中的电子邮件。

   ![SelectAI生成的电子邮件对话框](../marketing/assets/person-action-node-email-select-ai-generated.png){width="450" zoomable="yes"}

1. 在节点属性中，单击&#x200B;**[!UICONTROL 编辑电子邮件]**。

   节点现在显示电子邮件名称，并且电子邮件以红色图标显示在程序树的历程下，因为尚未发布该电子邮件。

1. 在&#x200B;**[!UICONTROL 操作]**&#x200B;选项卡中，选择&#x200B;**[!UICONTROL 电子邮件渠道配置]**。

   发布历程之前需要此配置。

   ![包含电子邮件渠道配置和程序树中历程下未发布的电子邮件的“操作”选项卡](../marketing/assets/person-action-node-email-ai-channel-configuration.png){width="700" zoomable="yes"}

1. 返回历程并[发布它](../marketing/person-journeys.md#publish)。

发布历程时，将随该历程发布人工智能个性化电子邮件，并且程序树中的历程下的图标将从红色更改为绿色。 如果图标未立即更改，请刷新程序树。

历程发布后显示![绿色电子邮件图标](../marketing/assets/person-action-node-email-ai-published.png){width="350"}

## 运行时行为 {#run-time-behavior}

您在历程中选择单个AI个性化电子邮件，而不是为每个受众选择一个变体。 当历程运行时，电子邮件会自动解析为与每个收件人的角色匹配的变体。 您不会为每个收件人选择变体。

## 限制 {#limitations}

| 限制 | 详细信息 |
| --- | --- |
| **自定义角色** | 尚不受支持。 该技能仅对来自现成[派生角色](../audiences/personas.md)的角色同类群组进行分类。 |
| **分析的数据不足** | 如果您的数据不支持面向角色同类群组的insight，则该技能会指出这一点并回退到该角色的一般最佳实践。 |
| **在创作过程中内联编辑** | 当您[从模板](#create-personalize-from-template)创建并个性化电子邮件时，只能内联编辑基本文本。 高级编辑需要[可视设计空间](../content/email-authoring.md)。 |
| **需要起始点** | 个性化电子邮件需要模板或项目群中的现有草稿电子邮件。 |
