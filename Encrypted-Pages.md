Pages with sensitive information are encrypted using [StatiCrypt](https://github.com/robinmoisson/staticrypt).
If any files need to be linked from an encrypted page, the file should NOT be uploaded to GitHub. Instead, upload it to the Wix site.

## Using StatiCrypt
Install StatiCrypt through npm with `npm install -g staticrypt`. Ensure `password_template.html` is in the same directory as the page that will be encrypted. Then, in the directory with the page to be encrypted, type `staticrypt page.html password -f password_template.html`, where page is replaced with the page name and password is the password that will be requested. The output file be be named test_encrypted.html.