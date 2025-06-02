In the Keycloak Admin Console, switch to the **realm** you want to use (it's not recommended to use the default `master` realm).

In the **Clients** section, create a **new client**, enabling the **Client authentication** option and keeping the **Standard flow** authentication flow enabled.

In the **Valid redirect URIs** field you should specify `https://yourwebsite/index.php/ccm/system/authentication/oauth2/keycloak/callback` (please replace 
`https://yourwebsite` with the root URL of your website).

Once you created the client, you need to copy its **Client ID** and **Client Secret**: they'll be needed in order to correctly configure the ConcreteCMS authentication.
