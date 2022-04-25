# 1. Overview

綠界全方位金流 SDK for node.js。這不是官方 SDK 的 fork 改寫版本，而是根據官方 API 規格全新實作的版本。

<br />
<br />

## 特點

- 內建 TypeScript 支援
- 將綠界全方位金流服務按職責區分為 Merchant（特店）、Payment（付款方式）、Query（查詢）、Action（操作）等類別
- 使用 [yup](https://github.com/jquense/yup) 對 API 文件所列參數與相依條件進行防衛驗證
- 使用即時串流解碼對 response 進行剖析
- 自動選擇查詢或報表檔的編解碼方式
- Serverless (Lambda) friendly
- Node.js v8.0+

<br />
<br />

## 對應官方版本

- [綠界科技全方位金流介接技術文件](https://www.ecpay.com.tw/Service/API_Dwnld)
- 版本: V5.4.1
- 文件編號: gw_p100
- 發布日期: 2022-03-22

<br />
<br />

## 安裝

```
npm install --save node-ecpay-aio
```

<br />
<br />

# 2. 使用流程說說明

- **Step 1**: 建立特店（`merchant`）
- **Step 2**: 可以用特店建立
  - 付款方式: `payment`
  - 查詢: `query`
  - 操作: `action`
- **Step 3**:
  - 付款方式可以執行結帳: `await payment.checkout()`
  - 查詢可以執行讀取: `await query.read()`
  - 操作可以執行: `await action.execute()`

<br />

```
          Step 1           |               Step 2                  |           Step 3

                                                      +------------+
                             merchant.createPayment() |            |
                           +------------------------->|   payment  |--> await payment.checkout()
                           |                          |            |
                           |                          +------------+
                           |
                    +------------+                    +------------+
                    |            | .createQuery()     |            |
 new Merchant() --->|  merchant  |------------------->|   query    |--> await query.read()
                    |            |                    |            |
                    +------------+                    +------------+
                           |
                           |                          +------------+
                           |                          |            |
                           +------------------------->|   action   |--> await action.execute()
                             merchant.createAction()  |            |
                                                      +------------+
```

<br />
<br />

# 3. Merchant Class

代表**綠界特店**的 Class，其實例帶有工廠方法 `createPayment()`、`createQuery()`以及`createAction()` 可以產生特店的結帳、資料查詢與信用卡作業操作。

```ts
import { Merchant } from 'node-ecpay-aio';
```

<br />
<br />

## new Merchant(mode, config[, ecpayServiceUrls])

代表**綠界特店**的 Class。

<br />

### Arguments:

1. `mode` (_String_): `'Test' | 'Production'`，各表示特店使用的是測試環境或生產環境的 API。
2. `config` (_Object_): 特店的組態參數如下

   ```ts
   {
     /* 以下為必填參數 */
     MerchantID: '2000132',         // 特店編號
     HashKey: '5294y06JbISpM5x9',
     HashIV: 'v77hoKGq4kWxNNIS',
     ReturnURL: 'https://yourservice.com/foo/bar', // 收付款結果的hook
     /* 以下為可選參數 */
     // PlatformID: '', //  平台商才需填, 我們大部分都不是平台商
     // OrderResultURL: 'https://exmaple.com/foo/bar' ,  // 付款成功後, 導向哪個網頁
     // ClientBackURL: 'https://exmaple.com/foobar',     // 付款成功後, 導向綠界預設頁面, 其上
     // PeriodReturnURL: 'https://exmaple.com/foo/bar',  // 定期定額收款結果
     // PaymentInfoURL: 'https://exmaple.com/bar/foo',   // ATM, CVS, BARCODE
     // ClientRedirectURL: 'https://exmaple.com/bar/foo' // ATM, CVS, BARCODE
   }
   ```

3. `ecpayServiceUrls` (_Object_, optional): API 端點，

<br />

### Returns:

- (_Object_): merchant 實例

<br />

### Examples:

```ts
import { Merchant } from 'node-ecpay-aio';

const merchant = new Merchant('Test', {
  MerchantID: 'merchant-id',
  HashKey: 'test-merchant-hashkey',
  HashIV: 'test-merchant-hashiv',
  ReturnURL: 'https://api.test.com/our/hook',
});
```

<br />
<br />

## .createPayment(PaymentClass, baseParams, params)

建立付款方式的工廠方法。

<br />

### Arguments:

1. `PaymentClass` (_Class_): 為各種付款方式的 Class：
   - `CreditOneTimePayment`: 信用卡一次付清
   - `CreditDividePayment`: 信用卡分期付款
   - `CreditPeriodPayment`: 信用卡定期定額 (訂閱式收費)
   - `WebATMPayment`: WebATM 付款
   - `ATMPayment`: ATM 付款
   - `CVSPayment`: 超商代碼付款
   - `BARCODEPayment`: 超商條碼付款
   - `AndroidPayPayment`: Google Pay 付款。綠界目前暫時停止此服務，故使用本 SDK 產生 `AndroidPayPayment` 時會自動 throw Error。
2. `baseParams` (_Object_): 所有付款方式都需要填的基本參數

   ```ts
   {
     // 必填
     MerchantTradeNo: 'tn12345678',
     MerchantTradeDate: '2022/04/25 18:26:12',
     TotalAmount: 500,
     TradeDesc: '交易描述',
     ItemName: '商品名稱',
     // 以下選填
     Remark: '備註',
     NeedExtraPaidInfo: 'N', // 'N': 不要, 'Y': 要
     StoreID: '',
     ReturnURL: 'https://...',
     ClientBackURL: 'https://...',
     ItemURL: 'https://...',
     OrderResultURL: 'https://...',
     CustomField1: '自訂欄位1',
     CustomField2: '自訂欄位2',
     CustomField3: '自訂欄位3',
     CustomField4: '自訂欄位4',
   }
   ```

3. `params` (_Object_): 根據不同的 PaymentClass 付款方式，各自需要的獨特參數。分述於下方各種付款方式範例。

<br />

### Returns:

- (_Object_): payment 實例

<br />

### Examples (各種付款方式範例):

1.  信用卡一次付清 (`CreditOneTimePayment`)

    ```ts
    const baseParams: BasePaymentParams = {
      MerchantTradeNo: 'tn12345678',
      MerchantTradeDate: '2021/04/17 10:55:26',
      TotalAmount: 1000,
      TradeDesc: '交易描述',
      ItemName: '商品名稱',
    };

    const params: CreditOneTimePaymentParams = {
      // 皆為選填
      BindingCard: 0, // 0: 不記憶, 1: 記憶卡片
      MerchantMemberID: 'user0000001',
      Language: '',
      Redeem: 'Y',
      UnionPay: 2, //0 | 1 | 2 | 3 | 4 | 5;
    };

    const payment = merchant.createPayment(CreditOneTimePayment, baseParams, params);

    payment.checkout(/* 可選填發票 */);
    ```

2.  信用卡分期付款 (`CreditDividePayment`)

    ```ts
    const baseParams: BasePaymentParams = {
      /* 略 */
    };

    const extraParams: CreditDividePaymentParams = {
      // 必填
      CreditInstallment: '3', // '3' | '6' | '12' | '18' | '24' | '30N'
      // 選填
      BindingCard: 0,
      MerchantMemberID: 'user0000001',
      Language: '',
      Redeem: 'Y',
      UnionPay: 2,
    };

    const payment = merchant.createPayment(CreditDividePayment, baseParams, params);

    payment.checkout(/* 可選填發票 */);
    ```

3.  信用卡定期定額 (`CreditPeriodPayment`)

    ```ts
    const baseParams: BasePaymentParams = {
      /* 略 */
    };

    const params: CreditPeriodPaymentParams = {
      PeriodAmount: 500,
      PeriodType: 'M', // 'D' | 'M' | 'Y'
      Frequency: 1,
      ExecTimes: 10,
      // 皆為選填
      PeriodReturnURL: 'https://...',
      BindingCard: 0, // 0: 不記憶, 1: 記憶卡片
      MerchantMemberID: 'user0000001',
      Language: '',
      Redeem: 'Y',
      UnionPay: 2, //0 | 1 | 2 | 3 | 4 | 5;
    };

    const payment = merchant.createPayment(CreditPeriodPayment, baseParams, params);

    payment.checkout(/* 可選填發票 */);
    ```

4.  WebATM 付款 (`WebATMPayment`)

    ```ts
    const baseParams: BasePaymentParams = {
      /* 略 */
    };

    const params: WebATMPaymentParams = {
      /* 無參數, 請保持空物件*/
    };

    const payment = merchant.createPayment(WebATMPayment, baseParams, params);

    payment.checkout();
    ```

5.  ATMPayment 付款 (`ATMPayment`)

    ```ts
    const baseParams: BasePaymentParams = {
      /* 略 */
    };

    const params: ATMPaymentParams = {
      // 皆為可選
      ExpireDate: '2022/04/18',
      PaymentInfoURL: 'https://...',
      ClientRedirectURL: 'https://...',
    };

    const payment = merchant.createPayment(ATMPayment, baseParams, params);

    payment.checkout();
    ```

6.  超商代碼付款 (`CVSPayment`)

    ```ts
    const baseParams: BasePaymentParams = {
      /* 略 */
    };

    const params: CVSPaymentParams = {
      // 皆為可選
      StoreExpireDate: '2022/04/30',
      PaymentInfoURL: 'https://...',
      ClientRedirectURL: 'https://...',
      Desc_1: 'POS 機顯示條目 1',
      Desc_2: 'POS 機顯示條目 2',
      Desc_3: 'POS 機顯示條目 3',
      Desc_4: 'POS 機顯示條目 4',
    };

    const payment = merchant.createPayment(CVSPayment, baseParams, params);

    payment.checkout();
    ```

7.  超商條碼付款 (`BARCODEPayment`)

    ```ts
    const baseParams: BasePaymentParams = {
      /* 略 */
    };

    const extraParams: BARCODEPaymentParams = {
      // 皆為可選
      StoreExpireDate: '2022/04/30',
      PaymentInfoURL: 'https://...',
      ClientRedirectURL: 'https://...',
      Desc_1: 'POS 機顯示條目 1',
      Desc_2: 'POS 機顯示條目 2',
      Desc_3: 'POS 機顯示條目 3',
      Desc_4: 'POS 機顯示條目 4',
    };

    const payment = merchant.createPayment(BARCODEPayment, baseParams, params);

    payment.checkout();
    ```

8.  Android Pay (GooglePay) (`AndroidPayPayment`) - 綠界目前停止服務

    ```ts
    const baseParams: BasePaymentParams = {
      /* 略 */
    };

    const params: AndroidPayPaymentParams = {
      // 未有此服務, 無參數
    };

    const payment = merchant.createPayment(AndroidPayPayment, baseParams, params);

    payment.checkout();
    ```

9.  由使用者在付款頁面自選付款方式 (`ALLPayment`)

    ```ts
    const baseParams: BasePaymentParams = {
      /* 略 */
    };

    const params: ALLPaymentParams = {
      // 選填
      IgnorePayment: ['WebATM'],
      // 可以填寫前述 1~8 之設定
    };

    const payment = merchant.createPayment(AndroidPayPayment, baseParams, params);

    payment.checkout();
    ```

## .createQuery(QueryClass, params)

建立查詢的工廠方法。

### Arguments:

1. `QueryClass` (_Class_): 為各種查詢 Class：
   - `TradeInfoQuery`: 訂單資料查詢
   - `TradeV2Query`: 查詢信用卡單筆明細紀錄
   - `PaymentInfoQuery`: ATM/CVS/BARCODE 取號結果查詢
   - `CreditCardPeriodInfoQuery`: 信用卡定期定額訂單查詢
   - `TradeNoAioQuery`: 下載特店對帳媒體檔
   - `FundingReconDetail`: 下載信用卡撥款對帳資料檔
2. `params` (_Object_): 根據不同的 QueryClass 查詢方式，各自所需的獨特參數。分述於下方各種查詢範例。

### Returns:

- (_Object_): query 實例

### Examples (各種查詢範例):

1. 訂單資料查詢 (`TradeInfoQuery`)

   ```ts
   const query = merchant.createQuery(FundingReconDetailQuery, {
     PayDateType: 'fund',
     StartDate: '2021-04-12',
     EndDate: '2021-04-13',
   });

   const result = await query.read(); // {}
   ```

2. 查詢信用卡單筆明細紀錄 (`TradeV2Query`)

   ```ts

   ```

3. ATM/CVS/BARCODE 取號結果查詢 (`PaymentInfoQuery`)

   ```ts

   ```

4. 信用卡定期定額訂單查詢 (`CreditCardPeriodInfoQuery`)

   ```ts

   ```

5. 下載特店對帳媒體檔 (`TradeNoAioQuery`)

   ```ts

   ```

6. 下載信用卡撥款對帳資料檔 (`FundingReconDetail`)

   ```ts

   ```

## .createAction(ActionClass, params)

建立操作的工廠方法。

### Arguments:

1. `ActionClass` (_Class_): 為各種操作 Class：

   - `DoAction`: 信用卡請退款作業
   - `CreditCardPeriodAction`: 信用卡定期定額訂單作業

2. `params` (_Object_): 根據不同的 ActionClass 操作方式，各自所需的獨特參數。分述於下方各種操作範例。

### Returns:

- (_Object_): action 實例

### Examples (各種操作範例):

1. 信用卡請退款作業 (`DoAction`)

   ```ts
   const action = merchant.createAction(DoAction, {
     // 皆為必填
     MerchantTradeNo: 'tn12345678',
     TradeNo: '8811223388121'.
     Action: 'C' , // 'C' | 'R' | 'E' | 'N'
     TotalAmount: 500
   });

   const result = await action.execute(); // {}
   ```

2. 信用卡定期定額訂單作業 (`CreditCardPeriodAction`)

   ```ts
   const action = merchant.createAction(CreditCardPeriodAction, {
     // 皆為必填
     MerchantTradeNo: 'tn12345678',
     Action: 'ReAuth', // 'ReAuth' | 'Cancel';
   });

   const result = await action.execute(); // {}
   ```

<br />
<br />

# 4. Payment Class

## .checkout([invoice])

所有的 Payment Classes 都有 `.checkout()` 的結帳方法。
如果需要開立電子發票，請於結帳時帶入發票參數 `chekcout(invoice)`。如不開立發票，直接執行`checkout()`即可。

### Arguments:

1. `invoice` (_Object_, optional): 發票參數
   結帳時開立電子發票

### Returns:

- (_String_): html redirect post form

### Examples (各種操作範例):

1. 不開立電子發票

   ```ts
   payment.checkout();
   ```

2. 要開立電子發票

   ```ts
   const invoice: InvoiceParams = {
     RelateNumber: 'rl-no',
     TaxType: '1',
     Donation: '0',
     Print: '0',
     InvoiceItemName: 'item1|item2',
     InvoiceItemCount: '2|5',
     InvoiceItemWord: '台|張',
     InvoiceItemPrice: '100|50',
     InvoiceRemark: '測試發票備註',
     CustomerPhone: '0911111111',
   };

   payment.checkout(invoice);
   ```

<br />
<br />

# 5. Query Class

## .read()

所有的 Query Classes 都有 `.read()` 的查詢資料讀取方法。

### Arguments:

1. `invoice` (_Object_, optional): 發票參數
   結帳時開立電子發票

### Returns:

- (_Promise_): promise

### Examples (各種操作範例):

```ts
query.read();
```

<br />
<br />

# 6. Action Class

## .read()

所有的 Query Classes 都有 `.read()` 的查詢資料讀取方法。

### Arguments:

1. `invoice` (_Object_, optional): 發票參數
   結帳時開立電子發票

### Returns:

- (_Promise_): promise

### Examples (各種操作範例):

```ts
query.read();
```

## 使用情境示意

```ts
import { Merchant } from 'node-ecpay-aio';

// Step 1: 建立特店

const merchant = new Merchant(/* 特店設定參數 */);

// [使用情境一] Step 2: 特店建立 payment => Step 3: 結帳

const payment = merchant.createPayment(/* 付款參數 */);
const result = await payment.checkout(/* (選填)發票參數 */);

// [使用情境二] Step 2: 特店建立 query => Step 3: 執行查詢

const query = merchant.createQuery(/* 查詢參數 */);
const result = await query.read();

// [使用情境三] Step 2: 特店建立 action => Step 3: 執行操作

const action = merchant.createAction(/* 操作參數 */);
const result = await action.execute();
```

### 結帳範例

```ts
import { Merchant, CreditOneTimePayment } from 'node-ecpay-aio';

const merchant = new Merchant('Test', {
  MerchantID: 'merchant-id',
  HashKey: 'test-merchant-hashkey',
  HashIV: 'test-merchant-hashiv',
  ReturnURL: 'https://api.test.com/our/hook',
});

const creditCard = merchant.createPayment(CreditOneTimePayment, {});

// Pick one:
// 不開發票
// const htmlRedirectPostForm = await payment.checkout();
// 要開發票
const htmlRedirectPostForm = await creditCard.checkout({
  RelateNumber: 'order-123456',
  TaxType: '1',
  Donation: '0',
  Print: '0',
  InvoiceItemName: '鉛筆|橡皮擦',
  InvoiceItemCount: '10|2',
  InvoiceItemWord: '支|顆',
  InvoiceItemPrice: '12|18',
  DelayDay: 0,
});
```

### 查詢範例

```ts
import { Merchant, TradeInfoQuery } from 'node-ecpay-aio';

const merchant = new Merchant('Test', {
  MerchantID: 'merchant-id',
  HashKey: 'test-merchant-hashkey',
  HashIV: 'test-merchant-hashiv',
  ReturnURL: 'https://api.test.com/our/hook',
});

const tradeInfo = merchant.createQuery(TradeInfoQuery, {});
const result = await tradeInfo.read();
```

### 操作範例

```ts
import { Merchant, CreditCardPeriodAction } from 'node-ecpay-aio';

const merchant = new Merchant('Test', {
  MerchantID: 'merchant-id',
  HashKey: 'test-merchant-hashkey',
  HashIV: 'test-merchant-hashiv',
  ReturnURL: 'https://api.test.com/our/hook',
});

const creditReAtuh = merchant.createAction(CreditCardPeriodAction, {
   MerchantTradeNo: 'some-trade-no';
   Action: 'ReAuth'
});

const result = await creditReAtuh.execute();
```
