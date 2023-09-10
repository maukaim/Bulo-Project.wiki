# How to manage Icons in Bulo Project. 

There is 2 main type of Icons.

## 1. The static Icons  
 
Additionally to the default icons available with Flutter, you may create your own set of icons.
Based on [this article on Medium](https://medium.com/codechai/how-to-use-custom-icons-in-flutter-834a079d977), the steps are:  

- Create your icon in svg format. the name of your file is used for the icon name.
- Go to [FlutterIcon.com](http://fluttericon.com/) and upload your icon here.
- Give a name to your icon pack as a `ValidDartClassName` , for example `BuloLogoIcon`. Try to end this with Icon.  
- Download the result, and dispatch them across Bulo front-end project:
  - The .fft file, add it to the `front-end/assets/fonts` folder.
  - The .dart file, add it to the `front-end/lib/widgets/global/icons/fonticons` folder.
  - The conf.json file, add it to the `front-end/lib/widgets/global/icons/fonticons/config` and rename it based on your Icon pack name. i.e `bulo-logo-config.json`.
- In the `pubsec.yaml` add this in flutter section:
```yaml
flutter:
  # ...
  # stuff
  # ...
  fonts:
    - family: BuloLogoIcon
      fonts:
        - asset: assets/fonts/BuloLogoIcon.ttf
``` 
And here you are ! Ready to use your Icons with an `Icon` widget.


## 2. The Animated Icons (Lottie). 

_Not yet fully tested. Coming soon__
