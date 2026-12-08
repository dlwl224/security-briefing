---
layout: briefing
title: "2026-12-04 보안 이슈 브리핑"
date: 2026-12-04 09:00:00 +0900
issue_no: 16
threat_level: 4
summary: "모바일 청첩장과 웹툰 플랫폼의 개인정보 유출 사고 및 소프트웨어 원격 코드 실행 취약점 발생"
tags: ["사고", "위협동향", "정책", "취약점"]
description: "바른손카드, 모바일 청첩장 개인정보 유출 / 레진엔터테인먼트, 고객 324만 명 개인정보 유출 / 미 NSA, 양자컴퓨터 대비 암호 체계 전환 촉구 / 브이bulletin 포럼 소프트웨어 원격 코드 실행 취약점 발견 / 영국, 공공 부문 랜섬웨어 몸값지금 전면 금지 추진"
items: [{"title": "바른손카드, 모바일 청첩장 개인정보 유출", "region": "국내", "category": "사고", "severity": 3, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "규모 불명", "국내 영향 +1"], "exploitation": "active", "scale": "unknown", "domestic": true, "critical_sector": false, "factor_note": "국내 모바일 청첩장 서비스에서 개인정보 대량 수집 발생", "core": "국내 청첩장 업체 바른손카드에서 모바일 청첩장 페이지를 통한 개인정보 대량 수집 사고가 발생했다. 신랑, 신부, 혼주의 성명과 연락처, 축의금 계좌번호 등이 유출됐다. 지난 10월 DB 침입 사고 이후 53일 만에 재발했다.", "background": "공격자는 자동화된 수단을 활용해 모바일 청첩장 페이지에 무단으로 접속하여 개인정보를 대량으로 긁어갔다. 청첩장 특성상 결혼 당사자와 가족의 연락처와 계좌번호가 공개되어 있어 위험하다. 접근통제 방식과 비정상 접속 탐지 체계의 부실이 원인으로 지적된다.", "impact": "유출된 정보는 보이스피싱이나 스미싱, 지인 사칭 등 2차 범죄에 악용될 우려가 크다. 당사자와 지인들은 출처가 불분명한 문자나 카카오톡 링크를 절대 누르지 않아야 한다. 기업은 비정상적인 대량 접근을 실시간으로 차단하는 보안 시스템을 강화해야 한다.", "key_figure": "53", "key_figure_label": "재발까지 소요된 일수", "cve": "", "cvss": 0.0, "source": "보안뉴스", "link": "https://www.boannews.com/news/articleView.html?idxno=147761", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.5.1", "2.6.2", "2.11.1"], "attack": ["T1595"], "actions": ["웹 서비스의 비정상 대량 요청 탐지 및 차단 룰 적용", "개인정보 조회 페이지에 대한 접근통제 강화", "유출 피해 고객 대상 2차 피싱 주의 안내 발송"]}, {"title": "레진엔터테인먼트, 고객 324만 명 개인정보 유출", "region": "국내", "category": "사고", "severity": 5, "severity_method": "rule", "severity_basis": ["실제 공격·악용 확인 +2", "대규모 +2", "국내 영향 +1"], "exploitation": "active", "scale": "large", "domestic": true, "critical_sector": false, "factor_note": "가입 고객 정보 324만 건 유출, 국내 웹툰 기업", "core": "웹툰 기업 레진엔터테인먼트가 과거 시스템 이전 과정에서 2024년 6월 이전 가입 고객의 개인정보가 유출된 사실을 확인했다. ID, 생년월일, 이메일 주소 등 약 324만 건의 정보와 고객 문의 내역 4만 9천 건이 털렸다. 회사는 개인정보보호위원회에 자진 신고했다.", "background": "과거 시스템을 운영하고 데이터를 이전하는 과정에서 보안 관리가 소홀했던 저장소의 데이터가 노출되었다. 현재 운영 중인 시스템과는 무관하다고 밝혔으나 대규모 데이터가 외부에 방치된 셈이다. 기업들이 시스템을 교체하거나 이전할 때 과거 데이터까지 안전하게 관리해야 하는 이유를 보여준다.", "impact": "이메일과 생년월일이 함께 유출되어 스팸 메일이나 명의 도용 등 부가 피해로 이어질 수 있다. 기업들은 오래된 데이터 저장소나 유휴 시스템을 철저히 폐기하거나 점검해야 한다. 이용자는 자신의 계정이 유출되었는지 확인하고 비밀번호를 주기적으로 바꿔야 한다.", "key_figure": "324만", "key_figure_label": "유출된 정보 건수", "cve": "", "cvss": 0.0, "source": "보안뉴스", "link": "https://www.boannews.com/news/articleView.html?idxno=147757", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.9.7", "3.2.1", "3.4.1"], "attack": [], "actions": ["과거 데이터 저장소 및 클라우드 이전 이력 전수조사", "유휴 시스템 및 폐기 대상 데이터베이스 접근 차단", "피해 고객 대상 유출 항목 및 보호조치 안내 통지"]}, {"title": "미 NSA, 양자컴퓨터 대비 암호 체계 전환 촉구", "region": "해외", "category": "위협동향", "severity": null, "severity_method": "rule", "severity_basis": ["정책·동향 기사 → 위험도 대신 '참고'"], "exploitation": "none", "scale": "large", "domestic": false, "critical_sector": true, "factor_note": "미국 국가안보국의 국가안보시스템 대상 암호 전환 권고", "core": "미국 국가안보국(NSA)이 국가안보시스템 소유자와 운영자들에게 양자컴퓨터 시대에 대비한 암호 체계로의 즉각적인 전환을 촉구했다. 최첨단 AI 기업들이 암호 체계의 보안에 영향을 미치는 새로운 발견을 비공개로 공유했기 때문이다.", "background": "양자컴퓨터가 상용화되면 기존의 복잡한 수학적 암호는 순식간에 풀리게 된다. 이를 방어하기 위해 양자컴퓨터로도 풀 수 없는 새로운 암호 체계인 양자 내성 암호로의 전환이 시급하다. 최근 AI 기술의 발전으로 관련 암호 분석 연구가 급물살을 타면서 위협이 현실화되고 있다.", "impact": "국가 안보와 주요 산업의 기밀 데이터가 미래에 무단 복호화될 위험이 커지고 있다. 기업과 기관은 장기적으로 보호해야 할 데이터가 있다면 지금부터 양자 내성 암호 도입 계획을 세워야 한다. 향후 전 세계 IT 표준과 보안 지침 전반에 큰 변화가 예상된다.", "key_figure": "", "key_figure_label": "", "cve": "", "cvss": 0.0, "source": "The Hacker News", "link": "https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.1.1", "2.7.1"], "attack": [], "actions": ["조직 내 사용 중인 암호 알고리즘 현황 파악 및 목록화", "양자 내성 암호(PQC) 관련 최신 표준 및 전환 가이드 검토", "장기 보관 기밀 데이터의 암호 체계 업그레이드 계획 수립"]}, {"title": "브이bulletin 포럼 소프트웨어 원격 코드 실행 취약점 발견", "region": "해외", "category": "취약점", "severity": 3, "severity_method": "rule", "severity_basis": ["공격 가능성 공개 +1", "대규모 +2"], "exploitation": "poc", "scale": "large", "domestic": false, "critical_sector": false, "factor_note": "vBulletin 소프트웨어 CVE-2026-137330 취약점 및 PoC 공개", "core": "온라인 포럼 솔루션인 vBulletin에서 인증 없이 서버를 장악할 수 있는 치명적인 원격 코드 실행 취약점이 발견됐다. 취약점의 식별 번호는 CVE-2026-137330이며 CVSS 점수 9.3점을 기록했다. 보안 연구원이 공격 PoC 코드를 공개했다.", "background": "취약점의 원인은 안전하지 않은 PHP 역직렬화 처리 방식이다. 공격자가 로그인 등 인증 절차를 거치지 않고 악성 요청을 보내면 서버가 이를 그대로 처리하면서 공격자가 원하는 명령어를 실행하게 된다. 웹서버 권한을 탈취하면 데이터베이스 기록이나 사용자 메시지까지 노출될 수 있다.", "impact": "전 세계 수만 개의 커뮤니티 사이트가 공격에 노출되어 데이터 유출이나 웹서버 장악 피해를 볼 수 있다. 관리자는 즉시 보안 패치를 적용하거나 웹방화벽을 통해 취약한 경로의 요청을 차단해야 한다. 방치할 경우 포럼 전체가 해커의 손에 넘어갈 수 있다.", "key_figure": "9.3", "key_figure_label": "CVSS 위험도 점수", "cve": "CVE-2026-137330", "cvss": 9.8, "source": "BleepingComputer", "link": "https://www.bleepingcomputer.com/news/security/critical-vbulletin-flaw-lets-attackers-run-commands-without-logging-in/", "cve_status": "nvd", "cvss_severity": "CRITICAL", "cvss_version": "3.1", "cvss_source": "CNA", "cvss_vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H", "epss": 2.34, "epss_percentile": 84.2, "epss_date": "2026-12-08", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "P2", "priority_reasons": ["CVSS 9.8 ≥ 7.0", "EPSS 2.34% ≥ 1%"], "cvss_factors": [{"k": "공격 경로", "v": "원격(인터넷) 공격 가능", "level": "bad"}, {"k": "공격 난이도", "v": "공격 쉬움", "level": "bad"}, {"k": "필요 권한", "v": "로그인 불필요", "level": "bad"}, {"k": "사용자 행동", "v": "클릭 등 불필요", "level": "bad"}, {"k": "영향 범위", "v": "해당 시스템에 한정", "level": "ok"}, {"k": "정보 유출", "v": "높음", "level": "bad"}, {"k": "데이터 변조", "v": "높음", "level": "bad"}, {"k": "서비스 마비", "v": "높음", "level": "bad"}], "cwe": ["CWE-502"], "isms": ["2.10.8", "2.11.2"], "attack": ["T1190", "T1210"], "actions": ["vBulletin 소프트웨어를 최신 패치 버전으로 긴급 업그레이드", "패치가 어려운 경우 WAF에서 취약한 ajax 경로의 POST 요청 차단", "웹서버 프로세스의 권한이 과도하게 설정되어 있는지 점검"]}, {"title": "영국, 공공 부문 랜섬웨어 몸값지금 전면 금지 추진", "region": "해외", "category": "정책", "severity": null, "severity_method": "rule", "severity_basis": ["정책·동향 기사 → 위험도 대신 '참고'"], "exploitation": "none", "scale": "large", "domestic": false, "critical_sector": true, "factor_note": "영국 정부의 공공 및 핵심 기반시설 랜섬웨어 몸값 지급 금지 법안 추진", "core": "영국 정부가 병원, 지방자치단체, 학교 등 공공 부문과 핵심 국가 기반시설의 랜섬웨어 몸값 지급을 법적으로 금지하기로 했다. 또한 중대형 민간 기업에는 랜섬웨어 피해 발생 시 의무적으로 신고하도록 규정한다. 이는 범죄 조직의 자금줄을 차단하기 위한 조치다.", "background": "랜섬웨어 조직들은 해킹 후 데이터를 인질삼아 막대한 몸값을 요구해 왔으며, 기업들이 이를 지불하는 것이 범죄를 키우는 악순환으로 이어졌다. 영국은 국가 안보를 위협하는 랜섬웨어 범죄에 대응하기 위해 사이버 예산을 대폭 늘리고 법적 제도를 정비해 왔다. 이번 조치는 범죄자의 수익 모델을 무너뜨려 공격 유인을 줄이려는 목적이다.", "impact": "공공기관과 핵심 기반시설이 해커의 협박에 굴복하지 않고 보안 능력을 강화하도록 강제하는 계기가 된다. 기업들은 사전에 철저한 백업과 보안 체계를 갖추지 않으면 큰 타격을 입을 수 있다. 글로벌 보안 규제가 처벌 위주에서 예방과 신고 의무화로 강화되는 추세를 보여준다.", "key_figure": "300", "key_figure_label": "자발적 신고 참여 기업 수", "cve": "", "cvss": 0.0, "source": "BleepingComputer", "link": "https://www.bleepingcomputer.com/news/security/uk-will-ban-public-sector-orgs-from-paying-ransomware-gangs/", "cve_status": "", "cvss_severity": "", "cvss_version": "", "cvss_source": "", "cvss_vector": "", "epss": 0.0, "epss_percentile": 0.0, "epss_date": "", "kev": false, "kev_date": "", "kev_ransomware": false, "priority": "", "priority_reasons": [], "cvss_factors": [], "cwe": [], "isms": ["2.9.3", "2.11.1", "2.11.5"], "attack": ["T1486"], "actions": ["핵심 데이터의 오프라인 및 불변형(WORM) 백업 체계 구축", "랜섬웨어 감염 시 대응 절차 및 유관기관 신고 프로세스 점검", "임직원 대상 최신 피싱 및 랜섬웨어 감염 예방 교육 실시"]}]
terms: [{"term": "양자 내성 암호", "english": "Post-Quantum Cryptography", "definition": "양자컴퓨터가 아주 빠르게 계산하더라도 풀 수 없도록 설계된 차세대 암호 기술이다."}, {"term": "역직렬화", "english": "Deserialization", "definition": "프로그램이 저장하거나 전달받은 데이터를 다시 사용할 수 있도록 원래의 객체 형태로 되돌리는 과정이다."}, {"term": "Proof-of-Concept", "english": "PoC", "definition": "어떤 취약점이 실제로 작동하는지 보여주기 위해 만든 시연용 공격 코드나 증명 결과물이다."}, {"term": "랜섬웨어", "english": "Ransomware", "definition": "컴퓨터 파일을 인질 삼아 열지 못하게 암호화한 뒤, 이를 풀어주는 대가로 돈을 요구하는 악성코드다."}, {"term": "CVSS", "english": "Common Vulnerability Scoring System", "definition": "컴퓨터 보안 취약점이 얼마나 위험하고 심각한지 점수로 매겨서 보여주는 공통 평가 척도다."}]
---

> 오늘의 주요 보안 이슈 5건 (국내 2 · 해외 3)

## 📌 한눈에 보기

1. **[국내·사고]** 바른손카드, 모바일 청첩장 개인정보 유출
2. **[국내·사고]** 레진엔터테인먼트, 고객 324만 명 개인정보 유출
3. **[해외·위협동향]** 미 NSA, 양자컴퓨터 대비 암호 체계 전환 촉구
4. **[해외·취약점]** 브이bulletin 포럼 소프트웨어 원격 코드 실행 취약점 발견
5. **[해외·정책]** 영국, 공공 부문 랜섬웨어 몸값지금 전면 금지 추진

---

## 1. 🚨 바른손카드, 모바일 청첩장 개인정보 유출

`국내` `사고` · 출처: [보안뉴스](https://www.boannews.com/news/articleView.html?idxno=147761)

**🎯 핵심**  
국내 청첩장 업체 바른손카드에서 모바일 청첩장 페이지를 통한 개인정보 대량 수집 사고가 발생했다. 신랑, 신부, 혼주의 성명과 연락처, 축의금 계좌번호 등이 유출됐다. 지난 10월 DB 침입 사고 이후 53일 만에 재발했다.

**📖 배경**  
공격자는 자동화된 수단을 활용해 모바일 청첩장 페이지에 무단으로 접속하여 개인정보를 대량으로 긁어갔다. 청첩장 특성상 결혼 당사자와 가족의 연락처와 계좌번호가 공개되어 있어 위험하다. 접근통제 방식과 비정상 접속 탐지 체계의 부실이 원인으로 지적된다.

**💥 영향**  
유출된 정보는 보이스피싱이나 스미싱, 지인 사칭 등 2차 범죄에 악용될 우려가 크다. 당사자와 지인들은 출처가 불분명한 문자나 카카오톡 링크를 절대 누르지 않아야 한다. 기업은 비정상적인 대량 접근을 실시간으로 차단하는 보안 시스템을 강화해야 한다.

---

## 2. 🚨 레진엔터테인먼트, 고객 324만 명 개인정보 유출

`국내` `사고` · 출처: [보안뉴스](https://www.boannews.com/news/articleView.html?idxno=147757)

**🎯 핵심**  
웹툰 기업 레진엔터테인먼트가 과거 시스템 이전 과정에서 2024년 6월 이전 가입 고객의 개인정보가 유출된 사실을 확인했다. ID, 생년월일, 이메일 주소 등 약 324만 건의 정보와 고객 문의 내역 4만 9천 건이 털렸다. 회사는 개인정보보호위원회에 자진 신고했다.

**📖 배경**  
과거 시스템을 운영하고 데이터를 이전하는 과정에서 보안 관리가 소홀했던 저장소의 데이터가 노출되었다. 현재 운영 중인 시스템과는 무관하다고 밝혔으나 대규모 데이터가 외부에 방치된 셈이다. 기업들이 시스템을 교체하거나 이전할 때 과거 데이터까지 안전하게 관리해야 하는 이유를 보여준다.

**💥 영향**  
이메일과 생년월일이 함께 유출되어 스팸 메일이나 명의 도용 등 부가 피해로 이어질 수 있다. 기업들은 오래된 데이터 저장소나 유휴 시스템을 철저히 폐기하거나 점검해야 한다. 이용자는 자신의 계정이 유출되었는지 확인하고 비밀번호를 주기적으로 바꿔야 한다.

---

## 3. 📡 미 NSA, 양자컴퓨터 대비 암호 체계 전환 촉구

`해외` `위협동향` · 출처: [The Hacker News](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html)

**🎯 핵심**  
미국 국가안보국(NSA)이 국가안보시스템 소유자와 운영자들에게 양자컴퓨터 시대에 대비한 암호 체계로의 즉각적인 전환을 촉구했다. 최첨단 AI 기업들이 암호 체계의 보안에 영향을 미치는 새로운 발견을 비공개로 공유했기 때문이다.

**📖 배경**  
양자컴퓨터가 상용화되면 기존의 복잡한 수학적 암호는 순식간에 풀리게 된다. 이를 방어하기 위해 양자컴퓨터로도 풀 수 없는 새로운 암호 체계인 양자 내성 암호로의 전환이 시급하다. 최근 AI 기술의 발전으로 관련 암호 분석 연구가 급물살을 타면서 위협이 현실화되고 있다.

**💥 영향**  
국가 안보와 주요 산업의 기밀 데이터가 미래에 무단 복호화될 위험이 커지고 있다. 기업과 기관은 장기적으로 보호해야 할 데이터가 있다면 지금부터 양자 내성 암호 도입 계획을 세워야 한다. 향후 전 세계 IT 표준과 보안 지침 전반에 큰 변화가 예상된다.

---

## 4. 🛠️ 브이bulletin 포럼 소프트웨어 원격 코드 실행 취약점 발견

`해외` `취약점` · 출처: [BleepingComputer](https://www.bleepingcomputer.com/news/security/critical-vbulletin-flaw-lets-attackers-run-commands-without-logging-in/)

**🎯 핵심**  
온라인 포럼 솔루션인 vBulletin에서 인증 없이 서버를 장악할 수 있는 치명적인 원격 코드 실행 취약점이 발견됐다. 취약점의 식별 번호는 CVE-2026-137330이며 CVSS 점수 9.3점을 기록했다. 보안 연구원이 공격 PoC 코드를 공개했다.

**📖 배경**  
취약점의 원인은 안전하지 않은 PHP 역직렬화 처리 방식이다. 공격자가 로그인 등 인증 절차를 거치지 않고 악성 요청을 보내면 서버가 이를 그대로 처리하면서 공격자가 원하는 명령어를 실행하게 된다. 웹서버 권한을 탈취하면 데이터베이스 기록이나 사용자 메시지까지 노출될 수 있다.

**💥 영향**  
전 세계 수만 개의 커뮤니티 사이트가 공격에 노출되어 데이터 유출이나 웹서버 장악 피해를 볼 수 있다. 관리자는 즉시 보안 패치를 적용하거나 웹방화벽을 통해 취약한 경로의 요청을 차단해야 한다. 방치할 경우 포럼 전체가 해커의 손에 넘어갈 수 있다.

---

## 5. 📜 영국, 공공 부문 랜섬웨어 몸값지금 전면 금지 추진

`해외` `정책` · 출처: [BleepingComputer](https://www.bleepingcomputer.com/news/security/uk-will-ban-public-sector-orgs-from-paying-ransomware-gangs/)

**🎯 핵심**  
영국 정부가 병원, 지방자치단체, 학교 등 공공 부문과 핵심 국가 기반시설의 랜섬웨어 몸값 지급을 법적으로 금지하기로 했다. 또한 중대형 민간 기업에는 랜섬웨어 피해 발생 시 의무적으로 신고하도록 규정한다. 이는 범죄 조직의 자금줄을 차단하기 위한 조치다.

**📖 배경**  
랜섬웨어 조직들은 해킹 후 데이터를 인질삼아 막대한 몸값을 요구해 왔으며, 기업들이 이를 지불하는 것이 범죄를 키우는 악순환으로 이어졌다. 영국은 국가 안보를 위협하는 랜섬웨어 범죄에 대응하기 위해 사이버 예산을 대폭 늘리고 법적 제도를 정비해 왔다. 이번 조치는 범죄자의 수익 모델을 무너뜨려 공격 유인을 줄이려는 목적이다.

**💥 영향**  
공공기관과 핵심 기반시설이 해커의 협박에 굴복하지 않고 보안 능력을 강화하도록 강제하는 계기가 된다. 기업들은 사전에 철저한 백업과 보안 체계를 갖추지 않으면 큰 타격을 입을 수 있다. 글로벌 보안 규제가 처벌 위주에서 예방과 신고 의무화로 강화되는 추세를 보여준다.

---

## 📚 오늘의 보안 용어

- **양자 내성 암호** (Post-Quantum Cryptography): 양자컴퓨터가 아주 빠르게 계산하더라도 풀 수 없도록 설계된 차세대 암호 기술이다.
- **역직렬화** (Deserialization): 프로그램이 저장하거나 전달받은 데이터를 다시 사용할 수 있도록 원래의 객체 형태로 되돌리는 과정이다.
- **Proof-of-Concept** (PoC): 어떤 취약점이 실제로 작동하는지 보여주기 위해 만든 시연용 공격 코드나 증명 결과물이다.
- **랜섬웨어** (Ransomware): 컴퓨터 파일을 인질 삼아 열지 못하게 암호화한 뒤, 이를 풀어주는 대가로 돈을 요구하는 악성코드다.
- **CVSS** (Common Vulnerability Scoring System): 컴퓨터 보안 취약점이 얼마나 위험하고 심각한지 점수로 매겨서 보여주는 공통 평가 척도다.

👉 지금까지 나온 용어는 [보안 용어 사전](../../glossary/)에서 볼 수 있어요.

---

<small>이 글은 공개된 보안 뉴스를 AI(Gemini)로 요약해 자동 작성했습니다. 정확한 내용은 각 출처 원문을 확인하세요.</small>
