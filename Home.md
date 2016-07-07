## 1. Project 선정
 * 본 프로젝트는 2016 웍스모바일 인턴쉽 프로젝트로, iOS에 대한 기초적인 학습과 평가를 위해 선정되었다.
 * iOS의 기본 개발 학습, Github의 사용법 학습을 위하여 선정된 프로젝트는 라인 메신저의 연락처 전송 기능인 Shake It과 QR Code이다.

## 2. 목표 및 예상결과물
 * 1차적인 목표는 iOS Stand Alone Application 제작이다.
 * 위의 목표를 통하여 Bluetooth 통신을 활용한 연락처 송수신 및 QR 코드를 활용한 연락처 공유, 저장이 가능한 Application을 만들어낸다.

## 3. 일정산정
 * 프로젝트 설계 : iOS App 기초 설계, 2016. 07. 05.
 * 기능 설계 및 개발 : 2016. 07. 06 - 2016. 08. 20.
  * QR Code Generator : 
  * QR Code Reader(Camera) : 
  * QR Code Reader(Image) : 
  * 연락처 Data Save : 
  * Acceleration & Gyroscope Sensor Control : 
  * Bluetooth Device Search & Connect : 
  * Bluetooth Communicate : 
 * UI 설계 및 개발 : 2016. 08. 22 - 2016. 08. 26
 * 테스팅 : 2016. 08. 29 - 2016. 09. 02
  * Unit Test

## 4. 시나리오

## 5. 상세기능
 * Accelator Sensor, Gyroscope를 활용하여 사용자의 액션을 인식하는 기능
 * Bluetooth 통신기술을 활용한 연락처 데이터를 송신, 수신 기능
 * 카메라를 이용하여 QR Code의 연락처 데이터를 읽어들이는 기능
 * 저장된 QR Code Image를 인식하여 연락처 데이터를 읽어들이는 기능
 * QR Code에 송신하고자 하는 연락처 데이터를 넣어 만들어내는 기능
 * 만들어진 QR Code를 이미지로 만들어 로컬에 저장하는 기능
 * 전달받은 연락처 데이터를 로컬에 저장하는 기능

 * 차후 개발 고려 항목
  * GPS 정보를 활용하여 주변에 위치한 디바이스와 데이터를 송신, 수신 기능(서버 Required)
  * 자바 환경의 간단한 GPS Matching Server 개발 고려
  * Android Application

## 6. 기술검토
 * Accelator Sensor : Using Core Motion Framework
 * Gyroscope Sensor : Using Core Motion Framework
 * Bluetooth : Using Core Bluetooth Framework or GameKit Framework
 * QR Code Reader : Using AVFoundation Framework (up to iOS 7)
 * QR Code Generator : Using CIFliter

## 7. 설계도
 * 2016. 07. 06. 현재 설계 진행 중.
![Architecture Image](https://github.com/soohan-jang/wos_intern_project/blob/master/intern_project_architecture.png)

## 8. 제약사항
 * 개발에 요구되는 AVFoundation Framework의 AVMetadataObjectTypeQRCode를 사용해야하므로, iOS7 이상의 버전에서 동작한다.
 * Bluetooth 4.0를 활용하므로 iPhone 4s 이상의 단말기에서 정상 동작한다. iPad는 3세대 이상부터 정상 동작한다.

## 9. 이슈내용
 * [Issues](https://github.com/soohan-jang/wos_intern_project/issues)

## 10. 참고문헌
 * [Git 입문 도움 자료](https://backlogtool.com/git-guide/kr/intro/intro1_1.html)
 * [iOS Core Bluetooth Practice](http://code.tutsplus.com/tutorials/ios-7-sdk-core-bluetooth-practical-lesson--mobile-20741)
  * [위의 내용 한글 번역본](http://samse.tistory.com/entry/iOS-7-SDK-Core-Bluetooth-%EC%8B%A4%EC%A0%84-%EC%97%B0%EC%8A%B5)
 * [Bluetooth 4.0 설명 자료](http://www.hardcopyworld.com/ngine/aduino/index.php/archives/1132)
 * [How to bluetooth communication both way](http://stackoverflow.com/questions/19020782/iphone-corebluetooth-central-manager-send-data-to-peripheral)
 * [QR Code Generate - Swift](http://www.appcoda.com/qr-code-generator-tutorial)
 * [QR Code Reader - Swift](http://www.appcoda.com/qr-code-ios-programming-tutorial)

 * Unit Test Guide & Reference
  * [UnitTest Guide](http://seorenn.blogspot.kr/2014/08/xcode-6-unit-test.html)
  * [UnitTest Guide2](http://kyejusung.com/2015/08/xcode-xcode6-%EC%9C%A0%EB%8B%9B%ED%85%8C%EC%8A%A4%ED%8A%B8unit-test-%EA%B0%80%EC%9D%B4%EB%93%9C/)

 * Image Filter Reference
  * [Image Filter List](http://reddolphin.tistory.com/55)
