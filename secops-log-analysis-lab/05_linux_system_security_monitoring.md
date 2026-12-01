# Python 기반 Linux 시스템 보안 모니터링 자동화


## 1. 실습 목적

* Rocky Linux 환경에서 시스템 자원 사용 상태를 모니터링하고, CPU, 메모리, 디스크 등의 사용량을 분석하여 시스템의 이상 징후를 탐지하는 것을 목적으로 한다.

* Python을 활용하여 시스템 정보를 자동으로 수집하고, 사전에 설정한 기준에 따라 자원 사용 상태를 점검하며, 분석 결과를 보고서로 생성하는 시스템 모니터링 프로그램을 구현한다.


<br>
<br>


## 2. 세부 학습 목표

1. Linux 시스템 정보 확인 : 운영체제, 호스트 이름, Python 버전 등 기본 시스템 정보 수집

2. CPU 사용률 모니터링 : Linux 시스템의 CPU 사용 정보를 확인하고 사용률 계산

3. 메모리 사용량 분석 : 전체 메모리와 사용 가능한 메모리 정보 확인, 메모리 사용률 계산

4. 디스크 사용량 분석 : 파일 시스템의 전체 용량과 사용량 확인, 디스크 사용률 계산

5. 시스템 이상 징후 탐지 : CPU, 메모리, 디스크 사용률에 대한 임계값 설정, 임계값 초과 시 WARNING 경고 출력

6. Python 기반 모니터링 자동화 : 시스템 정보를 자동으로 수집하고 분석하는 프로그램 구현, 분석 결과를 TXT 보고서로 저장


## 3. 주요 학습 내용 및 실습

1. 시스템 정보 확인 기능

* 전체 코드

```bash
import os
import platform
from datetime import datetime

print("===== Linux System Monitor =====")
print("Time:", datetime.now().strftime("%Y-%m-%d %H:%M:%S"))

# 운영체제 종류
print("Operating System:", platform.system())

# 호스트 이름
print("Hostname:", platform.node())

# Python 버전
print("Python Version:", platform.python_version())
```

![alt text](05_image/코드1.png)


* 실행 결과

![alt text](05_image/1결과.png)


<br>
<br>


2. CPU 사용률 계산 기능 추가

```bash
# Read CPU information

with open("/proc/stat", "r") as file:
    cpu_data = file.readline().split()

cpu_times = list(map(int, cpu_data[1:]))

idle_time = cpu_times[3] + cpu_times[4]
total_time = sum(cpu_times)

cpu_usage = (1 - idle_time / total_time) * 100

print("")
print("===== CPU Monitoring =====")
print(f"CPU Usage: {cpu_usage:.2f}%")
```

![alt text](<05_image/코드 2.png>)

<br>

* 핵심 코드

```bash

# cpu_data의 데이터들을 정수로 변환하여 리스트 처리
cpu_times = list(map(int, cpu_data[1:]))

# CPU 유휴 시간과 입출력 대기 시간을 합산
idle_time = cpu_times[3] + cpu_times[4]

# CPU 전체 시간을 합산 : CPU의 모든 상태별 시간을 합산 
total_time = sum(cpu_times)

# CPU 사용률 계산 : (1 - (유휴시간 / 전체시간)) * 100
cpu_usage = (1 - idle_time / total_time) * 100
```

<br>

* 출력 결과 : 약 0.94%의 CPU 사용률이 계산되어 출력됨.

![alt text](05_image/2결과.png)


<br>
<br>

3. 메모리 모니터링 기능 추가

```bash
# Read memory information

memory_info = {}

with open("/proc/meminfo", "r") as file:
    for line in file:
        key, value = line.split(":", 1)
        memory_info[key] = int(value.strip().split()[0])

total_memory = memory_info["MemTotal"]
available_memory = memory_info["MemAvailable"]

used_memory = total_memory - available_memory
memory_usage = (used_memory / total_memory) * 100

print("")
print("===== Memory Monitoring =====")
print(f"Total Memory: {total_memory / 1024 / 1024:.2f} GiB")
print(f"Used Memory: {used_memory / 1024 / 1024:.2f} GiB")
print(f"Memory Usage: {memory_usage:.2f}%")
```

<br>

![alt text](05_image/코드3.png)

* 핵심 코드

```bash

# /proc/meminfo 파일을 열어 딕셔너리 형태로 데이터 저장
memory_info = {}
with open("/proc/meminfo", "r") as file:

# 메모리 데이터를 키와 값 형태로 분리하여 저장
key, value = line.split(":", 1)
memory_info[key] = int(value.strip().split()[0])

# 전체 메모리와 사용 가능한 메모리 가져오기
total_memory = memory_info["MemTotal"]
available_memory = memory_info["MemAvailable"]

# 사용 중인 메모리 계산 후 메모리 사용률 계산
used_memory = total_memory - available_memory
memory_usage = (used_memory / total_memory) * 100

# 메모리 정보를 GiB 단위로 변환 후 출력
print(f"Total Memory: {total_memory / 1024 / 1024:.2f} GiB")
print(f"Used Memory: {used_memory / 1024 / 1024:.2f} GiB")

# 메모리 사용률 출력
print(f"Memory Usage: {memory_usage:.2f}%")
```

<br>
<br>

* 출력 결과 : 메모리 사용률은 MemAvailable을 기준으로 계산했기 때문에, Linux의 캐시 메모리 활용을 고려한 값으로 출력

![alt text](05_image/3결과.png)

<br>
<br>



4. 디스크 모니터링 기능 추가

