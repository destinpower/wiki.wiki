Revision History
23.1.18 : June.Shin - init version   
23.2.14 : June.Shin - RS232 PC Updater 파일 다운로드 링크 업데이트(Console log 활성화-업데이트 실패 줄어 듬)
***
기존에는 펌웨어 파일인 .out파일을 UNIFLASH 프로그램과 JTAG를 이용하여 업데이트 하였음.
유지 보수가 많아짐에 따라 업데이트의 편의를 위해 RS232업데이트 기능을 추가함.
 
MCU의 FLASH중 A영역에는 RS232 업데이터를 FLASH B영역은 펌웨어 영역으로 사용한다.
FLASH A에 RS232 업데이터는 Jtag으로 업데이트 해줘야 하며, 그 후에는 RS232업데이터가 동작하게 되면서 
RS232로 펌웨어 업데이트가 가능하다. 

   
# 1. [최초 1회] JTAG으로 RS232 업데이터 설치
생산된 보드에 최초 1회는 RS232업데이트를 지원해주는 펌웨어를 설치해야 한다.
펌웨어 이름은 "flash_rom.out"파일이며 UNIFLASH로 Jtag을 연결하여 펌웨어를 설치한다.
설치 후 Jtag을 빼면 LED25번이 1초 간격으로 빠르게 5회 깜박이면 이 때 부터 RS232로 업데이트가 가능하다.
![image](https://user-images.githubusercontent.com/81146457/212626908-15afb769-e51b-45ad-a77a-3a0a4eb1c748.png)

**이 작업은 한번 했으면 다시는 할 필요가 없음. 이 작업이 되지 않고 이미 현장에 나간 장비들은 위 작업을 해줘야 한다.**   

# 2. PC RS232컨버터로 MCU 펌웨어 업데이트
RS232로 펌웨어를 업데이트 하기 위해서는 기존 .out파일이 아닌 .hex파일이 있어야 한다. SVM은 V1.00.07부터 .hex로 배포된다.   
첨부된 DP_SW_SVM_CPU1_UPDATER.exe 파일을 실행하여 아래와 같은 순서로 진행한다.
1. "COM PORT"에 PC RS232컨버터 COM번호를 입력    
2. "open"을 눌러 SVM의 펌웨어 파일(hex)를 선택   
![image](https://user-images.githubusercontent.com/81146457/212637810-d8275aa1-6485-4885-b912-cc9f0eb2cd46.png)
   
업데이트가 성공적으로 진행되면 "업데이트 완료." 가 출력되고, 업데이트된 버전이 출력된다.    
(Update Ready/Stop 버튼을 누르면 MCU가 재부팅되면서 펌웨어 업데이트를 시작한다. 만일 "Update Ready/Stop" 눌러도 어떤 이유로 자동으로 재부팅되지 않으면 수동으로 전원 리셋을 수행한다. - MCU 제어전원을 뺏다 꼽으면 된다.)
### 개선할 점
PC용 업데이트 기능을 SVM 모니터링 페이지 추가하면 더 편리하게 업데이트 할 수 있다.


***
## 다운로드
### "flash_rom.out" : Jtag 업데이트 펌웨어   
http://gofile.me/4fNp4/eIQlTdhT4

### "DP_SW_SVM_CPU1_UPDATER.exe" : PC용 .Hex 업데이트 SW   
http://gofile.me/4fNp4/0GyasQrJz

### MCU펌웨어
![image](https://user-images.githubusercontent.com/81146457/212640463-8021e213-ec60-491d-8113-4dc70be0aed8.png)
    
NAS에서 Internal/Portable에 따른 최신 버전을 받으시기 바랍니다.
Portable은 보드 개정 버전에 따라 Rev.o과 Rev.1 로 나뉘어 있습니다.
Portable장비 업데이트 시에는 이경춘 선임 또는 상현씨에게 문의바랍니다.