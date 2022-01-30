# SwiftGen

> SwiftGen is a tool to automatically generate Swift code for resources of your projects 
> (like images, localised strings, etc), to make them type-safe to use.


대충 자동적으로 프로젝트의 리소스에 대해서 Swift 코드를 생성해주는 툴 ( type-safe 효과를 얻을 수 있음 )

## Configuration File
Swiftgen은 configuration file을 사용해 파일 유형(`string`,`fonts`...)에 따른 다양한 파서와 변수를 정의할 수 있도록 하는 command-line-tool을 제공하는데

`swiftgen config init` 을 통해서 configuration file을 생성할 수 있다.

각 파서는 리소스 타입(`string`,`ib`,`font`,`json` 등)에 해당하므로 각 타입에 대한 상수를 생성할 수 있게된다.

SwiftGen을 사용하려면 간단히 `swiftgen.yml` YAML 파일을 생성(수동으로 생성하거나 `swiftgen config init` 을 통해 생성할 수 있음)한 다음 내용을 채워 프로젝트에 적용시키면 된다.
config file에선 모든 파서에 대해 inputs/outputs/templates/parameters 목록을 나열해야 한다.

예제:
```
strings:
    inputs: Resources/Base.lproj
    outputs:
        - templateName: structured-swift5
            output: Generated/Strings.swift
xcassets:
    inputs:
        - Resources/Images.xcassets
        - Resources/MoreImages.xcassets
        - Resources/Colors.xcassets
    outputs:
        - templateName: swift5
            output: Generated/Assets.swift
```

그 다음 `swiftgen config run` 하거나 `swiftgen` 명령을 하면 configuration file에 설정된 대로 실해된다.

### 적용
이 프로젝트의 경우 크게 Image, Font, Color가 사용될 것이라고 예상되기 때문에 일단 `swiftgen.yml` 파일에 다음과 같이 내용을 추가해주었다.
```
input_dir: RunnerBe-iOS/Resources/
output_dir: RunnerBe-iOS/Resources/

xcassets:
  inputs:
    - Images.xcassets
    - Colors.xcassets
  outputs:
    templateName: swift5
    output: Assets+Generated.swift

fonts:
  inputs:
    - Fonts
  outputs:
    templateName: swift5
    output: Fonts+Generated.swift
```
> 프로젝트 초기에 추가되는 `assets.xcassets` 파일의 경우엔 처음에 지우고 실행했으나 AppIcon, AccentColor등 필수적으로 필요한 요소가 들어있어 다시 생성해주었다.

## Localizable 추가 관련 (220130)
앱에서 UI에 사용되는 문자열에 대하여 이후 로컬라이징이나 리터럴을 그대로 넣는게 마음에 걸려 로컬라이징 파일을 생성한 후에 이 문자열들을 관리하려 SwiftGen에 해당 옵션을 추가하기로 했다.

먼저 로컬라이징 파일을 만들기 위해 Strings 파일을 생성 후 프로젝트에 ko, en 을 사용한다고 체크하였다.(일단은..)

이렇게 했을 때, Localizable.strings가 생성되고 그 하위에 en.lproj, ko.lproj 파일이 생기게 되는데, 실제 Localizable.strings 파일은 존재하지 않고 디렉토리에 en.lproj, ko.lproj 파일만 생성되어 조금 당황하였다.

그래서 .swiftgen 파일에 `Localizable.strings`, `en.lproj, ko.lproj` 이렇게 추가해봤는데 오류가 나서 확인해본 결과 그냥 한 언어에 대해서 생성해주면 추가가 잘 되는 것 같다. 그래서 `en.lproj` 를 .swiftgen에 추가해 주었다.
```
strings:
  inputs:
    - Localization/en.lproj
  outputs:
    templateName: structured-swift5
    output: Localizable+Generated.swift
```

잘 동작하는지 확인해보기 위해 "Hello" 를 Key로 하여 en, kr에 대한 문자열을 추가한 후 확인해보았다.
```
// en.lproj
"Hello" = "Hello";

// kr.lproj
"Hello" = "안녕";
```

```swift
internal enum L10n {
  /// Hello
  internal static let hello = L10n.tr("Localizable", "Hello")
}
// swiftlint:enable explicit_type_interface function_parameter_count identifier_name line_length
// swiftlint:enable nesting type_body_length type_name vertical_whitespace_opening_braces

// MARK: - Implementation Details

extension L10n {
  private static func tr(_ table: String, _ key: String, _ args: CVarArg...) -> String {
    let format = BundleToken.bundle.localizedString(forKey: key, value: nil, table: table)
    return String(format: format, locale: Locale.current, arguments: args)
  }
}
```

그냥 쌩으로 로컬라이징 하기 위해선 lproj에 문자열을 추가한 뒤 다음함수를 이용하면 되는데
```swift
func localizedString(forKey key: String, 
               value: String?, 
               table tableName: String?) -> String
```
           
위 코드에서 `extension L10n` 에서 제대로 호출해주고있는 것으로 보아 swiftgen.yml 파일 내에선 한 언어에 대한 lproj 파일만 input으로 설정해 주어도 되는 것을 알 수 있다.
