You can create a new Sephpa object by using:

```php
$creditTransferFile = new SephpaCreditTransfer(
	'Initiator Name',
	'MessageID-1234', 
	SephpaCreditTransfer::SEPA_PAIN_001_002_03
);
```

You have to input the initiator name, the unique message id and the version of the file. The message id have to be unique for all sepa files you hand over to your bank. This is one of the things Sephpa will not check for you. 

Currently supported credit transfer versions are:

```
SEPA_PAIN_001_002_03: Credit transfer version pain.001.002.03
SEPA_PAIN_001_003_03: Credit transfer version pain.001.003.03
```

If you don't know which version to choose, ask your bank which versions they do accept. Normally banks are not the fastest and so they will most likely accept the older one.

By default `checkAndSanitize`  is set to true, which means that Sephpa will check and sanitize every input it self and throw exceptions if something can not be sanitized. This sounds nagging but if you turn off this checks and just ignore the exceptions your bank will not accept the files. But it is **recommended** to check all inputs at input time (using [SepaUtilities](https://github.com/AbcAeffchen/SepaUtilities)) and then only add valid data. Then you can turn off `checkAndSanitize` to prevent double checking everything.

Once you created the SephpaCreditTransfer object, you can add a payment collection. You can add as many payment collections as you like.