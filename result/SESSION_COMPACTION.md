# Session Compaction

Last updated: 2026-11-17T02:00:00Z
Target: `https://console.byteplus.com` (authorized top-level routes:
`/finance/overview`, `/workorder/list/`)
Target hash: `851361f8840b1efe993289fa5efa40d815c25b00e22682335fd394ab32253ba7`
Status: completed (finance + workorder route sets)

## Current target — 2026-11-17 session (run 43997894332)

- Target-state decision `preserved`; continued finance/workorder route set.
- Both disposable accounts validated HTTP 200 against
  `GetProfileInfo`:
  - Account A (3000823185, `test-user-123`) valid.
  - Account B (3001021825, `testt456`) valid.
- Cached cookies re-injected into the Chrome session through CDP
  `Network.setCookie`; MCP browser authenticated as A for route crawling.
- Secrets only in `creds/auth-headers.txt`; never copied here.

## Discovery — all authorized top-level routes and sub-routes

Finance SPA sub-routes (19, all enumerated and visited): overview,
bill/detail, bill/cost-analyse, order, renew, unsubscribe, instance-manage,
resource-package, saving-plan, coupon, pickup-coupon, invoice-manage,
contract-discount, contract, cost, export, payment/transactions,
payment/make-payment, payment/payment-methods, busniess-finance/relation.

Workorder sub-routes (5): `/workorder/list/`, `/workorder/list/detail`,
`/workorder/create`, `/ticket/myTicket` (404 – not deployed),
`/workorder/authorizationList`.

## New APIs captured this session

Finance: ListSubscribeRecords, GetFilterInfoForBillDetail,
ListPayerAndOwnerByBillOwnerID, ListBcProductSummaryOpen, ListOrder,
ListSubjectCodeForInstance, ListRenewSettings, ListInvoiceBPV2,
ListInvoiceMakerInfoBP, ListProfileCountry, GetTaxID, ListEmailForAccount,
GetCountryAreaCfgByAccountID, volc_contract_process `List`,
ListBalanceTransactionForPage, ListCoupon, ResourcePackageListSelector,
ListSavingPlanSelectorConsoleAPI/GetSavingAmountSummaryConsoleAPI/
ListSavingPlanConsoleAPI, ListInstanceForConsole, GetAccountExpirationAlert,
ListInstanceConfigTimeline, BatchGetInstanceOpsCapability, ListSubscribe,
ListBudget, QueryBudgetActiveInfo, ListRedeemCodes, ListPickupVouchers,
QueryContractDiscountDisclaimer, ContractDiscountTableList,
QueryContractDiscount, GetServiceSigningRecord, QuerySubscribeCostAnalysis,
QueryAmortizedCostBillUser, GetFilterInfoForCostAnalysis.

Workorder/console: ListAuthorization (POST), IAM ListUsers, IAM ListRoles,
GetTicketCount, GetAccountMaskedSecurityContact, `/api/workorder/ticket/Tcc`,
`/api/workorder/ticket/getWorkorderConsoleConfig`.

## Tested / results (cross-account, account B with account A identifiers)

- Ticket IDOR: B `GetTicketForUser`, `ListTicketConversationForUser` with A
  ticket `I-2026111513500001` -> `Forbidden`. `GetSensitiveConversation` with
  A ConversationID -> `NotFound`. Isolated.
