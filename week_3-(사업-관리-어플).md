## 프로젝트(사업 관리 어플)
<img src="https://github.com/user-attachments/assets/1de8189c-5a57-4370-b9ed-6ea6502eae53" width="750" height="450"/>

## 일정 계획

<img src="https://github.com/user-attachments/assets/8ef1ea7f-8f2c-40f6-9116-d988bbbd84a4" width="750" height="450"/>

## 개발환경(기술 스택 및 설명)
1. 회원가입 및 로그인 기능(사용자의 계정 생성 및 로그인)
-	Firebase Authentication(createUserWithEmailAndPassword, signInWithEmailAndPassword 메소드 사용)
-	Firestore  or Realtime Database(사용자 데이터 관리)
-	Push Notifications(FCM, 로그인 알림)
2. 커뮤니티(게시판 및 채팅)
-	Realtime Database or Firestore(실시간 데이터베이스, 게시물과 채팅 업데이트)
-	StreamBuilder(실시간 데이터 UI에 반영)
-	Push Notifications - Firebase Cloud Messaging(푸시 알림 기능)
3. Q&A 챗봇 기능(답변 챗봇)
-	Dialogflow 또는 Rasa(챗봇 엔진)
-	REST API(챗봇 서버와 Flutter 간의 데이터 통신을 위한 API 호출)
4. 세금 납부 기간 알림 및 캘린더 기능(납부 기한 알림 및 일정 관리)
-	Google Calendar API(캘린더 동기화)
-	Local Notifications & Datetime Picker
5. 증빙자료 촬영 기능(Flutter에서 제공하는 카메라 사용)
-	Google ML Kit or Tesseract OCR(텍스트 추출)
-	Firebase Storage(이미지 클라우드 저장 및 관리)

기술 스택 정리
-	프론트엔드: Flutter
-	백엔드: Firebase, REST API
-	데이터베이스: Firebase Realtime Database or Firestore
-	챗봇: Dialogflow 또는 Rasa(NLP 기반)
-	클라우드 기능: Firebase Cloud Messaging, Firebase Storage
-	API: Google Calendar API

## 시스템 구성도 요약
1.	클라이언트: Flutter 앱 (UI, 사용자 상호작용)
2.	백엔드: Firebase (인증, 데이터 저장, 실시간 커뮤니케이션, 알림)
3.	외부 API: Google Calendar, 챗봇 서비스(Dialogflow)
4.	사용자 요청 → 서버 처리 → 데이터베이스 업데이트 → 사용자에게 결과 반영

## 구현 결과
* 업데이트 예정
