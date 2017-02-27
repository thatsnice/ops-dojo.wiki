# Best Practices for Generic Users

This guide is for users of computing devices (desktop, laptop, tablet, "phone", etc) who have no need or interest in interacting with their devices in any way other than to solve their own specific problems.

## Security

"High Security" is inconvenient, but "Good Enough Security" is actually easy. 

### Safe Defaults

- Set your devices to time-out quickly (~20 minutes) and to require some kind of challenge (password, PIN, etc) to unlock them. This protects you from forgetting to lock your device and having someone use that opportunity to install malware.

### Use a password manager

 - Current favorite is LastPass, but that might change.
 - Using a password manager allows you to have a difference password for everything else.
 - You can also (and should) set up two-factor authentication to protect your password manager.

### Set up two-factor auth (2FA) for all your most critical identities

 - Critical identities are those which could be used to convince someone they are actually you
  - Your password manager
  - Your email
  - Your bank, if possible (not all of them support it)
  - "Social media"
 - 2FA options include [Yubikey](http://yubico.com) and [Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=en)

### Never reveal any of your credentials (password, PIN, etc) to anyone.

 - If someone says they need it to fix something, they're probably lying.
 - You can grant someone temporary access as needed.
 - If you suspect a credential has leaked, rotate (change) it.

### Have good password hygiene

- A good password is 
 - more expensive to guess or brute-force than the value of what it protects
  - Don't underestimate the value of your information or your device!
  - The cost to guess a password can be made astronomically high by not relying on your own cleverness.
  - The cost to guess a truly random password is a function of its ["entropy"](Password Entropy).
 - easy to obtain (password manager) or remember (practical system)

## Document Life-cycle

To state the obvious, documents are files like songs, pictures, essays and spreadsheets. The life cycle of anything consists of its creation, changes and retirement. The only documents which need life-cycle attention are those which cannot be retrieved with a trivial Google search. That usually means they were created by the user.

User-created documents require life-cycle attention because user time is precious, and because re-creating what was already good can be disastrously dis-heartening. The usual sayings about stitches in time and pound-foolishness apply. Good habits can save a lot of frustration.

### Single Authority

When a user has three versions of a document spread across three places (email, Google Docs, desktop), they may find the task of merging these documents to be more trouble than starting over, and that's the equivalent of losing all three of them. When composing a document, consciously decide where you intend to store your "master" copy. It's a good idea to make that location the same for as many related documents as possible, and it should be the easiest location for you to interact with.

When you end up with multiple versions you can count on the "master" to be _pretty_ close to what you want, and you can regard the other versions skeptically, which is better than distrusting all of them.

### Version Control

If your work style is complex enough you may find it useful, or even necessary, to rely on a Version Control System to help you manage your work.

... more to come.
