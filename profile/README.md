<p align="center">
  <img src="logo-wordmark.svg" width="440" alt="PurpleBPF">
</p>

<h3 align="center">공격을 자동 생성해 스스로 사각지대를 메우는 컨테이너 런타임 방어 루프</h3>

<p align="center">
  <img src="https://img.shields.io/badge/RED_%C3%97_BLUE-PURPLE-534AB7?style=for-the-badge&labelColor=1A1A18" alt="Red x Blue = Purple">
  <img src="https://img.shields.io/badge/eBPF-Tetragon-534AB7?style=for-the-badge&logo=linux&logoColor=white&labelColor=1A1A18" alt="eBPF Tetragon">
  <img src="https://img.shields.io/badge/MITRE-ATT%26CK-534AB7?style=for-the-badge&labelColor=1A1A18" alt="MITRE ATT&CK">
  <img src="https://img.shields.io/badge/STATUS-RESEARCH_PROTOTYPE-534AB7?style=for-the-badge&labelColor=1A1A18" alt="Research prototype">
</p>

<p align="center">
  <a href="https://github.com/purpleBPF/purplebpf"><b>Code</b></a> ·
  <a href="https://github.com/purpleBPF/docs"><b>Docs</b></a> ·
  <a href="https://github.com/purpleBPF/docs/blob/main/architecture/README.md"><b>Architecture</b></a> ·
  <a href="https://github.com/purpleBPF/docs/blob/main/data-model/README.md"><b>Data model</b></a>
</p>

---

> **탐지 도구는 자기가 무엇을 놓치고 있는지 스스로 알지 못한다.**

PurpleBPF는 공격(🔴 red)과 방어(🔵 blue)를 eBPF 위에서 합친 **self-evolving coverage loop**이다.
공격을 자동 생성·실행해 방어가 얼마나 탐지하는지 측정하고, 놓친 공격(False Negative)만 다시 겨냥해 룰을 스스로 보강한다.

공격을 직접 만들고 직접 쏘기 때문에 정답(ground truth)을 라벨링 비용 없이 얻는다. **생성이 곧 라벨이다.**

## 🔁 The Loop

```mermaid
flowchart LR
    G["🧠 Generate<br/>ATT&CK 지식그래프<br/>GraphRAG + gemma"]:::red
    V["🧪 Validate<br/>1차 필터 → Validator L1–3<br/>REVIEW는 Slack 검수"]:::red
    X["💥 Execute<br/>Lima VM 컨테이너<br/><i>y_true</i>"]:::red
    D["🛡️ Detect<br/>Tetragon eBPF → Mapper<br/><i>y_pred</i>"]:::blue
    M["📊 Measure<br/>Iceberg · DuckDB · dbt<br/>TP / FN / invalid"]:::purple
    G --> V --> X --> D --> M
    M -- "FN만 재겨냥" --> G

    classDef red fill:#FBE9E3,stroke:#D85A30,color:#1A1A18
    classDef blue fill:#E4F0FB,stroke:#378ADD,color:#1A1A18
    classDef purple fill:#EEEDFE,stroke:#534AB7,color:#1A1A18
```

라운드 하나(생성 → 측정)는 Dagster `coverage_loop`가 사람 개입 없이 돌린다.

## 🎯 겨냥하는 축

| 축 | ATT&CK | 노리는 지점 |
|---|---|---|
| 🧱 컨테이너 탈출 | **T1611** Escape to Host | 호스트 네임스페이스·파일시스템 침투 |
| 🔑 권한 상승 | **T1548** Abuse Elevation Control | setuid/setgid 악용 |
| 🕳️ 탐지 우회 채널 | **io_uring** | syscall 진입점 후킹을 비껴가는 비동기 I/O |

**타깃**: 보안 전문팀이 없는 클라우드 네이티브 스타트업·중소기업

## 📦 Repositories

| 저장소 | 설명 |
|---|---|
| [**purplebpf**](https://github.com/purpleBPF/purplebpf) | 공격 생성·검증·실행, Tetragon 매퍼, dbt 커버리지 모델, Dagster 오케스트레이션 |
| [**docs**](https://github.com/purpleBPF/docs) | 아키텍처 다이어그램, PostgreSQL ERD, Iceberg·dbt 데이터 모델 설명 |

## 🛠️ Stack

<table>
  <tr>
    <td align="right"><b>🔴 Offense</b></td>
    <td>
      <img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white" alt="Neo4j">
      <img src="https://img.shields.io/badge/Ollama_gemma2-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama">
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
      <img src="https://img.shields.io/badge/Slack_Review-4A154B?style=flat-square" alt="Slack">
    </td>
  </tr>
  <tr>
    <td align="right"><b>🔵 Defense</b></td>
    <td>
      <img src="https://img.shields.io/badge/Tetragon_eBPF-378ADD?style=flat-square" alt="Tetragon">
      <img src="https://img.shields.io/badge/Lima_VM-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Lima VM">
    </td>
  </tr>
  <tr>
    <td align="right"><b>🟣 Measure</b></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
      <img src="https://img.shields.io/badge/Apache_Iceberg-534AB7?style=flat-square" alt="Iceberg">
      <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB">
      <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square" alt="dbt">
      <img src="https://img.shields.io/badge/Dagster-4F43DD?style=flat-square" alt="Dagster">
      <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana">
    </td>
  </tr>
</table>

## 👥 Contributors

<a href="https://github.com/purpleBPF/purplebpf/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=purpleBPF/purplebpf" alt="contributors">
</a>

---

<p align="center"><sub><code>root@purplebpf:~$ attack | detect | measure | retarget</code></sub></p>
