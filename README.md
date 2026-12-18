# App

With apps you can tailor Weidmueller devices to your needs.

## Manifest

Meta-information about an app are stored in the manifest.
Please have a look into the [manifest documentation](./uc-manifest.schema-doc.md).

## App Packager

To publish an app you need to set up the app packager.
Please see the [USER_GUIDE](./USER_GUIDE.md) for details.

## Reverse Proxy

The apps installed on u-OS devices are protected by an [nginx](https://nginx.org/) reverse proxy.

The reverse proxy handles the identity and access management (IAM). Additionally, it acts as an SSL-Termination for a secure HTTPS-connection.

The uc-aom generates an [nginx](https://nginx.org/) configuration for each app during installation.

Specifically, uc-aom uses the configuration directives from the module [ngx_http_proxy_module](http://nginx.org/en/docs/http/ngx_http_proxy_module.html).

Please review the directive default values if you receive communication errors, e.g. timeouts from nginx.

The following is an example of the currently generated configuration:

```nginx
# {"com.weidmueller.uc.aom.reverse-proxy.version":"0.2.0","com.weidmueller.uc.aom.version":"0.5.3"}
location /app-example/ui {

    return 301 $scheme://$host/app-example/ui/$request_uri;

    location /app-example/ui/ {
        proxy_pass http://127.0.0.1:65000/;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        client_max_body_size 0;
        client_body_timeout 30m;
    }
}
```

Your app service has the possibility to override the nginx default behavior by using special [X-accel](https://www.nginx.com/resources/wiki/start/topics/examples/x-accel/#special-headers) header fields.

If you are using HTTP streaming such as [Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) (SSE) you probably need to disable the nginx proxy buffering, so that the request is sent immediately to the client.

To achieve this, set the value of the header field *X-Accel-Buffering* to *no*. Otherwise, the individual chunks will be sent in a bulk response from nginx to the client.

Have a look to the [proxy_buffering](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_buffering) directive for more information on the topic.

## IAM integration

Since manifest version 0.3 an app can rely on the u-OS identity and access management (IAM):
it learns who calls it, declares its own permissions and can use an OAuth2 client.
A complete example is the test app
[test-uc-addon-iam-integration](https://srvde554.weidmueller.com/gitlab/u-control/uc-aom/-/tree/master/testdata/test-uc-addon-iam-integration/@0.1.0) of uc-aom.

### Identity of the caller

The reverse proxy authenticates every request to an app and passes the result in two headers:

| Header                  | Value                                                                        |
| ----------------------- | ---------------------------------------------------------------------------- |
| `Iam-Authorized-Name`   | name of the user or client                                                   |
| `Iam-Authorized-Scopes` | comma-separated scopes of the caller, or `bypassAll` for an administrator    |

The reverse proxy always overwrites these headers, so a client cannot forge them on the way through the proxy.
To make sure that every request comes through the proxy, let the app listen on a unix socket in a volume with
the driver `local-nginx-socket` instead of a TCP port. Only the reverse proxy and root can reach that socket:

```json
"services": {
  "app": {
    "type": "docker-compose",
    "config": {
      "image": "example/app:1.0",
      "volumes": ["sockets:/run/app", "iam:/var/lib/app-iam"]
    }
  }
},
"environments": {
  "app": {
    "type": "docker-compose",
    "config": {
      "volumes": {
        "sockets": { "driver": "local-nginx-socket" },
        "iam": { "driver": "local-iam" }
      }
    }
  }
},
"publish": {
  "ui": { "from": "unix:sockets/app.sock", "to": "", "forwardCredentials": false }
}
```

The app creates `/run/app/app.sock` with mode `0666`; the volume keeps everybody but the proxy out.

`forwardCredentials` is optional and defaults to `false`: since manifest version 0.3 the reverse proxy does not forward
the caller's `Cookie` and `Authorization` headers to the app. Set it to `true` on a route whose app needs them.
Apps with older manifest versions receive them as before.

### Additional nginx configuration

A route can carry additional nginx configuration in `"nginx"`. It is inserted as is at the end of the route's
location; `@UPSTREAM@` stands for the `proxy_pass` target of the route:

```json
"publish": {
  "ui": {
    "from": "unix:sockets/app.sock",
    "to": "",
    "nginx": "proxy_read_timeout 1h;\nlocation /app-example/ws/ {\n    proxy_pass @UPSTREAM@/ws/;\n}"
  }
}
```

The add-on manager checks the configuration with `nginx -t` and rejects the app if it is invalid.
Weidmüller reviews this configuration with the manifest.

### Permissions

The app declares its permissions in files `permissions/<name>.json` of a volume with the driver `local-iam`.
It creates, changes and deletes them at installation or at any time later; `<name>` consists of letters, digits and
hyphens. Each file uses the format of the u-OS IAM and becomes a service of its own; a scope can belong to one file only:

```json
{
  "serviceId": "app-example",
  "name": "App example",
  "translation": {},
  "permissions": [
    {
      "name": "Settings: Read",
      "description": "Read the settings of the app.",
      "scope": "app-example.read",
      "translations": {}
    }
  ]
}
```

Start every scope with the name of the app. Administrators assign the permissions to roles in the u-OS user
management; the app sees them in `Iam-Authorized-Scopes`. Changes take effect at once: a permission that the app
removes from a file, or a file that it deletes, is withdrawn from all roles. The permissions are removed with the app.

### OAuth2 client

The u-OS IAM is an OpenID Connect provider. An app requests its own OAuth2 client by writing `oauth2-client.json`
into its `local-iam` volume:

```json
{
  "grantTypes": ["authorization_code", "refresh_token", "client_credentials"],
  "redirectURL": ["https://192.168.0.101/app-example/callback"],
  "scopeWhitelist": ["openid", "profile", "app-example.read"]
}
```

The add-on manager answers in `oauth2-credentials.json` in the same volume with `clientId` and `clientSecret`,
or with `error` if it refuses the request. The client is removed with the app.

- The app reaches the IAM at `https://host.uc-aom.internal/u-os-iam` if its service uses
  `"networkMode": "internal-bridge"`. The discovery document is at `/u-os-iam/.well-known/openid-configuration`.
  The device uses a self-signed certificate.
- With `client_credentials` the app gets a token for itself.
- For "Login with u-OS" use the authorization code flow with PKCE. The browser opens `/u-os-iam/authorize` on the
  device; the app exchanges the code at the token endpoint. Redirect URLs must match exactly, and a device can be
  reached under several addresses: add the redirect URL for the address the browser uses to `oauth2-client.json`
  before you start the login. Accept only your own callback on the host the request came from.
- Always request the scopes the app needs explicitly, and keep `scopeWhitelist` to these scopes.
