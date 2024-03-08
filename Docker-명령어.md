# Docker 명령어
```
service docker start
docker composer up    # docker-compose.yaml 파일이 있는 위치에서 실행

```

# EmailOperator
## 사전 설정 작업(Google)
* 구글 메일 서버 사용
* Gmail -> 설정 -> 모든 설정 보기 -> 전달 및 POP/IMAP -> IMAP 사용
* 구글 계정관리 -> 보안 -> 2단계 인증 -> 앱비밀번호 셋팅
## 사전 설정 작업(Airflow)
* Docker-compose.yaml 편집(environment 항목에 추가)
```
    AIRFLOW__SMTP__SMTP_HOST: 'smtp.gmail.com'
    AIRFLOW__SMTP__SMTP_USER: '{gmail 계정}'
    AIRFLOW__SMTP__SMTP_PASSWORD: '{앱비밀번호}'
    AIRFLOW__SMTP__SMTP_PORT: 584
    AIRFLOW__SMTP__SMTP_MAIL_FROM: '{gmail 계정}'
```

# PythonOperator
## 파이썬 오퍼레이터(가장 많이 쓰이는 오퍼레이터)
* 라이브러리 가져오기: from airflow.operators.python import PythonOperator
* PythonOperator: 정의된 파이썬 함수를 실행시키는 오퍼레이터
* BranchPythonOperator: 파이썬 함수 실행 결과에 따라 task를 선택적으로 실행시킬 때 사용되는 오퍼레이터
* ShortCircuitOperator: 파이썬 함수 실행 결과에 따라 후행 task를 실행하지 않고 종료시킬 수 있는 오퍼레이터
* PythonVirtualennvOperator: 파이썬 가상환경 생성 후 job 수행하고 마무리되면 가상환경 삭제하는 오퍼레이터
* ExternalPythonOperator: 기존에 존재하는 파이썬 가상환경에서 job 수행하게 하는 오퍼레이터

# 파이썬 모듈 경로 이해
* from airflow.operators.python import PythonOperator
* 파이썬은 sys.path 변수에서 모듈의 위치를 검색
* sys.path에 값을 추가하는 방법
  1) 명시적으로 추가(예: sys.path.append('/home/hnyu'))
  2) OS 환경변수 PYTHONPATH에 값을 추가
* Airflow는 자동적으로 dags 폴더와 plugins 폴더를 sys.path에 추가함(컨테이너에서 airflow info 명령을 실행해보기)

# 궁금증
* 기준일 도래한 경우/도래하지 않은 경우 각각 Trigger DAG를 실행하면 어떻게 될까?