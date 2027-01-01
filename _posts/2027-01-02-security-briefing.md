---
layout: briefing
title: "2027-01-02 보안 이슈 브리핑"
date: 2027-01-02 09:00:00 +0900
issue_no: 45
threat_level: 5
summary: "외부 위탁사와 소프트웨어 취약점을 노린 침해 사고가 이어졌다."
tags: ["사고", "정책", "취약점"]
description: "서울대 구글 메일 전체 사용자 목록 유출 / 미 NIST, 양자내성암호 전환 일정을 P-256 등 대상 구체화 / 디지털 상품거래 플랫폼 비단 해킹으로 자산정보 유출 정황 / 자피어, 외부 침해로 고객 기록 및 설정 데이터 유출 / CISA, 할로PSA 플랫폼 취약점 실제 악용 확인되어 긴급 패치 지시"
items: [{"title": "서울대 구글 메일 전체 사용자 목록 유출", "region": "국내", "category": "사고", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "규모 중간 +1", "핵심 업종 +1", "국내 영향 +1"], "exploitation": "active", "scale": "medium", "domestic": true, "critical_sector": true, "factor_note": "서울대 구글 메일 유지보수 업체 침해 및 전체 사용자 목록 유출", "core": "서울대학교 구글 이메일 서비스의 유지보수 업체가 침해사고를 당해 전체 사용자 목록과 소속 정보 등이 유출됐다. 공격자는 유지보수 업체의 관리 연동 정보를 악용해 구글 워크스페이스 관리 환경에 비정상 접근했다. 서울대는 즉시 접속을 차단하고 권한을 회수했다.", "background": "대학 등 공공기관을 노린 해킹이 증가하는 가운데 이번 사고는 직접 시스템이 아닌 외부 위탁사의 관리 계정이 통로로 악용됐다. 구글 워크스페이스는 클라우드 기반의 협업 및 이메일 서비스 환경을 뜻하며 연동 정보 관리의 허점이 화근이 됐다.", "impact": "유출된 이름과 소속 정보는 정교한 피싱 이메일에 악용되어 추가 피해를 낳을 수 있다. 이용자는 2단계 인증을 설정하고 금융기관이나 교수를 사칭한 메일에 각별히 주의해야 한다.", "key_figure": "28", "key_figure_label": "최근 서울대 해킹 피해 건수", "cve": "", "cvss": 0.0, "source": "보안뉴스", "link": "https://www.boannews.com/news/articleView.html?idxno=148385", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.3.1", "2.3.3", "2.10.8"], "attack": ["T1190", "T1195.002", "T1078"], "actions": ["외부 위탁사 관리 계정의 접근 권한 최소화 및 검토", "구글 메일 등 시스템 다중인증(MFA) 적용 확인", "외부 IP 접속 이력 및 관리자 로그 모니터링 강화"]}, {"title": "미 NIST, 양자내성암호 전환 일정을 P-256 등 대상 구체화", "region": "국내", "category": "정책", "severity": null, "severity_method": "rule", "severity_basis": ["정책·동향 기사 → 위험도 대신 '참고'"], "exploitation": "none", "scale": "large", "domestic": true, "critical_sector": true, "factor_note": "미 NIST의 양자내성암호 전환 일정 개정 및 사용 제한", "core": "미국 NIST가 양자내성암호 전환 일정을 개정하여 P-256과 Ed25519 등 384비트 미만 타원곡선 암호의 신규 사용을 2028년부터 불허하기로 했다. RSA와 P-384 이상 암호는 2029년부터 사용 비권장 단계에 들어간다. 기관들은 이에 맞춰 암호 체계 교체를 서둘러야 한다.", "background": "양자 컴퓨터가 발전하면 기존의 암호 체계가 쉽게 무력화될 수 있어 미리 안전한 암호로 바꾸는 작업을 진행 중이다. 타원곡선 암호는 짧은 길이로도 높은 보안성을 내지만 양자 공격에 취약해 새로운 표준인 양자내성암호로의 전환이 시급하다.", "impact": "기업과 기관은 사용하는 암호 알고리즘을 파악하고 2028년 제한 조치에 대비해야 한다. 장비와 소프트웨어의 서명 검증 기능을 점검해 업데이트가 끊기지 않도록 미리 준비해야 한다.", "key_figure": "2028", "key_figure_label": "신규 사용 불허 시작 연도", "cve": "", "cvss": 0.0, "source": "데일리시큐", "link": "https://www.dailysecu.com/news/articleView.html?idxno=210654", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.7.1", "2.8.1", "2.10.8"], "attack": [], "actions": ["보유 중인 정보시스템의 암호 알고리즘 현황 파악", "장기 보관 문서의 전자서명 검증 체계 점검", "공급사에 양자내성암호 지원 버전 및 일정 문의"]}, {"title": "디지털 상품거래 플랫폼 비단 해킹으로 자산정보 유출 정황", "region": "국내", "category": "사고", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2", "핵심 업종 +1", "국내 영향 +1"], "exploitation": "active", "scale": "large", "domestic": true, "critical_sector": true, "factor_note": "누적회원 124만 명 플랫폼 비단 개인정보 및 인증 토큰 유출", "core": "누적 회원 124만 명 규모의 디지털 상품거래 플랫폼 비단에서 외부 해킹으로 고객 개인정보와 계좌 및 자산정보가 유출됐을 가능성이 제기됐다. 회사는 로그인데이터와 인증 토큰 등이 유출되었을 수 있다고 밝혔다. 당국에 신고하고 수사를 의뢰한 상태다.", "background": "비단은 금과 은 같은 실물자산과 교환 가능한 디지털 상품권을 거래하는 곳이다. 로그인 인증 토큰이 유출되면 공격자가 비밀번호 없이도 사용자의 계정에 몰래 접근해 거래를 시도할 수 있는 위험이 생긴다.", "impact": "고객의 자산과 밀접한 플랫폼인 만큼 금전적 피해로 이어질 우려가 크다. 이용자는 즉시 비밀번호를 바꾸고 로그아웃 후 재로그인해야 하며 본인 거래내역을 확인해야 한다.", "key_figure": "124만", "key_figure_label": "누적 회원 수", "cve": "", "cvss": 0.0, "source": "데일리시큐", "link": "https://www.dailysecu.com/news/articleView.html?idxno=210653", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.1", "2.5.3", "2.11.5"], "attack": ["T1190", "T1539", "T1078"], "actions": ["유출 가능성이 있는 로그인 인증 토큰 즉시 폐기 및 재발급", "서비스 접속 로그 분석을 통한 비정상 거래 여부 점검", "KISA 및 수사기관 협조 체계 유지 및 고객 안내"]}, {"title": "자피어, 외부 침해로 고객 기록 및 설정 데이터 유출", "region": "해외", "category": "사고", "severity": 4, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2"], "exploitation": "active", "scale": "large", "domestic": false, "critical_sector": false, "factor_note": "업무 자동화 플랫폼 자피어 팀원 계정 악용 침해 사고", "core": "업무 자동화 플랫폼 자피어가 외부 침해 사고를 당해 고객 기록과 설정 데이터 등이 유출됐다. 공격자는 자피어 팀원의 계정을 이용해 분석 도구인 루커에 접근한 것으로 나타났다. 회사는 상세한 유출 규모를 조사 중이다.", "background": "업무 자동화 플랫폼은 여러 앱과 서비스를 서로 연결해 작업을 쉽게 처리하도록 돕는 도구이다. 핵심 관리자나 팀원 계정이 탈취되면 연동된 수많은 외부 서비스의 설정 정보까지 위험해질 수 있다.", "impact": "연동된 API 키나 액세스 토큰이 유출되었을 경우 연쇄적인 기업 정보 유출로 이어질 수 있다. 기업 보안 담당자는 연동된 외부 서비스의 권한을 재점검하고 키를 교체해야 한다.", "key_figure": "", "key_figure_label": "", "cve": "", "cvss": 0.0, "source": "The Hacker News", "link": "https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.1", "2.5.5", "2.9.4"], "attack": ["T1078", "T1539", "T1552"], "actions": ["임직원 계정 다중인증 설정 상태 전수 점검", "외부 연동 API 키 및 액세스 토큰 즉시 교체", "분석 도구 및 클라우드 서비스 접속 로그 모니터링 강화"]}, {"title": "CISA, 할로PSA 플랫폼 취약점 실제 악용 확인되어 긴급 패치 지시", "region": "해외", "category": "취약점", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2 (CISA KEV)", "대규모 +2", "핵심 업종 +1"], "exploitation": "active", "scale": "large", "domestic": false, "critical_sector": true, "factor_note": "HaloPSA 플랫폼 취약점 CVE-2026-160777 실제 악용 확인", "core": "미국 CISA는 할로PSA 플랫폼에서 발견된 새로운 보안 취약점이 실제 공격에 악용되고 있음을 확인했다. 해당 취약점은 CVE-2026-160777이며 CVSS 점수 9.3점으로 매우 위험하다. 연방 기관들은 정해진 기한까지 즉시 패치를 적용해야 한다.", "background": "할로PSA는 기업에서 서비스 관리와 지원 업무를 처리할 때 쓰는 통합 플랫폼이다. 취약점이란 프로그램에 난 구멍과 같아서 공격자가 이를 이용하면 시스템 내부로 쉽게 들어와 명령을 실행할 수 있다.", "impact": "공격자가 시스템을 완전히 장악할 수 있어 기업 운영에 치명적인 타격을 줄 수 있다. 관리자는 즉시 최신 보안 패치를 적용하고 외부 노출 구간을 점검해야 한다.", "key_figure": "9.3", "key_figure_label": "CVSS v4 점수", "cve": "CVE-2026-160777", "cvss": 9.8, "source": "The Hacker News", "link": "https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html", "cve_status": "nvd", "cvss_severity": "CRITICAL", "cvss_version": "3.1", "cvss_source": "CNA", "cvss_vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H", "epss": 8.55, "epss_percentile": 95.4, "epss_date": "2027-01-01", "kev": true, "kev_date": "2026-12-31", "kev_ransomware": false, "priority": "P1", "priority_reasons": ["CISA KEV 등재(실제 악용 확인)"], "cvss_factors": [{"k": "공격 경로", "v": "원격(인터넷) 공격 가능", "level": "bad"}, {"k": "공격 난이도", "v": "공격 쉬움", "level": "bad"}, {"k": "필요 권한", "v": "로그인 불필요", "level": "bad"}, {"k": "사용자 행동", "v": "클릭 등 불필요", "level": "bad"}, {"k": "영향 범위", "v": "해당 시스템에 한정", "level": "ok"}, {"k": "정보 유출", "v": "높음", "level": "bad"}, {"k": "데이터 변조", "v": "높음", "level": "bad"}, {"k": "서비스 마비", "v": "높음", "level": "bad"}], "cwe": ["CWE-288"], "isms": ["2.10.8", "2.11.2"], "attack": ["T1190", "T1210", "T1059"], "actions": ["HaloPSA 최신 보안 패치 및 업데이트 적용", "외부에 노출된 서비스 포트 및 접근 경로 점검", "방화벽 및 침입탐지 시스템을 통한 비정상 접근 차단"]}]
terms: [{"term": "구글 워크스페이스", "english": "Google Workspace", "definition": "구글이 제공하는 이메일, 문서 작성, 클라우드 저장소 등 업무용 도구 모음이다. 학교나 회사가 자체 도메인을 써서 구성원들의 계정을 관리하는 방식이다."}, {"term": "인증 토큰", "english": "Authentication Token", "definition": "웹사이트에 로그인했을 때 내가 맞다는 것을 증명하기 위해 컴퓨터가 발행해 주는 임시 열쇠다. 이 열쇠가 유출되면 비밀번호를 몰라도 내 계정에 접속할 수 있다."}, {"term": "양자내성암호", "english": "Post-Quantum Cryptography", "definition": "슈퍼컴퓨터보다 훨씬 강력한 양자 컴퓨터가 나와도 풀 수 없는 차세대 암호 기술이다. 기존의 복잡한 수학 공식을 대신해 양자 공격에도 안전한 새로운 방식을 쓴다."}, {"term": "공급망 공격", "english": "Supply Chain Attack", "definition": "보안이 강한 대기업을 직접 뚫는 대신 상대적으로 보안이 취약한 협력사나 외주 업체를 먼저 공격해 통로로 삼는 방식이다. 마치 성문 대신 성의 하수도를 통해 들어오는 것과 같다."}, {"term": "CVSS 점수", "english": "Common Vulnerability Scoring System", "definition": "컴퓨터 프로그램의 취약점이 얼마나 위험한지 0점부터 10점까지 매긴 점수다. 숫자가 높을수록 당장 고쳐야 하는 심각한 구멍이라는 뜻이다."}]
---

> 오늘의 주요 보안 이슈 5건 (국내 3 · 해외 2)

## 📌 한눈에 보기

1. **[국내·사고]** 서울대 구글 메일 전체 사용자 목록 유출
2. **[국내·정책]** 미 NIST, 양자내성암호 전환 일정을 P-256 등 대상 구체화
3. **[국내·사고]** 디지털 상품거래 플랫폼 비단 해킹으로 자산정보 유출 정황
4. **[해외·사고]** 자피어, 외부 침해로 고객 기록 및 설정 데이터 유출
5. **[해외·취약점]** CISA, 할로PSA 플랫폼 취약점 실제 악용 확인되어 긴급 패치 지시

---

## 1. 🚨 서울대 구글 메일 전체 사용자 목록 유출

`국내` `사고` · 출처: [보안뉴스](https://www.boannews.com/news/articleView.html?idxno=148385)

**🎯 핵심**  
서울대학교 구글 이메일 서비스의 유지보수 업체가 침해사고를 당해 전체 사용자 목록과 소속 정보 등이 유출됐다. 공격자는 유지보수 업체의 관리 연동 정보를 악용해 구글 워크스페이스 관리 환경에 비정상 접근했다. 서울대는 즉시 접속을 차단하고 권한을 회수했다.

**📖 배경**  
대학 등 공공기관을 노린 해킹이 증가하는 가운데 이번 사고는 직접 시스템이 아닌 외부 위탁사의 관리 계정이 통로로 악용됐다. 구글 워크스페이스는 클라우드 기반의 협업 및 이메일 서비스 환경을 뜻하며 연동 정보 관리의 허점이 화근이 됐다.

**💥 영향**  
유출된 이름과 소속 정보는 정교한 피싱 이메일에 악용되어 추가 피해를 낳을 수 있다. 이용자는 2단계 인증을 설정하고 금융기관이나 교수를 사칭한 메일에 각별히 주의해야 한다.

---

## 2. 📜 미 NIST, 양자내성암호 전환 일정을 P-256 등 대상 구체화

`국내` `정책` · 출처: [데일리시큐](https://www.dailysecu.com/news/articleView.html?idxno=210654)

**🎯 핵심**  
미국 NIST가 양자내성암호 전환 일정을 개정하여 P-256과 Ed25519 등 384비트 미만 타원곡선 암호의 신규 사용을 2028년부터 불허하기로 했다. RSA와 P-384 이상 암호는 2029년부터 사용 비권장 단계에 들어간다. 기관들은 이에 맞춰 암호 체계 교체를 서둘러야 한다.

**📖 배경**  
양자 컴퓨터가 발전하면 기존의 암호 체계가 쉽게 무력화될 수 있어 미리 안전한 암호로 바꾸는 작업을 진행 중이다. 타원곡선 암호는 짧은 길이로도 높은 보안성을 내지만 양자 공격에 취약해 새로운 표준인 양자내성암호로의 전환이 시급하다.

**💥 영향**  
기업과 기관은 사용하는 암호 알고리즘을 파악하고 2028년 제한 조치에 대비해야 한다. 장비와 소프트웨어의 서명 검증 기능을 점검해 업데이트가 끊기지 않도록 미리 준비해야 한다.

---

## 3. 🚨 디지털 상품거래 플랫폼 비단 해킹으로 자산정보 유출 정황

`국내` `사고` · 출처: [데일리시큐](https://www.dailysecu.com/news/articleView.html?idxno=210653)

**🎯 핵심**  
누적 회원 124만 명 규모의 디지털 상품거래 플랫폼 비단에서 외부 해킹으로 고객 개인정보와 계좌 및 자산정보가 유출됐을 가능성이 제기됐다. 회사는 로그인데이터와 인증 토큰 등이 유출되었을 수 있다고 밝혔다. 당국에 신고하고 수사를 의뢰한 상태다.

**📖 배경**  
비단은 금과 은 같은 실물자산과 교환 가능한 디지털 상품권을 거래하는 곳이다. 로그인 인증 토큰이 유출되면 공격자가 비밀번호 없이도 사용자의 계정에 몰래 접근해 거래를 시도할 수 있는 위험이 생긴다.

**💥 영향**  
고객의 자산과 밀접한 플랫폼인 만큼 금전적 피해로 이어질 우려가 크다. 이용자는 즉시 비밀번호를 바꾸고 로그아웃 후 재로그인해야 하며 본인 거래내역을 확인해야 한다.

---

## 4. 🚨 자피어, 외부 침해로 고객 기록 및 설정 데이터 유출

`해외` `사고` · 출처: [The Hacker News](https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html)

**🎯 핵심**  
업무 자동화 플랫폼 자피어가 외부 침해 사고를 당해 고객 기록과 설정 데이터 등이 유출됐다. 공격자는 자피어 팀원의 계정을 이용해 분석 도구인 루커에 접근한 것으로 나타났다. 회사는 상세한 유출 규모를 조사 중이다.

**📖 배경**  
업무 자동화 플랫폼은 여러 앱과 서비스를 서로 연결해 작업을 쉽게 처리하도록 돕는 도구이다. 핵심 관리자나 팀원 계정이 탈취되면 연동된 수많은 외부 서비스의 설정 정보까지 위험해질 수 있다.

**💥 영향**  
연동된 API 키나 액세스 토큰이 유출되었을 경우 연쇄적인 기업 정보 유출로 이어질 수 있다. 기업 보안 담당자는 연동된 외부 서비스의 권한을 재점검하고 키를 교체해야 한다.

---

## 5. 🛠️ CISA, 할로PSA 플랫폼 취약점 실제 악용 확인되어 긴급 패치 지시

`해외` `취약점` · 출처: [The Hacker News](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html)

**🎯 핵심**  
미국 CISA는 할로PSA 플랫폼에서 발견된 새로운 보안 취약점이 실제 공격에 악용되고 있음을 확인했다. 해당 취약점은 CVE-2026-160777이며 CVSS 점수 9.3점으로 매우 위험하다. 연방 기관들은 정해진 기한까지 즉시 패치를 적용해야 한다.

**📖 배경**  
할로PSA는 기업에서 서비스 관리와 지원 업무를 처리할 때 쓰는 통합 플랫폼이다. 취약점이란 프로그램에 난 구멍과 같아서 공격자가 이를 이용하면 시스템 내부로 쉽게 들어와 명령을 실행할 수 있다.

**💥 영향**  
공격자가 시스템을 완전히 장악할 수 있어 기업 운영에 치명적인 타격을 줄 수 있다. 관리자는 즉시 최신 보안 패치를 적용하고 외부 노출 구간을 점검해야 한다.

---

## 📚 오늘의 보안 용어

- **구글 워크스페이스** (Google Workspace): 구글이 제공하는 이메일, 문서 작성, 클라우드 저장소 등 업무용 도구 모음이다. 학교나 회사가 자체 도메인을 써서 구성원들의 계정을 관리하는 방식이다.
- **인증 토큰** (Authentication Token): 웹사이트에 로그인했을 때 내가 맞다는 것을 증명하기 위해 컴퓨터가 발행해 주는 임시 열쇠다. 이 열쇠가 유출되면 비밀번호를 몰라도 내 계정에 접속할 수 있다.
- **양자내성암호** (Post-Quantum Cryptography): 슈퍼컴퓨터보다 훨씬 강력한 양자 컴퓨터가 나와도 풀 수 없는 차세대 암호 기술이다. 기존의 복잡한 수학 공식을 대신해 양자 공격에도 안전한 새로운 방식을 쓴다.
- **공급망 공격** (Supply Chain Attack): 보안이 강한 대기업을 직접 뚫는 대신 상대적으로 보안이 취약한 협력사나 외주 업체를 먼저 공격해 통로로 삼는 방식이다. 마치 성문 대신 성의 하수도를 통해 들어오는 것과 같다.
- **CVSS 점수** (Common Vulnerability Scoring System): 컴퓨터 프로그램의 취약점이 얼마나 위험한지 0점부터 10점까지 매긴 점수다. 숫자가 높을수록 당장 고쳐야 하는 심각한 구멍이라는 뜻이다.

👉 지금까지 나온 용어는 [보안 용어 사전](../../glossary/)에서 볼 수 있어요.

---

<small>이 글은 공개된 보안 뉴스를 AI(Gemini)로 요약해 자동 작성했습니다. 정확한 내용은 각 출처 원문을 확인하세요.</small>
