Generate TAP output by running assertions in your tests. OmnisTAP offers a variety of assertions that ultimately call `$pass()` or `$fail()`. However, using specific assertions can save code in your tests and improve readability.

Every assertion allows for a description, noted as `pcDescription` in the list below. Use this description to provide an explanation for what it is the assertion covers.

## Basic
* `ioTAP.$pass(pcDescription)` generates `ok` output
* `ioTAP.$fail(pcDescription)` generates `not ok` output
* `ioTAP.$ok(pbExpression, pcDescription)` generates `ok` when `pbExpression` evaluates to `kTrue`
* `ioTAP.$notok(pbExpression, pcDescription)` generates `ok` when `pbExpression` evaluates to `kFalse`

## Messages
* `ioTAP.$diag(pcDescription)` generates diagnostic output beginning with `# [pcDescription]` 
* `$cinst.$when(pcCondition)` generates diagnostic output beginning with `# When [pcCondition]` and also groups TAP output in the IDE OmnisTAP window 

## Equality
* `ioTAP.$is_char(pcHave,pcWant,pcDescription)` generates `ok` when `pcHave` is equal to `pcWant` as character strings
* `ioTAP.$is_date(pdHave,pdWant,pcDescription)` generates `ok` when `pdHave` is equal to `pdWant` as date time (#FDT) values
* `ioTAP.$is_number(pnHave,pnWant,pcDescription)` generates `ok` when `pnHave` is equal to `pnWant` as floating dp values
* `ioTAP.$is_boolean(pbHave,pbWant,pcDescription)` generates `ok` when `pbHave` is equal to `pbWant`
* `ioTAP.$is_binary(pbnHave,pbnWant,pcDescription)` generates `ok` when `pbnHave` is equal to `pbnWant` using bincompare()
* `ioTAP.$is_list(pflHave,pflWant,pcDescription,pbTestSmartList)` generates `ok` when `pflHave` is equal to `pflWant` using these criteria
  * `$colcount` matches
  * `$linecount` matches
  * `$selected` matches on all lines
  * If `pbTestSmartList` is `kTrue`, then `$smartlist` matches
  * For each line and each column the values must match using the appropriate `ioTAP.$is_[type]` assertion for that column type
 * `ioTAP.$is_row(pfrHave,pfrWant,pcDescription)` generates `ok` when `pfrHave` is equal to `pfrWant` by casting the rows to lists and comparing them using `$is_list()`
* `ioTAP.$is_smartlist(pflHave,pflWant,pcDescription)` generates `ok` when `pflHave` is equal to `pflWant` using `$is_list()` and setting `pbTestSmartList` to `kTrue`
* `ioTAP.$is_time(pdHave,pdWant,pcDescription)` generates `ok` when `pdHave` is equal to `pdWant` as time values
* `ioTAP.$is_itemref(pirHave,pirWant,pcDescription)` generates `ok` when `pirHave` is equal to `pirWant`
* `ioTAP.$is_objectref(porHave,porWant,pcDescription)` generates `ok` when `porHave` is equal to `porWant`

## Inequality

## Matching
* $contains
* $doesnotcontain
* $isnumber
* $isnotnumber
* $ispositive
* $isnotpositive
* $isnegative
* $isnotnegative

## Clear and null

## Class introspection

## File system

## Xomps