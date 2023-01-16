Revision History
23.1.16 : June.Shin - init version   

***
기존에는 펌웨어 파일인 .out파일을 TI UNIFLASH SW와 JTAG를 이용하여 업데이트 함.
유지 보수가 많아짐에 따라 업데이트의 편의를 위해 RS232업데이트 기능을 추가하였음.
   
# 1. 최초 1회 JTAG으로 RS232 업데이터 설치
생산된 보드에 최초 1회는 RS232업데이트를 지원해주는 펌웨어를 설치해야 한다.
펌웨어 이름은 "flash_rom.out"파일이며 UNIFLASH로 Jtag을 연결하여 펌웨어를 설치한다.
설치 후 Jtag을 빼면 LED25번이 1초 간격으로 빠르게 5회 깜박이면 이 때 부터 RS232로 업데이트가 가능하다.
![image](https://user-images.githubusercontent.com/81146457/212626908-15afb769-e51b-45ad-a77a-3a0a4eb1c748.png)
   
# 2. RS232로 업데이트
첨부된 DP_SW_SVM_CPU1_UPDATER.exe 파일을 실행하여 아래와 같은 순서로 진행한다.
1. "COM PORT"에 PC RS232컨버터 COM번호를 입력    
2. "open"을 눌러 SVM의 펌웨어 파일(hex)를 선택   
![image](https://user-images.githubusercontent.com/81146457/212637810-d8275aa1-6485-4885-b912-cc9f0eb2cd46.png)
   
업데이트가 성공적으로 진행되면 "업데이트 완료." 가 출력되고, 업데이트된 버전이 출려고딘다.

