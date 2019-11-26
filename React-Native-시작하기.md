# React Native 시작하기

## 설치

### 설치 방법

리액트 네이티브를 시작하기 전 react native 앱을 설치하기 위해서는 두가지 방법이 있습니다.

- Expo CLI
- React Native CLI

Expo CLI 를 사용하면 Xcode나 Android Studio를 설치하지않고 프로젝트를 시작할 수 있기때문에 매우 쉽게 React-native를 시작할 수 있지만 확장이 힘들기 때문에 여기서는 전통적 방법인 React Native CLI 사용 방법에 대해서 설명하겠습니다.

## React Native Cli 환경 설치

React Native를 사용하기 전 일단 설치해야 할 것이 있습니다. React Native CLI(React Native 명령 행 인터페이스), Python2, JDK, Android Studio가 그것입니다.

윈도우즈에서는 윈도우즈 설치 관리자인 [초코라떼(Chocolatey)](https://chocolatey.org/install) 프로그램을 이용해서 간편하게 필요한 프로그램들을 설치할 수 있습니다. 우선 초코라떼를 설치합니다.

### 초코라떼 설치

[이곳](https://chocolatey.org/install)을 방문하면 설치 방법이 나와 있습니다.

1. `명령 프롬프트`를 **관리자 권한**으로 실행합니다. **반드시** 관리자 권한으로 실행해야 합니다. 검색창에서 `명령 프롬프트`를 검색한 후 검색된 명령 프롬프트 위에서 오른쪽 클릭하여 `관리자 권한으로 실행`을 누릅니다.
2. 다음 문자열을 복사하여 명령 프롬프트에 붙여넣기 한 후 실행합니다.

    ```cmd
    @"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
    ```

3. 에러없이 설치가 끝났으면 명령 프롬프트에 `choco` 또는 `choco -?`를 입력하여 실행을 해봅니다.
4. 더 자세한 사용법은 [이곳](https://chocolatey.org/docs/getting-started)을 참조합니다.

### Node, Python2, JDK 설치

[Node](https://nodejs.org/ko/), Python2, JDK가 이미 설치되어 있으면 생략해도 됩니다. 설치 안된 프로그램들만 설치하시면 됩니다. python2는 파이썬3가 설치되어 있으면 설치하지 않아도 된다고 하는데 정확한 것은 아닙니다. 제 경우는 파이썬3가 이미 설치되어 있어서 파이썬2를 설치하지 않았는데도 아직까지는 문제가 없었습니다. 설치는 앞에서 설치한 초코라떼를 이용합니다.

**관리자 권한**으로 `명령 프롬프트`를 실행하고 다음을 실행합니다.

```cmd
choco install -y nodejs.install python2 jdk8
```

nodejs lts(long term support) 버전을 설치하려면 위 `nodejs.install` 대신에 `nodejs-lts`라고 입력하면 됩니다.

> 참고로 노드와 JDK를 직접 다운 받아 설치할 수 있습니다. 노드를 직접 설치할 경우 Node 8.3 이상인지 확인해야합니다. [노드 설치하기.](https://nodejs.org/ko/)
>
> JDK는 8버전을 설치합니다. [JDK 8 다운.](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
)

### React Native CLI 설치

위 설치가 끝나면 React Native CLI 설치를 시작합니다. 명령 프롬프트를 열고 다음 명령을 실행합니다.

```cmd
npm install -g react-native-cli
```

> 가끔 `Can not find module 'npmlog'` 라는 오류가 발생할 수 있는데 이럴땐 직접 npm을 설치합니다. 리눅스에서는 `curl -0 -L https://npmjs.org/install.sh | sudo sh`을 실행합니다.

### Android 개발환경

React Native를 위한 준비단계로 마지막 하나는 Android Studio를 설치해 Android의 개발 환경을 만드는 것입니다.

1. Android Studio 설치

    [Android Studio 설치하기](https://developer.android.com/studio/index.html)

    설치유형을 선택하라는 메세지가 뜨면 "Custom(사용자 정의)" 버튼을 눌러 아래의 것들이 체크되어있는지 확인합니다.

    - Android SDK
    - Android SDK Platform
    - Performance (Intel ® HAXM)([AMD 참조하기](https://android-developers.googleblog.com/2018/07/android-emulator-amd-processor-hyper-v.html))
    - Android Virtual Device

    "Next" 버튼을 눌러 컴포넌트들을 모두 설치합니다. 설치가 완료되고 Welcome 화면이 뜨면 다음 단계를 진행합니다.

2. Android SDK 설치

    Android Studio는 가장 최신의 Android SDK를    설치합니다. 추가적인 Android SDK는 Android Studio의 SDK Manager에서 설치할 수 있습니다.

    SDK Manager는 "Welcome to Android Studio" 화면에서 볼 수 있습니다. "Configure"를 누르고 "SDK Manager"를 선택하면 됩니다.

    ![SDK Manager](images/GettingStartedAndroidStudioWelcomeWindows.png)

    > SDK Manager는 또한 Android Studio의    "Preferences"에서 찾을 수 있습니다. `Appearance & Behavior > System Settings > Android SDK`.

    SDK Manager에 있는 "SDK Platforms"를 선택하면 오른쪽 하단에 있는 "Show Package Details"를     체크합니다.

    `Android 9 (Pie)`를 확장하고 다음 항목이    체크되어있는지 확인합니다.

    - Android SDK Platform 28
    - Intel x86 Atom_64 System Image 또는 Google APIs     Intel x86 Atom System Image

    "SDK Tools"를 누르고 "Show Package Details" 옆의 확인란을 선택합니다. "Android SDK Build-Tools" 항목을 확장해 `28.0.3`이 선택되어있는지 확인합니다.

    마지막으로 "Apply"를 누르고 Android SDK와 관련 빌드 툴을 설치완료합니다.

3. ANDROID_HOME 환경 변수 구성하기.

    앱을 제대로 빌드하려면 환경 변수를 설정해야합니다.
    이 단계는 매우 **중요**합니다.

    Windows 제어판에서 `시스템 및 보안 > 시스템 > 고급 시스템 설정` 을 누르면 새로운 창이 뜹니다. 거기서 하단에 있는 `환경변수` 버튼을 누릅니다.

    그럼 두 가지 상자가 나오는데 위 상자는 사용자 변수, 아래 상자는 시스템 변수입니다. `시스템 변수`에 있는 `새로만들기` 버튼을 누르고 변수 이름은 `ANDROID_HOME`, 변수 값은 Android SDK 설치 경로를 지정합니다. 기본 Android SDK 설치 경로는 다음과 같습니다.

    ```cmd
    c:\Users\YOUR_USERNAME\AppData\Local\Android\Sdk
    ```

    여기서 `YOUR_USERNAME`은 사용자 계정 이름입니다.

    ![환경변수설정](images/GettingStartedAndroidEnvironmentVariableANDROID_HOME.png)

    환경변수를 추가 했다면 새로운 명령 프롬프트를 열어 환경변수가 제대로 설정되었는지 확인해봅니다. 명령 프롬프트에서 다음과 같이 실행했을 때 설정된 값이 출력되어야 합니다.

    ```cmd
    echo %android_home%
    ```

4. platform-tools 경로 설정하기

    위에서와 마찬가지로 Windows 제어판에서 `시스템 및 보안 > 시스템 > 고급 시스템 설정` 을 누르면 새로운 창이 뜹니다. 거기서 하단에 있는 `환경변수` 버튼을 누릅니다.

    `시스템 변수` 항목 중에서 `Path`를 두번 눌러 편집합니다. 변수 이름 중 `Path`를 선택하면 경로를 추가할 수 있게 나오는데 `새로만들기`를 누르고 platform-tools의 경로를 지정합니다. 기본 위치는 다음과 같습니다.

    ```cmd
    c:\Users\YOUR_USERNAME\AppData\Local\Android\Sdk\platform-tools
    ```

    여기서도 `YOUR_USERNAME`은 자신의 계정이름으로 변경해야합니다.

### 새로운 앱(Application) 만들기

이제 드디어 새 React Native 프로젝트를 생성할 준비가 끝났습니다. React Native 명령 인터페이스를 사용해 "FirstProject"라는 새로운 프로젝트를 만들어 봅니다.

```cmd
react-native init FirstProject
```

### Android 기기 준비

React Native Android 앱을 실행하려면 필수적으로 안드로이드 기기가 필요합니다. 두 가지 경우로 나뉘는데 물리적 기기와 PC에서 실행할 수 있는 가상기기(Virtual Device)입니다. 대부분 가상기기를 많이 사용하지만 컴퓨터 성능이 따라주지 못하면 물리적 기기를 사용할 것을 추천합니다.

#### 가상기기 추가

안드로이드 스튜디오를 실행합니다.

안드로이드를 설치하면 [가상기기 생성](https://developer.android.com/studio/run/managing-avds.html) 과정을 볼 수 있었을 것입니다. `Create Virtual Device`를 선택하고 원하는 폰을 선택한 후 `Next`를 누릅니다. 그런 다음 `Pie API Level 28` 이미지를 선택합니다. `Next`를 누르고 `Finish`를 눌러 가상기기 설치를 마칩니다.

#### 명령 프롬프트(CMD)에서 가상기기 실행

명령 프롬프트(cmd) 창을 통해서 가상기기를 실행할 줄 모른다면 Android Studio를 실행 시킨후 가상기기를 실행 시키는 방법을 쓸겁니다.
하지만 이는 시간적으로, 그리고 컴퓨터의 성능에도 별로 도움이 되지 않습니다. 그래서 cmd 창을 이용해 실행시키는 방법을 설명하겠습니다.

1. 자신의 컴퓨터에 emulator파일 경로를 찾습니다.

   저의 경우 C:\Users\\(User_name)\AppData\Local\Android\Sdk\emulator 에 위치해있었습니다. Android Studio를 설치할 때 따로 경로를 설정한 기억은 없음으로 아마 기본 설정 경로인것 같습니다.

2. cmd 창에서 emulator 파일의 경로로 이동합니다.

    ```cmd
    > cd C:\Users\\(User_name)\AppData\Local\Android\Sdk\emulator
    ```

3. 자신의 컴퓨터에 있는 emulator를 확인합니다.

    명령어: emulator -list-avds

    ```cmd
    > C:\Users\\(User_name)\AppData\Local\Android\Sdk\emulator>emulator -list-avds
    > Nexus_5X_API_29_x86
    > Pixel_2_API_28
    ```

    제 컴퓨테엔 Nexus_5X_API_29_x86, Pixel_2_API_28 두 개의 가상기기가 존재함을 알 수 있습니다.

4. 가상기기를 실행합니다.

    명령어 : emulator -avd avd_name [ {-option [value]} … ]

    ```cmd
    > C:\Users\\(User_name)\AppData\Local\Android\Sdk\emulator>emulator -avd Pixel_2_API_28
    ```

    명령어를 보면 옵션을 입력해, 특정한 상황을 줄 수 있지만 저는 옵션을 추가하지 않고 실행시켰습니다.

    실행결과는 아래와 같습니다.

    ```cmd
    > emulator: ERROR: AdbHostServer.cpp:93: Unable to connect to adb daemon on port: 5037
    > emulator: ERROR: AdbHostServer.cpp:93: Unable to connect to adb daemon on port: 5037
    > HAX is working and emulator runs in fast virt mode.
    > Your emulator is out of date, please update by launching Android Studio:
    > - Start Android Studio
    > - Select menu "Tools > Android > SDK Manager"
    > - Click "SDK Tools" tab
    > - Check "Android Emulator" checkbox
    > - Click "OK"
    ```

    저의 경우 emulator의 파일중 adb.exe가 최신화되지 않아 발생한 error입니다. Android Studio를 통해 최신화를 해주면 된다고 방법도 알려주고 있으니 최신화를 시켜주면 됩니다. 그리고 위의 error가 발생했지만 가상기기는 실행이되었습니다. Performance가 좋지 않을 수 있어 띄워주는 경고였습니다.

5. 종료하기

    가상기기를 닫게 되면 아래와 같은 문장이 cmd창에 출력되고 종료됩니다.

    ```cmd
    > emulator: Saving state on exit with session uptime 68633 ms
    ```

### React Native 앱(Application) 실행하기

먼저 안드로이드 기기를 실행한 후, React Native 프로젝트 폴더 안에서 'react-native run-android'를 실행합니다.

```cmd
cd FirstProject //프로젝트 폴더로 이동
react-native run-android //실행하기
```

모든게 완벽히 실행됐다면 에뮬레이터에서 새로운 앱이 보일것입니다.

### 앱 수정하기

이렇게 만들어진 새로운 앱을 우린 계속 수정해나가고 만들어낼것입니다.

- `App.js`를 선택한 텍스트 편집기에서 일부 행을 편집해 봅니다.
- 안드로이드 기기에서 `R+R` 키를 누르면(빠르게 2번 클릭) 새로고침 됩니다.
- 코드에 버그가 있으면 빨간 화면이 뜨는데 디버깅을 할 시간입니다.

## VS Code 사용법

1. 가상기기를 실행합니다.

2. 명령 프롬프트에서 프로젝트 폴더로 이동합니다.

    ```cmd
    cd FirstProject
    ```

3. 다음과 같이 VS Code를 실행합니다.

    ```cmd
    code .
    ```

4. 원하는 코드를 수정하고 저장합니다.
5. 가상기기에서 R을 2번 눌러 새로고침 합니다.

### 참고사항

프로젝트를 한번 실행 해보고 나서 그 다음 실행을 하는 경우가 있을 것입니다. 이 때, App을 수정하기 위해서 텍스트 편집기와 Android Studio에서 Virtual Device를 실행시킵니다. 텍스트 편집기에서 App.js의 코드를 수정한 뒤, Virtual Device에 변화를 바로 확인하기 위해서 R+R을 누른다면 Development Server에 연결되지 않았다는 오류 창이 보여질 것입니다.

시작하는 과정에서 생략한 부분이 있기 때문입니다.

시작 할 때, 텍스트 편집기와 Virtual Device 실행 그리고 cmd창을 통해

```cmd
cd [프로젝트의 경로]
react-native run-android
```

를 입력해서 react-native 가 android를 동작하게 해야합니다. 이 과정을 거친 후 수정 및 실행을 진행하면 제대로 동작 할 것입니다.

## 참조 사이트

- [페이스북 리액트 네이티브 시작하기](https://facebook.github.io/react-native/docs/getting-started)
