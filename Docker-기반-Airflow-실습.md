# 0. Mac에 Docker 설치
* https://docs.docker.com/desktop/install/mac-install/
* https://docs.docker.com/get-started/
* Docker Engine(Daemon)과 Docker CLI(Client)
* Docker Desktop 실행
```
sudo docker run hello-world
```

# 1. 아나콘다 설치 후 셋팅
## 가상환경 생성
```
conda create --name sp_mlops_env
```

## To activate this environment, use
```
$ conda activate sp_mlops_env
```

## To deactivate an active environment, use
```
$ conda deactivate
```

## 파이썬 설치
```
$ conda install --name sp_mlops_env python
```

## 가상환경 환경 확인
```
(base) $ conda activate sp_mlops_env
(sp_mlops_env) $ conda env list
(sp_mlops_env) $ conda info --envs
(sp_mlops_env) $ conda env export > environment_sp_mlops.yml
(base) $ conda env create --name new_env -f environment_sp_mlops.yml
```

# 2. Docker
## Docker
* 정의: 컨테이너화 기술을 사용하여 애플리케이션을 패키징하고 배포하는 데 사용되는 오픈 소스 플랫폼. 이를 통해 애플리케이션을 쉽게 배포하고 실행할 수 있음
* 특징: 경량화된 컨테이너를 제공하며, 이는 독립적이고, 이식성이 뛰어나며, 환경에 구애받지 않는 방식으로 애플리케이션을 실행

## Docker 주요 구성 요소:
* Docker Image: 애플리케이션을 실행하는데 필요한 모든 파일과 설정을 포함하는 템플릿
* Docker Container: Image를 기반으로 실행되는 실행 Instance
* Docker Daemon: Docker Image와 Container를 관리하는 background service
* Docker Registry: 외부 Image 저장소. 다른 사람들이 공유한 이미지를 사용할 수도 있고, private하게도 저장 가능
* Docker Client: 사용자가 Docker Daemon과 상호작용하는 Interface

## Docker 생성 단계:
* 1단계: Dockerfile 작성
* 2단계: Dockerfile 내에 스크립트를 실행한다면, 스크립트를 작성
* 3단계: Docker 이미지 빌드
* 4단계: Docker 컨테이너 실행

## Docker로 Airflow 실행
* 1단계: Dockerfile 작성
```
FROM python:3.8-slim

ENV AIRFLOW_HOME=/usr/local/airflow

RUN apt-get update && \
    apt-get install -y gcc libc-dev vim && \
    rm -rf /var/lib/apt/lists/*

RUN pip install apache-airflow

RUN mkdir -p $AIRFLOW_HOME
WORKDIR $AIRFLOW_HOME
RUN airflow db init

COPY my_dag.py $AIRFLOW_HOME/dags/

EXPOSE 8080

CMD airflow webserver -p 8080 & airflow scheduler
```
* 2단계: Dockerfile 내에 스크립트를 실행한다면, 스크립트를 작성
* 3단계: Docker 이미지 빌드
```
docker build -t sp_airflow_image .
```
* 4단계: Docker 컨테이너 실행
```
docker run --name sp_airflow -d -p 8080:8080 sp_airflow_image:latest
```
* 5단계: Airflow 계정 생성
```
docker ps
docker exec -it [컨테이너id 또는 이름] bash
airflow users create \
    --username [사용자명]\
    --firstname [이름]\
    --role Admin \
    --email [이메일 주소]
```
* 6단계: Airflow 접속
> http://localhost:8080

## DAG
```
from airflow import DAG
from airflow.operators.python_operator import PythonOperator
from date time import date time, timedelta

default_args = {
    'owner': 'airflow',
    'start_date': date time(2024, 1, 1),
    ###
}

dag = DAG(
    'example_dag',
    default_args=default_args,
    description='An example DAG'
    schedule_interval=timedelta(days=1),
)

def example_task():
    ###
    pass

task = PythonOperator(
    task_id='example_task',
    python_callable=example_task,
    dag=dag,
)
```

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

# 3. Airflow
## Celery Executor
https://amazelimi.tistory.com/entry/Airflow-LocalExecutor-사용-시-PostgreSQL-설치-Mac-M1-LIM

