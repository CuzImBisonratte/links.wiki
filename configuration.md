# Configuration details

Database settings

-   host: The host of your database
-   user: The user to access your database (should be a custom user for this application)
-   password: The password for the user
-   dbname: The name of the database

OAuth2 settings

-   clientId: The client ID you got from the Nextcloud OAuth2 client
-   clientSecret: The client secret you got from the Nextcloud OAuth2 client
-   redirectUri: The redirect URI you set in the Nextcloud OAuth2 client (Should be your link-shortener URL + /links/callback.php`)
-   cloudUrl: The URL of your Nextcloud instance (without trailing slash - e.g. `https://cloud.example.com`)

shortLinks customization

-   min: The minimum length of the short link (default: 3)
-   max: The maximum length of the short link (default: 255)
-   default: The default length of the short link (default: 5)
-   pretty: Wheter to use pretty links or not (default: false - See below)

instanceUrl: The URL of your link-shortener instance (without trailing slash - e.g. `https://link.example.com`)  
footerMsg: A message to display in the footer of the link-shortener (If empty, nothing will be displayed)

## Default configuration

This is the same configuration as shipped in `config.php.example`:

```php
<?php
return array(
    'db' => array(
        'host' => '',
        'username' => '',
        'password' => '',
        'dbname' => ''
    ),
    'oauth2' => array(
        'clientId' => '',
        'clientSecret' => '',
        'redirectUri' => 'https://YOUR-SERVER-ADRESS-HERE/links/callback.php',
        'cloudUrl' => ''
    ),
    'shortLinks' => array(
        'min' => 3,
        'max' => 255,
        'default' => 5,
        'pretty' => false
    ),
    'instanceUrl' => '',
    'footerMsg' => ''
);

```
