---
title: 為 AJO 行銷活動啟用頻率上限
description: Adobe Journey Optimizer 中的頻率上限會套用至個別產品建議層級，而且有賴擷取產品建議曝光次數和點選事件。這需要使用 Adobe Web SDK 來追蹤 decisioning.propositionDisplay 和 decisioning.propositionInteract 事件，並將它們對應到 Adobe Experience Platform 中更新的 XDM 體驗事件結構描述。
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2026-01-21T00:00:00.000Z
jira: KT-18526
exl-id: 34027499-0037-4ea1-813b-51be15eafe24
product_v2:
  - id: cb954087-f4fc-4456-afb9-e939cabcdc79
    internal-label: Journey Optimizer
feature_v2:
  - id: a984631b-2bae-4860-9b15-69c41a799dcb
    internal-label: APIs and SDKs
subfeature_v2:
  - id: a7a194a0-75e2-4913-8a83-14714fbf68e6
    internal-label: Decisioning API
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: d4f3ee0d644b4f962763e6807f014efe132a9a05
workflow-type: ht
source-wordcount: '230'
ht-degree: 100%
---
# 為 AJO 行銷活動啟用頻率上限

若要對產品建議套用頻率上限，請完成下列步驟：

## 更新事件結構描述

* 新增欄位群組以更新現有的事件結構描述，如圖所示
* ![事件結構描述](assets/schema.png)

## 更新產品建議的頻率上限


* ![產品建議](assets/offer-capping.png)

## 將追蹤權杖新增至產品建議

透過新增後備產品建議來編輯行銷活動中使用的決策原則
![後備](assets/fallback.png)

若要新增 trackingToken 和 ItemID，請按一下左側導覽的「決策原則」圖示，然後向下展開決策樹狀結構以選取 itemID 和 trackingToken。

將項目 ID 和追蹤權杖新增至包含產品建議的 div，如下所示
![id-and-tracking-token](assets/id-and-tracking-token.png)

這可確保每個呈現的產品建議都包含 data-tracking-token，這對於精確曝光和點選事件追蹤至關重要。


啟用修改後的行銷活動。


## 傳送曝光和追蹤事件

修改現有的 JavaScript 程式碼，以使用 Adobe Web SDK 擷取產品建議曝光和互動事件並傳送至 Adobe Experience Platform。請參閱[此處提供的範例程式碼。](capture-impression-click-events.md)
