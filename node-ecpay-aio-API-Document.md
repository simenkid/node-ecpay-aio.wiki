<a name="Overview"></a>
## 1. Overview  

綠界全方位金流 SDK for node.js。這不是官方 SDK 的 fork 改寫版本，而是根據官方 API 規格全新實作的版本。

### 特點

- 內建 TypeScript 支援
- 將綠界全方位金流服務按職責區分為 Merchant（特店）、Payment（付款方式）、Query（查詢）、Action（操作）等類別
- 使用 [yup](https://github.com/jquense/yup) 對 API 文件所列參數與相依條件進行防衛驗證
- 使用即時串流解碼對 response 進行剖析
- 自動選擇查詢或報表檔的編解碼方式
- Serverless (Lambda) friendly
- Node.js v8.0+

### 對應官方版本

- [綠界科技全方位金流介接技術文件](https://www.ecpay.com.tw/Service/API_Dwnld)
- 版本: V5.4.1
- 文件編號: gw_p100
- 發布日期: 2022-03-22

<a name="Flow"></a>
## 2. 使用流程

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

**Step 1** 建立特店

```ts
const merchant = new Merchant(/* 特店設定參數 */);
```

**Step 2** 特店可以**建立**付款方式、查詢或操作

- 建立付款方式

  ```ts
  const payment = merchant.createPayment(/* 付款參數 */);
  ```

- 建立查詢
  ```ts
  const query = merchant.createQuery(/* 查詢參數 */);
  ```
- 建立操作
  ```ts
  const action = merchant.createAction(/* 操作參數 */);
  ```

**Step 3** **執行**結帳、查詢或操作

- 結帳（結帳時可傳入發票參數順便開立電子發票，沒傳表示不開立）

  ```ts
  const result = await payment.checkout(/* 選填發票參數 */);
  ```

- 執行查詢

  ```ts
  const result = await query.read();
  ```

- 執行操作:

  ```ts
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

# Merchant

## Merchant(mode, config[, ecpayServiceUrls])

- 綠界特店
- mode: `'Test' | 'Production'`
- config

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

```ts
import { Merchant } from 'node-ecpay-aio';

const merchant = new Merchant('Test', {
  MerchantID: 'merchant-id',
  HashKey: 'test-merchant-hashkey',
  HashIV: 'test-merchant-hashiv',
  ReturnURL: 'https://api.test.com/our/hook',
});
```

## Factory

## Merchant.createPayment(SubClass, baseParams, params)

`SubClass` 為各種付款方式，包含有

- `CreditOneTimePayment`: 信用卡一次付清
- `CreditDividePayment`: 信用卡分期付款
- `CreditPeriodPayment`: 信用卡定期定額 (訂閱式收費)
- `WebATMPayment`: WebATM 付款
- `ATMPayment`: ATM 付款
- `CVSPayment`: 超商代碼付款
- `BARCODEPayment`: 超商條碼付款
- `AndroidPayPayment`: Google Pay 付款。暫不支援，因綠界目前停止此服務，使用本 SDK 產生 `AndroidPayPayment` 時會自動 throw Error。

### 各種付款方式範例

1. 信用卡一次付清 (`CreditOneTimePayment`)

```ts
const baseParams: BasePaymentParams = {
  MerchantTradeNo: 'trade-no',
  MerchantTradeDate: '2021/04/17 10:55:26',
  TotalAmount: 1000,
  TradeDesc: 'test trade description',
  ItemName: 'test item name',
};

const extraParams: CreditOneTimePaymentParams = {};

const payment = merchant.createPayment(CreditOneTimePayment, baseParams, extraParams);

payment.checkout();
```

2. 信用卡分期付款 (`CreditDividePayment`)

```ts
const baseParams: BasePaymentParams = {
  /* 略 */
};

const extraParams: CreditDividePaymentParams = {};

const payment = merchant.createPayment(CreditDividePayment, baseParams, extraParams);

payment.checkout();
```

3. 信用卡定期定額 (`CreditPeriodPayment`)

```ts
const baseParams: BasePaymentParams = {
  /* 略 */
};

const extraParams: CreditPeriodPaymentParams = {};

const payment = merchant.createPayment(CreditPeriodPayment, baseParams, extraParams);

payment.checkout();
```

4. WebATM 付款 (`WebATMPayment`)

```ts
const baseParams: BasePaymentParams = {
  /* 略 */
};

const extraParams: CreditPeriodPaymentParams = {};

const payment = merchant.createPayment(CreditPeriodPayment, baseParams, extraParams);

payment.checkout();
```

5. ATMPayment 付款 (`ATMPayment`)

```ts
const baseParams: BasePaymentParams = {
  /* 略 */
};

const extraParams: CreditPeriodPaymentParams = {};

const payment = merchant.createPayment(CreditPeriodPayment, baseParams, extraParams);

payment.checkout();
```

6. 超商代碼付款 (`CVSPayment`)

```ts
const baseParams: BasePaymentParams = {
  /* 略 */
};

const extraParams: CreditPeriodPaymentParams = {};

const payment = merchant.createPayment(CreditPeriodPayment, baseParams, extraParams);

payment.checkout();
```

7. 超商條碼付款 (`BARCODEPayment`)

```ts
const baseParams: BasePaymentParams = {
  /* 略 */
};

const extraParams: CreditPeriodPaymentParams = {};

const payment = merchant.createPayment(CreditPeriodPayment, baseParams, extraParams);

payment.checkout();
```

## Merchant.createQuery(SubClass, params)

SubClass: `TradeInfoQuery | CreditCardPeriodInfoQuery | TradeNoAioQuery | TradeV2Query | FundingReconDetail| PaymentInfoQuery`

```ts
const query = merchant.createQuery(FundingReconDetailQuery, {
  PayDateType: 'fund',
  StartDate: '2021-04-12',
  EndDate: '2021-04-13',
});

const result = await query.read(); // {}
```

## Merchant.createAction(SubClass, params)

SubClass: `CreditCardPeriodAction|DoAction`

```ts
const action = merchant.createAction(DoAction, _params);
const result = await action.execute(); // {}
```

## Payment.checkout([invoice])

如果需要開立電子發票，請於結帳時帶入發票參數 `chekcout(invoice)`。如不開立發票，直接執行`checkout()`即可。

結帳時開立電子發票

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

不開立電子發票

```ts
payment.checkout();
```
