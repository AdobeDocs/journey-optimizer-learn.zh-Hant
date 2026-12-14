---
title: 擷取曝光次數和互動事件
description: 擷取曝光和互動事件，並準備資料以在 Journey Optimizer 中報告。
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
recommendations: noDisplay, noCatalog
last-substantial-update: 2025-07-18T00:00:00.000Z
jira: KT-18526
exl-id: 7e6014b5-c5a6-467b-8e31-58c5d966464c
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
source-wordcount: '472'
ht-degree: 100%
---
# 擷取曝光次數和互動事件

若要啟用 AJO Decisioning 中的產品建議曝光數與點按數報告功能，必須設定下列元件：
>[!NOTE]
>
> 這些先決條件已在[先前教學課程](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/personalizing-offers-with-real-time-weather-data/create-schema-and-dataset)的建立結構描述和資料集區段中完成

## &#x200B;1. Adobe Experience Platform (AEP) 中的資料集

- 以 **XDM ExperienceEvent** 結構描述為基礎的資料集。

結構描述必須包含 `Web Details` 欄位群組，以擷取頁面 URL、推薦來源等。

## &#x200B;2. 資料流設定

- 必須在 Adobe Experience Platform 中建立&#x200B;**資料流**。
- 此資料流必須連結至上述設定的資料集，以確保所有 Web SDK 事件皆正確攝取至正確的目標。

## &#x200B;3. Adobe Experience Platform 標籤屬性

- 已設定為使用先前步驟中所建立資料流的 AEP Web SDK 擴充功能。
- 已設定 Experience Cloud ID 服務
- 已將名為 ECID 的資料元素新增至屬性
- 在呈現產品建議的網站上實作。


若要啟用產品建議績效報告，第一個步驟是擷取產品建議顯示時間 (曝光數) 和點選時間 (互動數)。這些事件為測量參與度、計算點進率，以及分析 Adobe Experience Platform 中的產品建議有效性奠定了基礎。

alloy(&quot;sendEvent&quot;) 函式可用來記錄使用者與 Adobe Journey Optimizer (AJO) 傳回之產品建議的互動。

sendEvent 承載包含事件類型 (用於曝光次數的 decisioning.propositionDisplay 或用於點選次數的 decisioning.propositionInteract)、唯一事件 ID、時間戳記和使用者身分識別 (identityMap)，以擷取產品建議互動。此外也包含顯示或點按的產品建議 (主張) 清單，以及追蹤權杖，以確保精確的歸因。此結構可讓您在 Adobe Journey Optimizer 中報告並最佳化個人化產品建議績效。

會擷取兩種類型的互動事件：

## 曝光事件

當產品建議呈現在頁面上且使用者可看到時，就會產生曝光。使用 decisioning.propositionDisplay 事件類型追蹤事件。


```javascript
 alloy("sendEvent", {
            xdm: {
              _id: generateUUID(),
              timestamp: new Date().toISOString(),
              eventType: "decisioning.propositionDisplay",
              identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "authenticated",
                      primary: true
                    }]
                  },
              _experience: {
                decisioning: {
                  propositionEventType: {
                    display: 1
                  },
                    propositionAction: {
                            id: offerId,
                            tokens: [trackingToken]
                  },
                  
                   propositions: window.latestPropositions
                  
                }
              }
            }
          });
        }
```

## 產品建議互動

當使用者按一下呈現產品建議內的行動號召 (CTA) 時，會記錄互動。使用 decisioning.propositionInteract 事件類型追蹤事件。

```javascript
alloy("sendEvent", {
                xdm: {
                  _id: generateUUID(),
                  timestamp: new Date().toISOString(),
                  eventType: "decisioning.propositionInteract",
                  identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "ambiguous",
                      primary: true
                    }]
                  },
                  _experience: {
                    decisioning: {
                      propositionEventType: {
                        interact: 1
                      },
                      propositionAction: {
                        id: offerId,
                        tokens: [trackingToken]
                      },
                       propositions: window.latestPropositions
                    }
                  }
                }
              })
```

在點按和曝光事件中包含主張對於 Adobe Journey Optimizer 中的準確產品建議報告至關重要。這些主張代表呈現給使用者的確切產品建議，可讓 Adobe 將使用者互動 (例如曝光數或點按次數) 歸因於系統所做的特定決策。

主張中的每個產品建議都包含一個追蹤權杖，這是 Adobe 產生的唯一識別碼。此權杖必須完全依照收到的方式在對應點選或曝光事件中傳遞 (不會變更)。比對追蹤權杖可確保 Adobe 能夠準確地將使用者動作與正確的產品建議決策建立關聯，以啟用下游報告和 AI 為基礎的最佳化。
