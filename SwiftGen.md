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