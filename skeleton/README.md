# ${{ values.name }}

${{ values.description }}

https://${{ values.name }}.i.learncloudnative.eu

## Development

```bash
go test ./...
docker build -t ${{ values.name }} .
docker run --rm -p 8080:8080 ${{ values.name }}
```

Open http://localhost:8080.
{% if values.keycloakAuth %}
## Authentication

The page logs people in with Keycloak (realm `beanscale`, client `${{ values.name }}`) in the browser,
using the Authorization Code flow with PKCE. The service verifies the access token's signature
offline against the realm's public key; it never calls Keycloak.

The `WebApplication` sets `OIDC_ISSUER` and `OIDC_PUBLIC_KEY`, `deploy/serviceidentity.yaml`
creates the public Keycloak client.
{% endif %}
## Deployment

`deploy/` is synced by Argo CD into the namespace `${{ values.name }}` (Application in the GitOps repo).
CI pushes `ghcr.io/${{ values.repoOwner | lower }}/${{ values.repoName | lower }}:main` on every push to `main`;
release-please creates release PRs, and every release adds an image tagged with its version.
