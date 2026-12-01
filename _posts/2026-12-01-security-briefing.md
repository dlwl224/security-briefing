---
layout: briefing
title: "2026-12-01 보안 이슈 브리핑"
date: 2026-12-01 09:00:00 +0900
issue_no: 13
threat_level: 3
summary: "공공기관과 게임사의 개인정보 유출 사고 및 플러그인 취약점 악용이 이어 진 하루"
tags: ["사고", "취약점"]
description: "인터넷우체국 해킹으로 73만여 명 개인정보 유출 확인 / RabbitMQ 관리 포트 취약점으로 관리자 권한 탈취 위험 / RubyGems 저장소 메타데이터 조작을 통한 코드 실행 결함 / 워드프레스 WP Rocket 캐시 플러그인 취약점 악용 공격 발생 / 온라인 게임 룬스케이프 개발사 해킹으로 이메일 등 정보 유출"
items: [{"title": "인터넷우체국 해킹으로 73만여 명 개인정보 유출 확인", "region": "국내", "category": "사고", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2", "핵심 업종 +1", "국내 영향 +1"], "exploitation": "active", "scale": "large", "domestic": true, "critical_sector": true, "factor_note": "국내 공공 우편서비스에서 73만 명의 개인정보 유출 확인", "core": "우정사업본부의 모바일 인터넷우체국 배달장소 변경서비스가 해킹되어 73만여 명의 개인정보가 유출되었다. 공격자는 8일간 해외 IP를 통해 등기우편물 관련 정보를 무단 조회했다. 우정사업본부는 서비스 일부 기능을 중단하고 경찰에 수사를 의뢰했다.", "background": "모바일 인터넷우체국은 고객 편의를 위해 수취인이 배달 장소를 바꿀 수 있는 서비스를 제공한다. 공격자는 이 서비스의 취약점이나 미흡한 본인확인 절차를 노려 대량의 정보를 조회했다. 이름, 주소, 전화번호 등의 정보가 유출되어 보이스피싱 등에 악용될 우려가 있다.", "impact": "유출된 정보는 우체국이나 공공기관을 사칭한 보이스피싱과 스미싱 범죄에 악용될 수 있다. 이용자는 의심스러운 문자메시지의 인터넷 주소를 누르지 말고 공식 앱을 통해 확인해야 한다. 기관은 비정상적인 대량 조회 탐지 체계를 강화해야 한다.", "key_figure": "73만", "key_figure_label": "유출 피해 인원", "cve": "", "cvss": 0.0, "source": "데일리시큐", "link": "https://www.dailysecu.com/news/articleView.html?idxno=209858", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.1", "2.9.4", "2.11.5"], "attack": ["T1190"], "actions": ["해외 IP 차단 및 모바일 서비스 접근 제한 검토", "비정상적인 대량 조회 행위 탐지 규칙 점검", "개인정보 접근 권한 및 인증 절차 강화"]}, {"title": "RabbitMQ 관리 포트 취약점으로 관리자 권한 탈취 위험", "region": "해외", "category": "취약점", "severity": 1, "severity_method": "rule", "severity_basis": ["악용 확인 안 됨", "규모 불명"], "exploitation": "none", "scale": "unknown", "domestic": false, "critical_sector": false, "factor_note": "RabbitMQ 관리 포트의 OAuth2 토큰 발급 결함", "core": "메시지 브로커인 RabbitMQ에 관리자 권한을 인증 없이 생성할 수 있는 치명적인 취약점이 발견되었다. 관리 포트에 접근할 수 있는 공격자가 OAuth2 로그인 기능을 악용할 수 있다. 메인테이너는 이를 해결하기 위해 패치 버전을 공개했다.", "background": "RabbitMQ는 시스템 간에 메시지를 전달하는 프로그램이다. 관리 플러그인의 OAuth2 로그인 과정에서 인증을 우회해 토큰을 발급받을 수 있는 결함이 존재했다. 외부에서 관리 포트에 접근할 수 있는 환경에서 위험이 커진다.", "impact": "시스템 관리자 권한을 탈취당할 경우 전체 메시지 브로커와 연동된 시스템이 장악당할 수 있다. 기업은 즉시 안전한 버전으로 업데이트를 적용해야 한다. 또한 관리 포트의 외부 노출을 차단하는 조치가 필요하다.", "key_figure": "4.4.1", "key_figure_label": "패치 버전", "cve": "", "cvss": 0.0, "source": "The Hacker News", "link": "https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.10.8", "2.6.2", "2.6.6"], "attack": ["T1190"], "actions": ["RabbitMQ를 최신 버전으로 즉시 업데이트", "관리 포트의 외부 인터넷 노출 여부 점검", "네트워크 방화벽에서 관리 포트 접근 제한"]}, {"title": "RubyGems 저장소 메타데이터 조작을 통한 코드 실행 결함", "region": "해외", "category": "취약점", "severity": 1, "severity_method": "rule", "severity_basis": ["악용 확인 안 됨", "규모 불명"], "exploitation": "none", "scale": "unknown", "domestic": false, "critical_sector": false, "factor_note": "RubyGems 저장소 업로드 기능의 메타데이터 검증 결함", "core": "루비 커뮤니티의 중앙 패키지 저장소인 RubyGems.org에서 임의의 코드 실행으로 이어질 수 있는 취약점이 수정되었다. API 키를 가진 계정이 업로드 과정에서 악의적인 정규식을 입력할 수 있는 문제였다. 운영진은 이를 메모리 제어 문제와 연계해 확인했다.", "background": "RubyGems는 개발자들이 만든 라이브러리인 젬을 공유하는 저장소이다. 패키지 업로드 시 메타데이터에 포함된 문자열을 처리하는 과정에서 검증이 부족해 발생했다. 공격자가 이를 이용하면 저장소 서버에서 코드를 실행할 수 있는 잠재적 위험이 있었다.", "impact": "공급망 공격으로 이어져 수많은 개발자와 사용자에게 악성 코드가 배포될 수 있었다. 저장소 운영진은 신속하게 취약점을 수정하여 추가 피해를 막았다. 오픈소스 소프트웨어를 사용하는 기업은 의존성 관리를 철저히 해야 한다.", "key_figure": "", "key_figure_label": "", "cve": "", "cvss": 0.0, "source": "The Hacker News", "link": "https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.8.5", "2.10.8", "2.11.2"], "attack": ["T1195.002"], "actions": ["API 키 권한 및 발급 이력 주기적 검토", "오픈소스 패키지 의존성 무결성 검증 강화", "저장소 관리자의 보안 권고 사항 모니터링"]}, {"title": "워드프레스 WP Rocket 캐시 플러그인 취약점 악용 공격 발생", "region": "해외", "category": "취약점", "severity": 4, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2"], "exploitation": "active", "scale": "large", "domestic": false, "critical_sector": false, "factor_note": "WP Rocket 취약점 실제 악용, 560만 개 사이트 대상", "core": "워드프레스 성능 최적화 플러그인인 WP Rocket에서 원격 코드 실행 취약점이 발견되어 실제 공격에 악용되고 있다. 인증되지 않은 공격자가 외부에서 PHP 코드를 다운로드하여 실행할 수 있다. 보안 업체는 수만 건의 악성 요청을 차단했다.", "background": "특정 캐시 및 글꼴 최적화 기능이 켜져 있을 때 공개된 엔드포인트의 데이터 검증이 미흡해 발생한 문제이다. 공격자는 이 경로를 통해 웹사이트에 악성 파일을 심으려 시도했다. 560만 개 이상의 사이트에서 사용되는 인기 플러그인이라 파급력이 크다.", "impact": "웹사이트가 해킹당해 변조되거나 추가 악성코드 유포지로 악용될 수 있다. 기업과 운영자는 즉시 플러그인을 최신 버전으로 업데이트해야 한다. 업데이트가 어렵다면 취약한 기능을 수동으로 꺼야 한다.", "key_figure": "560만", "key_figure_label": "영향받는 사이트 수", "cve": "CVE-2026-125812", "cvss": 9.8, "source": "BleepingComputer", "link": "https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/", "cve_status": "nvd", "cvss_severity": "CRITICAL", "cvss_version": "3.1", "cvss_source": "CNA", "cvss_vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H", "epss": 7.32, "epss_percentile": 94.5, "epss_date": "2026-12-01", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "P2", "priority_reasons": ["CVSS 9.8 ≥ 7.0", "EPSS 7.32% ≥ 1%"], "cvss_factors": [{"k": "공격 경로", "v": "원격(인터넷) 공격 가능", "level": "bad"}, {"k": "공격 난이도", "v": "공격 쉬움", "level": "bad"}, {"k": "필요 권한", "v": "로그인 불필요", "level": "bad"}, {"k": "사용자 행동", "v": "클릭 등 불필요", "level": "bad"}, {"k": "영향 범위", "v": "해당 시스템에 한정", "level": "ok"}, {"k": "정보 유출", "v": "높음", "level": "bad"}, {"k": "데이터 변조", "v": "높음", "level": "bad"}, {"k": "서비스 마비", "v": "높음", "level": "bad"}], "cwe": ["CWE-22"], "isms": ["2.10.3", "2.10.8", "2.11.3"], "attack": ["T1190"], "actions": ["WP Rocket 플러그인을 3.24.2 이상으로 업데이트", "취약한 캐시 및 글꼴 최적화 옵션 일시 비활성화", "웹서버 로그 및 외부 연결 기록 점검"]}, {"title": "온라인 게임 룬스케이프 개발사 해킹으로 이메일 등 정보 유출", "region": "해외", "category": "사고", "severity": 4, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2"], "exploitation": "active", "scale": "large", "domestic": false, "critical_sector": false, "factor_note": "게임 개발사 시스템 침해로 플레이어 이메일 등 유출", "core": "영국의 게임 개발사 Jagex가 해킹을 당해 플레이어들의 데이터가 유출되었다. 공격자는 이메일 주소, 인증 토큰 정보, 해시된 비밀번호 등에 접근했다. 개발사는 로그인 서버를 내리고 인증 토큰을 전면 리셋했다.", "background": "인기 다중접속 역할수행게임인 룬스케이프의 운영 시스템에 무단 접근이 발생했다. 게임 정보나 결제 세부 정보는 유출되지 않았으나 계정 보안과 관련된 정보가 노출되었다. 유출된 이메일 주소는 향후 피싱 공격에 악용될 수 있다.", "impact": "유출된 정보를 이용한 2차 피싱 공격으로 사용자의 계정이 탈취될 위험이 있다. 이용자는 비밀번호를 변경하고 다중 인증을 재설정해야 한다. 기업은 사고 발생 시 신속한 세션 차단과 투명한 안내가 중요하다.", "key_figure": "", "key_figure_label": "", "cve": "", "cvss": 0.0, "source": "BleepingComputer", "link": "https://www.bleepingcomputer.com/news/security/runescape-devs-warn-players-to-change-their-passwords-after-breach/", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.3", "2.5.4", "2.11.5"], "attack": ["T1078"], "actions": ["사용자 계정 비밀번호 변경 및 다중 인증 재설정", "로그인 세션 및 인증 토큰 강제 만료 조치", "유출된 이메일을 악용한 피싱 메일 모니터링"]}]
terms: [{"term": "OAuth2", "english": "OAuth 2.0", "definition": "비밀번호를 직접 알려주지 않고도 다른 웹사이트나 앱의 내 정보에 안전하게 접근할 수 있게 해주는 열쇠 발급 시스템이다."}, {"term": "정규식", "english": "Regular Expression", "definition": "특정한 규칙을 가진 문자열의 집합을 표현하는 형식으로, 주로 텍스트에서 원하는 문자를 찾을 때 사용한다."}, {"term": "공급망 공격", "english": "Supply Chain Attack", "definition": "보안이 취약한 협력업체나 오픈소스 라이브러리를 먼저 감염시킨 뒤, 이를 사용하는 최종 기업들을 공격하는 우회 침투 방법이다."}, {"term": "다중 인증", "english": "Multi-Factor Authentication", "definition": "비밀번호 외에 스마트폰 알림이나 인증번호 등 두 가지 이상의 방법을 함께 써서 신원을 확인하는 안전장치이다."}]
---

> 오늘의 주요 보안 이슈 5건 (국내 1 · 해외 4)

## 📌 한눈에 보기

1. **[국내·사고]** 인터넷우체국 해킹으로 73만여 명 개인정보 유출 확인
2. **[해외·취약점]** RabbitMQ 관리 포트 취약점으로 관리자 권한 탈취 위험
3. **[해외·취약점]** RubyGems 저장소 메타데이터 조작을 통한 코드 실행 결함
4. **[해외·취약점]** 워드프레스 WP Rocket 캐시 플러그인 취약점 악용 공격 발생
5. **[해외·사고]** 온라인 게임 룬스케이프 개발사 해킹으로 이메일 등 정보 유출

---

## 1. 🚨 인터넷우체국 해킹으로 73만여 명 개인정보 유출 확인

`국내` `사고` · 출처: [데일리시큐](https://www.dailysecu.com/news/articleView.html?idxno=209858)

**🎯 핵심**  
우정사업본부의 모바일 인터넷우체국 배달장소 변경서비스가 해킹되어 73만여 명의 개인정보가 유출되었다. 공격자는 8일간 해외 IP를 통해 등기우편물 관련 정보를 무단 조회했다. 우정사업본부는 서비스 일부 기능을 중단하고 경찰에 수사를 의뢰했다.

**📖 배경**  
모바일 인터넷우체국은 고객 편의를 위해 수취인이 배달 장소를 바꿀 수 있는 서비스를 제공한다. 공격자는 이 서비스의 취약점이나 미흡한 본인확인 절차를 노려 대량의 정보를 조회했다. 이름, 주소, 전화번호 등의 정보가 유출되어 보이스피싱 등에 악용될 우려가 있다.

**💥 영향**  
유출된 정보는 우체국이나 공공기관을 사칭한 보이스피싱과 스미싱 범죄에 악용될 수 있다. 이용자는 의심스러운 문자메시지의 인터넷 주소를 누르지 말고 공식 앱을 통해 확인해야 한다. 기관은 비정상적인 대량 조회 탐지 체계를 강화해야 한다.

---

## 2. 🛠️ RabbitMQ 관리 포트 취약점으로 관리자 권한 탈취 위험

`해외` `취약점` · 출처: [The Hacker News](https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html)

**🎯 핵심**  
메시지 브로커인 RabbitMQ에 관리자 권한을 인증 없이 생성할 수 있는 치명적인 취약점이 발견되었다. 관리 포트에 접근할 수 있는 공격자가 OAuth2 로그인 기능을 악용할 수 있다. 메인테이너는 이를 해결하기 위해 패치 버전을 공개했다.

**📖 배경**  
RabbitMQ는 시스템 간에 메시지를 전달하는 프로그램이다. 관리 플러그인의 OAuth2 로그인 과정에서 인증을 우회해 토큰을 발급받을 수 있는 결함이 존재했다. 외부에서 관리 포트에 접근할 수 있는 환경에서 위험이 커진다.

**💥 영향**  
시스템 관리자 권한을 탈취당할 경우 전체 메시지 브로커와 연동된 시스템이 장악당할 수 있다. 기업은 즉시 안전한 버전으로 업데이트를 적용해야 한다. 또한 관리 포트의 외부 노출을 차단하는 조치가 필요하다.

---

## 3. 🛠️ RubyGems 저장소 메타데이터 조작을 통한 코드 실행 결함

`해외` `취약점` · 출처: [The Hacker News](https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html)

**🎯 핵심**  
루비 커뮤니티의 중앙 패키지 저장소인 RubyGems.org에서 임의의 코드 실행으로 이어질 수 있는 취약점이 수정되었다. API 키를 가진 계정이 업로드 과정에서 악의적인 정규식을 입력할 수 있는 문제였다. 운영진은 이를 메모리 제어 문제와 연계해 확인했다.

**📖 배경**  
RubyGems는 개발자들이 만든 라이브러리인 젬을 공유하는 저장소이다. 패키지 업로드 시 메타데이터에 포함된 문자열을 처리하는 과정에서 검증이 부족해 발생했다. 공격자가 이를 이용하면 저장소 서버에서 코드를 실행할 수 있는 잠재적 위험이 있었다.

**💥 영향**  
공급망 공격으로 이어져 수많은 개발자와 사용자에게 악성 코드가 배포될 수 있었다. 저장소 운영진은 신속하게 취약점을 수정하여 추가 피해를 막았다. 오픈소스 소프트웨어를 사용하는 기업은 의존성 관리를 철저히 해야 한다.

---

## 4. 🛠️ 워드프레스 WP Rocket 캐시 플러그인 취약점 악용 공격 발생

`해외` `취약점` · 출처: [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/)

**🎯 핵심**  
워드프레스 성능 최적화 플러그인인 WP Rocket에서 원격 코드 실행 취약점이 발견되어 실제 공격에 악용되고 있다. 인증되지 않은 공격자가 외부에서 PHP 코드를 다운로드하여 실행할 수 있다. 보안 업체는 수만 건의 악성 요청을 차단했다.

**📖 배경**  
특정 캐시 및 글꼴 최적화 기능이 켜져 있을 때 공개된 엔드포인트의 데이터 검증이 미흡해 발생한 문제이다. 공격자는 이 경로를 통해 웹사이트에 악성 파일을 심으려 시도했다. 560만 개 이상의 사이트에서 사용되는 인기 플러그인이라 파급력이 크다.

**💥 영향**  
웹사이트가 해킹당해 변조되거나 추가 악성코드 유포지로 악용될 수 있다. 기업과 운영자는 즉시 플러그인을 최신 버전으로 업데이트해야 한다. 업데이트가 어렵다면 취약한 기능을 수동으로 꺼야 한다.

---

## 5. 🚨 온라인 게임 룬스케이프 개발사 해킹으로 이메일 등 정보 유출

`해외` `사고` · 출처: [BleepingComputer](https://www.bleepingcomputer.com/news/security/runescape-devs-warn-players-to-change-their-passwords-after-breach/)

**🎯 핵심**  
영국의 게임 개발사 Jagex가 해킹을 당해 플레이어들의 데이터가 유출되었다. 공격자는 이메일 주소, 인증 토큰 정보, 해시된 비밀번호 등에 접근했다. 개발사는 로그인 서버를 내리고 인증 토큰을 전면 리셋했다.

**📖 배경**  
인기 다중접속 역할수행게임인 룬스케이프의 운영 시스템에 무단 접근이 발생했다. 게임 정보나 결제 세부 정보는 유출되지 않았으나 계정 보안과 관련된 정보가 노출되었다. 유출된 이메일 주소는 향후 피싱 공격에 악용될 수 있다.

**💥 영향**  
유출된 정보를 이용한 2차 피싱 공격으로 사용자의 계정이 탈취될 위험이 있다. 이용자는 비밀번호를 변경하고 다중 인증을 재설정해야 한다. 기업은 사고 발생 시 신속한 세션 차단과 투명한 안내가 중요하다.

---

## 📚 오늘의 보안 용어

- **OAuth2** (OAuth 2.0): 비밀번호를 직접 알려주지 않고도 다른 웹사이트나 앱의 내 정보에 안전하게 접근할 수 있게 해주는 열쇠 발급 시스템이다.
- **정규식** (Regular Expression): 특정한 규칙을 가진 문자열의 집합을 표현하는 형식으로, 주로 텍스트에서 원하는 문자를 찾을 때 사용한다.
- **공급망 공격** (Supply Chain Attack): 보안이 취약한 협력업체나 오픈소스 라이브러리를 먼저 감염시킨 뒤, 이를 사용하는 최종 기업들을 공격하는 우회 침투 방법이다.
- **다중 인증** (Multi-Factor Authentication): 비밀번호 외에 스마트폰 알림이나 인증번호 등 두 가지 이상의 방법을 함께 써서 신원을 확인하는 안전장치이다.

👉 지금까지 나온 용어는 [보안 용어 사전](../../glossary/)에서 볼 수 있어요.

---

<small>이 글은 공개된 보안 뉴스를 AI(Gemini)로 요약해 자동 작성했습니다. 정확한 내용은 각 출처 원문을 확인하세요.</small>
