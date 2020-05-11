Direct debits work the same way as credit transfers, but they have little different inputs.

```php
$directDebitFile = new SephpaDirectDebit(
	'Initiator Name', 
	'MessageID-1235', 
	SephpaDirectDebit::SEPA_PAIN_008_002_02
);

$directDebitCollection = $directDebitFile->addCollection([

	// required information about the creditor
	'pmtInfId'      => 'PaymentID-1235',        // ID of the payment collection
	'lclInstrm'     => SepaUtilities::LOCAL_INSTRUMENT_CORE_DIRECT_DEBIT,
	'seqTp'         => SepaUtilities::SEQUENCE_TYPE_RECURRING,
	'cdtr'          => 'Name of Creditor',      // (max 70 characters)
	'iban'          => 'DE87200500001234567890',// IBAN of the Creditor
	'bic'           => 'BELADEBEXXX',           // BIC of the Creditor
	'ci'            => 'DE98ZZZ09999999999',    // Creditor-Identifier
	
	// optional
	'ccy'           => 'EUR',                   // Currency. Default is 'EUR'
	'btchBookg'     => 'true',                  // BatchBooking, only 'true' or 'false'
	//'ctgyPurp'      => ,                      // Do not use this if you not know how. For further information read the SEPA documentation
	'ultmtCdtr'     => 'Ultimate Creditor Name',// just an information, this do not affect the payment (max 70 characters)
	'reqdColltnDt'  => '2013-11-25'             // Requested Collection Date: YYYY-MM-DD
]);

$directDebitCollection->addPayment([
	
	// required information about the debtor
	'pmtId'         => 'TransferID-1235-1',     // ID of the payment (EndToEndId)
	'instdAmt'      => 2.34,                    // amount
	'mndtId'        => 'Mandate-Id',            // Mandate ID
	'dtOfSgntr'     => '2010-04-12',            // Date of signature
	'bic'           => 'BELADEBEXXX',           // BIC of the Debtor
	'dbtr'          => 'Name of Debtor',        // (max 70 characters)
	'iban'          => 'DE87200500001234567890',// IBAN of the Debtor
	
	// optional
	'amdmntInd'     => 'false',                 // Did the mandate change
	'elctrncSgntr'  => 'test',                  // do not use this if there is a paper-based mandate
	'ultmtDbtr'     => 'Ultimate Debtor Name',  // just an information, this do not affect the payment (max 70 characters)
	//'purp'        => ,                        // Do not use this if you not know how. For further information read the SEPA documentation
	'rmtInf'        => 'Remittance Information',// unstructured information about the remittance (max 140 characters)
	// only use this if 'amdmntInd' is 'true'. at least one must be used
	'orgnlMndtId'           => 'Original-Mandat-ID',
	'orgnlCdtrSchmeId_nm'   => 'Creditor-Identifier Name',
	'orgnlCdtrSchmeId_id'   => 'DE98AAA09999999999',
	'orgnlDbtrAcct_iban'    => 'DE87200500001234567890',// Original Debtor Account
	'orgnlDbtrAgt'          => 'SMNDA'          // only 'SMNDA' allowed if used
]);
```

> Note: With pain.008.001.02 the key orgnlDbtrAgt is no longer available. It got replaced with orgnlDbtrAgt_bic and you can input the old BIC. But in general it looks like you just can omit both orgnlDbtrAcct_iban and orgnlDbtrAgt_bic and it should work.