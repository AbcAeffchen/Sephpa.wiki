## Sephpa object

```php
$directDebitFile = new SephpaCreditTransfer(
	'Crédit Société S.A.', 
	'2004180913-325562255',
	SephpaCreditTransfer::SEPA_PAIN_001_001_03
);
```

### Mandatory / Required parameters

| Parameter     | Description                   |
|:--------------|:------------------------------|
| initgPty / Nm | Initiating Party / Name       |
| msgId         | Message Identification        |
| -             | ISO 20022 XML Message version |

## Payment collection

```php
$creditTransferCollection = $creditTransferFile->addCollection([
	'pmtInfId'	=> 'B325562255',
	'dbtr'		=> 'Crédit Société S.A., 83 cours Roosevelt, 13009 Marseille',
	'iban'		=> 'FR2030003000502379126724C76'
]);
```

### Mandatory / Required parameters

| Parameter | Description                        |
|:----------|:-----------------------------------|
| pmtInfId  | Payment Information Identification |
| dbtr      | Debtor                             |
| iban      | IBAN                               |

### Optional parameters

| Parameter   | Description              |
|:------------|:-------------------------|
| bic         | BIC                      |
| ccy         | Currency                 |
| btchBookg   | Batch Booking            |
| reqdExctnDt | Requested Execution Date |
| ultmtDbtr   | Ultimate Debtor          |

## Payment data

```php
$directDebitCollection->addPayment([
	'pmtId' 	=> '511244325',
	'instdAmt' 	=> '15.0000',
	'cdtr' 		=> 'Danique Aaldenberg, Boerhaavelaan 7, 2500 DL Den Haag',
	'iban' 		=> 'NL24ABNA8214484995'
]);
```

### Mandatory / Required parameters

| Parameter | Description            |
|:----------|:-----------------------|
| pmtId     | Payment Identification |
| instdAmt  | Instructed Amount      |
| iban      | IBAN                   |
| cdtr      | Creditor               |

### Optional parameters

| Parameter | Description            |
|:----------|:-----------------------|
| bic       | BIC                    |
| ultmtDbtr | Ultimate Debtor        |
| ultmtCdtr | Ultimate Creditor      |
| rmtInf    | Remittance Information |
| purp      | Purpose                |
