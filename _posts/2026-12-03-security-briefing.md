---
layout: briefing
title: "2026-12-03 보안 이슈 브리핑"
date: 2026-12-03 09:00:00 +0900
issue_no: 15
threat_level: 4
summary: "주요 플랫폼과 장비의 취약점 패치 및 개인정보 유출 사고가 이어진 하루"
tags: ["사고", "위협동향", "취약점"]
description: "테이블오더 플랫폼 티오더 해킹으로 점주 및 고객 정보 유출 / 병원 예약 플랫폼 굿닥 API 인증 취약점으로 개인정보 유출 / HPE 네트워킹 장비에서 최고 위험도 취약점 두 건 패치 / 구형 아이폰 대상 악성코드 공격 확산에 왓츠앱 긴급 업데이트 촉구 / 크롬 158버전 업데이트로 취약점 229개 대거 패치"
items: [{"title": "테이블오더 플랫폼 티오더 해킹으로 점주 및 고객 정보 유출", "region": "국내", "category": "사고", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2", "국내 영향 +1"], "exploitation": "active", "scale": "large", "domestic": true, "critical_sector": false, "factor_note": "누적 35만대 태블릿 보급 기업에서 가맹점주 및 고객 정보 유출 발생", "core": "국내 테이블오더 플랫폼 티오더가 외부 해킹으로 가맹점주와 매장 이용 고객의 개인정보가 유출되는 사고를 겪었다. 공격자는 일부 시스템에 불법 접근해 정보를 조회 및 반출했다. 회사는 침입 경로를 차단하고 KISA와 개인정보보호위원회에 신고했다.", "background": "테이블오더는 식당 등에서 손님이 태블릿으로 직접 주문하는 시스템이다. 외부 미확인 공격자가 이 플랫폼의 취약한 시스템에 접근하면서 개인정보 유출이 발생했다. 주민등록번호는 유출되지 않았으나 계정 정보와 연락처 등이 포함되었다.", "impact": "가맹점주와 이용 고객의 민감한 연락처 및 계정 정보가 유출되어 2차 피해 우려가 있다. 동일한 비밀번호를 다른 서비스에서 사용하지 않도록 변경하고, 의심스러운 연락을 주의해야 한다.", "key_figure": "35만", "key_figure_label": "태블릿 보급 대수", "cve": "", "cvss": 0.0, "source": "보안뉴스", "link": "https://www.boannews.com/news/articleView.html?idxno=147722", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.1", "2.9.4", "2.11.5"], "attack": ["T1190"], "actions": ["관리자 계정 비밀번호 및 인증 정보 즉시 교체", "외부 노출 시스템의 취약점 전수 점검 실시", "비정상 접근 탐지 및 차단 체계 상시 강화"]}, {"title": "병원 예약 플랫폼 굿닥 API 인증 취약점으로 개인정보 유출", "region": "국내", "category": "사고", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "규모 중간 +1", "핵심 업종 +1", "국내 영향 +1"], "exploitation": "active", "scale": "medium", "domestic": true, "critical_sector": true, "factor_note": "API 인증 취약점으로 9만 3332명 개인정보 유출", "core": "병원 예약관리 플랫폼 굿닥에서 API 인증 취약점을 악용한 해킹으로 9만 명이 넘는 개인정보가 유출되었다. 회사는 사고 인지 후 비정상 접근 경로를 차단하고 웹 방화벽 설정을 완료했다. 개인정보보호위원회에 관련 신고도 마쳤다.", "background": "응용 프로그램 인터페이스(API)는 서로 다른 프로그램이 데이터를 주고받게 돕는 통로이다. 이 통로의 인증 과정에 허점이 있어 공격자가 허가받지 않은 접근을 시도할 수 있었다. 성명과 휴대전화번호 등이 유출 대상에 포함되었다.", "impact": "유출된 정보로 인해 스팸 문자나 피싱 등 2차 피해가 발생할 수 있다. 기업은 API 인증 구조의 보안성을 강화하고 정기적인 취약점 점검을 수행해야 한다.", "key_figure": "93332", "key_figure_label": "유출 피해 인원", "cve": "", "cvss": 0.0, "source": "보안뉴스", "link": "https://www.boannews.com/news/articleView.html?idxno=147703", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.6.3", "2.10.8", "2.11.2"], "attack": ["T1190"], "actions": ["API 인증 및 접근 제어 설정 상태 점검", "웹 애플리케이션 방화벽 차단 룰 적용 확인", "개인정보 처리 시스템 로그 모니터링 강화"]}, {"title": "HPE 네트워킹 장비에서 최고 위험도 취약점 두 건 패치", "region": "해외", "category": "취약점", "severity": 3, "severity_method": "rule", "severity_basis": ["악용 확인 안 됨", "대규모 +2", "핵심 업종 +1"], "exploitation": "none", "scale": "large", "domestic": false, "critical_sector": true, "factor_note": "최고 위험도 10.0 점수 장비 전체 장악 가능 취약점 패치", "core": "휴렛팩커드엔터프라이즈(HPE)가 네트워킹 중앙 온프레미스 장비의 최고 위험도 보안 취약점 두 건에 대한 보안 업데이트를 배포했다. 이 취약점들이 악용되면 공격자가 장비 통제권을 완전히 장악하고 민감 정보에 접근할 수 있다.", "background": "온프레미스란 소프트웨어를 자체 서버에 직접 설치해 운영하는 방식을 뜻한다. 기업 내부 네트워크를 관리하는 장비 특성상 보안 허점이 존재할 경우 전체 시스템이 위험에 노출된다. 제조업체는 이를 막기 위해 긴급히 패치를 제공했다.", "impact": "기업 네트워크 장비가 장악되면 내부망 전체가 해커의 손에 넘어갈 수 있어 치명적이다. 관리자는 즉시 최신 보안 업데이트를 적용하여 장비를 보호해야 한다.", "key_figure": "10.0", "key_figure_label": "CVSS 점수", "cve": "", "cvss": 0.0, "source": "The Hacker News", "link": "https://thehackernews.com/2026/12/hpe-patches-two-100-rated-flaws-that.html", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.10.1", "2.10.8", "2.11.2"], "attack": ["T1210"], "actions": ["HPE 장비 펌웨어 및 보안 업데이트 적용", "장비 관리자 페이지 외부 노출 여부 점검", "네트워크 장비 접근 로그 모니터링"]}, {"title": "구형 아이폰 대상 악성코드 공격 확산에 왓츠앱 긴급 업데이트 촉구", "region": "해외", "category": "위협동향", "severity": null, "severity_method": "rule", "severity_basis": ["정책·동향 기사 → 위험도 대신 '참고'"], "exploitation": "active", "scale": "large", "domestic": false, "critical_sector": false, "factor_note": "구형 아이폰 운영체제 취약점을 악용한 악성코드 공격 확산", "core": "메타가 소유한 메신저 왓츠앱이 구형 아이폰 운영체제를 감염시키는 악성코드 공격 확산에 따라 사용자에게 즉시 iOS 업데이트를 촉구했다. 구형 버전의 취약점이 악성코드 침입 통로로 악용되고 있다.", "background": "모바일 운영체제는 시간이 지나며 발견되는 보안 허점을 고치기 위해 새로운 버전을 배포한다. 오래된 버전은 보안 지원이 부족하거나 새로운 공격 기법을 막지 못해 위험에 취약하다. 이를 악용한 웹 기반 악성코드 공격이 퍼지고 있다.", "impact": "개인 스마트폰이 악성코드에 감염되면 사생활 침해 및 중요 계정 탈취로 이어진다. 이용자는 즉시 기기의 운영체제와 애플리케이션을 최신 버전으로 업데이트해야 한다.", "key_figure": "", "key_figure_label": "", "cve": "", "cvss": 0.0, "source": "The Hacker News", "link": "https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.10.6", "2.10.8"], "attack": ["T1203"], "actions": ["임직원 모바일 기기 OS 최신 버전 업데이트 확인", "공개된 취약점 관련 단말기 보안 공지 전파", "모바일 단말기 악성앱 감염 여부 점검"]}, {"title": "크롬 158버전 업데이트로 취약점 229개 대거 패치", "region": "해외", "category": "취약점", "severity": 2, "severity_method": "rule", "severity_basis": ["악용 확인 안 됨", "대규모 +2"], "exploitation": "none", "scale": "large", "domestic": false, "critical_sector": false, "factor_note": "웹 브라우저 제품군에서 229개 취약점 대규모 패치", "core": "구글 크롬 브라우저가 최신 158 업데이트를 통해 총 229개의 다양한 보안 취약점을 해결했다. 웹 브라우저는 사용자들이 인터넷을 이용할 때 자주 사용하는 소프트웨어로 보안 유지가 매우 중요하다.", "background": "소프트웨어를 만들다 보면 코드에 실수나 허점이 생기기 마련이다. 이를 취약점이라고 하며 해커들은 이를 통해 악성코드를 심거나 시스템을 공격한다. 제조사들은 정기적으로 이를 모아 대규모 패치를 배포한다.", "impact": "취약점을 방치하면 웹서핑 중 악성 웹사이트를 통해 PC가 감염될 수 있다. 사용자들은 브라우저를 최신 상태로 유지하여 잠재적 위협을 예방해야 한다.", "key_figure": "229", "key_figure_label": "패치된 취약점 수", "cve": "", "cvss": 0.0, "source": "SecurityWeek", "link": "https://www.securityweek.com/chrome-158-update-patches-229-vulnerabilities/", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.10.6", "2.10.8"], "attack": ["T1189"], "actions": ["사내 업무용 PC 웹브라우저 최신 버전 업데이트", "브라우저 자동 업데이트 기능 활성화 상태 점검", "취약점 패치 현황 자산 관리 시스템에 반영"]}]
terms: [{"term": "API", "english": "Application Programming Interface", "definition": "컴퓨터나 프로그램끼리 서로 대화하고 데이터를 주고받을 수 있도록 만든 연결 통로이다. 식당의 주문을 주방에 전달해 주는 웨이터와 비슷한 역할을 한다."}, {"term": "온프레미스", "english": "On-Premises", "definition": "회사가 자체적으로 서버와 컴퓨터 장비를 직접 사서 사무실 내부에 두고 소프트웨어를 운영하는 방식을 말한다. 빌려 쓰는 클라우드와 반대되는 개념이다."}, {"term": "취약점", "english": "Vulnerability", "definition": "프로그램이나 컴퓨터 건물의 설계도에 있는 허점이나 창문 열림 같은 보안 약점이다. 해커들은 이 틈을 타서 몰래 침입한다."}]
---

> 오늘의 주요 보안 이슈 5건 (국내 2 · 해외 3)

## 📌 한눈에 보기

1. **[국내·사고]** 테이블오더 플랫폼 티오더 해킹으로 점주 및 고객 정보 유출
2. **[국내·사고]** 병원 예약 플랫폼 굿닥 API 인증 취약점으로 개인정보 유출
3. **[해외·취약점]** HPE 네트워킹 장비에서 최고 위험도 취약점 두 건 패치
4. **[해외·위협동향]** 구형 아이폰 대상 악성코드 공격 확산에 왓츠앱 긴급 업데이트 촉구
5. **[해외·취약점]** 크롬 158버전 업데이트로 취약점 229개 대거 패치

---

## 1. 🚨 테이블오더 플랫폼 티오더 해킹으로 점주 및 고객 정보 유출

`국내` `사고` · 출처: [보안뉴스](https://www.boannews.com/news/articleView.html?idxno=147722)

**🎯 핵심**  
국내 테이블오더 플랫폼 티오더가 외부 해킹으로 가맹점주와 매장 이용 고객의 개인정보가 유출되는 사고를 겪었다. 공격자는 일부 시스템에 불법 접근해 정보를 조회 및 반출했다. 회사는 침입 경로를 차단하고 KISA와 개인정보보호위원회에 신고했다.

**📖 배경**  
테이블오더는 식당 등에서 손님이 태블릿으로 직접 주문하는 시스템이다. 외부 미확인 공격자가 이 플랫폼의 취약한 시스템에 접근하면서 개인정보 유출이 발생했다. 주민등록번호는 유출되지 않았으나 계정 정보와 연락처 등이 포함되었다.

**💥 영향**  
가맹점주와 이용 고객의 민감한 연락처 및 계정 정보가 유출되어 2차 피해 우려가 있다. 동일한 비밀번호를 다른 서비스에서 사용하지 않도록 변경하고, 의심스러운 연락을 주의해야 한다.

---

## 2. 🚨 병원 예약 플랫폼 굿닥 API 인증 취약점으로 개인정보 유출

`국내` `사고` · 출처: [보안뉴스](https://www.boannews.com/news/articleView.html?idxno=147703)

**🎯 핵심**  
병원 예약관리 플랫폼 굿닥에서 API 인증 취약점을 악용한 해킹으로 9만 명이 넘는 개인정보가 유출되었다. 회사는 사고 인지 후 비정상 접근 경로를 차단하고 웹 방화벽 설정을 완료했다. 개인정보보호위원회에 관련 신고도 마쳤다.

**📖 배경**  
응용 프로그램 인터페이스(API)는 서로 다른 프로그램이 데이터를 주고받게 돕는 통로이다. 이 통로의 인증 과정에 허점이 있어 공격자가 허가받지 않은 접근을 시도할 수 있었다. 성명과 휴대전화번호 등이 유출 대상에 포함되었다.

**💥 영향**  
유출된 정보로 인해 스팸 문자나 피싱 등 2차 피해가 발생할 수 있다. 기업은 API 인증 구조의 보안성을 강화하고 정기적인 취약점 점검을 수행해야 한다.

---

## 3. 🛠️ HPE 네트워킹 장비에서 최고 위험도 취약점 두 건 패치

`해외` `취약점` · 출처: [The Hacker News](https://thehackernews.com/2026/12/hpe-patches-two-100-rated-flaws-that.html)

**🎯 핵심**  
휴렛팩커드엔터프라이즈(HPE)가 네트워킹 중앙 온프레미스 장비의 최고 위험도 보안 취약점 두 건에 대한 보안 업데이트를 배포했다. 이 취약점들이 악용되면 공격자가 장비 통제권을 완전히 장악하고 민감 정보에 접근할 수 있다.

**📖 배경**  
온프레미스란 소프트웨어를 자체 서버에 직접 설치해 운영하는 방식을 뜻한다. 기업 내부 네트워크를 관리하는 장비 특성상 보안 허점이 존재할 경우 전체 시스템이 위험에 노출된다. 제조업체는 이를 막기 위해 긴급히 패치를 제공했다.

**💥 영향**  
기업 네트워크 장비가 장악되면 내부망 전체가 해커의 손에 넘어갈 수 있어 치명적이다. 관리자는 즉시 최신 보안 업데이트를 적용하여 장비를 보호해야 한다.

---

## 4. 📡 구형 아이폰 대상 악성코드 공격 확산에 왓츠앱 긴급 업데이트 촉구

`해외` `위협동향` · 출처: [The Hacker News](https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html)

**🎯 핵심**  
메타가 소유한 메신저 왓츠앱이 구형 아이폰 운영체제를 감염시키는 악성코드 공격 확산에 따라 사용자에게 즉시 iOS 업데이트를 촉구했다. 구형 버전의 취약점이 악성코드 침입 통로로 악용되고 있다.

**📖 배경**  
모바일 운영체제는 시간이 지나며 발견되는 보안 허점을 고치기 위해 새로운 버전을 배포한다. 오래된 버전은 보안 지원이 부족하거나 새로운 공격 기법을 막지 못해 위험에 취약하다. 이를 악용한 웹 기반 악성코드 공격이 퍼지고 있다.

**💥 영향**  
개인 스마트폰이 악성코드에 감염되면 사생활 침해 및 중요 계정 탈취로 이어진다. 이용자는 즉시 기기의 운영체제와 애플리케이션을 최신 버전으로 업데이트해야 한다.

---

## 5. 🛠️ 크롬 158버전 업데이트로 취약점 229개 대거 패치

`해외` `취약점` · 출처: [SecurityWeek](https://www.securityweek.com/chrome-158-update-patches-229-vulnerabilities/)

**🎯 핵심**  
구글 크롬 브라우저가 최신 158 업데이트를 통해 총 229개의 다양한 보안 취약점을 해결했다. 웹 브라우저는 사용자들이 인터넷을 이용할 때 자주 사용하는 소프트웨어로 보안 유지가 매우 중요하다.

**📖 배경**  
소프트웨어를 만들다 보면 코드에 실수나 허점이 생기기 마련이다. 이를 취약점이라고 하며 해커들은 이를 통해 악성코드를 심거나 시스템을 공격한다. 제조사들은 정기적으로 이를 모아 대규모 패치를 배포한다.

**💥 영향**  
취약점을 방치하면 웹서핑 중 악성 웹사이트를 통해 PC가 감염될 수 있다. 사용자들은 브라우저를 최신 상태로 유지하여 잠재적 위협을 예방해야 한다.

---

## 📚 오늘의 보안 용어

- **API** (Application Programming Interface): 컴퓨터나 프로그램끼리 서로 대화하고 데이터를 주고받을 수 있도록 만든 연결 통로이다. 식당의 주문을 주방에 전달해 주는 웨이터와 비슷한 역할을 한다.
- **온프레미스** (On-Premises): 회사가 자체적으로 서버와 컴퓨터 장비를 직접 사서 사무실 내부에 두고 소프트웨어를 운영하는 방식을 말한다. 빌려 쓰는 클라우드와 반대되는 개념이다.
- **취약점** (Vulnerability): 프로그램이나 컴퓨터 건물의 설계도에 있는 허점이나 창문 열림 같은 보안 약점이다. 해커들은 이 틈을 타서 몰래 침입한다.

👉 지금까지 나온 용어는 [보안 용어 사전](../../glossary/)에서 볼 수 있어요.

---

<small>이 글은 공개된 보안 뉴스를 AI(Gemini)로 요약해 자동 작성했습니다. 정확한 내용은 각 출처 원문을 확인하세요.</small>