## Docker Compose
* 여러 개의 도커 컨테이너 설정을 한방에 관리하기 위한 도커 확장 기술. Airflow를 설치하기 위한 도커 컨테이너 세팅 내용이 들어있음
* https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html
```
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/2.9.1/docker-compose.yaml'
mkdir -p ./dags ./logs ./plugins ./config
echo -e "AIRFLOW_UID=$(id -u)" > .env
docker-compose up airflow-init
docker compose --profile flower up
docker compose up -d
컨테이너만 내리기(Ctrl+C) docker-compose down
전체 삭제 docker-compose down --volumes --rmi all
```
https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html
* 컨테이너는 외부 파일을 인식할 수 없다.
* 컨테이너 안에 파일을 만들면 컨테이너 재시작시 파일이 사라진다.

## Airflow 파이썬 버전 확인해서 로컬 환경에 해당 버전의 파이썬 설치하기
```
python -V
```
https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html

## VSCode 설치하기
* VSCode 다운로드: https://code.visualstudio.com/download#
* VSCode 설치, 파이썬 확장팩 설치
* 프로젝트 생성
* 파이썬 가상환경 설정: python -m venv ./venv

## Git 설치
```
brew install git
```

# Task Decorator
## Python Decorator 이해
* 원래의 함수를 감싸서(Wrapping) 바깥에 추가 기능을 덧붙이는 방법
* 함수를 감싼다
  * 파이썬은 함수 안에 함수를 선언하는 것이 가능하고
  * 함수의 인자로 함수를 전달하는 것이 가능하며
  * 함수 자체를 리턴하는 것이 가능하다.
  ```
  def outer func(target_func):
      def inner_func():
          print('target 함수 실행 전입니다.')
          target_func()
          print('target 함수 실행 후입니다.')
      return inner_func
  ```

# 파이썬 함수 인자
## 파이썬 함수인자, *args
* args로 들어온 값은 튜플로 저장된다.
* args에서 값을 꺼낼 때는 인덱스를 이용한다.(예: args[0], args[1])
* args라는 이름 외 다른 이름으로 받아도 됨(예: some_func(*kk):)

## 파이썬 함수인자, **kwargs
* 딕셔너리에서 dict['name'] 시도시, name이라는 키가 없을 때 에러가 발생한다.
  * 이 때 dict.get('name')으로 시도하면 name이라는 키가 없을 때 에러나지 않고 None이 반환되어 상대적으로 안전하다. dict.get('name') or ''의 의미는 name이라는 키가 있으면 value를 꺼내오고 키가 없으면 빈 문자열('')을 받는다는 것을 의미한다.
```
def some_func(**kwargs):
    print(type(kwargs))
    print(kwargs)
    name = kwargs.get('name') or ''
    country = kwargs.get('country') or ''
    print(f'name:{name}, country:{country}')

some_func(name='hjkim', country='kr')
```

# Python Operator: op_args 파라미터
## Case 1. 함수에 일반 변수만 있을 경우
```
def regist(name, sex):
    print(f'이름은 {name}이고 성별은 {sex}입니다')

python_task = PythonOperator(
    task_id='python_task',
    python_callable=regist,
    op_args=['hnyu', 'woman']
)
```
## Case 2. 함수에 일반 변수 + *args도 있을 경우
```
def regist(name, sex, *args):
    print(name)
    print(sex)
    print(args)

python_task = PythonOperator(
    task_id='python_task',
    python_callable=regist,
    op_args=['hnyu', 'woman', 'kr', 'Seoul']
)
```

## Case 3. 함수에 *args 변수만 있을 경우
```
def regist(*args):
    print(args)

python_task = PythonOperator(
    task_id='python_task',
    python_callable=regist,
    op_args=['hnyu', 'woman', 'kr', 'Seoul']
)
```

# Python Operator: op_kwargs 파라미터
## Case 1. 함수에 일반 변수만 있을 경우
```
def regist(name, sex):
    print(f'이름은 {name}이고 성별은 {sex}입니다')

python_task = PythonOperator(
    task_id='python_task',
    python_callable=regist,
    op_kwargs={'name': 'hnyu', 'sex': 'woman'}   # 딕셔너리로 작성
)
```
## Case 2. 함수에 일반 변수 + **kwargs도 있을 경우
```
def regist(name, sex, **kwargs):
    print(name)
    print(sex)
    print(kwargs)

python_task = PythonOperator(
    task_id='python_task',
    python_callable=regist,
    op_kwargs={'name': 'hnyu', 'sex': 'woman', 'country': 'kr', 'city': 'Seoul'}
)
```

