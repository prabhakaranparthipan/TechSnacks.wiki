## Overview

OAuth 2.0 is an open standard for access delegation, designed to allow a website or application to access resources hosted by other web services on behalf of a user without sharing credentials. It specifies roles for a resource owner, client, authorization server, and resource server, and uses access tokens issued over HTTPS to grant scoped permissions. OAuth 2.0 replaced OAuth 1.0 in 2012, was published as RFC 6749 in October 2012, and has become the de facto industry standard for authorization.

---

## Why

OAuth 2.0 addresses key security challenges by eliminating the need for users to share passwords with third-party services and by enabling fine-grained, revocable access through scoped access tokens. It leverages transport-layer security (HTTPS), token expiration, and optional refresh tokens to limit exposure and maintain seamless user experiences. By decoupling authentication from resource access, OAuth 2.0 reduces the risk of credential theft and supports integrations across web, mobile, and IoT platforms.

---

## Use Cases

OAuth 2.0 is widely adopted across diverse scenarios where secure, delegated access is required. Common use cases include:

- Social media login integrations that allow users to sign in with Google, Facebook, or Twitter without creating new credentials.
- Payment gateway authorizations, enabling e-commerce sites to process transactions via PayPal or Stripe without handling payment details.
- Enterprise single sign-on (SSO), where employees use centralized identity providers (e.g., Okta or Azure AD) to access multiple business applications.
- Internet of Things (IoT) and device authorization, facilitating secure connections between resource-constrained devices and cloud platforms.
- Healthcare data interoperability, granting fitness or medical apps controlled access to electronic health records while preserving patient privacy.

---

## Grant Types

OAuth 2.0 defines several grant types, each addressing a specific authorization scenario. The most common grant types include:

| Grant Type                                | Description                                                                                     |
|-------------------------------------------|-------------------------------------------------------------------------------------------------|
| Authorization Code Grant                  | Exchange an authorization code for an access token via a secure back-channel                    |
| Implicit Grant                            | Obtain an access token directly from the authorization endpoint (now deprecated for security)   |
| Resource Owner Password Credentials Grant | Exchange user credentials directly for an access token (for highly trusted clients)             |
| Client Credentials Grant                  | Client authenticates with its own credentials to obtain an access token (machine-to-machine)    |
| Device Authorization Grant                | Poll-based flow for devices with limited input capabilities                                     |
| Refresh Token Grant                       | Exchange a refresh token for a new access token without user involvement                        |

---

## Flows

In OAuth 2.0, grant types map to specific flows—sequences of HTTP requests and responses that implement each authorization scenario.

1. Authorization Code Flow  
   The client redirects the resource owner’s user agent to the authorization server’s authorization endpoint; after user consent, the server returns an authorization code to the client, which it exchanges for an access token via a secure back-channel.

2. Implicit Flow  
   The client obtains an access token directly from the authorization endpoint redirect, suitable for high-latency environments but now deprecated due to security concerns.

3. Resource Owner Password Credentials Flow  
   The client collects user credentials and exchanges them for an access token directly at the token endpoint, recommended only for first-party or highly trusted clients.

4. Client Credentials Flow  
   The client authenticates with its own credentials at the token endpoint and receives an access token, typically used for service-to-service or machine-to-machine communication.

5. Device Authorization Flow  
   The client requests a device and user code from the device authorization endpoint; the user authorizes the device on a separate user agent, after which the client polls the token endpoint for the access token.

6. Refresh Token Flow  
   The client exchanges a refresh token for a new access token after the original has expired, without further user interaction.

---

## Examples

- Web Application Access to Google Drive  
  A third-party app redirects users to Google’s OAuth 2.0 server for consent to Drive scopes and then uses the issued access token to manage files without needing user credentials.

- Fitness App Scheduling via Google Calendar  
  A fitness application uses OAuth 2.0 to request calendar scopes; once granted, it fetches and schedules events in the user’s calendar, enhancing user engagement without exposing passwords.

- Payment Checkout via PayPal  
  E-commerce sites engage PayPal’s OAuth 2.0 flow to process transactions securely, enabling users to authorize payments without sharing financial credentials with the merchant.

- Smart TV Streaming Service  
  Streaming apps employ the Device Authorization Flow, presenting users with a code to authorize on another device, after which the app polls for an access token to enable content streaming.
