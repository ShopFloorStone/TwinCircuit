# TwinCircuit · X Layer TapeOut Accelerate

TwinCircuit helps electronics manufacturers and independent test teams hand off unfinished work across factories while keeping one acceptance specification and one review trail. Capacity bookings, completed batches and the rule version stay attached to the order.

## TwinCircuit 1.5.0

[Try the live demo](https://twincircuit.online/) · [Check a delivery report](https://twincircuit.online/verify/) · [Download the reviewer package](./TwinCircuit-review-app.zip)

The homepage now offers a 60-second interactive handoff. The [83-second video](https://twincircuit.online/demo/en/) documents the earlier prototype.

| Workflow | What's new |
| --- | --- |
| Recover a rejected batch | Rebook the affected units at the original or another compatible factory. The original review stays in the order history. |
| Review external measurements | Enter measured values or import the order's UTF-8 CSV. A second reviewer checks each external batch. |
| Deliver to a customer | Download a single-order JSON report or print it to PDF. The browser checks the file digest, quantities and frozen circuit locally. |
| Collect eight readings | Each measurement run binds one device, order, reservation, workpiece and specification. |

This update follows the original event submission. Local regression covered 138 application tests and 28 gateway tests. The release test used simulated devices and a local EVM. A report's internal checks alone cannot authenticate the sender or certify a physical part.

## Review the workflow

1. Select **Play handoff demo** on the English homepage. Watch order TC-024 assign 60 units to factory A and 40 to factory B. No account or wallet is needed.
2. Factory A completes 40 units, then stops. Factory B takes over the 20 remaining units and finishes with 60 in total. Pause or take over to inspect an individual batch.
3. Open the final report and download the customer JSON. Select the file on the [verification page](https://twincircuit.online/verify/) to replay the 800 simulated vector results locally.

## Run the full application locally

Extract [TwinCircuit-review-app.zip](./TwinCircuit-review-app.zip) and run the following command in the extracted directory with Node.js 24.15 or newer. The website has no installation dependencies.

~~~sh
node server.mjs
~~~

Open [the local website](http://127.0.0.1:4173/) and select **Play handoff demo**. The package includes the server, browser UI, the two factory illustrations, demo video, gateway, firmware source, escrow contract and regression tests. Optional guides, extra illustrations and prebuilt firmware can be restored from the project website using `node review-assets.mjs`. The script verifies each file against its SHA-256 digest.

[English guide](https://twincircuit.online/guide/en/) · [中文指南](https://twincircuit.online/guide/)

## Reproduce the TapeOut integration

The application compiles digital acceptance rules to TapeOut-compatible NAND netlists. It reads a registered TapeOut processor on X Layer mainnet and compares each circuit output with local replay. TC-IC/0.1 defines a first-article readiness rule, two measurement dispositions and a process-license eligibility rule.

From the repository root, use Node.js 24.15 or newer.

```sh
node review.mjs
node review.mjs --xlayer
```

The first command checks the published artifact digest and replays all 96 vectors across four profiles offline. The second command also reads the existing public reference circuit and checks all four two-input NAND combinations at one block. The X Layer network ID is 196 and the reference Circuit ID is 2. The commands only read data.

[TC-IC/0.1 public draft](https://twincircuit.online/standard/en/) · [TapeOut integration guide](https://twincircuit.online/guide/en/developer-and-chain/) · [Reference processor on X Layer](https://web3.okx.com/explorer/x-layer/address/0x839bdd6fa7a66416a609a735e11de5411b98574e)

## What we built during the event

- **November 19, 2026** Public prototype, bilingual workflow demo and TC-IC/0.1 draft with reproducible vectors.
- **November 26, 2026** Reusable factory specification templates, concurrent order-handling improvements and deployment of the BEM escrow contract to X Layer mainnet.

The simulation, physical bench, existing TapeOut circuit and escrow deployment are distinct evidence. Physical acceptance requires an independent review. The project’s TFT and TC-IC application netlists are available for local replay, with their mainnet publication still pending in the project records. The public prototype report records zero customer PLC deployments and zero live mainnet payments.

[Prototype evidence](https://twincircuit.online/whitepaper/en/#chapter-10) · [Escrow deployment transaction](https://web3.okx.com/explorer/x-layer/tx/0xf99600fd97644380a4c5ed18acf6a882144e199f2302f42b0c769eca1a3f929f)

## 中文简介

TwinCircuit 让多家工厂按同一版规格承接、转交和验收检测工单。点击首页「体验双厂转单」，约一分钟即可看到 A 厂停机后，B 厂接手 20 件，双方合计完成 100 件检测。

1.5 支持按原件号安排复测、导入 CSV 并独立审核、按订单交付客户报告，以及把设备读回绑定到同一工件和检测轮次。下载客户版 JSON 后可在[核验页](https://twincircuit.online/verify/)本地复算。核验通过仅说明文件内容和规则一致，实物质量仍需现场确认。

解压评审包后使用 Node.js 24.15 或更新版本运行 `node server.mjs`。升级旧实例前请备份数据库，未绑定轮次的历史读回需要重新采集。包内 `docs/V1.5.md` 和 `docs/TESTS-1.5.md` 说明本版操作及测试范围。
