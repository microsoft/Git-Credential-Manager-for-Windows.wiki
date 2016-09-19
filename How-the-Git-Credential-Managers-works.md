# All Git remotes
The Git Credential Manager for Windows (GCM) is a credential helper for Git. It securely stores your credentials in the Windows Credential Manager so you only need to enter them once for each remote repo you access. All future Git commands will reuse the existing credentials. The following flows explain how Git HTTPS authentication works with and without the GCM.

## Git HTTPS authentication with the GCM

1.	`git` needs to work with a remote host over the HTTPS protocol and invokes `git-remote-https`.
2.	`git-remote-https` negotiates with the host.
3.	The host rejects `git-remote-https` due to lack of credentials.
4.	`git-remote-https` fails with a reason code linked to credentials.
5.	`git` invokes `git-credential` in hopes of acquiring useful credentials.
6.	`git-credential` scans Git's configuration to see if any helpers are registered.
7.	`git-credential` invokes the helpers one at a time in the order listed in hopes of one having useful credentials for the + values.
8.	`git-credential` finds that `credential.helper=manager` and invokes `git-credential-manager` with the "get" option.
9.	`git-credential-manager` lacks credentials for the remote.
10.	`git-credential-manager` looks at the configuration to determine if these are basic credentials, Visual Studio Team Services, or GitHub; if the request is multi-factor authentication; etc.
11.	In the case of basic credentials, `git-credential-manager` tells `git-credential` the truth that it does not have any credentials for it.
12.	`git-credential` then prompts the user at the command line for credentials.
13.	The user enters credentials.
14.	`git-credential` invokes `git-credential-manager` with the "store" option and supplies the credentials for storage.

# Visual Studio Team Services authentication

The experience for [Team Services](https://www.visualstudio.com/products/visual-studio-team-services-vs) is the same as other Git remotes except a dialog asks for your [Microsoft Account](https://www.microsoft.com/en-us/account) or [Azure Active Directory](https://azure.microsoft.com/en-us/services/active-directory/) credentials the first time you authenticate to a Team Services remote repo. A mutli-factor authentication experience will be shown if it’s configured. After that, authentication uses a Team Services personal access token to silently authenticate. If you’ve already authenticated to Team Services using Visual Studio, we’ll silently use those credentials for Git on the command prompt so you aren’t prompted.

## Git HTTPS authentication with the GCM to a Team Services remote repo

1.	Check to see if a [personal access token](https://www.visualstudio.com/en-us/docs/setup-admin/team-services/use-personal-access-tokens-to-authenticate) exists in the Windows Credential Manager or the Visual Studio cache
2.	If cached credentials aren’t found, a dialog is shown to get the user’s Microsoft Account or Azure Active Directory credentials. The dialog will show a multi-factor experience if it’s configured for the user’s identity.
3.	If authentication succeeds, the GCM creates a personal access token with read / write code permissions for the team project.
4.	The personal access token is stored in the Windows Credential Manager and used to perform the requests Git command.

<insert animated gif>

# GitHub 2-factor authentication

GitHub authentication without 2-factor will go through the standard GCM flow. If you have 2-factor, you’re asked to enter your passcode on the command line after you enter your username and password.

Git HTTPS authentication with the GCM to a GitHub remote repo and [2-factor authentication](https://github.com/blog/1614-two-factor-authentication) enabled on your GitHub accounts

1. Check to see if credentials existing in the Windows Credential Manager
2. If cached credentials aren’t found, the GCM will display a [GitHub branded dialog](https://github.com/Microsoft/Git-Credential-Manager-for-Windows/pull/216) asking for credential information.
3. If authentication succeeds, the GCM creates a [personal access token](https://github.com/blog/1509-personal-api-tokens) with read / write code permissions for the repo.
4. The personal access token is stored in the Windows Credential Manager and used to perform the requests Git command.