## Case 3. 함수에 **kwargs 변수만 있을 경우
```
def regist(**kwargs):
    name=kwargs['name'] or ''
    sex=kwargs['sex'] or ''
    country=kwargs['country'] or ''
    city=kwargs['city'] or ''
    print(f'name은 {name}이고, 성별은 {sex}이고, 국가는 {country}이고, 도시는 {city} 입니다.)

python_task = PythonOperator(
    task_id='python_task',
    python_callable=regist,
    op_args=['hnyu', 'woman', 'kr', 'Seoul'],
    op_kwargs={'phone': '010-1234-1234', 'email': 'hnyu86@naver.com'}
)
```

## Case 4. 일반 파라미터 + *args + **kwargs가 모두 있는 경우에도 변수 전달 가능
```
def regist(name, sex, *args, **kwargs):
    print(name)
    print(sex)
    print(args)
    print(kwargs)

python_task_2 = PythonOperator(
    task_id='python_task_2',
    python_callable=regist,
    op_kwargs={'name': 'hnyu', 'sex': 'woman', 'country': 'kr', 'city': 'Seoul'}
```

# Jinja 템플릿
* 문서(파일)에서 특정 양식으로 작성된 값을 런타임시 실제 값으로 치환해주는 처리 엔진
* 템플릿 엔진은 여러 솔루션이 존재하며 그 중 Jinja 템플릿은 파이썬 언어에서 사용하는 엔진
* 파이썬 기반 웹 프레임워크인 Flask, Django에서 주로 사용(주로 HTML 템플릿 저장 후 화면에 보여질 때 실제 값으로 변환해서 출력)
  * SQL 작성시에도 활용 가능
```
from jinja2 import Template

template = Template('my name is {{name}}')
new_template = template.render(name='hnyu')
print(new_template)
```

## Airflow에서 사용법
* 오퍼레이터 파라미터 입력시 중괄호 {} 2개를 이용하면 Airflow에서 기본적으로 제공하는 변수들을 치환된 값으로 입력할 수 있음
  * 예: 수행 날짜, DAG_ID
  * https://airflow.apache.org/docs/apache-airflow/stable/templates-ref.html
* 모든 오퍼레이터, 모든 파라미터에 Template 변수 적용이 가능하지 않음
* Airflow 공식 문서에서 어떤 파라미터에 Template 변수 적용 가능한지 확인 필요
  * https://airflow.apache.org/docs/apache-airflow/stable/_api/airflow/operators/index.html

# Bash Operator
* 어떤 파라미터에 Template를 사용할 수 있는가?
* 파라미터
  * bash_command (str) (templated)
  * env (dict[str, str]|None) (templated)
  * append_env (bool)
  * output_encoding (str)
  * skip_exit_code (int)
  * cwd (str|None)
```
bash_t1 = BashOperator(
    task_id='bash_t1',
    bash_command='echo "End date is {{ data_interval_end }}"'
)

bash_t2 = BashOperator(
    task_id='bash_t2',
    env={'START_DATE': '{{ data_interval_start | ds }}',    # ds: yyyy-mm-dd 형식
         'END_DATE': '{{ data_interval_end | ds }}'},
    bash_command='echo "Start date is $START_DATE" + ' echo "End date is $END_DATE"'  
) 
```

# Airflow 날짜 개념
## Airflow 날짜 Template 변수
* 예: 일 배치
      _________________________
      |                       |
---이전배치일--------------------배치일---
  2024-03-24                2024-03-25
 = 논리적 기준일               = data_interval_end
 = data_interval_start     = next_execution_date (과거 버전) 
 = dag_run.logical_date
 = ds (yyyy-mm-dd 형식)
 = ts (타임스탬프)
 = execution_date (과거 버전)

