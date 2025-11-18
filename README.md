# JMeter + InfluxDB + Grafana Monitoring Stack

이 프로젝트는 **JMeter 성능 테스트 결과를 실시간으로 시각화**하기 위해  
**InfluxDB(메트릭 저장) + Grafana(대시보드)** 환경을 Docker Compose로 빠르게 구성한 것입니다.

---

## 📦 구성 요소

| 서비스 | 설명 |
|--------|------|
| **InfluxDB 1.8** | JMeter Backend Listener가 메트릭을 저장하는 시계열 DB |
| **Grafana** | 실시간 성능 지표를 시각화하는 대시보드 툴 |
| **JMeter** | 로컬에서 실행하는 부하/성능 테스트 툴 (Docker 내부 아님) |

---

## 🚀 시작하기

### 1) Docker Compose 실행

```bash
docker compose up -d
```

### 2) Grafana 접속

브라우저에서 아래 주소로 접속:

```
http://localhost:3100
```

기본 인증은 비활성화되어 있으며  
JMeter용 InfluxDB 데이터소스가 자동으로 생성됩니다.

---

## 📊 JMeter 설정 (Backend Listener)

JMeter 테스트 플랜에서 **Backend Listener** 추가 후 아래 값 설정:

| Key | Value |
|------|--------|
| Backend Listener implementation | `org.apache.jmeter.visualizers.backend.influxdb.InfluxdbBackendListenerClient` |
| influxdbMetricsSender | `org.apache.jmeter.visualizers.backend.influxdb.HttpMetricsSender` |
| **influxdbUrl** | `http://localhost:8086/write?db=jmeter` |
| application | jmeter |
| measurement | jmeter |
| summaryOnly | false |
| samplersRegex | .* |

JMeter 테스트를 실행하면 InfluxDB로 메트릭이 저장되고  
Grafana에서 **응답시간, TPS, 오류율, 스레드 수 등**을 실시간으로 확인할 수 있습니다.

---

## 📁 프로젝트 구조

```
.
├── docker-compose.yml
├── grafana-datasource.yaml
├── grafana-dashboard.yaml
└── dashboards/            # (선택) Grafana 대시보드 JSON 파일 위치
```

---

## 📌 포트 정보

| 서비스 | 포트 |
|--------|------|
| Grafana | **3100** |
| InfluxDB | **8086** |

포트는 필요에 따라 `docker-compose.yml`에서 변경할 수 있습니다.

---

## 📝 대시보드 추가

`dashboards/` 폴더에 JSON 대시보드를 넣으면  
Grafana가 자동으로 로딩합니다.

JMeter용 대표 대시보드 ID(Import 가능):

```
5496  – JMeter Load Test Dashboard
```

---

## ✔ 참고

- JMeter는 Docker 내부에 포함되지 않습니다. (GUI/CLI 모두 로컬 실행)
- InfluxDB Database 이름: `jmeter`
- Grafana Datasource 이름: `InfluxDB-JMeter`

---

## 🧩 License
MIT License