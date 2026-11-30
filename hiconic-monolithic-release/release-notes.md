# Hiconic Monolithic Release Notes ${version}

- Fixed login, external authentication, and logout redirects behind reverse proxies to use the public application URL, including the correct HTTPS scheme and path prefix.
- Fixed login continuation URLs to preserve the externally visible request URL.
- Added `WebServerContract.externalRequestUrl(HttpServletRequest, String)` for resolving application-relative redirect targets using forwarding headers or the configured public origin. Custom `WebServerContract` implementations must implement this method.
- Added rejection of protocol-relative redirect targets beginning with `//` in the new URL resolver.