## 모든 Template 날짜 변수 출력하기
```
from airflow import DAG
import pendulum
import datetime
from airflow.decorators import task
from pprint import pprint

with DAG(
    dag_id="dags_python_show_templates",
    schedule="15 11 * * *",
    start_date=pendulum.datetime(2024, 3, 8, tz="Asia/Seoul"),
    catchup=True,
) as dag:
    
    @task(task_id="print_task")
    def show_templates(**kwargs):
        pprint(kwargs)
    
    show_templates()
```

# Python 오퍼레이터 with Template
* Python 오퍼레이터는 어떤 파라미터에 Template을 쓸 수 있는가?
* 파라미터
  * python_callable
  * op_kwargs
  * op_args
  * templates_dict
  * templates_exts
  * show_return_value_in_logs
  * https://airflow.apache.org/docs/apache-airflow/stable/_api/airflow/operators/python/index.html
```
def python_function1(start_date, end_date, **kwargs):
    print(start_date)
    print(end_date)

python_t1 = PythonOperator(
    task_id='python_t1',
    python_callable=python_function1,
    op_kwargs={'start_date': '{{ data_interval_start | ds}}',
               'end_date': '{{ data_interval_end | ds }}'}
)

python_t1
```
* Python 오퍼레이터는 **kwargs에 Template 변수들을 자동으로 제공해주고 있음
```
@task(task_id='python_t2')
def python_function2(**kwargs):
    print(kwargs)    # 딕셔너리 형태
    print('ds: ' + kwargs['ds'])
    print('ts: ' + str(kwargs['ts']))
    print('data_interval_start: ' + str(kwargs['data_interval_start']))
    print('data_interval_end: ' + str(kwargs['data_interval_end']))
    print('task_instance: ' + str(kwargs['ti']))

python_function2()
```

# Bash 오퍼레이터 with Macro
## Macro 변수
* Template 변수 기반 다양한 날짜 연산 가능하도록 연산 모듈을 제공하고 있음
* Macro를 잘 쓰려면 파이썬 datetime 및 dateutil 라이브러리에 익숙해져야 함

## 파이썬 datetime + dateutil 라이브러리 이해
```
from datetime import datetime
from dateutil import relative delta

now = datetime(year=2024, month=3, day=10)
print('현재시간: ' + str(now))
print('---------------월 연산---------------')
print(now + relativedelta.relativedelta(month=1))    # 1월로 변경
print(now.replace(month=1))                          # 1월로 변경
print(now + relativedelta.relativedelta(months=-1))  # 1개월 빼기
print('---------------일 연산---------------')
print(now + relativedelta.relativedelta(day=1))      # 1일로 변경
print(now.replace(day=1))                            # 1일로 변경
print(now + relativedelta.relativedelta(days=-1))    # 1일 빼기
print('---------------연산 여러 개---------------')
print(now + relativedelta.relativedelta(months=-1) + relativedelta.relativedelta(days=-1))    # 1개월, 1일 빼기
```

## Bash 오퍼레이터에서 Macro 변수 활용하기
* 예1) 첫번째 task. 매월 말일 수행되는 dag에서 변수 START_DATE: 전월 말일, 변수 END_DATE: 어제로 env 셋팅하기
* 예2) 두번째 task. 매월 둘째주 토요일(6#2)에 수행되는 dag에서 변수 START_DATE: 2주 전 월요일, 변수 END_DATE: 2주 전 토요일로 env 셋팅하기

# Python 오퍼레이터 with Macro

# Xcom (Cross Communication)
* Airflow DAG 안 Task 간 데이터 공유를 위해 사용되는 기술
  * 예) Task1 수행 중 내용이나 결과를 Task2에서 사용 또는 입력으로 주고 싶은 경우
* 주로 작은 규모의 데이터 공유를 위해 사용(Xcom 내용은 메타 DB의 Xcom 테이블에 값이 저장됨)
* 1GB 이상의 대용량 데이터 공유를 위해서는 외부 솔루션 사용 필요(AWS S3, HDFS 등)

