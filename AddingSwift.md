### Adding a .swift file to `rtn-centered-text-swift-lib`

Just added a simple .swift file, with content like this (RTNCenteredText.swift):

```swift
@objc
class HelloFromSwift {
  @objc
  func sayHello() {
    print("Hello from Swift!")
  }
}
```


```sh
RCT_NEW_ARCH_ENABLED=1 pod install
```

But then running I'm getting this error
  
```
...
[!] The following Swift pods cannot yet be integrated as static libraries:

The Swift pod `rtn-centered-text-swift-lib` depends upon `React-Fabric`, `React-graphics`, `React-utils`, and `React-debug`, which do not    define modules. To opt into those targets generating module maps (which is necessary to import them from Swift when building as static libraries), you may set `use_modular_headers!` globally in your Podfile, or specify `:modular_headers => true` for particular dependencies.
```

One solution is USE_FRAMEWORKS=1 so try again:

```sh
USE_FRAMEWORKS=static RCT_NEW_ARCH_ENABLED=1 pod install
```

