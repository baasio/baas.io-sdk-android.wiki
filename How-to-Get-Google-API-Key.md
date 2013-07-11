baas.io는 GCM(Google Cloud Messaging)을 이용하여 Push 서비스를 제공하고 있습니다.
본 가이드는 Push 서비스를 이용하기 위해 필요한 Google API Key와 Sender ID를 어떻게 생성하는지 설명합니다.

더 자세한 설명은 [Getting Started with GCM](http://developer.android.com/google/gcm/gs.html)을 참고 바랍니다. 

### Step 1. Google 계정 만들기

Google 계정을 만듭니다. 이미 있으시다면 있는 것을 사용하실 수 있습니다.

### Step 2. Google API Project 생성하여 GCM Sender ID를 얻습니다.

1. [Google APIs Console Page](https://code.google.com/apis/console) 페이지로 이동합니다.
2. 생성된 API Project가 없다면 아래의 화면이 보일 것입니다.

	![<Create GCM Project>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/gcm-create-api-proj.png)

	※ 이미 생성된 Project가 있다면 Dashboard 화면이 보일 것입니다. 여기서 새로운 Project를 더 생성할 수 있습니다.

3. Create Project를 클릭하면 브라우저의 URL이 아래와 같은 형태로 보여질 것입니다.

		https://code.google.com/apis/console/#project:4815162342

4. 여기에서 #project: 다음에 표시되는 숫자가 GCM Sender ID 입니다. 여기서는 4815162342가 GCM Sender ID입니다.

### Step 3. GCM Service를 활성화합니다.

1. [Google APIs Console Page](https://code.google.com/apis/console) 페이지에서 Services를 선택합니다.
2. Google Cloud Messaging for Android를 ON으로 설정하여 활성화시킵니다.
3. 약관을 확인하여, 승인을 합니다.

### Step 4. Google API Key를 생성하여 얻어냅니다.

1. [Google APIs Console Page](https://code.google.com/apis/console) 페이지에서 API Access를 선택합니다. 그러면 아래와 같은 화면이 보여집니다.

	![<API Access>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/gcm-api-access.png)

2. Create new Server key 버튼을 클릭하면 아래와 같은 화면이 나타납니다. 특별히 입력하지 않으셔도 됩니다. 

	![<Config server key>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/gcm-config-server-key.png)

3. Create 버튼을 클릭하면 아래와 같이 Api key가 생성되어 보여집니다. 아래 화면에서는 YourKeyWillBeShownHere라는 글자 위치에 표시됩니다.

	![<GCM Api Key>](https://raw.github.com/wiki/baasio/baas.io-sdk-android/images/gcm-api-key.png)

	※ Key를 변경할 필요가 있으시면 Generate new key를 선택하여 새로운 키를 발급 받으실 수 있습니다. 새로운 키를 발급받으시면 이전 키는 24시간까지는 활성화된 상태로 유지됩니다.

<br>

## 축하합니다. 이제 Push 서비스를 이용해보세요!!

이 과정을 통해 생성된 Google API Key와 Sender ID는 baas.io의 Push서비스를 이용하기위한 설정을 할 때 꼭 필요합니다. 꼭 메모하셨다가 사용하시기 바랍니다. 

아래 링크를 클릭하시면 Push 서비스를 활성화하기 위한 가이드로 이동합니다.

[Push 기능 활성화하기](https://github.com/baasio/baas.io-sdk-android/wiki/Getting-Started#step-3-push--)  