Pages with sensitive information are encrypted using [StatiCrypt](https://github.com/robinmoisson/staticrypt).
If any files need to be linked from an encrypted page, the file should NOT be uploaded to GitHub. Instead, upload it to the Wix site.

## Using StatiCrypt
1. Install StatiCrypt through npm with `npm install -g staticrypt`.
2. Ensure `password_template.html` is in the same directory as the page that will be encrypted. 
3. Then, in the directory with the page to be encrypted, type `staticrypt page.html password -f password_template.html`, where page is replaced with the page name and password is the password that will be requested. The output file be be named test_encrypted.html.

## Alternative method without installation
This method requires an existing staticrypt encrypted page.
1. Go to https://robinmoisson.github.io/staticrypt/
2. Paste the HTML of the page that needs to be encrypted into the main text box.
3. Enter the password into the passphrase box.
4. Copy the encrypted string and paste it into the existing encrypted page. It should replace an existing string near the bottom of the page called `encryptedMsg`.