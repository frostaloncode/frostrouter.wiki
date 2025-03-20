# Usage

After you install it, here's how to use Flutter. The package includes three different versions.

## FrostRouter

The version with hex codes verifies the color.

```dart
import 'package:frostrouter/frostrouter.dart';

final frostrouter = frostrouter();

final frostrouter = FrostRouter(
  [
    FrostRoute(
      name: 'page0', 
      path: '/', 
      builder: (context) => PageZero(),
    ),
    FrostRoute(
      name: 'page1', 
      path: '/pageone', 
      builder: (context) => PageOne(),
    ),
    FrostRoute(
      name: 'Page2', 
      path: '/pagetwo', 
      builder: (context) => PageTwo(),
    )
  ]

  void main(){
    runApp(
      MaterialApp.router(
        routerConfig: frostrouter.config,
      )
    );
  }
);
```

## Page Redirection with Path
```dart
frostrouter.frostRoutePath('/pageone');
```

## Page Redirection with Name
```dart
frostrouter.frostRouteName('page0');
```

## Page Redirection with Pop
```dart
frostrouter.frostRoutePop();
```

## Page Redirection with Return
```dart
frostrouter.frostRouteReturn();
```

## Extension

Build Context makes it easy for you to get things done.


```dart
import 'package:frostrouter/src/extension/extension.dart';

context.frostPath('/pagetwo));

context.frostName('pagetwo');

context.frostPop();

context.frostReturn();

```
