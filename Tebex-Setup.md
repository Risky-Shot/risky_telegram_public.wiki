1. Server - Tebex Linkup : Follow this guide to link your server to your Tebex store. https://docs.tebex.io/creators/tebex-control-panel/game-servers/fivem
2. Create a command package https://creator.tebex.io/packages

Under Game Server Commands add a new Command
Command Set at "When the package is purchased" `tebex_purchase_do_not_run {"transId":"{transaction}", "packageName":"{packageName}", "packageId":"{packageId} "}`

Your Package Should look like this
![{1CF6F166-50E3-4E98-B923-0F40C3DCDA78}](https://github.com/user-attachments/assets/4ca4355d-0dbf-4de8-9770-57d009517ef3)

3. Save and Publish your package with other details such as price/description.