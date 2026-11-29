# Static Analysis

Useful resources and tools:

- [Flutter - Security False Positives](https://docs.flutter.dev/reference/security-false-positives)


Dump flutter packages, after unpacking the APK/IPA:  

```shell
# Android
strings lib/arm64-v8a/libapp.so | grep package: | cut -d '/' -f 1 | sort | uniq 

# iOS
strings Frameworks/App.framework/App | grep package: | cut -d '/' -f 1 | sort | uniq 
```

Extract Dart classes, methods and members from the AOT Runtime - `libapp.so` using [blutter](https://github.com/worawit/blutter):

```shell
python blutter.py <APK or libapp.so> <output dir>  
```

- Always inspect `pp.txt` which may contain useful information such as hardcoded API Keys, usernames, password, etc.

Extract Dart pseudo code using [flutterdec](https://github.com/caverav/flutterdec) with `blutter` backend:

```shell
# Using FLUTTERDEC_BLUTTER_PY - requires blutter venv to be activated
FLUTTERDEC_BLUTTER_PY="<blutter .py location>" flutterdec decompile --adapter-backend blutter --function-scope app-unknown --app-package <app package> --out <results output dir> <target APK>

# Using FLUTTERDEC_BLUTTER_CMD - specify the whole command for running blutter
FLUTTERDEC_BLUTTER_CMD="</blutter/venv/bin/python> <blutter .py location>" flutterdec decompile --adapter-backend blutter --function-scope app-unknown --app-package <app package> --out <results output dir> <target APK>
```

- `--function-scope app-unknown`: filter out Flutter and Dart internals
- `--app-package: <app package>`: include only specific package classes


Check if iOS app is obfuscated:

```shell 
strings Frameworks/App.framework/App | grep -E 'Controller|Repository|Service|ViewModel'
```

- Obfuscation is present if is not possible to recover any class name. 
- **Beware**: there may be references to third-party classes from external modules or plugins; look for class names which are likely to correspond to first-party code.

**Note**: Flutter obfuscation affects class and methods names but not static strings (e.g. containing hardcoded sensitive information) and may not rename all class members names. - [Flutter Docs - Obfuscate](https://docs.flutter.dev/deployment/obfuscate)
