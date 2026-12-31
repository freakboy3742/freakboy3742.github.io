Title: Pygame CE on mobile devices
Date: 2026-12-31 11:00:00
Summary: Ever wanted to write a mobile game using Python? Well, now you can. As an end-of-year holiday project, I have ported Pygame CE to iOS and Android. Here's a step-by-step guide to getting a Pygame CE app running on your own phone.

I've been working on supporting Python on mobile platforms for almost 13 years. A lot of that work has been a slow grind, building tools and extending standards to allow for iOS and Android support.

One of those tools is [Briefcase](https://briefcase.beeware.org). Briefcase is a tool for deploying a Python project as a standalone app - for desktop, but also for mobile. Historically, when I've spoken about Briefcase, I've said that it can be used for any GUI framework. I've also said that while it can be used to deploy a Python app to iOS and Android, it's only as good as the underlying libraries. The example I usually gave was Pygame - Briefcase *can* be used to deploy a Pygame CE app for *desktop* platforms - but it can't be used to deploy a Pygame CE app on iOS and Android, because *Pygame CE* doesn't support iOS or Android.

As an end-of-year holiday project, I decided to do something about this.

## Running Pygame CE on mobile

This is a work in progress. Everything is based on branches and forks; if it breaks, you get to keep all the shiny pieces. But if you're up for an adventure, here's how you get a Pygame CE app running on your phone.

### Download Pygame CE for mobile

The code for iOS and Android support has been submitted as [Pygame CE PR 4114](https://github.com/pygame-community/pygame-ce/pull/4114). That PR is based on the [`mobile-support` branch of my own Pygame CE fork](https://github.com/freakboy3742/pygame-ce/tree/mobile-support), and contains the modifications needed to configure Pygame CE for Android and iOS. This mostly consists of build system changes - configuring the compilation of downstream dependencies, and a handful of modifications to Pygame CE's code to support edge cases of iOS and Android usage. Most of the code modifications are actually in the test suite, due to the complexities associated with starting mobile applications.

The PR includes a `build-mobile` CI configuration to build mobile wheels. If CI has run recently on that PR, the build artefacts for the `build-mobile` task will include `pygame-wheels-android` and `pygame-wheels-ios` wheel collections that can be downloaded. If there's a recent build, you should be able to download those archives.

### Compiling Pygame CE for mobile

If there isn't a recent `build-mobile` run available, you will need to compile Pygame CE yourself. Clone the `mobile-support` branch of my Pygame CE fork:

```console
git clone -b mobile-support https://github.com/freakboy3742/pygame-ce
```

To target iOS, you'll need a macOS machine, with Xcode 26+ and an iOS SDK installed. Xcode can be installed from the [App Store](https://apps.apple.com/app/xcode/id497799835). When you start Xcode for the first time, you'll be prompted to download SDKs; you'll need an iOS SDK. If you've already got Xcode, you can check if you have an iOS SDK by opening the Settings panel and checking the Components tab; if you've got an iOS SDK, you'll see it listed under the Platform Support section. If it isn't, there will be a "Get" button.

To target Android, you'll need a macOS or Linux machine. You'll also need to [install the same build pre-requisites that are needed to build CPython for Android](https://github.com/python/cpython/tree/v3.16.0a3/Platforms/Android#prerequisites). In particular, you'll need:

* An Android SDK. You don't need the full Android Studio - you only need the Command Line Tools. Unpack the command line tools as described in the CPython `README` linked above, and set the `ANDROID_HOME` environment variable.
* A Java SDK. The [Temurin install from Adoptium](https://adoptium.net) is a good source.

Unfortunately, it's not currently possible to build Android wheels on Windows. You can build an Android *app* using Windows, but you can't build the Pygame CE wheels. You'll need to source pre-compiled Android wheels to build an Android app on Windows.

Once you've installed the pre-requisites, change into the `pygame-ce` source directory, create a Python 3 virtual environment, and install `cibuildwheel`. I'm going to use Python 3.14 in these instructions; you could also use 3.13 or 3.15 with appropriate modifications.

```console
cd pygame-ce
python3.14 -m venv venv
source venv/bin/activate
python -m pip install cibuildwheel==4.3.5
```

You can then use `cibuildwheel` to compile wheels for your platform of choice. For Android, run:

```console
CIBW_BUILD="cp314-*" cibuildwheel --platform android --archs all
```

For iOS, run:

```console
CIBW_BUILD="cp314-*" cibuildwheel --platform ios
```

These builds will take a while - around 5-10 minutes, depending on your machine. When they complete, there should be a `wheelhouse` directory that contains at least 2 `.whl` files.

## Run Flappy Bee

We now have Pygame CE wheels - but we need a project to test them on. You could use any Pygame project; but in this walk through, we're going to use a demo game called Flappy Bee. Clone the Flappy Bee repository:

```console
git clone https://github.com/freakboy3742/flappy-bee
```

Then, create and activate a Python 3 virtual environment (again, I'm using Python 3.14, but 3.13 or 3.15 will also work), and install Briefcase:

```console
cd flappy-bee
python3.14 -m venv venv
source venv/bin/activate
python -m pip install briefcase==0.4.8
```

Next, create a `wheelhouse` sub-directory in the `flappy-bee` directory. If you downloaded pre-built Pygame CE wheels, unpack the zip file archives into the `wheelhouse` directory; if you built wheels yourself, copy them into the wheelhouse folder.

You can now run Flappy Bee on a device emulator. For Android, run:

```console
briefcase run android
```

Or, for iOS, run:
```console
briefcase run iOS
```

To run the app on a physical Android device, you'll need to follow the instructions on [this page](https://developer.android.com/studio/debug/dev-options#enable) to enable Developer options and enable USB Debugging. Once you've done this, attach your phone to your laptop with a USB cable, and run:

```console
briefcase run android -d
```
and select the device from the list of options.

To run the app on an iOS device, you'll need to sign up for an Apple Developer account. The free tier of Apple Developer accounts will allow you to run the app on your phone for 7 days; after that, you'll need to re-upload the app to your phone. You can lift this limitation by upgrading to a paid (US$99/year) account.

Once you've got a Developer account, you'll need to get a signing identity and configure Xcode to use that identity. The [Briefcase documentation](https://briefcase.beeware.org/en/latest/reference/platforms/iOS/xcode/#ios-deploy) provides details on what you need to do.

Then, run:

```console
briefcase run iOS -d
```
and select your physical iOS device from the menu options.

Congratulations - you should now have Flappy Bee running on your phone!

If you hit problems - get in touch. I'm active on the [BeeWare Discord server](https://beeware.org/bee/chat), and I lurk on the [Pygame CE Discord](https://pyga.me/discord) as well.

## Why did I do this?

So, why bother doing this? Haven't I got something better to do with my holiday? There are two reasons.

Firstly - games have always been a gateway for Python adoption. Many people get into programming because they want to write their own games. My daughter studied ATAR Computer Science for her last two years of high school - and her very first assignment was to write a game using Pygame.

If someone is learning how to write a game, wanting that game to run on their phone is an obvious request. Pygame CE's own source code has had [this code](https://github.com/pygame-community/pygame-ce/blob/d7fc9b4cd55e8c77c674db5d3d5878076f0c0475/meson.build#L30) for over 2 years lamenting the lack of Android support. So - this is me filling a gap.

Secondly - Pygame CE is a useful edge case for exposing the assumptions Briefcase has made about deploying code to iOS and Android. The CPython mobile testbed apps, and Briefcase's own template apps, both make a number of assumptions about how a Python project needs to run on mobile. Those assumptions have worked well to date, allowing the development of [Toga](https://toga.beeware.org), BeeWare's cross-platform GUI toolkit. They've also allowed a number of projects to [publish mobile wheels to PyPI](https://beeware.org/mobile-wheels). However, Pygame CE tests those assumptions, and points out what needs to be configurable to support *all* Python apps on mobile platforms.

## What's next?

I've [contributed the Pygame CE modifications as a PR](https://github.com/pygame-community/pygame-ce/pull/4114); I'm intending to work with the Pygame CE maintainers to get the patch merged. Pygame CE itself is also in the process of migrating to SDL3. The mobile-specific changes needed to support SDL3 should be relatively minor; I'm hoping to make myself available as needed to support the mobile aspects of that work.

Another body of future work involves formalizing the edge cases that have needed accommodations to get Pygame CE working in Briefcase and `cibuildwheel`. Running Pygame CE apps on Briefcase currently requires template branches for [Android](https://github.com/beeware/briefcase-android-gradle-template/tree/pygame-ce) and [iOS](https://github.com/beeware/briefcase-iOS-Xcode-template/tree/pygame-ce) deployment. Those template branches mostly relate to differences in application startup, and the incorporation of non-Python code in the deployed project. This requirement isn't unique to Pygame CE - many projects have a requirement for additional non-Python code for integration purposes.

`cibuildwheel` has similar requirements - most of the code changes in Pygame CE for Android exist to accommodate the fact that certain Java resources aren't available in the Android testbed, rather than being something actually needed at runtime. If the CPython testbed is going to be a true general purpose testing tool for Python, we need to be able to accommodate unusual testing requirements such as those needed by Pygame CE.

Lastly, I'm hoping to write some games myself. Watch this space...
