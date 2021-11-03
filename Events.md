By default, the package triggers a set of events when certain actions occur. You may listen to these events in order the enchance the functionality of you application.

### `MakelarisJR\Laravel2FA\Events\UserAuthorized`

Triggers when a user is authorised using 2fa successfully. 

Data:
+ Authenticatable $authenticatable
+ bool $remember

### `MakelarisJR\Laravel2FA\Events\AuthorizationFailed`

Triggers when a 2fa authentication fails. 

Data:
+ Authenticatable $authenticatable

### `MakelarisJR\Laravel2FA\Events\BackupCodeUsed`

Triggers when a 2fa backup code is used. 

Data:
+ Authenticatable $authenticatable
+ string $code