As the user is passed on from the beautiful "Splash Screen" by the fade-animation the user is presented with the loginscreen.

Accepttest
1. Add two sign in methods
    a. Facebook
    b. Google
2. When signed in, i go to Chat rooms
3. If error happens, user is shown an dialog

The loginscreen contains the same image as on the frontpage, but trades out the welcome message for two buttons; one for Facebook-login and one for Google-login.
These login buttons authenticate themselves with their servers and then registers their login-tokens with firebase. Firebase handles the user-instance for both google and facebook.
When the login-methods are processing a ProgressBar is shown in the center of the screen.
If either sign-in option fails, the user is promted, with not a dialog, but a Toast that tells the user to try again.

The Login