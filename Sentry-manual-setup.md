## Install

Add the following in the `pubspec.yaml` file.

```
dependencies:
  sentry_flutter: ^9.6.0
```

## Configure

Refactor `main.dart` to match the following:

```dart
import 'package:flutter/widgets.dart';
import 'package:sentry_flutter/sentry_flutter.dart';

Future<void> main() async {
  await SentryFlutter.init(
    (options) {
      options.dsn = <YOUR_ACCOUNT_DNS_URL>;
      // Adds request headers and IP for users, for more info visit:
      // https://docs.sentry.io/platforms/dart/guides/flutter/data-management/data-collected/
      options.sendDefaultPii = true;
    },
    appRunner: () => runApp(
      SentryWidget(
        child: MyApp(),
      ),
    ),
  );

  // you can also configure SENTRY_DSN, SENTRY_RELEASE, SENTRY_DIST, and
  // SENTRY_ENVIRONMENT via Dart environment variable (--dart-define)
}
```

## Verify

Test that errors are correctly sent by configuring an intentional error with the following format:

```dart
import 'package:sentry/sentry.dart';

try {
  throw StateError('Sentry Test Exception');
} catch (exception, stackTrace) {
  await Sentry.captureException(
    exception,
    stackTrace: stackTrace,
  );
}
```

## Additional resources
[Sentry manual setup](https://docs.sentry.io/platforms/dart/guides/flutter/manual-setup/)