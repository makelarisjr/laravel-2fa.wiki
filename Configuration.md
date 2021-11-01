# Environment Variables

## LARAVEL2FA_ENABLED (boolean)

Determines if the 2fa is enabled.

## LARAVEL2FA_YUBIKEY_ENABLED (boolean)

Determines if the ubikey 2fa provider is enabled.

## LARAVEL2FA_YUBIKEY_ID (string)

Yubikey id.

## LARAVEL2FA_YUBIKEY_SECRET (string)

Yubikey secret.

## LARAVEL2FA_GOOGLE_ENABLED (boolean)

Determines if the Google provider is enabled.

# Other notable configuration variables
(`config/laravel2fa.php`)

## default_redirect

Specifies the route to which a user will be redirected after they authenticate.

## routes_prefix

Specifies the prefix for the routes of the package.