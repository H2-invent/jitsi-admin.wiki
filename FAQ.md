1. First try if the database schema is correct `doc:sche:up`
2. `cache:clear`

### The Add new room button opens a modal, but the room is not saved correctly, and the background grid is only half the size.
__solution:__ Check the .env.local and check the swiftmailer part. the Transport has to be set, and the encryption must be valid. The Error is logged in the logfile, so check this file.

### TOO_MANY_REDIRECTS Error
1. Make sure the db schema is up to date
2. check if the ENv-Variable: `strict_allow_user_creation ` is set to 1

### Jitsi-admin shows ERR_BLOCKED_BY_RESPONSE after clicking "start in browser"


If your browser shows the following screen. Congratulations you realy understood the security, but in the __jitsi-admin > v0.72.0__ we use the jitsi-iframe api. So pleas add the jitsi-admin as frame-ancestor in your nginx config.[ See here how to fix this issue](https://jitsi-admin.de) or disable the iframe function.
<div class="col-lg-6">
1. your browser looks like this
</div>
<div class="col-lg-6">
<img src="https://user-images.githubusercontent.com/22790152/159730303-ab6e4657-d123-4896-9f15-c3e742df0de4.png" width="500" height="auto">
</div>
</div>

<div class="row">
<div class="col-lg-6">
2. Click the setting button
</div>
<div class="col-lg-6">
<img src="https://user-images.githubusercontent.com/22790152/159731229-98a91c1b-05c8-4406-bb4e-d69cf80c857c.png" width="500" height="auto">
</div>
</div>
<div class="row">
<div class="col-lg-6">
3. click the edit button to edit the server settings
</div>
<div class="col-lg-6">
<img src="https://user-images.githubusercontent.com/22790152/159731131-f329dd35-57c4-41de-be08-b87d790a8efa.png" width="500" height="auto">
</div>
</div>
<div class="row">
<div class="col-lg-6">
4. Test if you can open the page correctly by click the button.
</div>
<div class="col-lg-6">
<img src="https://user-images.githubusercontent.com/22790152/159731754-8a4f6bed-0528-4609-9c06-a96c8629ab73.png" width="500" height="auto">
</div>
</div>
<div class="row">
<div class="col-lg-6">
5. If the page is showing the error which is shown in picture 1 then activate the checkbox. 
</div>
<div class="col-lg-6">
<img src="https://user-images.githubusercontent.com/22790152/159731364-4a230217-3e65-45c2-a487-b3486f007773.png" width="500" height="auto">
</div>
</div>

