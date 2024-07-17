<div align="center">
<b>HELLO USER</b><br>
Welcome to VFormOOPAPI's Wiki!!, <br>
We will show you how to use it
</div>

## What is this?
- This is a menu virion created and developed by [VennDev](https://github.com/VennDev)
- It is similar to `FormAPI` in that there are *3 types* of menus, which are:
> - [Normal Menu](https://github.com/ClickedTran/VFormOOPAPI/wiki/Normal-Form)
> - [Custom Menu](https://github.com/ClickedTran/VFormOOPAPI/wiki/Custom-Form)
> - [Modal Menu](https://github.com/ClickedTran/VFormOOPAPI/wiki/Modal-Form)
- And of course, each type will have different roles and uses, click on each type to learn how it operates or you can see [how to create custom menu at config](https://github.com/ClickedTran/VFormOOPAPI/wiki/Create-a-quick-feature-in-Config.yml)

## Code in onEnable()
```php
...
use venndev\vapm\VapmPMMP;

public function onEnable() : void{
 VapmPMMP::init($this);
}
```
- Note: if you do not add `VapmPMMP::init($this)` to `onEnable()` then your chance of failure is up to _**99.99%**_
- In the latest version of VFormOOPAPI, you need to use `YourClass::getInstance($player)->send()` instead of `YourClass::send($player)`