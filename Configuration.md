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
All configuration variables are contained in `config/laravel2fa.php`. If you do not see this file in your project's config folder you can publish it using `php artisan vendor:publish`.

## default_redirect (string)

Specifies the route to which a user will be redirected after they authenticate.

## routes_prefix (string)

Specifies the prefix for the routes of the package.

## register_routes (boolean)

Specifies wether or nor the routes will be registered. You may want to turn this off only if you are implementing your own 2fs controllers & views.

## register_middleware (boolean)

Specifies wether or nor the middleware `otp` will be registered. You may want to turn this off only if you are implementing your own 2fs controllers & views.