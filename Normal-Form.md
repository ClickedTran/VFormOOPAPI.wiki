According to the introduction at [HOME](https://github.com/ClickedTran/VFormOOPAPI/wiki), this is the first menu type of the three, and is also the easiest menu to make

Its implementation steps will be as follows:
### Example Code:
```php
use pocketmine\player\Player;

use venndev\vformoopapi\Form;
use venndev\vformoopapi\attributes\VForm;
use venndev\vformoopapi\attributes\normal\VButton;
use vennvdev\vformoopapi\utils\TypeForm;

#[VForm(
  title: "Your Menu Title",
  type: TypeForm::NORMAL_FORM,
  content: "Your Menu Content"
)]
final class YourClass extends Form{
  
  public function __construct(Player $player){
   parent::__construct($player);
  }

  #[VButton(
    text: "Your Text", //Button1
    image: "Your Path"    
  )]
  public function YourTextFunction(Player $player, mixed $data) : void{
   $player->sendMessage("You have pressed button 1");
  }

  #[VButton(
    text: "Your Text 2" //button2
  )]
  public function YourFunction(Player $player, mixed $data) : void{
   $player->sendMessage("You pressed button 2");
  }
  
  #[VButton(
    text: "Your Text 3", //button3
    label: "This is button 3's label"
  )]
  public function YourFunction(Player $player, mixed $data) : void{
   $player->sendMessage("You pressed button 3");
  }
  
  public function onClose(Player $player) : void{
    $player->sendMessage("You have closed the menu");
  }
}
```
- NOTE: 
>- You need to do something like `Example Code` for the menu to work
>- `#[VButton()]` => `Create Button for menu`
>- `#[VForm()]` => `Create new menu`
>- `image` => `Add your image for button`
>- `label` => `Add label for button`

### Explain
- A: Why put `#[VForm()]` and `#[VButton()]` outside the function?
- B: Because when you leave it like that, it will detail more things, or you can add content for a smoother look
---
- A: Can I edit the name of the `onClose` function?
- B: Are not! If you edit it, then when you press X on the menu, it will not show what is coded in the function
---
