---
layout: briefing
title: "2026-12-14 보안 이슈 브리핑"
date: 2026-12-14 09:00:00 +0900
issue_no: 26
threat_level: 4
summary: "서버 취약점 악용과 쇼핑몰 침해사고가 이어지며 공급망과 인프라 보안 위협이 두드러졌다."
tags: ["사고", "정책", "취약점"]
description: "MS 취약점 &#x27;NemesIIS&#x27; 악용 급증…국내 제약사 기밀 유출 정황 / 풀무원 해킹으로 고객 57만 명 정보 및 공동현관 비밀번호 유출 / 레저 가상자산 지갑 서명 결함으로 개인키 유출 위험 경고 / 클라우드플레어, 저작권 차단 판결 여파로 벨기에 DNS 서비스 중단 / CISA, 임의 코드 실행 취약점 악용된 Vite 도구를 KEV에 긴급 등재"
items: [{"title": "MS 취약점 'NemesIIS' 악용 급증…국내 제약사 기밀 유출 정황", "region": "국내", "category": "사고", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2 (CISA KEV)", "대규모 +2", "핵심 업종 +1", "국내 영향 +1"], "exploitation": "active", "scale": "large", "domestic": true, "critical_sector": true, "factor_note": "전 세계 3,395대 피해 및 국내 제약사 기밀 유출 정황", "core": "마이크로소프트 닷넷 프레임워크 기반 웹 서비스에서 발생한 원격 코드 실행 취약점(CVE-2026-142748, CVSS 9.8)을 악용한 공격으로 전 세계 3,395대 이상의 서버가 침해되었다. AI 자동화 도구인 아르텍스(ARTEX)를 동원한 침투와 랜섬웨어 배포가 확인되었으며, 국내 한 제약기업에서도 5.5GB 규모의 기밀문서가 탈취된 정황이 드러났다.", "background": "NemesIIS는 ASP.NET의 런타임 컴파일 과정에서 발생하는 보안 결함으로 공격자가 인증 없이 임의 코드를 실행할 수 있다. 공격자들은 AI 자동화 프레임워크를 이용해 취약점 탐색부터 내부 침투 및 권한 상승까지 걸리는 시간을 대폭 단축했다. 주요 공격 대상은 외부로 노출된 윈도 서버 기반 웹 서비스 환경이다.", "impact": "국내 제약 분야의 핵심 의약품 인허가 및 연구 데이터가 외부로 유출될 위험에 처했으며 다수의 웹 서비스가 랜섬웨어 감염 위협을 받고 있다. 시스템 관리자는 닷넷 및 IIS 관련 긴급 패치를 적용하고 서버를 재부팅해야 하며, 기 침해 여부를 확인하기 위해 웹셸 및 비정상 프로세스 점검을 서둘러야 한다.", "key_figure": "3,395대", "key_figure_label": "전 세계 피해 서버 수", "cve": "CVE-2026-142748", "cvss": 9.8, "source": "데일리시큐", "link": "https://www.dailysecu.com/news/articleView.html?idxno=210215", "cve_status": "nvd", "cvss_severity": "CRITICAL", "cvss_version": "3.1", "cvss_source": "CNA", "cvss_vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H", "epss": 99.99, "epss_percentile": 100.0, "epss_date": "2026-12-13", "kev": true, "kev_date": "2026-12-09", "kev_ransomware": true, "priority": "P1", "priority_reasons": ["CISA KEV 등재(실제 악용 확인)", "EPSS 99.99% ≥ 10%"], "cvss_factors": [{"k": "공격 경로", "v": "원격(인터넷) 공격 가능", "level": "bad"}, {"k": "공격 난이도", "v": "공격 쉬움", "level": "bad"}, {"k": "필요 권한", "v": "로그인 불필요", "level": "bad"}, {"k": "사용자 행동", "v": "클릭 등 불필요", "level": "bad"}, {"k": "영향 범위", "v": "해당 시스템에 한정", "level": "ok"}, {"k": "정보 유출", "v": "높음", "level": "bad"}, {"k": "데이터 변조", "v": "높음", "level": "bad"}, {"k": "서비스 마비", "v": "높음", "level": "bad"}], "cwe": ["CWE-94"], "isms": ["2.10.8", "2.11.2", "2.11.3"], "attack": ["T1190", "T1059", "T1486"], "actions": ["외부 노출된 IIS 서버 닷넷 및 IIS 보안 패치 적용", "웹 서버 내 미인가 웹셸 생성 및 비정상 프로세스 점검", "침해 의심 서버의 ASP.NET 암호화 키와 계정 정보 갱신"]}, {"title": "풀무원 해킹으로 고객 57만 명 정보 및 공동현관 비밀번호 유출", "region": "국내", "category": "사고", "severity": 4, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "규모 중간 +1", "국내 영향 +1"], "exploitation": "active", "scale": "medium", "domestic": true, "critical_sector": false, "factor_note": "국내 쇼핑몰 고객 약 57만 명의 개인정보 유출 확인", "core": "식품기업 풀무원의 공식 온라인 쇼핑몰이 외부 해킹 공격을 받아 고객 약 57만 명의 개인정보가 유출되었다. 유출된 데이터에는 이름, 연락처, 주소 외에도 배송용 공동현관 비밀번호 약 5,800건이 포함되었다.", "background": "공격자는 시스템에 무단 접근하여 일반 회원뿐만 아니라 휴면 회원 39만여 명의 정보까지 불법 조회 및 유출했다. 전자상거래 배송 편의를 위해 수집되었던 주거시설 공동현관 출입 정보가 함께 유출되어 물리적 보안 우려가 커졌다.", "impact": "개인정보 유출로 인한 스미싱·보이스피싱 피해뿐 아니라 주거 침입 등 2차 오프라인 범죄로 이어질 위험이 존재한다. 피해 이용자는 타 사이트와 중복된 비밀번호를 변경하고 거주지 공동현관 비밀번호를 교체해야 한다.", "key_figure": "57만 명", "key_figure_label": "개인정보 유출 고객 수", "cve": "", "cvss": 0.0, "source": "데일리시큐", "link": "https://www.dailysecu.com/news/articleView.html?idxno=210207", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.1", "2.6.3", "3.4.1"], "attack": ["T1078", "T1005"], "actions": ["장기 미이용 휴면 회원의 개인정보 파기 실태 전수 점검", "공동현관 비밀번호 등 민감 출입정보 저장 시 암호화 적용", "외부 침투 경로 역추적 및 웹 애플리케이션 접근제어 강화"]}, {"title": "레저 가상자산 지갑 서명 결함으로 개인키 유출 위험 경고", "region": "해외", "category": "취약점", "severity": 2, "severity_method": "rule", "severity_basis": ["악용 확인 안 됨", "규모 불명", "핵심 업종 +1", "국내 영향 +1"], "exploitation": "none", "scale": "unknown", "domestic": true, "critical_sector": true, "factor_note": "가상자산 지갑 앱 서명 결함으로 개인키 역산 위험 확인", "core": "가상자산 하드웨어 지갑 제조사 레저(Ledger) 기기에서 특정 횟수 이상 트랜잭션에 서명할 경우 개인키가 역산될 수 있는 결함이 확인되었다. 탭루트 계정으로 비트코인을 송금한 구버전 앱 사용자 및 7종의 암호화폐 앱이 위험에 노출되었다.", "background": "하드웨어 지갑은 암호화폐 개인키를 오프라인에 안전하게 보관하도록 돕는 보안 기기이다. 그러나 이번 결함은 서명 알고리즘 처리 과정의 문제로 인해 일정 수준 이상의 서명 데이터가 누적되면 내부 암호키가 추출될 위험을 발생시킨다.", "impact": "개인키가 유출될 경우 기기 보유 여부와 무관하게 지갑에 보관된 가상자산이 전액 탈취될 수 있다. 레저는 영향을 받는 앱을 최신 버전으로 업데이트하고 자산을 새로운 안전한 주소로 이전할 것을 권고했다.", "key_figure": "8개", "key_figure_label": "영향받는 암호화폐 앱 수", "cve": "", "cvss": 0.0, "source": "The Hacker News", "link": "https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.7.2", "2.8.2", "2.10.8"], "attack": [], "actions": ["보유 중인 레저 기기 내 비트코인 및 관련 앱 최신 버전 갱신", "영향받는 구버전 앱으로 서명했던 계정의 자산 타 지갑 이전", "암호화 키 유출 여부 모니터링 및 트랜잭션 이상 징후 확인"]}, {"title": "클라우드플레어, 저작권 차단 판결 여파로 벨기에 DNS 서비스 중단", "region": "해외", "category": "정책", "severity": null, "severity_method": "rule", "severity_basis": ["정책·동향 기사 → 위험도 대신 '참고'"], "exploitation": "none", "scale": "large", "domestic": false, "critical_sector": true, "factor_note": "벨기에 국가 전체 1.1.1.1 DNS 서비스 철수 결정", "core": "클라우드플레어가 벨기에 법원의 저작권 침해 사이트 차단 명령 및 하루 최대 10만 유로의 이행강제금 부과에 반발하여 벨기에 내 1.1.1.1 퍼블릭 DNS 서비스를 중단하기로 결정했다. 이로 인해 벨기에 내 주요 공공, 금융, 의료 기관 및 IoT 장비의 인터넷 접속 장애 우려가 제기되었다.", "background": "DNS는 영문 도메인 주소를 컴퓨터가 인식하는 숫자 IP 주소로 바꿔주는 일종의 '인터넷 전화번호부' 역할을 수행한다. 권리자 단체들의 요청을 받은 벨기에 법원은 특정 불법 사이트 연결을 차단하도록 명령했으나, 기술 기업은 공용 DNS의 기본 구조상 국가 단위의 콘텐츠 차단 적용이 불합리하다고 주장하고 있다.", "impact": "해당 DNS 주소가 기기에 고정 설정된 라우터, 온도조절기 등 IoT 장비가 작동 불능에 빠질 수 있으며 현지 이용자들의 정상적인 인터넷 접근이 차단될 수 있다. 서비스 철수 전까지 장비 제조사와 이용자는 DNS 설정을 다른 안정적인 서비스로 변경해야 한다.", "key_figure": "10만 유로", "key_figure_label": "일일 불이행 강제금", "cve": "", "cvss": 0.0, "source": "BleepingComputer", "link": "https://www.bleepingcomputer.com/news/security/cloudflare-to-stop-its-1111-dns-service-in-belgium-on-january-2/", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.9.2", "2.12.1"], "attack": [], "actions": ["네트워크 장비 내 1.1.1.1 고정 설정 여부 점검 및 대체 DNS 확보", "해외 법적 규제에 따른 인프라 차단 위험성 영향 평가 수립", "외부 의존 DNS 서비스 장애 시 자동 우회 연결 경로 구성"]}, {"title": "CISA, 임의 코드 실행 취약점 악용된 Vite 도구를 KEV에 긴급 등재", "region": "해외", "category": "취약점", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2 (CISA KEV)", "대규모 +2", "핵심 업종 +1", "국내 영향 +1"], "exploitation": "active", "scale": "large", "domestic": true, "critical_sector": true, "factor_note": "CISA KEV 등재로 실제 악용 확인, 널리 쓰이는 빌드 도구", "core": "미국 CISA는 웹 개발 빌드 도구인 Vite에서 임의 코드 실행이 가능한 취약점(CVE-2026-140097)이 실제 공격에 악용된 것을 확인하고 KEV 목록에 긴급 추가했다. 공격자는 조작된 모듈 식별자를 전송하여 시스템 인증 없이 코드를 실행할 수 있다.", "background": "Vite는 현대 웹 애플리케이션 프런트엔드 개발에 매우 널리 사용되는 빌드 및 개발 서버 도구이다. 이번 취약점은 출력 데이터의 인코딩이나 이스케이프 처리가 적절하지 않아 공격자가 악성 코드를 개발 서버 내로 주입할 수 있는 결함(CWE-116)이다.", "impact": "소프트웨어 개발 환경이나 빌드 시스템이 장악되어 공급망 침해 사고로 확산할 가능성이 있다. 미 연방기관은 지침에 따라 신속히 패치를 적용해야 하며, 해당 도구를 사용하는 모든 개발 조직도 최신 업데이트를 설치해야 한다.", "key_figure": "CVE-2026-140097", "key_figure_label": "등재된 CVE 번호", "cve": "CVE-2026-140097", "cvss": 9.1, "source": "CISA KEV", "link": "https://nvd.nist.gov/vuln/detail/CVE-2026-140097", "cve_status": "nvd", "cvss_severity": "CRITICAL", "cvss_version": "4.0", "cvss_source": "CNA", "cvss_vector": "CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X", "epss": 4.26, "epss_percentile": 91.6, "epss_date": "2026-12-13", "kev": true, "kev_date": "2026-12-11", "kev_ransomware": false, "priority": "P1", "priority_reasons": ["CISA KEV 등재(실제 악용 확인)"], "cvss_factors": [{"k": "공격 경로", "v": "원격(인터넷) 공격 가능", "level": "bad"}, {"k": "공격 난이도", "v": "공격 쉬움", "level": "bad"}, {"k": "전제 조건", "v": "특정 조건 필요", "level": "ok"}, {"k": "필요 권한", "v": "로그인 불필요", "level": "bad"}, {"k": "사용자 행동", "v": "클릭 등 불필요", "level": "bad"}, {"k": "정보 유출", "v": "높음", "level": "bad"}, {"k": "데이터 변조", "v": "높음", "level": "bad"}], "cwe": ["CWE-116"], "isms": ["2.8.5", "2.10.8", "2.11.2"], "attack": ["T1190", "T1059", "T1195.002"], "actions": ["프로젝트 내 Vite 라이브러리 버전 전수 조사 및 최신 패치", "개발 서버의 외부 인터넷 직접 노출 차단 및 망분리 적용", "개발 도구 의존성 보안 검사 자동화 파이프라인 구축"]}]
terms: [{"term": "DNS", "english": "Domain Name System", "definition": "사람이 읽는 영문 사이트 주소를 컴퓨터가 이해하는 숫자 IP 주소로 변환해 주는 인터넷 세계의 전화번호부다."}, {"term": "원격 코드 실행", "english": "Remote Code Execution (RCE)", "definition": "해커가 기기에 직접 손대지 않고도 인터넷을 통해 악성 명령어를 실행시켜 기기를 마음대로 조종하는 취약점이다."}, {"term": "웹셸", "english": "Web Shell", "definition": "해커가 웹 서버에 몰래 심어두는 악성 파일로, 웹 브라우저를 통해 서버 관리자 권한으로 명령을 내릴 수 있는 일종의 뒷문이다."}, {"term": "개인키", "english": "Private Key", "definition": "암호화폐나 전자서명에서 소유권을 증명하고 거래를 승인하는 비밀 도장과 같아서 외부에 유출되면 자산이 털리게 된다."}]
---

> 오늘의 주요 보안 이슈 5건 (국내 2 · 해외 3)

## 📌 한눈에 보기

1. **[국내·사고]** MS 취약점 'NemesIIS' 악용 급증…국내 제약사 기밀 유출 정황
2. **[국내·사고]** 풀무원 해킹으로 고객 57만 명 정보 및 공동현관 비밀번호 유출
3. **[해외·취약점]** 레저 가상자산 지갑 서명 결함으로 개인키 유출 위험 경고
4. **[해외·정책]** 클라우드플레어, 저작권 차단 판결 여파로 벨기에 DNS 서비스 중단
5. **[해외·취약점]** CISA, 임의 코드 실행 취약점 악용된 Vite 도구를 KEV에 긴급 등재

---

## 1. 🚨 MS 취약점 'NemesIIS' 악용 급증…국내 제약사 기밀 유출 정황

`국내` `사고` · 출처: [데일리시큐](https://www.dailysecu.com/news/articleView.html?idxno=210215)

**🎯 핵심**  
마이크로소프트 닷넷 프레임워크 기반 웹 서비스에서 발생한 원격 코드 실행 취약점(CVE-2026-142748, CVSS 9.8)을 악용한 공격으로 전 세계 3,395대 이상의 서버가 침해되었다. AI 자동화 도구인 아르텍스(ARTEX)를 동원한 침투와 랜섬웨어 배포가 확인되었으며, 국내 한 제약기업에서도 5.5GB 규모의 기밀문서가 탈취된 정황이 드러났다.

**📖 배경**  
NemesIIS는 ASP.NET의 런타임 컴파일 과정에서 발생하는 보안 결함으로 공격자가 인증 없이 임의 코드를 실행할 수 있다. 공격자들은 AI 자동화 프레임워크를 이용해 취약점 탐색부터 내부 침투 및 권한 상승까지 걸리는 시간을 대폭 단축했다. 주요 공격 대상은 외부로 노출된 윈도 서버 기반 웹 서비스 환경이다.

**💥 영향**  
국내 제약 분야의 핵심 의약품 인허가 및 연구 데이터가 외부로 유출될 위험에 처했으며 다수의 웹 서비스가 랜섬웨어 감염 위협을 받고 있다. 시스템 관리자는 닷넷 및 IIS 관련 긴급 패치를 적용하고 서버를 재부팅해야 하며, 기 침해 여부를 확인하기 위해 웹셸 및 비정상 프로세스 점검을 서둘러야 한다.

---

## 2. 🚨 풀무원 해킹으로 고객 57만 명 정보 및 공동현관 비밀번호 유출

`국내` `사고` · 출처: [데일리시큐](https://www.dailysecu.com/news/articleView.html?idxno=210207)

**🎯 핵심**  
식품기업 풀무원의 공식 온라인 쇼핑몰이 외부 해킹 공격을 받아 고객 약 57만 명의 개인정보가 유출되었다. 유출된 데이터에는 이름, 연락처, 주소 외에도 배송용 공동현관 비밀번호 약 5,800건이 포함되었다.

**📖 배경**  
공격자는 시스템에 무단 접근하여 일반 회원뿐만 아니라 휴면 회원 39만여 명의 정보까지 불법 조회 및 유출했다. 전자상거래 배송 편의를 위해 수집되었던 주거시설 공동현관 출입 정보가 함께 유출되어 물리적 보안 우려가 커졌다.

**💥 영향**  
개인정보 유출로 인한 스미싱·보이스피싱 피해뿐 아니라 주거 침입 등 2차 오프라인 범죄로 이어질 위험이 존재한다. 피해 이용자는 타 사이트와 중복된 비밀번호를 변경하고 거주지 공동현관 비밀번호를 교체해야 한다.

---

## 3. 🛠️ 레저 가상자산 지갑 서명 결함으로 개인키 유출 위험 경고

`해외` `취약점` · 출처: [The Hacker News](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html)

**🎯 핵심**  
가상자산 하드웨어 지갑 제조사 레저(Ledger) 기기에서 특정 횟수 이상 트랜잭션에 서명할 경우 개인키가 역산될 수 있는 결함이 확인되었다. 탭루트 계정으로 비트코인을 송금한 구버전 앱 사용자 및 7종의 암호화폐 앱이 위험에 노출되었다.

**📖 배경**  
하드웨어 지갑은 암호화폐 개인키를 오프라인에 안전하게 보관하도록 돕는 보안 기기이다. 그러나 이번 결함은 서명 알고리즘 처리 과정의 문제로 인해 일정 수준 이상의 서명 데이터가 누적되면 내부 암호키가 추출될 위험을 발생시킨다.

**💥 영향**  
개인키가 유출될 경우 기기 보유 여부와 무관하게 지갑에 보관된 가상자산이 전액 탈취될 수 있다. 레저는 영향을 받는 앱을 최신 버전으로 업데이트하고 자산을 새로운 안전한 주소로 이전할 것을 권고했다.

---

## 4. 📜 클라우드플레어, 저작권 차단 판결 여파로 벨기에 DNS 서비스 중단

`해외` `정책` · 출처: [BleepingComputer](https://www.bleepingcomputer.com/news/security/cloudflare-to-stop-its-1111-dns-service-in-belgium-on-january-2/)

**🎯 핵심**  
클라우드플레어가 벨기에 법원의 저작권 침해 사이트 차단 명령 및 하루 최대 10만 유로의 이행강제금 부과에 반발하여 벨기에 내 1.1.1.1 퍼블릭 DNS 서비스를 중단하기로 결정했다. 이로 인해 벨기에 내 주요 공공, 금융, 의료 기관 및 IoT 장비의 인터넷 접속 장애 우려가 제기되었다.

**📖 배경**  
DNS는 영문 도메인 주소를 컴퓨터가 인식하는 숫자 IP 주소로 바꿔주는 일종의 '인터넷 전화번호부' 역할을 수행한다. 권리자 단체들의 요청을 받은 벨기에 법원은 특정 불법 사이트 연결을 차단하도록 명령했으나, 기술 기업은 공용 DNS의 기본 구조상 국가 단위의 콘텐츠 차단 적용이 불합리하다고 주장하고 있다.

**💥 영향**  
해당 DNS 주소가 기기에 고정 설정된 라우터, 온도조절기 등 IoT 장비가 작동 불능에 빠질 수 있으며 현지 이용자들의 정상적인 인터넷 접근이 차단될 수 있다. 서비스 철수 전까지 장비 제조사와 이용자는 DNS 설정을 다른 안정적인 서비스로 변경해야 한다.

---

## 5. 🛠️ CISA, 임의 코드 실행 취약점 악용된 Vite 도구를 KEV에 긴급 등재

`해외` `취약점` · 출처: [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-140097)

**🎯 핵심**  
미국 CISA는 웹 개발 빌드 도구인 Vite에서 임의 코드 실행이 가능한 취약점(CVE-2026-140097)이 실제 공격에 악용된 것을 확인하고 KEV 목록에 긴급 추가했다. 공격자는 조작된 모듈 식별자를 전송하여 시스템 인증 없이 코드를 실행할 수 있다.

**📖 배경**  
Vite는 현대 웹 애플리케이션 프런트엔드 개발에 매우 널리 사용되는 빌드 및 개발 서버 도구이다. 이번 취약점은 출력 데이터의 인코딩이나 이스케이프 처리가 적절하지 않아 공격자가 악성 코드를 개발 서버 내로 주입할 수 있는 결함(CWE-116)이다.

**💥 영향**  
소프트웨어 개발 환경이나 빌드 시스템이 장악되어 공급망 침해 사고로 확산할 가능성이 있다. 미 연방기관은 지침에 따라 신속히 패치를 적용해야 하며, 해당 도구를 사용하는 모든 개발 조직도 최신 업데이트를 설치해야 한다.

---

## 📚 오늘의 보안 용어

- **DNS** (Domain Name System): 사람이 읽는 영문 사이트 주소를 컴퓨터가 이해하는 숫자 IP 주소로 변환해 주는 인터넷 세계의 전화번호부다.
- **원격 코드 실행** (Remote Code Execution (RCE)): 해커가 기기에 직접 손대지 않고도 인터넷을 통해 악성 명령어를 실행시켜 기기를 마음대로 조종하는 취약점이다.
- **웹셸** (Web Shell): 해커가 웹 서버에 몰래 심어두는 악성 파일로, 웹 브라우저를 통해 서버 관리자 권한으로 명령을 내릴 수 있는 일종의 뒷문이다.
- **개인키** (Private Key): 암호화폐나 전자서명에서 소유권을 증명하고 거래를 승인하는 비밀 도장과 같아서 외부에 유출되면 자산이 털리게 된다.

👉 지금까지 나온 용어는 [보안 용어 사전](../../glossary/)에서 볼 수 있어요.

---

<small>이 글은 공개된 보안 뉴스를 AI(Gemini)로 요약해 자동 작성했습니다. 정확한 내용은 각 출처 원문을 확인하세요.</small>
