As the user loads up, he or she is presented with a "Splash Screen" containing an image and a little "Welcome"-message.
Accepttest:
1. Splash loads while the application is loading up
2. When finish next screen should fade in
    a. If you are logged in, go to Chat rooms
    b. If you are not logged in, go to Login screen

Currently the app-dosent do much loading in the beginning but is held up by a handler so the user has the possibility to enjoy the beautiful "Splash Screen"-animations (jk). As of right now the user allways is logged out whenever the app exists, but if the user were to still have an firebase accesstoken the user would be taken directly to the Chatroom-screen.

But the user is transferred to the LoginScreen.