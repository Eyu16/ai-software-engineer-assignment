# Bug Explanation

## What was the bug?

The `request` method in `HttpClient` failed to refresh the OAuth2 token when `oauth2Token` was set to a plain object (e.g., `{ accessToken: "stale", expiresAt: 0 }`). The condition on lines 21-24 only checked for `null` tokens or expired `OAuth2Token` instances, missing the case where a plain object was assigned. This caused the method to skip token refresh and fail to set the Authorization header.

## Why did it happen?

The condition `!this.oauth2Token || (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)` had a logic gap:
- Plain objects are truthy, so `!this.oauth2Token` evaluates to `false`
- Plain objects are not instances of `OAuth2Token`, so the second part also evaluates to `false`
- The entire condition evaluates to `false`, preventing token refresh

## Why does your fix solve it?

The fix adds `!(this.oauth2Token instanceof OAuth2Token)` to the condition. Now the token refreshes when:
1. Token is `null`
2. Token is not an `OAuth2Token` instance (catches plain objects)
3. Token is an expired `OAuth2Token` instance

This ensures plain objects trigger a refresh, and the refreshed `OAuth2Token` instance properly sets the Authorization header.

## What's one realistic case / edge case your tests still don't cover?

The tests don't cover concurrent requests during token refresh. If multiple API requests occur simultaneously when a token refresh is needed, they might all trigger `refreshOAuth2()` concurrently, potentially creating race conditions or unnecessary multiple refresh calls. A more robust implementation would use a lock or promise-based mechanism to ensure only one refresh happens at a time.

