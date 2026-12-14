---
title: 對透過 AJO Decisioning 提供的 Adobe Journey Optimizer (AJO) 產品建議實作頻率上限
description: 本教學課程透過對使用 AJO Decisioning 提供的產品建議啟用頻率上限，來擴充現有的 Adobe Journey Optimizer (AJO) 實作。它概述如何擷取用於頻率上限的曝光和互動事件。
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2026-01-21T00:00:00.000Z
jira: KT-18526
exl-id: ae74485f-9ea1-428d-9c07-5db0c5cf93fb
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
source-wordcount: '214'
ht-degree: 100%
---
# 對透過 AJO Decisioning 提供的 Adobe Journey Optimizer (AJO) 產品建議實作頻率上限

本教學課程示範如何對 Adobe Journey Optimizer 中的產品建議套用頻率上限，以控制使用者隨時間看到相同產品建議的頻率。

本教學課程假設您已依照[根據天氣條件個人化產品建議的教學課程](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/personalizing-offers-with-real-time-weather-data/introduction)設定 AJO 行銷活動

透過 Adobe Web SDK 擷取 decisioning.propositionDisplay 和 decisioning.propositionInteract 事件，並將這些事件對應至 Adobe Experience Platform (AEP) 中的 XDM 結構描述，Adobe Journey Optimizer 可以準確地追蹤產品建議曝光和互動，並啟用頻率上限來限制向使用者顯示產品建議的頻率。

## 本教學課程的先決條件

繼續之前，請確定您擁有使用 Decisioning 且正在主動向網頁介面提供產品建議的有效 Adobe Journey Optimizer 行銷活動。

本教學課程假設產品建議傳遞已正常運作，並專注於設定和驗證頻率上限行為。




