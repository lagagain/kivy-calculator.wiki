This project use kivy package.  Kivy is a cross platforms package for Python, but if you want to build an app for Android or iOS, you still need the SDKs for the special platform.

I don't have any Apple products, especially, Mac or MacBook, so I can't build an app for iOS, and that why I only release Android app on [Release Page](https://github.com/lagagain/kivy-calculator/releases/).

**Welcome to share your experience for build an app for iOS. You can make an issue or send me mail.**

-------

This page share how to build an app for Android.

As like as mention before, You still need the SDKs for the special platform.  For Android, you need [Android's SDKs](https://developer.android.com/studio). 

Lucky, there is an almost-auto tool for build Android App -- [buildozer](https://github.com/kivy/buildozer).  You can find a simple document on [Kivy's site](https://kivy.org/doc/stable/guide/packaging-android.html?highlight=android), and this page is also follow it, but I take a note more something for this project.

For simple using, you can only read the [README](https://github.com/lagagain/kivy-calculator), but if you want to build Android App by yourself, you can follow this page.

# Step-1: Clone this project
```bash
git clone https://github.com/lagagain/kivy-calculator.git
```

# Step-2(optional): Create a Virtual-Environment
```bash
python -m venv venv
source venv/bin/activate
```

# Step-3: Install dependence.

```bash
pip install kivy Cython
```

> note: You need to install cython too, if you want to build an Android app.


# Step-4: Download and Install buildozer

```bash
git clone https://github.com/kivy/buildozer.git
cd buildozer
python setup.py install
```

# Step-5: Generate `buildozer.spec` file

Back to Project root.

```bash
buildozer init
```

And edit `source.dir` in `buildozer.spec` file.

```diff
- source.dir = .
+ source.dir = src
```

# Step-6: Pack it for Android.

```bash
BUILDOZER_ALLOW_ORG_TEST_DOMAIN=1 buildozer android release
```
> note: Add an environment variable -- BUILDOZER_ALLOW_ORG_TEST_DOMAIN, because I hadn't changed the `package.domain` in `buildozer.spec`.

It will try to Download SDKs for Android to `$HOME/.buildozer`.  If you see the Android's SDK License(Terms and Conditions), type (Y)es to accept the license.  It also will build something at `<PROJECT_ROOT>/.buildozer`

After all finish, the APK/AAB will be in bin directory.

> note: [2022-03-23] I build a `aab` which is new Android APP format in this time.

# Q&A

## There was a problem confirming the ssl certificate
https://stackoverflow.com/questions/61794830/buildozer-error-there-was-a-problem-for-ssl-certificate

```bash
sudo apt install libssl-dev
rm -rf .buildozer
```