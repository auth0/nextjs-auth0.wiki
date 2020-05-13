# Examples

## Prevent users from signing in if their email address is not validated

You can use the `onUserLoaded` hook to prevent a session from being created, eg:

```js
import auth0 from '../../lib/auth0';

export default async function callback(req, res) {
  try {
    await auth0.handleCallback(req, res, {
      onUserLoaded: async (req, res, session, state) => {
        if (!session.user.email_verified) {
          const err = new Error('You need to validate your email address first');
          err.code = 'require_email_verification';

          throw err;
        }

        return session;
      }
    });
  } catch (error) {
    if (error.code === 'require_email_verification') {
      res.writeHead(302, {
        Location: '/email-validate'
      });
      res.end();
    }

    res.status(error.status || 500).end(error.message);
  }
}
```

> Note: In order to receive the `email_verified` claim you have to request the email scope, eg: `openid profile email` (the `AUTH0_SCOPE` setting).