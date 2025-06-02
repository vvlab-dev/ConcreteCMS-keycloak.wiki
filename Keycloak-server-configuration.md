In the Keycloak Admin Console, switch to the **realm** you want to use (it's not recommended to use the default `master` realm).

In the **Clients** section, create a **new client**, enabling the **Client authentication** option and keeping the **Standard flow** authentication flow enabled.

In the **Valid redirect URIs** and **Valid post logout redirect URIs** you may want to specify the URL of your website(s).

Once you created the client, you need to copy its **Client ID** and **Client Secret**: they'll be needed in order to correctly configure the ConcreteCMS authentication.
