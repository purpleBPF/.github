<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="PurpleBPF — Generate · Execute · Detect · Measure"/>
</p>

<p align="center">
  <a href="https://github.com/purpleBPF/purplebpf"><img src="https://img.shields.io/badge/main%20repo-purplebpf-7F77DD?style=for-the-badge&logo=github&logoColor=white&labelColor=0F0D1E" alt="Main repository"/></a>
  <a href="https://github.com/purpleBPF/docs"><img src="https://img.shields.io/badge/design%20docs-docs-378ADD?style=for-the-badge&logo=github&logoColor=white&labelColor=0F0D1E" alt="Design docs"/></a>
  <img src="https://img.shields.io/badge/MITRE-ATT%26CK-D85A30?style=for-the-badge&labelColor=0F0D1E" alt="MITRE ATT&CK"/>
  <img src="https://img.shields.io/badge/status-research%20prototype-CECBF6?style=for-the-badge&labelColor=0F0D1E" alt="Research prototype"/>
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

<p align="center">
  <img src="./assets/loop.svg" width="100%" alt="Generate → Validate → Execute → Detect → Measure → FN 재겨냥">
</p>

라운드 하나(생성 → 측정)는 Dagster `coverage_loop`가 사람 개입 없이 돌린다.

## 🎯 겨냥하는 축

| 축 | ATT&CK | 노리는 지점 |
|---|---|---|
| 🧱 컨테이너 탈출 | **T1611** Escape to Host | 호스트 네임스페이스·파일시스템 침투 |
| 🔑 권한 상승 | **T1548** Abuse Elevation Control | setuid/setgid 악용 |
| 🌀 탐지 우회 채널 | **io_uring** | syscall 진입점 후킹을 비껴가는 비동기 I/O |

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

## 👥 Members

<table>
  <tr>
    <td align="center"><a href="https://github.com/galgalrobot"><img src="https://avatars.githubusercontent.com/u/113568273?v=4&s=120" width="80" alt="galgalrobot"/><br/><sub><b>권준희</b><br/>@galgalrobot</sub></a></td>
    <td align="center"><a href="https://github.com/chlgmltn"><img src="https://avatars.githubusercontent.com/u/133852698?v=4&s=120" width="80" alt="chlgmltn"/><br/><sub><b>최희수</b><br/>@chlgmltn</sub></a></td>
    <td align="center"><a href="https://github.com/stacknoah"><img src="https://avatars.githubusercontent.com/u/98939393?v=4&s=120" width="80" alt="stacknoah"/><br/><sub><b>Jaewoo Song</b><br/>@stacknoah</sub></a></td>
    <td align="center"><a href="https://github.com/phw0773"><img src="https://avatars.githubusercontent.com/u/165365821?v=4&s=120" width="80" alt="phw0773"/><br/><sub><b>박혜원</b><br/>@phw0773</sub></a></td>
    <td align="center"><a href="https://github.com/jeun66"><img src="https://avatars.githubusercontent.com/u/161836293?v=4&s=120" width="80" alt="jeun66"/><br/><sub><b>송정은</b><br/>@jeun66</sub></a></td>
  </tr>
</table>

---

<p align="center">
  <img src="./logo-wordmark.svg" width="220" alt="PurpleBPF"/><br/>
  <sub><code>root@purplebpf:~$ attack | detect | measure | retarget</code></sub>
</p>
