# Tailscale JWT Authentication Test

This repository contains a GitHub Action that builds the Tailscale client from the `sam/tailscale-up-with-jwt` branch and demonstrates JWT-based authentication with Tailscale.

## What it does

The GitHub Action workflow (`build-tailscale-with-jwt.yml`) performs the following steps:

1. **Builds Tailscale from source**: Checks out the `sam/tailscale-up-with-jwt` branch from [tailscale/tailscale](https://github.com/tailscale/tailscale/tree/sam/tailscale-up-with-jwt)
2. **Sets up Go 1.23**: Uses the latest Go version as required by Tailscale
3. **Compiles binaries**: Uses Tailscale's `build_dist.sh` script to build both `tailscale` and `tailscaled` with proper version information
4. **Requests GitHub JWT**: Uses GitHub's OIDC provider to generate a JWT token
5. **Connects to Tailscale**: Uses the JWT as an authkey with `tailscale up --authkey={JWT}`
6. **Tests connectivity**: Verifies the Tailscale connection works

## Features

- **Secure authentication**: Uses GitHub's OIDC JWT tokens instead of static authkeys
- **Latest Tailscale build**: Builds from the specific branch that supports JWT authentication
- **Proper cleanup**: Automatically disconnects and cleans up after the test
- **Comprehensive logging**: Shows connection status, IP addresses, and connectivity tests

## Usage

### Manual trigger

You can manually trigger the workflow from the Actions tab in GitHub.

### Automatic triggers

The workflow runs automatically on:

- Push to `main` branch
- Pull requests to `main` branch

## Requirements

For this workflow to work with Tailscale's JWT authentication, you'll need:

1. A Tailscale account configured to accept JWT tokens from GitHub OIDC
2. Proper OIDC configuration in your Tailscale admin console
3. The `sam/tailscale-up-with-jwt` branch must support JWT authentication

## Security

- JWT tokens are automatically masked in GitHub Action logs
- Tailscale connection is cleaned up after each run
- Uses GitHub's built-in OIDC provider for secure token generation
- No static credentials are stored in the repository

## Workflow Permissions

The workflow requires:

- `id-token: write` - To request JWT tokens from GitHub OIDC
- `contents: read` - To checkout the Tailscale repository

## Troubleshooting

If the workflow fails:

1. **JWT token issues**: Check that GitHub OIDC is properly configured in your Tailscale admin console
2. **Build failures**: Ensure the `sam/tailscale-up-with-jwt` branch is compatible with Go 1.23
3. **Connection issues**: Verify that JWT authentication is enabled in your Tailscale account

## References

- [Tailscale repository](https://github.com/tailscale/tailscale)
- [Tailscale JWT branch](https://github.com/tailscale/tailscale/tree/sam/tailscale-up-with-jwt)
- [GitHub OIDC documentation](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect)
