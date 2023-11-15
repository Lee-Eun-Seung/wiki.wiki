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