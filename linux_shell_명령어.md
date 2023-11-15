# nohup
리눅스나 유닉스 시스템에서 백그라운드로 프로세스를 실행시키고, 해당 터미널이 종료된 후에도 그 프로세스가 계속 실행되게 하는 스크립트
* 기본 구조
```shell
$ nohup <process_name>
   ex1) nohup run.sh
   ex2) nohup uvicorn main:app --reload --host=0.0.0.0 --port=8000
```

* OZScheduler Start Shell(Background)
```shell
nohup sh ./scheduler.sh 1>/dev/null 2>&1 &
```
_1>/dev/null_ : 표준 출력(standard output)을 /dev/null로 리다이렉션. 이는 모든 표준 출력을 버린다는 의미로, 프로세스에서 나오는 모든 메시지나 결과가 무시

_2>&1_ : 표준 에러(standard error)를 표준 출력으로 리다이렉션. 따라서 표준 에러도 /dev/null로 보냄

_&_ : 프로세스를 백그라운드에서 실행. 쉘 프롬프트를 다시 획득할 수 있게 해주고, 명령어를 실행한 터미널과의 연결을 끊어 독립적으로 실행

***

# ps
현재 실행 중인 프로세스(Process)에 대한 정보를 보여주는 명령어
* Option
 > ps -e 또는 ps aux : 시스템에 실행 중인 모든 프로세스에 대한 정보를 표시합니다.  
 > ps -f 또는 ps -l : 각 프로세스에 대한 상세 정보를 표시합니다. 이에는 PID (프로세스 ID), PPID (부모 프로세스 ID), CPU 및 메모리 사용 등이 포함됩니다.  
 > ps -u username : 특정 사용자가 소유한 프로세스에 대한 정보를 표시합니다.  
 > ps -x : 컨트롤 터미널이 없는 프로세스를 포함하여 모든 프로세스를 표시합니다.  
 > ps -o format : 원하는 출력 형식을 지정할 수 있습니다.  
 > ps --sort=column 또는 ps aux --sort=-%cpu : 지정된 열을 기준으로 출력을 정렬합니다.  

글자색은 <span style="color:red">span HTML태그를 이용</span>하면 됩니다.