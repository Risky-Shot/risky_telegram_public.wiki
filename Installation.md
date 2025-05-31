1. Make sure these dependencies are installed (which should be already installed)
   - vorp_core
   - vorp_inventory
   - oxmysql
2. Download the package from your purchase list http://portal.cfx.re/ and extract it in your resources (if zipped) and make sure it's named as `telegram`
3. Run the sql file from `_install` in your database.
4. Move the telegram item image from `_install` to `vorp_inventory/html/img/items` directory
5. Ensure the `telegram` using `ensure telegram` in your server.cfg
6. Start your server and enjoy!