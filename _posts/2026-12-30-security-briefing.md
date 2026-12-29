---
layout: briefing
title: "2026-12-30 보안 이슈 브리핑"
date: 2026-12-30 09:00:00 +0900
issue_no: 42
threat_level: 4
summary: "클라우드 키 악용과 제로데이 취약점을 노린 대규모 개인정보 및 소스 코드 유출 사고가 발생한 하루"
tags: ["사고", "취약점"]
description: "네오위즈 피망, 클라우드 접근 키 악용으로 개인정보 유출 / 법무부 출입국 홈페이지 3곳 해킹으로 외국인 정보 유출 / 구글, 직원 자격증명 도용으로 제미나이 4 AI 모델 코드 탈취 당해 / 페이퍼컷, 제로데이 공격에 악용된 취약점 7개 긴급 패치 / 레드햇, 앤서블 갤럭시에 대한 보안 침해 발생으로 서비스 중단"
items: [{"title": "네오위즈 피망, 클라우드 접근 키 악용으로 개인정보 유출", "region": "국내", "category": "사고", "severity": 3, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "규모 불명", "국내 영향 +1"], "exploitation": "active", "scale": "unknown", "domestic": true, "critical_sector": false, "factor_note": "클라우드 접근 키 악용을 통한 국내 게임 포털 개인정보 유출", "core": "게임 포털 피망에서 클라우드 접근 키 악용으로 이용자 개인정보가 유출됐다. 지난 10일 클라우드 저장소 파일 일부가 외부로 전송되었으며, 네오위즈는 11일 키를 차단하고 관계 기관에 신고했다.", "background": "외부 공격자가 클라우드 서비스 접근 키를 무단으로 사용하여 내부 저장소에 접근했다. 이름이나 비밀번호 등 민감한 정보는 유출되지 않았으나 회원번호와 본인확인 식별값 등이 포함되었다. 탈퇴한 계정의 정보도 유출 범위에 포함되었을 수 있다.", "impact": "이용자는 개인정보 포털에서 본인확인 이력을 점검해야 한다. 기업은 클라우드 접근 권한과 키 관리를 엄격히 통제해야 한다.", "key_figure": "18", "key_figure_label": "대외 공지 소요 일수", "cve": "", "cvss": 0.0, "source": "보안뉴스", "link": "https://www.boannews.com/news/articleView.html?idxno=148333", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.5", "2.9.4", "2.10.2"], "attack": ["T1078"], "actions": ["클라우드 접근 키 전면 차단 및 즉시 교체", "개인정보 유출 여부 확인 및 대상자 개별 통지", "외부 노출된 클라우드 저장소 권한 재점검"]}, {"title": "법무부 출입국 홈페이지 3곳 해킹으로 외국인 정보 유출", "region": "국내", "category": "사고", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "규모 중간 +1", "핵심 업종 +1", "국내 영향 +1"], "exploitation": "active", "scale": "medium", "domestic": true, "critical_sector": true, "factor_note": "외국인 개인정보 약 39만 8천 건 유출, 국내 정부기관 시스템", "core": "법무부가 운영하는 전자여행허가, 비자포털, 하이코리아 홈페이지에서 해킹 사고가 발생했다. 비정상 접근 기록 분석 결과 외국인 개인정보 약 39만 8000건이 유출된 것으로 추정된다.", "background": "출입국 및 체류 관련 민원 서비스를 제공하는 전자정부 시스템들이 단기간에 걸쳐 잇따라 외부 공격을 받았다. 성명, 생년월일, 여권번호 등 신원 확인과 출입국 심사에 활용되는 중요 정보가 유출 정황에 포함되었다.", "impact": "외국인 대상의 표적형 피싱이나 보이스피싱 등 2차 피해가 우려된다. 정부와 기업은 주요 시스템의 공통 취약점을 점검하고 접근 권한을 강화해야 한다.", "key_figure": "398000", "key_figure_label": "유출 추정 개인정보 건수", "cve": "", "cvss": 0.0, "source": "데일리시큐", "link": "https://www.dailysecu.com/news/articleView.html?idxno=210591", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.1", "2.9.4", "2.11.2"], "attack": ["T1190"], "actions": ["취약한 출입국 시스템 조회 서비스 일시 중단", "비정상 접근 기록 분석 및 보안 취약점 개선", "개인정보 유출 대상자 개별 통지 및 보호조치"]}, {"title": "구글, 직원 자격증명 도용으로 제미나이 4 AI 모델 코드 탈취 당해", "region": "해외", "category": "사고", "severity": 2, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "규모 불명"], "exploitation": "active", "scale": "unknown", "domestic": false, "critical_sector": false, "factor_note": "직원 자격증명 도용을 통한 AI 모델 소스 코드 탈취", "core": "구글은 직원 자격증명을 악용한 외부 공격자가 테스트 환경에 침입해 제미나이 4 하이드로젠 및 카본 코드 사본을 탈취했다고 밝혔다. 이번 침해사고는 2026년 크리스마스 연휴 기간에 발생했다.", "background": "공격자는 직원의 인증 정보를 이용해 보안이 분리된 클라우드 테스트 환경에 접근했다. 핵심 인공지능 모델의 소스 코드가 유출되면서 지적재산권 및 기술 보안에 비상이 걸렸다.", "impact": "기업의 핵심 자산인 AI 모델 코드가 유출되어 산업 경쟁력에 큰 타격을 줄 수 있다. 기업은 내부망 접근 권한 관리와 다중 인증을 철저히 점검해야 한다.", "key_figure": "2", "key_figure_label": "침해사고 발생 일수", "cve": "", "cvss": 0.0, "source": "The Hacker News", "link": "https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.3", "2.5.5", "2.10.2"], "attack": ["T1078"], "actions": ["임직원 계정 자격증명 및 세션 즉시 무효화", "클라우드 테스트 환경 접근 통제 강화", "소스 코드 저장소 접근 로그 정밀 점검"]}, {"title": "페이퍼컷, 제로데이 공격에 악용된 취약점 7개 긴급 패치", "region": "해외", "category": "취약점", "severity": 4, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2"], "exploitation": "active", "scale": "large", "domestic": false, "critical_sector": false, "factor_note": "인터넷 노출 서버 대상 제로데이 공격 및 원격 코드 실행", "core": "페이퍼컷은 인쇄 관리 소프트웨어의 NG 및 MF 제품에서 제로데이 공격에 악용된 7개의 취약점을 해결하기 위한 긴급 보안 업데이트를 발표했다. 공격자들은 최대 4개의 취약점을 연계하여 원격 코드 실행을 달성했다.", "background": "인터넷에 노출된 서버를 대상으로 인공지능의 도움을 받은 제로데이 공격이 감지되었다. 취약한 버전을 사용하는 서버들이 원격 제어 위협에 노출됨에 따라 제조사가 긴급히 패치를 배포했다.", "impact": "서버가 완전히 장악될 경우 기업 내부망 전체가 위험에 빠질 수 있다. 관리자는 즉시 최신 버전으로 업데이트하고 인터넷 노출을 차단해야 한다.", "key_figure": "7", "key_figure_label": "조치된 취약점 개수", "cve": "", "cvss": 0.0, "source": "BleepingComputer", "link": "https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks/", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.10.3", "2.10.8", "2.11.2"], "attack": ["T1190", "T1210"], "actions": ["페이퍼컷 NG 및 MF 제품 최신 버전으로 패치", "외부 인바운드 인터넷 액세스 일시 차단", "서버 침해 흔적 및 비정상 계정 여부 점검"]}, {"title": "레드햇, 앤서블 갤럭시에 대한 보안 침해 발생으로 서비스 중단", "region": "해외", "category": "사고", "severity": 4, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2"], "exploitation": "active", "scale": "large", "domestic": false, "critical_sector": false, "factor_note": "앤서블 갤럭시 인프라 침해 및 공급망 확산 우려", "core": "레드햇은 앤서블 갤럭시 공개 저장소에서 보안 침해 사고가 발생해 플랫폼을 오프라인으로 전환하고 조사를 진행 중이다. 공격자는 제로데이 취약점을 악용해 인프라를 손상시키고 관리자 자격증명을 탈취했다.", "background": "개발자들이 자동화 도구와 스크립트를 공유하는 플랫폼의 임포트 워커 취약점이 공격에 악용되었다. 공격자는 악성 코드를 업로드하고 데이터베이스 및 깃허브 토큰 등 다수의 인증 정보를 노출시켰다.", "impact": "개발 환경과 공급망 전체에 악성 코드가 유입될 위험이 있어 파급력이 매우 크다. 사용자는 다운로드한 패키지의 무결성을 검증하고 관련 토큰을 교체해야 한다.", "key_figure": "38215", "key_figure_label": "영향받은 사용자 계정 수", "cve": "", "cvss": 0.0, "source": "BleepingComputer", "link": "https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.8.5", "2.9.3", "2.11.1"], "attack": ["T1195.002", "T1552"], "actions": ["갤럭시 API 토큰 및 깃허브 OAuth 인증 정보 교체", "다운로드한 컬렉션 및 역할의 무결성 검증", "CI/CD 파이프라인 및 내부 저장소 침해 여부 감사"]}]
terms: [{"term": "제로데이", "english": "Zero-Day", "definition": "보안 취약점이 발견되었으나 아직 제조사나 개발자의 공식 수정 패치가 나오기도 전에 이를 악용해 이루어지는 보안 공격이다. 마치 집에 새로운 도둑맞을 구멍이 생겼는데 자물쇠 장인이 아직 오지 않은 상태와 같다."}, {"term": "소스 코드", "english": "Source Code", "definition": "컴퓨터 프로그램을 사람이 읽을 수 있는 언어로 작성한 설계도 원본이다. 건물의 설계도가 유출되면 건물의 구조와 약점을 쉽게 파악할 수 있는 것과 같다."}, {"term": "자격증명", "english": "Credential", "definition": "사용자 아이디와 비밀번호, 보안 토큰 등 시스템에 로그인하거나 권한을 인정받기 위해 사용하는 열쇠 같은 정보다. 신분증이나 출입 카드에 비유할 수 있다."}, {"term": "공급망 공격", "english": "Supply Chain Attack", "definition": "보안이 상대적으로 취약한 협력업체나 오픈소스 저장소를 먼저 공격하여, 이를 사용하는 수많은 기업과 사용자에게 연쇄적으로 피해를 주는 우회 공격 방식이다. 믿고 쓰던 마트의 식재료에 몰래 독을 타는 것과 같다."}]
---

> 오늘의 주요 보안 이슈 5건 (국내 2 · 해외 3)

## 📌 한눈에 보기

1. **[국내·사고]** 네오위즈 피망, 클라우드 접근 키 악용으로 개인정보 유출
2. **[국내·사고]** 법무부 출입국 홈페이지 3곳 해킹으로 외국인 정보 유출
3. **[해외·사고]** 구글, 직원 자격증명 도용으로 제미나이 4 AI 모델 코드 탈취 당해
4. **[해외·취약점]** 페이퍼컷, 제로데이 공격에 악용된 취약점 7개 긴급 패치
5. **[해외·사고]** 레드햇, 앤서블 갤럭시에 대한 보안 침해 발생으로 서비스 중단

---

## 1. 🚨 네오위즈 피망, 클라우드 접근 키 악용으로 개인정보 유출

`국내` `사고` · 출처: [보안뉴스](https://www.boannews.com/news/articleView.html?idxno=148333)

**🎯 핵심**  
게임 포털 피망에서 클라우드 접근 키 악용으로 이용자 개인정보가 유출됐다. 지난 10일 클라우드 저장소 파일 일부가 외부로 전송되었으며, 네오위즈는 11일 키를 차단하고 관계 기관에 신고했다.

**📖 배경**  
외부 공격자가 클라우드 서비스 접근 키를 무단으로 사용하여 내부 저장소에 접근했다. 이름이나 비밀번호 등 민감한 정보는 유출되지 않았으나 회원번호와 본인확인 식별값 등이 포함되었다. 탈퇴한 계정의 정보도 유출 범위에 포함되었을 수 있다.

**💥 영향**  
이용자는 개인정보 포털에서 본인확인 이력을 점검해야 한다. 기업은 클라우드 접근 권한과 키 관리를 엄격히 통제해야 한다.

---

## 2. 🚨 법무부 출입국 홈페이지 3곳 해킹으로 외국인 정보 유출

`국내` `사고` · 출처: [데일리시큐](https://www.dailysecu.com/news/articleView.html?idxno=210591)

**🎯 핵심**  
법무부가 운영하는 전자여행허가, 비자포털, 하이코리아 홈페이지에서 해킹 사고가 발생했다. 비정상 접근 기록 분석 결과 외국인 개인정보 약 39만 8000건이 유출된 것으로 추정된다.

**📖 배경**  
출입국 및 체류 관련 민원 서비스를 제공하는 전자정부 시스템들이 단기간에 걸쳐 잇따라 외부 공격을 받았다. 성명, 생년월일, 여권번호 등 신원 확인과 출입국 심사에 활용되는 중요 정보가 유출 정황에 포함되었다.

**💥 영향**  
외국인 대상의 표적형 피싱이나 보이스피싱 등 2차 피해가 우려된다. 정부와 기업은 주요 시스템의 공통 취약점을 점검하고 접근 권한을 강화해야 한다.

---

## 3. 🚨 구글, 직원 자격증명 도용으로 제미나이 4 AI 모델 코드 탈취 당해

`해외` `사고` · 출처: [The Hacker News](https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html)

**🎯 핵심**  
구글은 직원 자격증명을 악용한 외부 공격자가 테스트 환경에 침입해 제미나이 4 하이드로젠 및 카본 코드 사본을 탈취했다고 밝혔다. 이번 침해사고는 2026년 크리스마스 연휴 기간에 발생했다.

**📖 배경**  
공격자는 직원의 인증 정보를 이용해 보안이 분리된 클라우드 테스트 환경에 접근했다. 핵심 인공지능 모델의 소스 코드가 유출되면서 지적재산권 및 기술 보안에 비상이 걸렸다.

**💥 영향**  
기업의 핵심 자산인 AI 모델 코드가 유출되어 산업 경쟁력에 큰 타격을 줄 수 있다. 기업은 내부망 접근 권한 관리와 다중 인증을 철저히 점검해야 한다.

---

## 4. 🛠️ 페이퍼컷, 제로데이 공격에 악용된 취약점 7개 긴급 패치

`해외` `취약점` · 출처: [BleepingComputer](https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks/)

**🎯 핵심**  
페이퍼컷은 인쇄 관리 소프트웨어의 NG 및 MF 제품에서 제로데이 공격에 악용된 7개의 취약점을 해결하기 위한 긴급 보안 업데이트를 발표했다. 공격자들은 최대 4개의 취약점을 연계하여 원격 코드 실행을 달성했다.

**📖 배경**  
인터넷에 노출된 서버를 대상으로 인공지능의 도움을 받은 제로데이 공격이 감지되었다. 취약한 버전을 사용하는 서버들이 원격 제어 위협에 노출됨에 따라 제조사가 긴급히 패치를 배포했다.

**💥 영향**  
서버가 완전히 장악될 경우 기업 내부망 전체가 위험에 빠질 수 있다. 관리자는 즉시 최신 버전으로 업데이트하고 인터넷 노출을 차단해야 한다.

---

## 5. 🚨 레드햇, 앤서블 갤럭시에 대한 보안 침해 발생으로 서비스 중단

`해외` `사고` · 출처: [BleepingComputer](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/)

**🎯 핵심**  
레드햇은 앤서블 갤럭시 공개 저장소에서 보안 침해 사고가 발생해 플랫폼을 오프라인으로 전환하고 조사를 진행 중이다. 공격자는 제로데이 취약점을 악용해 인프라를 손상시키고 관리자 자격증명을 탈취했다.

**📖 배경**  
개발자들이 자동화 도구와 스크립트를 공유하는 플랫폼의 임포트 워커 취약점이 공격에 악용되었다. 공격자는 악성 코드를 업로드하고 데이터베이스 및 깃허브 토큰 등 다수의 인증 정보를 노출시켰다.

**💥 영향**  
개발 환경과 공급망 전체에 악성 코드가 유입될 위험이 있어 파급력이 매우 크다. 사용자는 다운로드한 패키지의 무결성을 검증하고 관련 토큰을 교체해야 한다.

---

## 📚 오늘의 보안 용어

- **제로데이** (Zero-Day): 보안 취약점이 발견되었으나 아직 제조사나 개발자의 공식 수정 패치가 나오기도 전에 이를 악용해 이루어지는 보안 공격이다. 마치 집에 새로운 도둑맞을 구멍이 생겼는데 자물쇠 장인이 아직 오지 않은 상태와 같다.
- **소스 코드** (Source Code): 컴퓨터 프로그램을 사람이 읽을 수 있는 언어로 작성한 설계도 원본이다. 건물의 설계도가 유출되면 건물의 구조와 약점을 쉽게 파악할 수 있는 것과 같다.
- **자격증명** (Credential): 사용자 아이디와 비밀번호, 보안 토큰 등 시스템에 로그인하거나 권한을 인정받기 위해 사용하는 열쇠 같은 정보다. 신분증이나 출입 카드에 비유할 수 있다.
- **공급망 공격** (Supply Chain Attack): 보안이 상대적으로 취약한 협력업체나 오픈소스 저장소를 먼저 공격하여, 이를 사용하는 수많은 기업과 사용자에게 연쇄적으로 피해를 주는 우회 공격 방식이다. 믿고 쓰던 마트의 식재료에 몰래 독을 타는 것과 같다.

👉 지금까지 나온 용어는 [보안 용어 사전](../../glossary/)에서 볼 수 있어요.

---

<small>이 글은 공개된 보안 뉴스를 AI(Gemini)로 요약해 자동 작성했습니다. 정확한 내용은 각 출처 원문을 확인하세요.</small>
