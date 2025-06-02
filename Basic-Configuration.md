Install the **Authentication with Keycloak** ConcreteCMS package the usual way.

Once installed, you can go to the *System & Settings* > *Login & Registration* > *Authentication Types* dashboard page.

There you'll see the Keycloak authentication type: configure it by specifying the parameters of your Keycloak server (see the [Keycloak server configuration](Keycloak-server-configuration) page).

You can configure the authentication type so that ConcreteCMS users can be attached and/or detached to Keycloak users.

The Keycloak authentication also supports multiple Keycloak servers/realms: you can specify one or more regular expressions that email addresses should match to choose a specific Keycloak server/realm.

For example, you may want to use a realm for the email addresses that match `*@mydomain\.com$`, and a second realm for any other address.