# Getting Started

본 가이드는 안드로이드 개발자를 위한 페이지이며 SDK 프로젝트를 Import하여 앱을 쉽게 개발하기 위한 가이드입니다. 
baas.io Android SDK 는 오픈소스로 제공되고 있습니다. SDK 코드의 수정이나 개선된 내용은 pull request 를 요청하세요.
android 개발자 여러분의 참여를 환영합니다.
(Eclipse 기준)

## <b>※ 개발하기 전에 다시 한번 체크하기</b> ##

- Android ADT 및 SDK를 항상 최신으로 유지하는 것을 권장합니다. 개발틀로 Eclipse를 이용하시는 분들은 [Installing the Eclipse Plugin 페이지](http://developer.android.com/sdk/installing/installing-adt.html)를 확인하시기 바랍니다.
- Text file encoding 방법이 UTF-8 기준으로 개발되어 있습니다. 사용하시는 개발툴의 Text file encoding 설정이 UTF-8로 되어 있는지 확인합니다.

<br>

## <b>다운로드</b> ##

**git clone**

baas.io android SDK 는 오픈 소스로 제공됩니다. clone을 받으시거나 fork를 하셔서 자유롭게 이용하실 수 있습니다.

	git clone https://github.com/baasio/baas.io-sdk-android.git

**압축(Zip) 파일 다운로드**

	https://github.com/baasio/baas.io-sdk-android/archive/master.zip

<br>

## <b>라이브러리 의존성</b> ##
다음의 라이브러리는 baas.io-sdk-android/BaasioAndroid/libs 에 이미 포함되어 있습니다.

- gcm.jar

	: Push 서비스를 위한 [Google Cloud Messaging](http://developer.android.com/google/gcm/gs.html) 라이브러리입니다.
- jackson-core.asl-1.9.1.jar, jackson-mapper-asl-1.9.1.jar

	: JSON 파서로 [Jackson](http://jackson.codehaus.org/)을 사용하고 있습니다.
- spring-android-core-1.0.0.RELEASE.jar, spring-android-rest-template-1.0.0.RELEASE.jar

	: 서버 통신 모듈은 [Spring for android](http://www.springsource.org/spring-android)를 사용하고 있습니다.
- slf4j-android-1.6.1-RC1.jar

	: 로그를 위한 모듈입니다.

<br>

## <b>SDK 프로젝트 Import</b> ##

<b>Step 1.</b>"File-Import" 를 선택합니다.

![<Import>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/File-Import.png)

<b>Step 2.</b>Import 다이얼로그에서 "General-Existing Projects into Workspace"를 선택하고 "Next"버튼을 선택합니다.

![<Existing Projects into Workspace>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/Existing_Projects_into_Workspace.png)

<b>Step 3.</b>다음 Imprt 다이얼로그 화면에서 "Select root directory"의 "Browse"버튼을 눌러 다운로드 받은 SDK 폴더를 선택하고, "Projects:"에서 BaasioAndroid 프로젝트를 선택하고 "Finish"를 선택합니다.

![<Import BaasioAndroid project>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/select_BaasioAndroid.png)

<b>Step 4.</b>"Project-Clean..."하여 Clean Build하면 Import가 완료됩니다.


<br>

## <b>새로운 앱 개발을 위한 준비</b> ##

<b>Step 1.</b>"New-Android Application Project"를 선택하여 새로운 Project를 생성합니다.

![<New android application project>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/New-Android_Application_Project.png)

<b>Step 2.</b>"New Android Application"에서 필요한 정보를 넣어 주고 "Finish"를 눌러 프로젝트를 생성 해 줍니다.

![<New android application 다이얼로그>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/New_Android_Application.png)

<b>Step 3.</b>생성된 프로젝트에서 오른쪽 마우스를 클릭하여 Properties를 선택합니다.

![<Properties 다이얼로그>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/Project-Properties.png)

<b>Step 4.</b>Properties 다이얼로그에서 Android를 선택하고 아래에 있는 Library에서 Add버튼을 선택합니다.

![<Import>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/Project-Properties-Dialog.png)

<b>Step 5.</b>Projection Selection 다이얼로그에서 BaasioAndroid 프로젝트를 선택하고, "OK"를 선택하시면 모든 준비가 완료됩니다.

![<Import>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/Project_Selection.png)
