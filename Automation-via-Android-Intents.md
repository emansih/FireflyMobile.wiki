Firefly Mobile supports adding data non-interactively via Android Intents. This allows users to leverage tools such as Tasker, ADB to create automation tasks. 

Current supported Intent: 
- firefly.hisname.ADD_PIGGY_BANK
- firefly.hisname.ADD_BILL
- firefly.hisname.ADD_DEPOSIT
- firefly.hisname.ADD_WITHDRAW
- firefly.hisname.ADD_TRANSFER

The below examples will be using ADB. 

**To add piggy bank**
```
am broadcast -a firefly.hisname.ADD_PIGGY_BANK --es name 'An example piggy bank' --es accountId '1' --es targetAmount '1' --es startDate '2018-10-14' -n xyz.hisname.fireflyiii/.GenericReceiver
```

**To add bills**
```
am broadcast -a firefly.hisname.ADD_BILL --es name 'An example bill' --es billMatch 'a rule to match, another rule to match' --es minAmount '1' --es maxAmount '2' --es billDate '2018-10-14' --es repeatFreq 'monthly' --es skip '0' --es currencyCode 'usd' --es notes 'a simple note' -n xyz.hisname.fireflyiii/.GenericReceiver
```
NB `notes` parameter is optional

**To add deposits**
```
am broadcast -a firefly.hisname.ADD_DEPOSIT --es description 'An example deposit' --es date '2018-10-14' --es amount '1'
--es currency 'usd' --es destinationName 'your_destination_account' -n xyz.hisname.fireflyiii/.GenericReceiver
```

**To add withdrawal**
```
am broadcast -a firefly.hisname.ADD_WITHDRAW --es description 'An example withdrawal' --es date '2018-10-14' --es amount '1' --es currency 'usd' --es sourceName 'your_source_account' -n xyz.hisname.fireflyiii/.GenericReceiver
```

**To add transfer**
```
am broadcast -a firefly.hisname.ADD_TRANSFER --es description 'An example transfer' --es date '2018-10-14' --es amount '1' --es currency 'usd' --es sourceName 'your_source_account' --es destinationName 'your_destination_account' -n xyz.hisname.fireflyiii/.GenericReceiver
```