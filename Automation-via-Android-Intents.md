Firefly Mobile supports adding data non-interactively via Android Broadcast Receivers. This allows users to leverage tools such as Tasker and ADB to create automation tasks. This is similar to [Cron jobs in Firefly III](https://firefly-iii.readthedocs.io/en/latest/installation/cronjob.html).

Current supported Receivers: 
- firefly.hisname.ADD_PIGGY_BANK
- firefly.hisname.ADD_BILL
- firefly.hisname.ADD_DEPOSIT
- firefly.hisname.ADD_WITHDRAW
- firefly.hisname.ADD_TRANSFER

The below examples will be using ADB. 

---
**To add piggy bank**
```
am broadcast -a firefly.hisname.ADD_PIGGY_BANK --es name 'An example piggy bank' --es accountId '1' --es targetAmount '1' --es startDate '2018-10-14' -n xyz.hisname.fireflyiii/.receiver.PiggyBankReceiver
```
Supported parameters:
- name
- accountId
- targetAmount
- currentAmount(Optional)
- startDate(Optional)
- endDate(Optional)
- notes(Optional)
---
**To add bills**
```
am broadcast -a firefly.hisname.ADD_BILL --es name 'An example bill' --es billMatch 'a rule to match, another rule to match' --es minAmount '1' --es maxAmount '2' --es billDate '2018-10-14' --es repeatFreq 'monthly' --es skip '0' --es currencyCode 'usd' --es notes 'a simple note' -n xyz.hisname.fireflyiii/.receiver.BillReceiver
```
Supported parameters:
- name
- billMatch
- minAmount
- maxAmount
- billDate
- repeatFreq
- skip
- currencyCode
- notes(Optional)

---
**To add deposits**
```
am broadcast -a firefly.hisname.ADD_DEPOSIT --es description 'An example deposit' --es date '2018-10-14' --es amount '1'
--es currency 'usd' --es destinationName 'your_destination_account' -n xyz.hisname.fireflyiii/.receiver.TransactionReceiver
```
Mandatory parameters:
- destinationName
- description
- date
- amount
- currency

Optional parameters: 
- tags
- categoryName
- interestDate
- bookDate
- processDate
- dueDate
- paymentDate
- invoiceDate
---
**To add withdrawal**
```
am broadcast -a firefly.hisname.ADD_WITHDRAW --es description 'An example withdrawal' --es date '2018-10-14' --es amount '1' --es currency 'usd' --es sourceName 'your_source_account' -n xyz.hisname.fireflyiii/.receiver.TransactionReceiver
```
Mandatory parameters:
- sourceName
- description
- date
- amount
- currency

Optional parameters: 
- tags
- billName
- budgetName
- categoryName
- interestDate
- bookDate
- processDate
- dueDate
- paymentDate
- invoiceDate

---
**To add transfer**
```
am broadcast -a firefly.hisname.ADD_TRANSFER --es description 'An example transfer' --es date '2018-10-14' --es amount '1' --es currency 'usd' --es sourceName 'your_source_account' --es destinationName 'your_destination_account' -n xyz.hisname.fireflyiii/.receiver.TransactionReceiver
```
Mandatory parameters:
- destinationName
- sourceName
- description
- date
- amount
- currency

Optional parameters: 
- piggyBankName
- tags
- categoryName
- interestDate
- bookDate
- processDate
- dueDate
- paymentDate
- invoiceDate
---

n.b. All date parameters must follow the `yyyy-mm-dd` format