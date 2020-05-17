## Sephpa object

```php
$directDebitFile = new SephpaDirectDebit(
	'Crédit Société S.A.', 
	'2004180913-325562255',
	SephpaDirectDebit::SEPA_PAIN_008_001_02
);
```

### Mandatory / Required parameters

| Parameter     | Description                   |
|:--------------|:------------------------------|
| InitgPty / Nm | Initiating Party / Name       |
| MsgId         | Message Identification        |
| -             | ISO 20022 XML Message version |

## Payment collection

```php
$directDebitCollection = $directDebitFile->addCollection(
	array(
		'pmtInfId'		=> 'B325562255',
		'lclInstrm'		=> SepaUtilities::LOCAL_INSTRUMENT_CORE_DIRECT_DEBIT,
		'seqTp'			=> SepaUtilities::SEQUENCE_TYPE_RECURRING,
		'cdtr'			=> 'Crédit Société S.A., 83 cours Roosevelt, 13009 Marseille',
		'iban'			=> 'FR2030003000502379126724C76',
		'bic'			=> 'ACCLFRP1XXX',
		'ci'			=> 'FR53ZZZ05112443226'
	)
);
```

### Mandatory / Required parameters

| Parameter | Description                        |
|:----------|:-----------------------------------|
| pmtInfId  | Payment Information Identification |
| lclInstrm | Local Instrument                   |
| seqTp     | Sequence Type                      |
| cdtr      | Creditor                           |
| iban      | IBAN                               |
| ci        | Creditor Identifier                |

### Optional parameters

| Parameter    | Description               |
|:-------------|:--------------------------|
| bic          | BIC                       |
| ccy          | Currency                  |
| btchBookg    | Batch Booking             |
| ultmtCdtr    | Ultimate Creditor         |
| reqdColltnDt | Requested Collection Date |

## Payment data

```php
$directDebitCollection->addPayment(
	array(
		'pmtId' 		=> '511244325',
		'instdAmt' 		=> '15.0000',
		'mndtId' 		=> 'M512346588NL',
		'dtOfSgntr' 	=> '2016-06-09',
		'bic' 			=> 'NOTAVAIL',
		'dbtr' 			=> 'Danique Aaldenberg, Boerhaavelaan 7, 2500 DL Den Haag',
		'iban' 			=> 'NL24ABNA8214484995'
	)
);
```

### Mandatory / Required parameters

| Parameter | Description            |
|:----------|:-----------------------|
| pmtId     | Payment Identification |
| instdAmt  | Instructed Amount      |
| mndtId    | Mandate Identification |
| dtOfSgntr | Date Of Signature      |
| dbtr      | Debtor                 |
| iban      | IBAN                   |

### Optional parameters

| Parameter           | Description                                              |
|:--------------------|:---------------------------------------------------------|
| bic                 | BIC                                                      |
| amdmntInd           | Amendment Indicator                                      |
| ultmtDbtr           | Ultimate Debtor                                          |
| rmtInf              | Remittance Information                                   |
| orgnlMndtId         | Original Mandate Identification                          |
| orgnlCdtrSchmeId_nm | Original Creditor Scheme Identification / Name           |
| orgnlCdtrSchmeId_id | Original Creditor Scheme Identification / Identification |
| orgnlDbtrAcct_iban  | Original Debtor Account / IBAN                           |
| orgnlDbtrAgt        | Original Debtor Agent                                    |
