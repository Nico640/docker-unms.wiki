Useful commands (execute inside the container)

- List users: `node cli/user.js`
- Change user password: `node cli/user.js password USERNAME` (replace USERNAME with the username of the UISP user, it will prompt for a new password)
- Disable 2FA: `node cli/user.js two-factor USERNAME` (replace USERNAME with the username of the UISP user)