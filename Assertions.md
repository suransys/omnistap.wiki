

<!-- toc -->

- [Overview](#overview)
- [Basic](#basic)
- [Messages](#messages)
- [Equality](#equality)
- [Inequality](#inequality)
- [Matching](#matching)
- [Clear and null](#clear-and-null)
- [File system](#file-system)
- [Class introspection](#class-introspection)
- [Xcomps](#xcomps)

<!-- tocstop -->

## Overview
Generate TAP output by running assertions in your tests. OmnisTAP offers a variety of assertions that ultimately call `$pass()` or `$fail()`. However, using specific assertions can save code in your tests and improve readability.

Every assertion allows for a description, noted as `pcDescription` in the list below. Use this description to provide an explanation for what it is the assertion covers.

## Basic
* `ioTAP.$pass(pcDescription)` generates `ok` output
* `ioTAP.$fail(pcDescription)` generates `not ok` output
* `ioTAP.$ok(pbExpression, pcDescription)` generates `ok` when `pbExpression` evaluates to `kTrue`
* `ioTAP.$notok(pbExpression, pcDescription)` generates `ok` when `pbExpression` evaluates to `kFalse`

## Messages
* `ioTAP.$diag(pcDescription)` generates diagnostic output beginning with `# [pcDescription]` 
* `$cinst.$when(pcCondition)` generates diagnostic output beginning with `# When [pcCondition]` and groups TAP output in the IDE OmnisTAP window 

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
* `ioTAP.$isnt_char(pcHave,pcWant,pcDescription)` generates `ok` when `pcHave` is not equal to `pcWant` as character strings
* `ioTAP.$isnt_date(pdHave,pdWant,pcDescription)` generates `ok` when `pdHave` is not equal to `pdWant` as date time (#FDT) values
* `ioTAP.$isnt_number(pnHave,pnWant,pcDescription)` generates `ok` when `pnHave` is not equal to `pnWant` as floating dp values
* `ioTAP.$isnt_boolean(pbHave,pbWant,pcDescription)` generates `ok` when `pbHave` is not equal to `pbWant`

## Matching
* `ioTAP.$contains(pcHave,pcWant,pcDescription)` generates `ok` when `pcHave` is contained by `pcWant` using `pos()`
* `ioTAP.$doesnotcontain(pcHave,pcWant,pcDescription)` generates `ok` when `pcHave` is not contained by `pcWant` using `pos()`
* `ioTAP.$isnumber(pcHave,pcDescription)` generates `ok` when `pcHave` is a number using `isnumber()`
* `ioTAP.$isnotnumber(pcHave,pcDescription)` generates `ok` when `pcHave` is not a number using `isnumber()`
* `ioTAP.$ispositive(pnHave,pcDescription)` generates `ok` when `pnHave` is greater than 0
* `ioTAP.$isnotpositive(pnHave,pcDescription)` generates `ok` when `pnHave` is less than or equal than 0
* `ioTAP.$isnegative(pnHave,pcDescription)` generates `ok` when `pnHave` is less than 0
* `ioTAP.$isnotnegative(pnHave,pcDescription)` generates `ok` when `pnHave` is greater than or equal to 0

## Clear and null
* `ioTAP.$isclear(pfHave,pcDescription)` generates `ok` when `pfHave`, passed by reference, is clear using `isclear()`
* `ioTAP.$isnotclear(pfHave,pcDescription)` generates `ok` when `pfHave`, passed by reference, is not clear using `isclear()`
* `ioTAP.$isnull(pfHave,pcDescription)` generates `ok` when `pfHave`, passed by reference, is null using `isnull()`
* `ioTAP.$isnotnull(pfHave,pcDescription)` generates `ok` when `pfHave`, passed by reference, is not null using `isnull()` 

## File system
* `ioTAP.$fileexists(pcFilePath,pcDescription)` generates `ok` when a file exists at `pcFilePath`
* `ioTAP.$filedoesntexist(pcFilePath,pcDescription)` generates `ok` when a file does not exist at `pcFilePath`

## Class introspection
* `ioTAP.$hasclass(pcLibraryName,pcClassName,pcDescription)` generates `ok` when there is a class named `pcClassName` in the library named `pcLibraryName`
* `ioTAP.$hasntclass(pcLibraryName,pcClassName,pcDescription)` generates `ok` when there is not a class named `pcClassName` in the library named `pcLibraryName`
* `ioTAP.$hasmethod(pcLibraryName,pcClassName,pcMethodName,pcDescription)` generates `ok` when there is a class method named `pcMethodName` on a class named `pcClassName` in the library named `pcLibraryName`
* `ioTAP.$hasntmethod(pcLibraryName,pcClassName,pcMethodName,pcDescription)` generates `ok` when there is a not class method named `pcMethodName` on a class named `pcClassName` in the library named `pcLibraryName`
* `ioTAP.$hasparam(pcLibraryName,pcClassName,pcMethodName,pcParamName,pcDescription)` generates `ok` when there is a parameter named `pcParamName` for a class method named `pcMethodName` on a class named `pcClassName` in the library named `pcLibraryName`
* `ioTAP.$hasntparam(pcLibraryName,pcClassName,pcMethodName,pcParamName,pcDescription)` generates `ok` when there is not a parameter named `pcParamName` for a class method named `pcMethodName` on a class named `pcClassName` in the library named `pcLibraryName`
* `ioTAP.$hasparamnumber(pcLibraryName,pcClassName,pcMethodName,pcParamName,pnParam,pcDescription)` generates `ok` when the parameter named `pcParamName` is number `pnParam` for a class method named `pcMethodName` on a class named `pcClassName` in the library named `pcLibraryName`
* `ioTAP.$hasntparamnumber(pcLibraryName,pcClassName,pcMethodName,pcParamName,pnParam,pcDescription)` generates `ok` when the parameter named `pcParamName` is not number `pnParam` for a class method named `pcMethodName` on a class named `pcClassName` in the library named `pcLibraryName`
* `ioTAP.$libopen(pcLibraryName,pcDescription)` generates `ok` when there is a library open named `pcLibraryName`
* `ioTAP.$libnotopen(pcLibraryName,pcDescription)` returns `ok` when there is not a library open named `pcLibraryName`
* `ioTAP.$hasobj(pcLibraryName,pcClassName,pcObjName,pcDescription)` generates `ok` when there is an entry in the top-level `$objs` group with the name `pcObjName` on the class with the name `pcClassName` in the library with the name `pcLibraryName`
* `ioTAP.$hasntobj(pcLibraryName,pcClassName,pcObjName,pcDescription)` generates `ok` when there is not an entry in the top-level `$objs` group with the name `pcObjName` on the class with the name `pcClassName` in the library with the name `pcLibraryName`

## Xcomps
* `ioTAP.$xcompexists(pcXcompName,pcDescription)` generates `ok` when there is a xcomp loaded with the name `pcXcompName`