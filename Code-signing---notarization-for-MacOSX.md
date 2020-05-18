_Required: to have an Apple Dev account with a paid subscription active_

# Code signing

1. Run **Xcode**
1. Open menu **Xcode** > **Preferences...** > **Accounts** > **Manage Certificates...**
1. Add a certificate of each type : 
	* Apple Developpment
	* Apple Distribution
	* Mac Installer Distribution
	* Developper ID Application
	* Developper ID Installer
1. Open Keychain Access (trousseau d'accès)
1. In the left panel, select **login** (session) keychain and category **My Certificates** (Mes certificats)
1. Select the 5 created certificate in the list > right click **Export**
1. Save them in a file named `certs.p12` and set a secured password
1. Encode certificate to base64, e.g. `base64 -i certs.p12 -o encoded.txt`
1. Set 2 secrets in Github project (Settings > Secrets > New secret):
    1. `mac_certs`: content of previously generated `encoded.txt`
    1. `mac_certs_password`: password set during certificate export

Refs:
* https://github.com/samuelmeuli/action-electron-builder#code-signing
* https://www.electron.build/code-signing#how-to-export-certificate-on-macos

# Notarization

1. Login to App Store Connect API
1. Generate an API key with `App Manager` (Gestionnaire d'apps) access
1. **Download** key and copy in a file the `issuer ID` and `key id` displayed on the page
1. Set 3 secrets in Github project (Settings > Secrets > New secret):
    1. `api_key`: content of the download key file (`.p8`)
    1. `api_key_id`: `key id` copied previously
    1. `api_key_issuer_id`: `issuer ID` copied previously

Refs:
* https://samuelmeuli.com/blog/2019-12-28-notarizing-your-electron-app/#authentication
* https://github.com/samuelmeuli/action-electron-builder#notarization