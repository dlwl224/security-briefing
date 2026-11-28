---
layout: briefing
title: "2026-11-29 보안 이슈 브리핑"
date: 2026-11-29 09:00:00 +0900
issue_no: 11
threat_level: 4
summary: "소프트웨어 취약점과 클라우드 및 개발 환경을 노린 사이버 공격과 보안 규제 강화가 이어진 하루."
tags: ["사고", "정책", "취약점"]
description: "과기정통부, ISMS-P 인증 심사 강화 및 제재 기준 구체화 / 인터넷우체국 해킹으로 등기우편물 고객 정보 11만여 건 유출 / 네트워크 모니터링 툴 &#x27;Cacti&#x27; 제로데이 취약점 공개 / 미 공군 클라우드 플랫폼 해킹 등 연쇄 연방 기관 침해 발생 / 소프트웨어 거인 SAP, 소스코드 유출 의혹 속 보안 사고 확인"
items: [{"title": "과기정통부, ISMS-P 인증 심사 강화 및 제재 기준 구체화", "region": "국내", "category": "정책", "severity": null, "severity_method": "rule", "severity_basis": ["정책·동향 기사 → 위험도 대신 '참고'"], "exploitation": "none", "scale": "large", "domestic": true, "critical_sector": true, "factor_note": "국내 모든 ISMS 및 ISMS-P 인증 의무 대상 기업과 기관에 적용", "core": "과학기술정보통신부는 정보보호 관리체계 인증의 실효성을 높이기 위해 심사 인력을 6명 이상으로 늘리고 예비·본심사 제도를 도입하는 고시 개정안을 행정예고했다. 또한 외부 노출 자산을 인증 범위에 포함하고 중대한 침해사고 시 심사를 중단하는 근거도 마련했다.", "background": "최근 AI를 악용한 자동화 공격으로 개인정보 유출 사고가 잇따르면서 정부가 보안 관리의 사각지대를 줄이기 위해 제도를 정비하고 있다. 정보통신망법 시행령 개정의 후속 조치로 추진되며, 부실 인증을 막고 규제 중복을 해소하는 것이 목적이다.", "impact": "기업과 기관은 향후 인증 심사 시 외부 노출 자산을 포함해야 하므로 사전 점검과 보안 관리를 강화해야 한다. 보안 담당자는 개정안 내용을 파악하고 인증 심사 기준 변화에 맞춰 내부 보안 체계를 정비해야 한다.", "key_figure": "6", "key_figure_label": "최소 심사원 수", "cve": "", "cvss": 0.0, "source": "보안뉴스", "link": "https://www.boannews.com/news/articleView.html?idxno=147606", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.1.1", "2.10.8", "2.11.2"], "attack": [], "actions": ["외부에 노출된 IT 자산 현황을 파악하고 인증 범위에 포함", "개정되는 ISMS-P 심사 기준에 맞춰 보안 문서 및 절차 정비", "내부 시스템의 패치 관리 및 취약점 점검 체계 점검"]}, {"title": "인터넷우체국 해킹으로 등기우편물 고객 정보 11만여 건 유출", "region": "국내", "category": "사고", "severity": 4, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "소규모", "핵심 업종 +1", "국내 영향 +1"], "exploitation": "active", "scale": "small", "domestic": true, "critical_sector": true, "factor_note": "국내 우체국 이용 고객 11만 3855명의 개인정보 유출", "core": "우정사업본부는 외부의 불법 해킹 공격으로 인터넷우체국의 수취인 배달장소 변경서비스에서 등기우편물 고객 11만 3855명의 개인정보가 유출된 것을 확인했다. 해커들은 해외 IP를 악용해 서비스에 접근했으며, 우정사업본부는 해당 IP를 차단하고 경찰에 수사를 의뢰했다.", "background": "해커들이 모바일 인터넷우체국 서비스의 취약점을 노려 해외 IP 주소로 우편물 접수 정보에 무단 접근했다. 개인정보보호위원회에 신고가 접수되었으며 당국은 추가 유출 여부와 정확한 피해 규모를 조사하고 있다.", "impact": "유출된 성명, 주소, 전화번호 등이 보이스피싱이나 스미싱 같은 2차 범죄에 악용될 수 있어 이용자의 주의가 필요하다. 기관은 비회원 로그인 서비스를 일시 중단하고 이상징후 실시간 모니터링을 강화하는 등의 조치를 취했다.", "key_figure": "113855", "key_figure_label": "피해 고객 수", "cve": "", "cvss": 0.0, "source": "보안뉴스", "link": "https://www.boannews.com/news/articleView.html?idxno=147603", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.3", "2.9.4", "2.11.5"], "attack": ["T1078"], "actions": ["해외 IP 대역의 비정상적인 접근 시도 차단 및 모니터링 강화", "공개 웹 서비스의 인증 및 로그인 로직 취약점 점검", "개인정보 처리 시스템의 접속 기록 주기적 점검"]}, {"title": "네트워크 모니터링 툴 'Cacti' 제로데이 취약점 공개", "region": "해외", "category": "취약점", "severity": 2, "severity_method": "rule", "severity_basis": ["공격 가능성 공개 +1", "규모 중간 +1"], "exploitation": "poc", "scale": "medium", "domestic": false, "critical_sector": false, "factor_note": "공개된 PoC를 통해 누구나 악용 가능한 상태, 널리 쓰이는 오픈소스", "core": "오픈소스 네트워크 모니터링 도구인 Cacti에서 인증 없이 원격으로 명령을 실행할 수 있는 제로데이 취약점과 공격 코드가 공개됐다. 공격자는 단 4번의 HTTP 요청만으로 취약한 서버에서 임의 명령을 실행할 수 있다.", "background": "Cacti는 라우터나 스위치 등의 성능을 모니터링하는 프로그램으로, 게스트 계정의 그래프 표시 설정에서 입력값 검증이 미흡해 발생한 저장형 SQL 인젝션 취약점이다. 연구원이 제조사의 소통 방식에 불만을 품고 패치 전 공격 코드를 무단 공개했다.", "impact": "Cacti 서버가 공격당하면 기업 네트워크 내부의 다른 장비 정보나 인증 정보가 유출될 위험이 크다. 관리자는 즉시 게스트 계정을 비활성화하고 외부 접속을 신뢰할 수 있는 네트워크로 제한해야 한다.", "key_figure": "4", "key_figure_label": "요청 횟수", "cve": "", "cvss": 0.0, "source": "BleepingComputer", "link": "https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.6.3", "2.10.3", "2.10.8"], "attack": ["T1190"], "actions": ["Cacti 게스트 계정 기능 비활성화 조치", "웹 인터페이스에 대한 외부 접근을 신뢰된 IP로 제한", "애플리케이션 로그에서 비정상적인 폴러 설정 변경 여부 확인"]}, {"title": "미 공군 클라우드 플랫폼 해킹 등 연쇄 연방 기관 침해 발생", "region": "해외", "category": "사고", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2", "핵심 업종 +1"], "exploitation": "active", "scale": "large", "domestic": false, "critical_sector": true, "factor_note": "미 공군 클라우드 및 연방 기관 대상 연쇄 침해 사고 발생", "core": "미 공군의 클라우드 컴퓨팅 플랫폼인 클라우드 원이 해킹당해 애플리케이션 마이그레이션이 중단되는 사고가 발생했다. 최근 미 연방수사국과 중앙정보국 등 주요 정부 기관을 겨냥한 사이버 침해 사고가 잇따르고 있다.", "background": "공격자들은 소프트웨어 취약점과 AI 기반 자동화 침투 테스트 플랫폼 등을 활용해 연방 기관의 시스템에 접근한 것으로 알려졌다. AI 에이전트를 이용한 공격은 취약점 탐색부터 권한 상승까지의 과정을 빠르게 자동화할 수 있다.", "impact": "국방 및 기밀 정보를 다루는 핵심 기관의 안보 공백 우려가 커지며 글로벌 공급망과 클라우드 보안 전반에 비상등이 켜졌다. 기업들은 인공지능 기반의 자동화된 공격 도구를 악용한 침해 시도에 대비해 방어 체계를 점검해야 한다.", "key_figure": "162", "key_figure_label": "마이크로소프트 테넌트 피해 수", "cve": "", "cvss": 0.0, "source": "BleepingComputer", "link": "https://www.bleepingcomputer.com/news/security/us-air-force-cloud-platform-reportedly-hacked-in-latest-federal-breach/", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.10.2", "2.11.1", "2.11.3"], "attack": ["T1190", "T1068"], "actions": ["클라우드 인프라 및 관리자 계정에 대한 다중 인증 적용", "외부에 노출된 관리 콘솔 및 테스트 환경 접근 통제", "AI 도구를 활용한 자동화된 공격 탐지 모니터링 구축"]}, {"title": "소프트웨어 거인 SAP, 소스코드 유출 의혹 속 보안 사고 확인", "region": "해외", "category": "사고", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2", "핵심 업종 +1"], "exploitation": "active", "scale": "large", "domestic": false, "critical_sector": true, "factor_note": "글로벌 소프트웨어 거인 SAP의 개발 인프라 침해 사고", "core": "글로벌 기업용 소프트웨어 기업 SAP가 소프트웨어 개발 인프라에서 의심스러운 활동을 포착하고 보안 사고가 발생했다고 확인했다. 해커들은 깃허브 개발 환경에 침투해 직원 인증 토큰을 탈취하고 소스코드를 복사하거나 수정하려 했다.", "background": "독일 언론 등에 따르면 해커들은 소프트웨어 개발 환경을 타깃으로 삼아 내부 시스템에 접근했으며, SAP는 이에 대응해 비상 대응 작전을 가동했다. 회사는 고객 비즈니스 데이터에 대한 무단 접근 증거는 발견되지 않았다고 밝혔다.", "impact": "SAP의 솔루션은 전 세계 수많은 기업과 공공기관의 핵심 업무에 쓰이기 때문에 공급망 공격으로 이어질 경우 파장이 매우 크다. 기업 보안 담당자는 사용 중인 소프트웨어의 무결성을 검증하고 디지털 키와 인증 토큰을 점검해야 한다.", "key_figure": "", "key_figure_label": "", "cve": "", "cvss": 0.0, "source": "The Record", "link": "https://therecord.media/sap-germany-cyberattack-github", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.1", "2.8.5", "2.11.5"], "attack": ["T1195", "T1552"], "actions": ["개발 환경 및 소스코드 저장소 접근 권한 재검토", "소프트웨어 검증을 위한 디지털 인증서 및 키 갱신", "개발자 계정의 인증 토큰 유출 여부 확인 및 폐기"]}]
terms: [{"term": "제로데이 취약점", "english": "Zero-Day Vulnerability", "definition": "보안 허점이 발견되었으나 아직 제조사나 개발자가 공식적인 해결책이나 패치를 내놓지 않은 상태의 위험한 약점을 말한다."}, {"term": "SQL 인젝션", "english": "SQL Injection", "definition": "데이터베이스와 소통하는 입력창에 악의적인 명령어를 집어넣어 시스템을 마음대로 조종하는 해킹 기법이다."}, {"term": "공급망 공격", "english": "Supply Chain Attack", "definition": "보안이 상대적으로 취약한 협력업체나 오픈소스 프로그램에 먼저 침투한 뒤, 이를 통해 안전한 본래 목표를 공격하는 우회 침투 방법이다."}]
---

> 오늘의 주요 보안 이슈 5건 (국내 2 · 해외 3)

## 📌 한눈에 보기

1. **[국내·정책]** 과기정통부, ISMS-P 인증 심사 강화 및 제재 기준 구체화
2. **[국내·사고]** 인터넷우체국 해킹으로 등기우편물 고객 정보 11만여 건 유출
3. **[해외·취약점]** 네트워크 모니터링 툴 'Cacti' 제로데이 취약점 공개
4. **[해외·사고]** 미 공군 클라우드 플랫폼 해킹 등 연쇄 연방 기관 침해 발생
5. **[해외·사고]** 소프트웨어 거인 SAP, 소스코드 유출 의혹 속 보안 사고 확인

---

## 1. 📜 과기정통부, ISMS-P 인증 심사 강화 및 제재 기준 구체화

`국내` `정책` · 출처: [보안뉴스](https://www.boannews.com/news/articleView.html?idxno=147606)

**🎯 핵심**  
과학기술정보통신부는 정보보호 관리체계 인증의 실효성을 높이기 위해 심사 인력을 6명 이상으로 늘리고 예비·본심사 제도를 도입하는 고시 개정안을 행정예고했다. 또한 외부 노출 자산을 인증 범위에 포함하고 중대한 침해사고 시 심사를 중단하는 근거도 마련했다.

**📖 배경**  
최근 AI를 악용한 자동화 공격으로 개인정보 유출 사고가 잇따르면서 정부가 보안 관리의 사각지대를 줄이기 위해 제도를 정비하고 있다. 정보통신망법 시행령 개정의 후속 조치로 추진되며, 부실 인증을 막고 규제 중복을 해소하는 것이 목적이다.

**💥 영향**  
기업과 기관은 향후 인증 심사 시 외부 노출 자산을 포함해야 하므로 사전 점검과 보안 관리를 강화해야 한다. 보안 담당자는 개정안 내용을 파악하고 인증 심사 기준 변화에 맞춰 내부 보안 체계를 정비해야 한다.

---

## 2. 🚨 인터넷우체국 해킹으로 등기우편물 고객 정보 11만여 건 유출

`국내` `사고` · 출처: [보안뉴스](https://www.boannews.com/news/articleView.html?idxno=147603)

**🎯 핵심**  
우정사업본부는 외부의 불법 해킹 공격으로 인터넷우체국의 수취인 배달장소 변경서비스에서 등기우편물 고객 11만 3855명의 개인정보가 유출된 것을 확인했다. 해커들은 해외 IP를 악용해 서비스에 접근했으며, 우정사업본부는 해당 IP를 차단하고 경찰에 수사를 의뢰했다.

**📖 배경**  
해커들이 모바일 인터넷우체국 서비스의 취약점을 노려 해외 IP 주소로 우편물 접수 정보에 무단 접근했다. 개인정보보호위원회에 신고가 접수되었으며 당국은 추가 유출 여부와 정확한 피해 규모를 조사하고 있다.

**💥 영향**  
유출된 성명, 주소, 전화번호 등이 보이스피싱이나 스미싱 같은 2차 범죄에 악용될 수 있어 이용자의 주의가 필요하다. 기관은 비회원 로그인 서비스를 일시 중단하고 이상징후 실시간 모니터링을 강화하는 등의 조치를 취했다.

---

## 3. 🛠️ 네트워크 모니터링 툴 'Cacti' 제로데이 취약점 공개

`해외` `취약점` · 출처: [BleepingComputer](https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/)

**🎯 핵심**  
오픈소스 네트워크 모니터링 도구인 Cacti에서 인증 없이 원격으로 명령을 실행할 수 있는 제로데이 취약점과 공격 코드가 공개됐다. 공격자는 단 4번의 HTTP 요청만으로 취약한 서버에서 임의 명령을 실행할 수 있다.

**📖 배경**  
Cacti는 라우터나 스위치 등의 성능을 모니터링하는 프로그램으로, 게스트 계정의 그래프 표시 설정에서 입력값 검증이 미흡해 발생한 저장형 SQL 인젝션 취약점이다. 연구원이 제조사의 소통 방식에 불만을 품고 패치 전 공격 코드를 무단 공개했다.

**💥 영향**  
Cacti 서버가 공격당하면 기업 네트워크 내부의 다른 장비 정보나 인증 정보가 유출될 위험이 크다. 관리자는 즉시 게스트 계정을 비활성화하고 외부 접속을 신뢰할 수 있는 네트워크로 제한해야 한다.

---

## 4. 🚨 미 공군 클라우드 플랫폼 해킹 등 연쇄 연방 기관 침해 발생

`해외` `사고` · 출처: [BleepingComputer](https://www.bleepingcomputer.com/news/security/us-air-force-cloud-platform-reportedly-hacked-in-latest-federal-breach/)

**🎯 핵심**  
미 공군의 클라우드 컴퓨팅 플랫폼인 클라우드 원이 해킹당해 애플리케이션 마이그레이션이 중단되는 사고가 발생했다. 최근 미 연방수사국과 중앙정보국 등 주요 정부 기관을 겨냥한 사이버 침해 사고가 잇따르고 있다.

**📖 배경**  
공격자들은 소프트웨어 취약점과 AI 기반 자동화 침투 테스트 플랫폼 등을 활용해 연방 기관의 시스템에 접근한 것으로 알려졌다. AI 에이전트를 이용한 공격은 취약점 탐색부터 권한 상승까지의 과정을 빠르게 자동화할 수 있다.

**💥 영향**  
국방 및 기밀 정보를 다루는 핵심 기관의 안보 공백 우려가 커지며 글로벌 공급망과 클라우드 보안 전반에 비상등이 켜졌다. 기업들은 인공지능 기반의 자동화된 공격 도구를 악용한 침해 시도에 대비해 방어 체계를 점검해야 한다.

---

## 5. 🚨 소프트웨어 거인 SAP, 소스코드 유출 의혹 속 보안 사고 확인

`해외` `사고` · 출처: [The Record](https://therecord.media/sap-germany-cyberattack-github)

**🎯 핵심**  
글로벌 기업용 소프트웨어 기업 SAP가 소프트웨어 개발 인프라에서 의심스러운 활동을 포착하고 보안 사고가 발생했다고 확인했다. 해커들은 깃허브 개발 환경에 침투해 직원 인증 토큰을 탈취하고 소스코드를 복사하거나 수정하려 했다.

**📖 배경**  
독일 언론 등에 따르면 해커들은 소프트웨어 개발 환경을 타깃으로 삼아 내부 시스템에 접근했으며, SAP는 이에 대응해 비상 대응 작전을 가동했다. 회사는 고객 비즈니스 데이터에 대한 무단 접근 증거는 발견되지 않았다고 밝혔다.

**💥 영향**  
SAP의 솔루션은 전 세계 수많은 기업과 공공기관의 핵심 업무에 쓰이기 때문에 공급망 공격으로 이어질 경우 파장이 매우 크다. 기업 보안 담당자는 사용 중인 소프트웨어의 무결성을 검증하고 디지털 키와 인증 토큰을 점검해야 한다.

---

## 📚 오늘의 보안 용어

- **제로데이 취약점** (Zero-Day Vulnerability): 보안 허점이 발견되었으나 아직 제조사나 개발자가 공식적인 해결책이나 패치를 내놓지 않은 상태의 위험한 약점을 말한다.
- **SQL 인젝션** (SQL Injection): 데이터베이스와 소통하는 입력창에 악의적인 명령어를 집어넣어 시스템을 마음대로 조종하는 해킹 기법이다.
- **공급망 공격** (Supply Chain Attack): 보안이 상대적으로 취약한 협력업체나 오픈소스 프로그램에 먼저 침투한 뒤, 이를 통해 안전한 본래 목표를 공격하는 우회 침투 방법이다.

👉 지금까지 나온 용어는 [보안 용어 사전](../../glossary/)에서 볼 수 있어요.

---

<small>이 글은 공개된 보안 뉴스를 AI(Gemini)로 요약해 자동 작성했습니다. 정확한 내용은 각 출처 원문을 확인하세요.</small>
