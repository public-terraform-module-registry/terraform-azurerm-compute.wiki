* ~Support password authentication~ →Should we use no-password sudoers image when using password authentication? →[Closed]Found that initial user need sudo pass when do sudo even custom image
* Support static private IP address
* ~Support more than one data disk~ → [passed] divide the function into a different module "terraform-azurerm-manageddisk"
* ~[Linux]Support automount~　→[Conditionally passed] with disable_password_authentication=true →　[passed]using VM extention(custom script) and put a mount.sh on git.
* ~[Windows]Support automount"~ →　[passed]using VM extention(custom script) and put a mount.ps1 on git.
* Support provision script
* ~Should it windows vm be de divided?"~ →no need
* ~Support Custom image~→https://www.terraform.io/docs/providers/azurerm/d/image.html　Note that the custom image Should be placed on the resource group of target subscription
* Support 0.12