## Python 오퍼레이터에서 Xcom 사용하기
### 방법 1) **kwargs에 존재하는 ti (task_instance) 객체 활용
* template 변수에서 task_instance라는 객체를 얻을 수 있으며 task_instance 객체가 가진 xcom_push 메서드를 활용할 수 있음
```
@task(task_id='python_xcom_push_task')
def xcom_push(**kwargs):
    ti = kwargs('ti')
    ti.xcom_push(key="result1", value="value_1")
    ti.xcom_push(key="result2", value=[1, 2, 3])

@task(task_id='python_xcom_pull_task')
def xcom_pull(**kwargs):
    ti = kwargs('ti')
    value_key1 = t1.xcom_pull(key="result1")
    value_key2 = t1.xcom_pull(key="result2", task_ids='python_xcom_push_task')
    print(value_key1)
    print(value_key2)
```
### 방법 2-1) 파이썬 함수의 return 값 활용(1안)
```
@task(task_id='xcom_push_by_return')
def xcom_push_by_return(**kwargs):
    transaction_value = 'status Good'
    return transaction_value

@task(task_id='xcom_pull_by_return')
def xcom_pull_by_return(status, **kwargs):
    print(status)

xcom_pull_by_return(xcom_push_by_return())    # task 데코레이터 사용시 함수 입력/출력 관계만으로 Task flow 정의가 됨
```

### 방법 2-2) 파이썬 함수의 return 값 활용(2안)
```
@task(task_id='xcom_push_by_return')
def xcom_push_return(**kwargs):
    transaction_value = 'status Good'
    return transaction_value    # return한 값은 자동으로 xcom에 key='return_value', task_ids=task_id로 저장됨

@task(task_id='xcom_pull_by_return')
def xcom_pull_return_by_method(**kwargs):
    ti = kwargs['ti']    # return한 값을 꺼낼 때는 key를 명시하지 않아도 됨(자동으로 key='return_value'를 찾음)
    pull_value = ti.xcom_pull(key='return_value', task_ids='xcom_push_by_return')    # return한 Task가 여러 개 있을 때는 task_ids를 찾음
    print(pull_value)

xcom_push_by_return() >> xcom_pull_by_return()
```

## Bash 오퍼레이터에서 Xcom 사용하기
* Bash 오퍼레이터는 env, bash_command 파라미터에서 Template 이용하여 push/pull
```
bash_push = BashOperator(
    task_id='bash_push',
    bash_command="echo STARY && "
                 "echo XCOM_PUSHED "
                 "{{ ti.xcom_push(key='bash pushed', value='first_bash_message') }} && "
                 "echo COMPLETE"    # 마지막 출력문은 자동으로 return_value에 저장됨
)

bash_pull = BashOperator(
    task_id='bash_pull',
    env={'PUSHED_VALUE': "{{ ti.xcom_pull(key='bash_pushed') }}",
         'RETURN_VALUE': "{{ ti.xcom_pull(task_ids='bash_push' }}"},
    bash_command="echo $PUSHED_VALUE && echo $RETURN_VALUE",
    do_xcom_push=False
)
```

# Python & Bash 오퍼레이터 with Xcom
## Python -> Bash 오퍼레이터 Xcom 전달


## Bash -> Python 오퍼레이터 Xcom 전달


# Jupyter notebook 실행
(venv) pip install jupyter
(venv) python -m notebook

# Concepts
## Container
* 어떤 것을 실행하기 위해 필요한 모든 요소를 포함하는 소프트웨어 패키지
* 운영체제를 가상화한 형식이기 때문에, 클라우드에서부터 개인 노트북에 이르기까지 어디서나 실행 가능
* SW 개발팀은 컨테이너화를 통해 더욱 신속하게 작업을 진행하고 효율적으로 소프트웨어를 배포할 수 있음 -> 전례없는 수준의 확장성을 확보하게 됨
* 정의: 애플리케이션과 그 필요한 모든 것(코드, 런타임, 시스템 도구, 시스템 라이브러리 등)을 포함하는 표준화된 단위. 애플리케이션은 어떤 컴퓨팅 환경에서도 일관되게 실행될 수 있음
* 작동 원리: 운영 체제의 커널을 공유하며, 각 컨테이너는 서로 격리된 공간에서 실행. 이는 각 Container가 자체 파일 시스템을 가지고 있는 가벼운 '가상 환경'과 유사하다고 보면 됨. 하드웨어 구조는 가상화하지 않음
