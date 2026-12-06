---
title: "Famue PA03용 LineageOS 17.1"
date: 2026-12-04
last_modified_at: 2026-12-04
categories: [ "맨든것" ]
excerpt: "루팅보다 더 재밌다"
---

For the English documentation on how to install LineageOS on Famue PA03, see [here](https://gist.github.com/sinusinu/b21da95fe6539b8992182533abb8c89d).

## 어서옵쇼

<img src="../../assets/images/famue-pa03-lineage/pa03-lineage.jpg" style="display:block; margin-left:auto; margin-right:auto">
<div class="img-cap">"굳이 루팅이 필요할까 싶다" - 시누, 한 달 전</div>

루팅도 해봤지만 결국 루팅만으로는 만족할 수 없어 커스텀 롬을 올렸다.

## 각종 링크

[디바이스 트리 (GitHub)](https://github.com/sinusinu/android_device_alps_PA03)

[최신 릴리즈 (GitHub)](https://github.com/sinusinu/android_device_alps_PA03/releases/latest)

## 설치 방법

1. 최신 릴리즈의 `recovery.img` 파일과 `lineage-17.1-(날짜)-UNOFFICIAL-PA03.zip` 파일을 다운받는다.
2. 부트로더 언락을 한다.
3. `fastboot flash recovery recovery.img`
4. 설치된 LineageOS 리커버리로 들어간다.
5. `lineage-17.1-(날짜)-UNOFFICIAL-PA03.zip` 파일을 설치한다.
6. 첫 설치일 경우 공장초기화한다.
7. 첫 부팅 후 설정을 마친 뒤 홈 화면에서 1분 가량 기다렸다가 한 번 재시작한다.
8. 끝!

## 이야기 타임

### 루팅!

PA03은 확실히 괜찮은 기기였지만, 묘한 커스텀이 되어있는 순정 펌웨어는 역시 인터넷에 연결하기에 충분한 신뢰를 주지 못했고, 오프라인 음악 감상이 슬슬 질려가기 시작할 즈음 먼저 순정 펌웨어를 유지한 채로 루팅을 해보려 했다.

옛날옛적 진저브레드 시절에 취약점을 이용한 루팅이나 좀 해 봤던 입장에서 요즘 기기는 어떻게 루팅을 하나 궁금했는데, 부트로더가 막혀있는 기기들은 여전히 취약점 위주의 루팅 솔루션을 써야 하지만 오랜 시간이 지나며 요즘은 공격 벡터가 많이 사라진 상태고, 부트로더를 열 수 있고 부트 파티션을 추출할 수 있는 기기는 부트로더를 열고 부트 파티션의 램디스크에 Magisk 등 루트 권한을 제공하는 저수준 바이너리를 주입한 뒤 유저랜드에서 그 바이너리를 통해 권한을 획득하는 방식의 루팅이 가장 흔한 것 같더라.

PA03은 부트로더를 손쉽게 언락할 수 있었고, 대다수의 MediaTek AP에 내장된 BROM Mode와 통신할 수 있는 `mtkclient`라는 툴을 통해 부트 파티션을 포함한 모든 파티션을 추출해낼 수 있었다.

변경한 이미지를 다시 플래싱할 때는 `fastboot`를 이용할 수 있었고, 부트로더 락 외에 특별한 보호 조치는 걸려있지 않아 루팅까지는 손쉽게 달성할 수 있었다.

<img src="../../assets/images/famue-pa03-lineage/pa03-root.jpg" style="display:block; margin-left:auto; margin-right:auto">
<div class="img-cap">루팅은 생각보다 훨씬 쉬웠다</div>

### 커펌!

하지만 요즘은 순정 안드로이드도 많이 좋아져서 그런지, 순정 펌웨어에 고작 루팅만 하는 것만으로는 특별히 대단한 개조가 된다던지 뭐가 엄청 좋아진다던지 그런 건 없더라. 애초에 웬만한 기능은 순정이나 아님 `adb shell`에서 전부 다 사용할 수 있고, AOSP가 아닌 애매한 커스텀이 된 순정 펌웨어에 먹히는 무슨 패치같은게 있을 리도 없고.

루팅까지 했음에도 여전히 재미없는 PA03을 보니, 이렇게 됐으니 "기왕 시작한 김에" 아예 커스텀 펌웨어를 올려봐야겠다 싶었다.

제조사가 커널 소스 코드를 줄 리가 없으니 커널은 순정 펌웨어의 것을 그대로 사용해야 할테고, 순정 커널 버전이 3.18.119였기에 커널 4.x를 필요로 하는 안드로이드 11 이상은 못 올린다. 따라서 안드로이드 버전은 순정과 똑같은 안드로이드 10(LineageOS 17.1)밖에 선택지가 없었다. 뭐, 같은 버전이면 포팅하기도 쉽겠지.

고딩 때 친구가 비슷한 작업을 하던 걸 어깨 너머로 구경한 적이 있었어서, 안드로이드 커스텀 펌웨어를 만들려면 어디를 찾아보고 무엇을 만들어야하는지 어렴풋이 알고는 있긴 했는데, 직접 해보려니 역시 이해가 되지 않는 부분이 많이 있었다.

다행히 요즘은 세상이 좋아져서 적절한 힌트를 툭툭 던져주는 멍청이가 하나 생겼으니, 대부분의 작업은 클로드가 어디어디에 무슨무슨 파일을 만들어야 한다고 알려주면 내가 순정 덤프에서 필요한 값을 뽑아내 빈 자리를 채우는 식으로 이루어졌다.

여담이지만 AI가 이제 코딩을 사람보다 잘 하느니 프로그래머가 대체될 거라느니 하는 사람들은 뭘 보고 그런 소리를 하는 건지 모르겠다. 이 작업을 하면서 "You're right, I was wrong"을 정말 셀 수 없이 많이 읽었다. 내가 빈약하게나마 알고 있어서 오류를 짚을 수 있었으니 망정이지, 아무것도 모르는 사람이 "해줘"하고 팔짱 끼고 있었다간 훨씬 오랜 시간이 걸려 엉망진창으로 기워진 쓰레기가 나왔을 게 뻔히 보인다.

아무튼 그래서 값 하나 파일 하나 줄줄이 끼워간 끝에, 처음으로 SurfaceFlinger가 살아난 걸 봤을 땐 비명이 절로 나왔다.

<img src="../../assets/images/famue-pa03-lineage/pa03-lineage-first-boot-1.jpg" style="display:block; margin-left:auto; margin-right:auto">
<div class="img-cap">첫 부트 애니메이션</div>

...물론 이제 와서 보면 이 때는 한 20% 정도 온 거였지만...

<img src="../../assets/images/famue-pa03-lineage/pa03-lineage-first-boot-2.jpg" style="display:block; margin-left:auto; margin-right:auto">
<div class="img-cap">건강의 신호 (아님)</div>

그래도 순정 커널을 그대로 사용하고 각종 드라이버도 순정 덤프에서 그대로 뽑아와 사용한 덕에, 포팅은 상당히 빠른 속도로 진행되었다. 부팅 안 되는 벽돌 첫 플래싱부터 "괜찮은데?"까지 대략 4일 정도 걸린 것 같다.

다만 순정 커널과 순정 드라이버를 그대로 사용하고 있는 만큼, 커펌의 의도가 보안이었다면 이를 완벽하게 해결하지는 못했다고 할 수 있겠다. 보통은 안드로이드 런타임 위에서 그치겠지만 의지로 가득 찬 악인이라면 커널과 드라이버에도 백도어를 심어놓을 수 있겠지. 덤으로 LineageOS 17.1의 보안 패치도 멈춘 지 오래고...

그래도 순정 펌웨어보다 훨씬 많은 커스텀이 가능하고, 수상한 선탑재 애플 뮤직 스포티파이 앱 같은 것도 없고, 무거운 Play 서비스 없이 훨씬 빠르고 쾌적한 경험을 얻는 정도의 목적은 완벽하게 달성했다고 본다.

적어도 순정 펌웨어는 인터넷에 연결되면 뭔지 모를 온갖 것들을 다운로드하려고 발악을 했었는데 LineageOS는 그냥 인터넷에 물려놔도 내가 아무것도 안 하면 네트워크 요청도 아무것도 안 가긴 하더라.

<img src="../../assets/images/famue-pa03-lineage/pa03-lineage-version.jpg" style="display:block; margin-left:auto; margin-right:auto">
<div class="img-cap">일단 재미로는 4만원 뽕뽑기 성공</div>

## 관련 포스트

[충동구매한 Famue PA03 리뷰](../famue-pa03/)