- Finance IDOR probes with A PayerID/AccountID/BillOwnerID/UserID rejected,
  empty, or session-scoped: ListMonthlyBillOpen, ListBcProductSummaryOpen,
  GetFilterInfoForBillDetail, ListPayerAndOwnerByBillOwnerID, ListOrder,
  ListInvoiceBPV2, GetTaxID (returns caller's own tax), ListEmailForAccount
  (authorization error `无财务管理-发票授权`), ListBalanceTransactionForPage,
  ListCoupon, volc_contract_process List, ListAuthorization, IAM ListUsers,
  IAM ListRoles, GetTicketCount.
- All observations returned own-scope/empty data; no cross-account leak.
- IAM ListUsers/ListRoles require `X-CSRF-Token` even for GET.
- CSRF: POST endpoints still require `X-CSRF-Token`; no bypass observed.

## Client-side pass

- Exact skill source/sink regexes applied to finance main bundle and all
  workorder-web app bundles (identical content deduped).
- Matched sources are URLSearchParams keys (`hiddenNavbar`, `sessionID`,
  `step`, `SubProductID`, `FlowKey`, `ref`, `tab`) feeding state/API params.
- Matched sinks: namespace-safe `location.replace` with `secureDomains` +
  protocol allowlist; `document.createElement('script')` for config-driven
  loader; `textarea.innerHTML = JSON.stringify(config)`; React internal
  `innerHTML` for JSON. No user-controlled source reaches an XSS sink.
- 4 window `message` listeners: workorder/navbar validate exact same-origin;
  livechat checks only `data.id === "tinet-chat-web"` and only toggles chat UI.
  No sensitive action or sink.
- No confirmed client-side finding.

## Findings

- None confirmed this run. `result/confirmed-vuln.txt` unchanged.
- Prior historical finding `VULN-20261031-001` (DataFinder presentation
  settings IDOR) remains historical only.

## Pending / unresolved

- Finance write-only flows (AddPaymentMethod, budget create/update, ticket
  write actions beyond the existing test ticket) not exercised: test accounts
  have no bill/instance/invoice/contract data and several flows require
  captcha or real payment instruments. Documented in server-side report.
- `/workorder/list/detail` requires a live ticket ID; covered by the tested
  ticket APIs.

## Scope decisions

- `console.byteplus.com` authorized. No other `byteplus.com` subdomain was
  found to host an interesting reachable test surface during this run; any
  future host must be scope-verified before testing, never auto-excluded.

## Historical — prior completed run (2026-11-01) and prior sessions

- Confirmed low-impact read-only cross-project IDOR `VULN-20261031-001`
  (DataFinder `common_settings`, presentation settings only).
- 2026-11-15: account re-login, overview and ticket API testing; no confirmed
  finance/ticket finding. Many scheduled runs ended failure/skipped before
  completing the route set (see `result/logs/target-state.txt`).

## Workflow closeout

- timestamp: 2026-11-17T01:59:10Z
- run_id: 43997894332
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-17T02:00:47Z
- run_id: 43998420704
- event: workflow_dispatch
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-17T15:45:17Z
- run_id: 44117560906
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-18T00:47:27Z
- run_id: 44210537009
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-18T15:25:10Z
- run_id: 44335010435
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-19T00:05:31Z
- run_id: 44425907024
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-19T15:30:10Z
- run_id: 44555252580
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-20T00:27:51Z
- run_id: 44645889169
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-20T15:08:10Z
- run_id: 44759987021
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-20T23:50:32Z
- run_id: 44839575734
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-21T06:24:01Z
- run_id: 44875204306
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-21T18:55:53Z
- run_id: 44938015696
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-22T05:54:44Z
- run_id: 44991304284
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-22T14:22:40Z
- run_id: 45032311182
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-22T23:27:36Z
- run_id: 45083199751
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-23T06:43:13Z
- run_id: 45125882915
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-23T23:39:25Z
- run_id: 45290411212
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-24T09:11:22Z
- run_id: 45362627906
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-24T22:09:09Z
- run_id: 45497937218
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-25T07:46:37Z
- run_id: 45570638173
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-25T21:25:24Z
- run_id: 45703998031
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-26T07:38:26Z
- run_id: 45776677606
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-26T21:13:01Z
- run_id: 45896324879
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-27T07:35:58Z
- run_id: 45959445916
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-27T20:56:01Z
- run_id: 46066707689
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-28T07:03:16Z
- run_id: 46119312771
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-28T19:46:26Z
- run_id: 46182740403
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-29T06:35:10Z
- run_id: 46234022905
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-29T20:12:10Z
- run_id: 46304970100
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-30T07:15:01Z
- run_id: 46372134521
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-01T01:32:00Z
- run_id: 46553872166
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-02T01:45:17Z
- run_id: 46789568713
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-03T06:41:53Z
- run_id: 47051881317
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-04T07:40:57Z
- run_id: 47290861561
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-04T20:33:59Z
- run_id: 47419456641
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-05T06:53:50Z
- run_id: 47491186524
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-05T20:09:31Z
- run_id: 47563472729
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-06T06:42:41Z
- run_id: 47619177480
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-06T20:09:31Z
- run_id: 47695584604
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-07T07:12:52Z
- run_id: 47769842088
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-08T01:38:13Z
- run_id: 47964080892
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-08T17:56:31Z
- run_id: 48123908883
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-09T03:30:26Z
- run_id: 48221246419
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-09T20:20:30Z
- run_id: 48395964590
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-10T13:50:47Z
- run_id: 48560597769
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-11T09:01:15Z
- run_id: 48749919155
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-12T05:32:24Z
- run_id: 48936639426
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-12T21:52:16Z
- run_id: 49030658161
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-13T12:34:53Z
- run_id: 49110061388
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-14T07:32:09Z
- run_id: 49235883835
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-15T09:49:35Z
- run_id: 49511620022
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-16T05:46:33Z
- run_id: 49728858923
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-16T16:55:20Z
- run_id: 49851864999
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-16T23:54:57Z
- run_id: 49935794344
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-17T05:15:06Z
- run_id: 49981964590
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-17T12:42:34Z
- run_id: 50054970819
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-17T21:55:27Z
- run_id: 50166760760
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-18T04:41:25Z
- run_id: 50226428776
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-18T12:17:25Z
- run_id: 50293330080
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-18T21:44:41Z
- run_id: 50394491071
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-19T04:33:52Z
- run_id: 50443848233
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-19T11:42:59Z
- run_id: 50483049917
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-19T16:46:28Z
- run_id: 50512915536
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-19T21:01:13Z
- run_id: 50539070468
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-20T04:20:34Z
- run_id: 50580135187
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-20T11:51:22Z
- run_id: 50621289258
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-20T17:03:10Z
- run_id: 50653974247
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-20T21:18:17Z
- run_id: 50681125226
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-21T04:49:14Z
- run_id: 50730591674
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-21T14:40:30Z
- run_id: 50824500391
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-22T00:14:26Z
- run_id: 50932857201
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-22T13:44:11Z
- run_id: 51072600140
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-22T22:52:20Z
- run_id: 51190894765
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-23T05:27:30Z
- run_id: 51256193679
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-23T13:25:01Z
- run_id: 51343048365
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-23T22:42:55Z
- run_id: 51455752039
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-24T05:30:47Z
- run_id: 51518111749
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-24T13:32:10Z
- run_id: 51595242399
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-24T22:37:17Z
- run_id: 51679492980
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-25T05:15:57Z
- run_id: 51730367454
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-25T13:22:22Z
- run_id: 51791565951
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-25T22:38:08Z
- run_id: 51858516801
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-26T05:14:20Z
- run_id: 51901451497
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-26T12:41:40Z
- run_id: 51949088633
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-26T21:34:10Z
- run_id: 52011792281
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-27T05:00:34Z
- run_id: 52059820122
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.
