본 가이드는 안드로이드 개발자를 위한 페이지이며 SDK 다운로드 정보를 참고하여 필요한 개발환경 구성이 완료된 상태를 기준으로 구성되어 있습니다.

baas.io에서는 앱 개발자 분들이 많이 사용하시는 사용자 관리, 파일 업/다운로드, Push 메시지 송/수신, 고객센터 등의 기능을 손쉽게 사용할 수 있는 클라우드 기반 서비스를 제공합니다.

baas.io에서 제공되는 Android SDK는 REST API에 익숙하지 않은 Android 개발자 분들도 간단한 설정만으로 baas.io의 모든 기능을 사용할 수 있도록 구성되어 있습니다


***OS 지원***

- Android OS 2.2 이상 4.2.x 이하

***라이브러리 의존성***

- [Google cloud messaging](http://developer.android.com/google/gcm/index.html)
	- gcm.jar
- [Spring for android](http://www.springsource.org/spring-android)
	- spring-android-core-1.0.1.RELEASE.jar
	- spring-android-rest-template-1.0.1.RELEASE.jar
- [Jackson](http://jackson.codehaus.org/)
	- jackson-core-asl-1.9.1.jar
	- jackson-mapper-asl-1.9.1.jar
- [slf4j](http://www.slf4j.org/)
	- slf4j-android-1.6.1-RC1.jar

***기타 샘플 프로젝트 다운로드***

- [Sample Project(Kitchen Sink)](https://github.com/baasio/baas.io-sample-android/archive/master.zip)
	- baas.io의 기능별로 구현된 샘플
- [Startup Project](https://github.com/baasio/baas.io-startup-android/archive/master.zip)
	- baas.io의 기본설정만 구현된 샘플
- [모바일 고객센터](https://github.com/baasio/baas.io-helpcenter-android/archive/master.zip)
	- baas.io의 모바일 고객센터가 구현된 샘플


## 구성

본 페이지는 baas.io Android SDK를 Import하여 새로운 앱을 개발하기 위한 가이드인 Getting Started와 기능별로 SDK의 사용법을 가이드하는 SDK Guide로 구성되어 있습니다.

- [Getting Started](https://github.com/baasio/baas.io-sdk-android/wiki/Getting-Started)
	- baas.io SDK를 이용하여 앱을 생성하는 것을 따라 할 수 있도록 단계별로 설명하고 있습니다. 
- [SDK Guide](https://github.com/baasio/baas.io-sdk-android/wiki/Android-SDK-Guide)
	- baas.io SDK의 구조와 사용법을 기능별로 설명하고 있습니다.
- [Facebook Guide](https://github.com/baasio/baas.io-sdk-android/wiki/Facebook-Guide)
	- Facebook 로그인을 통해 baas.io에 가입/로그인하는 방법을 설명하고 있습니다.
- [Google API Key 발급 Guide](https://github.com/baasio/baas.io-sdk-android/wiki/How-to-Get-Google-API-Key)
	- Google API Key를 발급받는 방법을 설명하고 있습니다. 
- [Reference](https://baas.io/docs/ko/android/reference/)
	- Javadoc으로 각 클래스와 매소드를 설명합니다.

## 기타 참조 링크

- [GCM (Google Cloud Message) Service Guide]((http://developer.android.com/google/gcm/index.html))
- [Facebook Developers Guide - Use Facebook Login](https://developers.facebook.com/docs/howtos/androidsdk/3.0/login-with-facebook/)
- [Facebook Application - configuration](https://developers.facebook.com/apps)
- [Spring for Android](http://www.springsource.org/spring-android)
- [Jackson Java JSON-processor](http://jackson.codehaus.org/)