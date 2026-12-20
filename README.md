# SHIHAB AI - Android App

Ei project-e tomar `index.html` ta Android app hishebe wrap kora ache (Capacitor).
Firebase scripts app-er bhetore-i ache (www/js), tai CDN lagbe na.

## Shohoj upay: GitHub diye APK banano (computer-e Android Studio lagbe na)

1. github.com-e free account khulo, ekta notun repository banao (Private rakhte paro).
2. Ei folder-er shob file (hidden `.github` folder shoho) repository-te upload koro.
3. Repository-r **Actions** tab-e jao, **Build Android APK** workflow select kore **Run workflow** chapo.
4. 5-10 minute pore build shesh hole oi run-e **Artifacts** theke `SHIHAB-AI-apk` download koro.
5. Zip khulle `app-debug.apk` pabe. Phone-e install koro (Unknown sources allow korte hobe).

## Nijer computer-e banate chaile

Lagbe: Node.js 20+, Android Studio, JDK 17.

    npm install
    npx cap add android
    npx cap sync android
    npx cap open android      # Android Studio khulbe: Build > Build APK(s)

`www/index.html` change korle abar `npx cap sync android` chalaw.

## Firebase-e ekta check

Firebase Console > Authentication > Settings > Authorized domains-e `localhost` thaka lagbe
(default-e thake). Anonymous sign-in chalu thakte hobe.

## Play Store-e dite chaile

Debug APK shudhu nijer/friends-der jonno. Play Store-er jonno signed release build (AAB) lagbe,
ar Google Play Developer account ($25 one-time).
