What is teldrive?
Teldrive is a concept which uses telegram unlimited storage feature to store you files.

What does teldrive needs to get started?
A telegram channel which is used to store files, Telegram bots used to upload/download files, teldrive binary (available on github), A server to host in case you want to access it from anywhere.

My Teldrive uploads are slow.
If you are sure your internet isn't slow, try using teledrive uploader-cli tool or rclone to upload files.

Where can i find database provider?
You can either self host database or use neon.tech a free database provider.

I am getting Error 500, error 400 or error xxx.
Most of the cases can be easily fixed via logout and login, but if that doesnt solve your problem than report your issue to dev **Include Logs**

I am getting hash mismatch error.
Logout and login again.

Is my telegram account safe, how do i know developer is not getting my n*des?
You don't. Man just read the code on github or hire a security expect if you are paranoid. (maybe the dev is watching your n*des)

Will telegram ban my account for using teldrive?
Currently there has been no instance of happing this. If this happens with you, do share with everyone.

How much data can teldrive store?
As much as telgram lets you store.

What happens if teldrive shuts down tomorrow or telegram kills it?
There is no free lunch, if something is mission critical dont store it online or keep multiple copies at different locations. Developer is not responsible for your breakup.

I downloaded the binary but teldrive won't start.
You need teldrive binary as well as a file named teldrive.env which contains environment varients needed by teldrive to work.

Where can i find more details about teldrive.env?
Visit the project github and you can find more details there.

I am getting error 401: Auth_Key_Unregistered.
Check your teldrive.env file. If you updated teldrive check readme on github for mandatory variables.

What is file size limit i can upload via teldrive?
There is no file size limit, altough you may see th file being chucked in telegram channel but don't worry, it will be reconstructed when you download it back.

Larger file uploads are filing.
Web-ui is not reliable for large file uploads because of browser restriction. Try using uploader-cli or rclone.

Can i use third party downloader?
Yes, you can use 3rd party downloaders like aria2, idm, fdm etc.

Rclone has no option for teldrive.
You need a seperate rclone visit the github page and compile the rclone for youself.

How can i migerate from **Drive to teldrive?
Use rclone to migerate.

Rclone Issue: I can't find Access Token and Api host.
Login to teldrive (the login url is API HOST) and after login go to developer tools(accessible via pressing F12) than cookies, copy the user_session. user_session is Access token.

I need to login everytime.
Use latest chrome/Firefox and if you use different browser or devices than you will need to login every time.

I want dev to implement (xxxx) functionlity.
No, this doesn't work this way. You can request dev he might consider it or maybe you can build the functionality youself.