```bash
# Read disk information

disk_usage = shutil.disk_usage("/")

total_disk = disk_usage.total
used_disk = disk_usage.used
free_disk = disk_usage.free

disk_percent = (used_disk / total_disk) * 100

print("")
print("===== Disk Monitoring =====")
print(f"Total Disk: {total_disk / 1024 / 1024 / 1024:.2f} GiB")
print(f"Used Disk: {used_disk / 1024 / 1024 / 1024:.2f} GiB")
print(f"Free Disk: {free_disk / 1024 / 1024 / 1024:.2f} GiB")
print(f"Disk Usage: {disk_percent:.2f}%")
```

![alt text](05_image/코드4.png)
![alt text](05_image/코드4-1.png)

<br>

* 핵심 코드

```bash

# 파일과 디스크 관련 기능을 제공하는 파이썬 모듈
import shutil

# 리눅스 루트 디렉터리의 디스크 정보 가져오기 : "/"
disk_usage = shutil.disk_usage("/")

# 전체 디스크 용량 가져오기
total_disk = disk_usage.total

# 사용 중인 디스크 용량 가져오기
used_disk = disk_usage.used

# 남은 디스크 용량 가져오기
free_disk = disk_usage.free

# 디스크 사용률 계산
disk_percent = (used_disk / total_disk) * 100

# GiB 단위로 변환 후 출력
print(f"Total Disk: {total_disk / 1024 / 1024 / 1024:.2f} GiB")
```

<br>
<br>

* 실행 결과

![alt text](05_image/4결과.png)

<br>
<br>

5. 임계값 기반 경고 기능 추가

 * CPU 임계값 설정 및 경고 기능 추가

 ```bash
# Check CPU usage threshold
CPU_THRESHOLD = 80

if cpu_usage >= CPU_THRESHOLD:
    print("WARNING: High CPU Usage!")
else:
    print("CPU Status: Normal")
 ```

 <br>


* 메모리 임계값 설정 및 경고 기능 추가

 ```bash
# Check memory usage threshold
MEMORY_THRESHOLD = 80

if memory_usage >= MEMORY_THRESHOLD:
    print("WARNING: High Memory Usage!")
else:
    print("Memory Status: Normal")
 ```

<br>

* 디스크 임계값 설정 및 경고 기능 추가

 ```bash
 # Check disk usage threshold
DISK_THRESHOLD = 80

if disk_percent >= DISK_THRESHOLD:
    print("WARNING: High Disk Usage!")
else:
    print("Disk Status: Normal")
 ```

<br>

![alt text](05_image/코드5.png)
![alt text](05_image/코드6.png)
![alt text](05_image/코드7.png)

<br>

* 실행 결과

![alt text](05_image/5결과.png)
![alt text](05_image/6결과.png)
![alt text](05_image/7결과.png)


<br>
<br>


6. 최종 보고서 파일로 정리 (system_report.txt)

* 마지막에 해당 코드 추가

```bash
# Generate system monitoring report
with open("system_report.txt", "w") as report:
    report.write("===== Linux System Security Monitoring Report =====\n")
    report.write(f"Time: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n")
    report.write(f"Operating System: {platform.system()}\n")
    report.write(f"Hostname: {platform.node()}\n")
    report.write(f"Python Version: {platform.python_version()}\n")

    report.write("\n===== CPU Monitoring =====\n")
    report.write(f"CPU Usage: {cpu_usage:.2f}%\n")
    report.write(f"CPU Status: {'WARNING' if cpu_usage >= CPU_THRESHOLD else 'Normal'}\n")

    report.write("\n===== Memory Monitoring =====\n")
    report.write(f"Total Memory: {total_memory / 1024 / 1024:.2f} GiB\n")
    report.write(f"Used Memory: {used_memory / 1024 / 1024:.2f} GiB\n")
    report.write(f"Memory Usage: {memory_usage:.2f}%\n")
    report.write(f"Memory Status: {'WARNING' if memory_usage >= MEMORY_THRESHOLD else 'Normal'}\n")

    report.write("\n===== Disk Monitoring =====\n")
    report.write(f"Total Disk: {total_disk / 1024 / 1024 / 1024:.2f} GiB\n")
    report.write(f"Used Disk: {used_disk / 1024 / 1024 / 1024:.2f} GiB\n")
    report.write(f"Free Disk: {free_disk / 1024 / 1024 / 1024:.2f} GiB\n")
    report.write(f"Disk Usage: {disk_percent:.2f}%\n")
    report.write(f"Disk Status: {'WARNING' if disk_percent >= DISK_THRESHOLD else 'Normal'}\n")
```

![alt text](05_image/코드8.png)

<br>

* 실행 결과

![alt text](05_image/8결과.png)

<br>
<br>



## 4. 결론 및 프로젝트를 통해 배운 점

* 본 프로젝트에서는 Python을 활용하여 Linux 시스템의 CPU, 메모리, 디스크 사용률을 수집하고 모니터링하는 자동화 프로그램을 구현하였다. 설정한 임계값을 기준으로 시스템 상태를 확인하고, 사용률이 기준을 초과하면 경고를 표시하며 모니터링 결과를 텍스트 파일로 자동 저장하도록 구성하였다.

* 프로젝트를 진행하면서 Linux의 /proc 파일 시스템을 통한 시스템 정보 수집, Python의 조건문을 활용한 상태 판별, 파일 입출력을 통한 보고서 생성 방법을 익혔다. 또한 각 자원 사용률을 계산하고 결과를 확인하는 과정을 통해 시스템 자원 관리와 모니터링의 중요성을 이해할 수 있었다.

* 이번 프로젝트를 통해 Linux와 Python을 연계한 시스템 모니터링 자동화의 기본 원리를 익혔으며, 이를 바탕으로 향후 실시간 모니터링, 로그 분석 및 보안 이벤트 탐지 프로젝트로 확장하고자 한다.