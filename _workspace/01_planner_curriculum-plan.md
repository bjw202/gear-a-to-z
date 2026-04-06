# 기어 설계 수학 교육 커리큘럼 구조 설계서

> 생성일: 2026-04-01
> 소스: `2026-04-01-gear-design-mathematics/` 디렉토리 내 9개 문서
> 용도: edu-writer 에이전트의 입력 문서
> 설계 원칙: 학습자 관점 의존 관계 기반, 모듈당 1-2시간 학습 세션

---

## 1. 커리큘럼 개요

### 1.1 전체 모듈 구조 (10개 모듈, 권장 순서)

| 순서 | 모듈 ID | 모듈명 | 난이도 | 예상 시간 | 선수 모듈 |
|------|---------|--------|--------|-----------|-----------|
| 1 | M01 | 인벌류트 곡선과 기초 수학 | 초급 | 1.5h | 없음 |
| 2 | M02 | 기어 기본 파라미터 체계 | 초급 | 1.5h | M01 |
| 3 | M03 | 단일 치형 좌표 생성 | 중급 | 2.0h | M01, M02 |
| 4 | M04 | 전위(Profile Shift)와 검증 | 중급 | 2.0h | M02, M03 |
| 5 | M05 | 스퍼 기어 3D 모델링 | 중급 | 1.5h | M03 |
| 6 | M06 | 헬리컬 기어 수학 | 중급 | 1.5h | M03, M05 |
| 7 | M07 | 베벨/내접/랙 기어 | 중급-고급 | 2.0h | M03, M05 |
| 8 | M08 | 기어 절삭 공구 설계 | 고급 | 2.0h | M03, M04 |
| 9 | M09 | 웜 기어 수학 | 고급 | 2.0h | M02 |
| 10 | M10 | 강도 해석, 측정, 통합 검증 | 고급 | 2.0h | M04, M08 |

### 1.2 의존 관계 그래프

```
M01 (인벌류트 곡선)
 |
 +---> M02 (기본 파라미터)
 |      |
 |      +---> M04 (전위/검증) -------> M08 (절삭 공구) ---> M10 (강도/측정/통합)
 |      |                                                      ^
 |      +---> M09 (웜 기어)                                    |
 |                                                             |
 +---> M03 (치형 좌표 생성)                                    |
        |                                                      |
        +---> M05 (스퍼 3D) ---> M06 (헬리컬)                  |
        |                                                      |
        +---> M07 (베벨/내접/랙) ---------------------------->+
        |
        +---> M04 (전위/검증)
```

### 1.3 기호 통일 규약 (전 모듈 공통)

모든 모듈에서 아래 기호 규약을 일관 적용한다. (소스: 00-synthesis.md 1장)

| 기호 | 의미 | 비고 |
|------|------|------|
| z | 잇수 (tooth count) | z1: 구동, z2: 피동 |
| m | 모듈 (module) | m_n: 법선, m_t: 횡단면, m_x: 축직각 |
| alpha_0 | 기준 압력각 (standard pressure angle) | 통상 20도 |
| alpha_w | 물림 압력각 (working pressure angle) | 전위 시 변동 |
| t | 인벌류트 파라미터 (involute parameter) | 전개각 |
| inv() | 인벌류트 함수 | inv(alpha) = tan(alpha) - alpha |
| r_0 | 기준원 반지름 (pitch radius) | r_0 = mz/2 |
| r_b | 기초원 반지름 (base radius) | r_b = r_0 cos(alpha_0) |
| r_a | 이끝원 반지름 (tip radius) | |
| r_f | 이뿌리원 반지름 (root radius) | |
| x | 전위 계수 (profile shift coefficient) | |
| beta | 비틀림각 (helix angle) | 헬리컬 기어 |
| gamma | 리드각 (lead angle) | 웜 기어 |
| delta | 피치원추각 (pitch cone angle) | 베벨 기어 |

---

## 2. 모듈별 상세 아웃라인

---

### M01: 인벌류트 곡선과 기초 수학

**난이도**: 초급
**예상 시간**: 1.5시간
**학습 목표**: 인벌류트 곡선의 수학적 정의를 이해하고, 파라미터 방정식으로부터 곡선을 생성할 수 있다.

#### 섹션 구성

**S1.1 인벌류트 곡선의 직관적 이해 (20분)**
- 인벌류트 곡선의 물리적 의미: 기초원에 감긴 실을 풀어가며 만드는 곡선
- 왜 기어 치형에 인벌류트를 사용하는가: 등속 전동의 원리 (기초원 접선 = 작용선)
- 소스: R1 S1.1

**S1.2 파라미터 방정식 (30분)**
- 직교 좌표 표현:
  - x(t) = r_b (cos t + t sin t)
  - y(t) = r_b (sin t - t cos t)
- 극좌표 표현:
  - r(t) = r_b sqrt(1 + t^2)
  - theta(t) = t - arctan(t)
- 역함수:
  - t = sqrt((r/r_b)^2 - 1)
  - t = tan(alpha) (여기서 alpha는 해당 반지름에서의 압력각)
- [Python 시각화] 기초원 반지름 변화에 따른 인벌류트 곡선 그래프
- 소스: R1 S1.1, _shared-facts.md Fact-1

**S1.3 인벌류트 함수 (20분)**
- 정의: inv(alpha) = tan(alpha) - alpha
- 기하학적 의미: 기초원에서 인벌류트 곡선까지의 각도 편차
- 인벌류트 함수의 역함수 문제 (해석적 해 없음 -> 수치적 해법은 M04에서)
- [Python 시각화] inv(alpha) 함수 그래프 (alpha: 0~70도)
- 소스: R1 S1.1, R4 SB

**S1.4 압력각의 의미 (20분)**
- 기준 압력각 alpha_0: 기준원(pitch circle)에서의 압력각
- 임의 반지름 r에서의 압력각: cos(alpha_r) = r_b / r
- 작용선(line of action)과 압력각의 관계
- [Python 시각화] 기어 치형 위 임의 점에서의 압력각 도해
- 소스: R1 S1.1, R1 S1.2

#### 소스 매핑
| 섹션 | 소스 문서 | 소스 섹션 |
|------|-----------|-----------|
| S1.1 | 01-involute-gear-fundamentals.md | S1.1 도입부 |
| S1.2 | 01-involute-gear-fundamentals.md | S1.1 수식부 |
| S1.3 | 01-involute-gear-fundamentals.md | S1.1 inv() |
| S1.4 | 01-involute-gear-fundamentals.md | S1.2 |

#### Python 시각화 목록
- [VIZ-M01-1] 인벌류트 곡선 (r_b 변화에 따른 패밀리)
- [VIZ-M01-2] inv(alpha) 함수 그래프
- [VIZ-M01-3] 압력각 도해 (치형 위 임의 점)
- [VIZ-M01-4] 인벌류트 곡선 생성 애니메이션 (실 풀기 과정)

---

### M02: 기어 기본 파라미터 체계

**난이도**: 초급
**예상 시간**: 1.5시간
**학습 목표**: 기어의 기본 치수 관계를 이해하고, 주어진 모듈과 잇수로부터 모든 기본 파라미터를 계산할 수 있다.

#### 섹션 구성

**S2.1 모듈과 잇수 (20분)**
- 모듈(m)의 정의: 기준원 지름을 잇수로 나눈 값 (m = d_0 / z)
- Diametral Pitch(DP)와의 관계: DP = 25.4/m (인치 계열)
- 단위 변환: m(mm) <-> DP(1/inch)
- UnitConverter 클래스 개념 (상세 구현은 M04에서)
- 소스: R1 S1.2, R4 SC

**S2.2 기준원 관련 원의 체계 (30분)**
- 기준원(pitch circle): d_0 = m * z
- 기초원(base circle): d_b = d_0 * cos(alpha_0)
- 이끝원(tip circle): d_a = d_0 + 2*h_a = m(z + 2)
- 이뿌리원(root circle): d_f = d_0 - 2*h_f = m(z - 2.5)
- 이높이: h_a = m (어덴덤), h_f = 1.25m (디덴덤)
- 클리어런스: c = 0.25m
- [Python 시각화] 4개 원의 동심원 도해 (z=20, m=3 예시)
- 소스: R1 S1.2, _shared-facts.md Fact-2

**S2.3 피치와 치두께 (20분)**
- 원주 피치: p = pi * m
- 기초원 피치: p_b = pi * m * cos(alpha_0)
- 이두께: s_0 = p/2 = pi*m/2 (기준원 위)
- 이틈(space width): e_0 = p/2
- 백래시(backlash) 개념
- 소스: R1 S1.2

**S2.4 물림 기본 개념 (20분)**
- 중심 거리: a = m(z_1 + z_2)/2
- 물림률(contact ratio) 개념 소개 (상세 수식은 M04에서)
- 작용선(line of action)과 물림 호(arc of action)
- [Python 시각화] 기어 쌍의 물림 도해
- 소스: R1 S2.1, R1 S2.2

#### 소스 매핑
| 섹션 | 소스 문서 | 소스 섹션 |
|------|-----------|-----------|
| S2.1 | 01-involute-gear-fundamentals.md, 04-implementation-supplement.md | S1.2, SC |
| S2.2 | 01-involute-gear-fundamentals.md | S1.2 |
| S2.3 | 01-involute-gear-fundamentals.md | S1.2 |
| S2.4 | 01-involute-gear-fundamentals.md | S2.1-S2.2 |

#### Python 시각화 목록
- [VIZ-M02-1] 4개 원(기준원, 기초원, 이끝원, 이뿌리원) 동심원 도해
- [VIZ-M02-2] 기어 쌍 물림 도해 (중심 거리, 작용선)
- [VIZ-M02-3] 모듈별 기어 크기 비교 (m=1, 2, 3, 5 동일 z)

---

### M03: 단일 치형 좌표 생성

**난이도**: 중급
**예상 시간**: 2.0시간
**학습 목표**: 8단계 치형 생성 알고리즘을 이해하고 구현하여, 하나의 기어 이(tooth)의 완전한 2D 좌표를 생성할 수 있다.

#### 섹션 구성

**S3.1 치형 생성 알고리즘 개요 (15분)**
- 8단계 절차 개관
- 각 단계의 역할과 상호 관계
- 입력 파라미터: m, z, alpha_0, x(전위계수)
- 출력: (x, y) 좌표 배열
- 소스: R1 S3.4

**S3.2 Step 1-3: 인벌류트 곡선 생성 (25분)**
- Step 1: 기본 파라미터 계산 (r_b, r_0, r_a, r_f)
- Step 2: 인벌류트 파라미터 범위 결정
  - t_start: r_b에서 시작 (또는 r_f > r_b일 때 r_f에서)
  - t_end: r_a에서 종료, t = sqrt((r_a/r_b)^2 - 1)
- Step 3: 인벌류트 좌표 생성
  - x(t) = r_b(cos t + t sin t)
  - y(t) = r_b(sin t - t cos t)
- [Python 코드] involute_point(r_b, t) 함수
- 소스: R1 S1.1, R1 S3.4 Step 1-3

**S3.3 Step 4-5: 치형 위치 조정 (25분)**
- Step 4: 기준원 위 이두께 반각(half tooth angle) 계산
  - theta_s = s_0 / (2 * r_0) = pi/(2*z)
  - 전위 보정: theta_s += (2*x*tan(alpha_0))/(2*r_0)
- Step 5: 인벌류트 기준 보정
  - 인벌류트 곡선의 시작점을 x축 기준으로 회전
  - 회전 각도: theta_s + inv(alpha_0)
- [Python 시각화] 이두께 반각과 치형 위치 관계
- 소스: R1 S3.4 Step 4-5

**S3.4 Step 6: 이뿌리 필렛 (30분)**
- Fetvaci 에피트로코이드 필렛 (프로젝트 표준)
  - 호브 절삭 시뮬레이션 기반
  - primary trochoid + secondary trochoid
  - 에피트로코이드 방정식: 커터 이끝 코너가 기어 이뿌리에 그리는 궤적
- 원호 근사 (간이 방법)
  - 이뿌리원과 인벌류트 시작점을 원호로 연결
  - 접선 연속 조건
- 필렛 선택 기준: 정밀 해석 시 Fetvaci, 빠른 모델링 시 원호 근사
- [Python 시각화] Fetvaci 필렛 vs 원호 근사 비교
- 소스: R1 S1.3, R3 S2.4 (Fetvaci 에피트로코이드), 99-critic-review.md (Fetvaci 채택 결정)

**S3.5 Step 7-8: 대칭 및 완성 (15분)**
- Step 7: 반대쪽 인벌류트 (y축 대칭 반전)
- Step 8: 이뿌리 호(root arc) 연결
  - 인접 이 사이의 이뿌리원 호
  - r_f 위의 원호 보간
- 완전한 단일 이 프로파일 조립
- [Python 시각화] 완성된 단일 이 프로파일 (인벌류트 + 필렛 + 이뿌리호)
- 소스: R1 S3.4 Step 7-8

**S3.6 전체 기어 프로파일 (10분)**
- 단일 이를 z번 회전 복사: theta_i = 2*pi*i/z
- 전체 기어 2D 외곽선 조립
- [Python 시각화] 완성된 전체 기어 2D 프로파일 (z=20)
- 소스: R1 S3.5

#### 소스 매핑
| 섹션 | 소스 문서 | 소스 섹션 |
|------|-----------|-----------|
| S3.1 | 01-involute-gear-fundamentals.md | S3.4 개요 |
| S3.2 | 01-involute-gear-fundamentals.md | S1.1, S3.4 Step 1-3 |
| S3.3 | 01-involute-gear-fundamentals.md | S3.4 Step 4-5 |
| S3.4 | 01-involute-gear-fundamentals.md, 03-gear-cutting-tool-design.md | S1.3, S2.4 |
| S3.5 | 01-involute-gear-fundamentals.md | S3.4 Step 7-8 |
| S3.6 | 01-involute-gear-fundamentals.md | S3.5 |

#### Python 시각화 목록
- [VIZ-M03-1] 인벌류트 곡선 파라미터 범위 (t_start ~ t_end)
- [VIZ-M03-2] 이두께 반각과 치형 위치 관계
- [VIZ-M03-3] Fetvaci 에피트로코이드 필렛 vs 원호 근사 비교
- [VIZ-M03-4] 완성된 단일 이 프로파일 (모든 구간 색상 구분)
- [VIZ-M03-5] 완성된 전체 기어 2D 프로파일

#### 포함 코드
- involute_point(r_b, t) 함수
- tooth_profile(m, z, alpha_0, x) 함수
- gear_profile(m, z, alpha_0, x) 함수 (전체 조립)

---

### M04: 전위(Profile Shift)와 검증

**난이도**: 중급
**예상 시간**: 2.0시간
**학습 목표**: 전위의 필요성과 수학적 효과를 이해하고, 기어 파라미터의 수치적 검증 알고리즘을 구현할 수 있다.

#### 섹션 구성

**S4.1 전위의 필요성 (20분)**
- 언더컷(undercut) 현상
  - 발생 조건: z < z_min = 2 / sin^2(alpha_0) (alpha_0=20도 -> z_min=17)
  - 물리적 의미: 이뿌리에서 인벌류트가 침범됨
- 전위의 목적: 언더컷 방지, 중심 거리 조정, 물림률 최적화
- [Python 시각화] 언더컷 발생 치형 (z=12, x=0) vs 전위 치형 (z=12, x=0.4)
- 소스: R1 S2.5, _shared-facts.md Fact-3

**S4.2 전위 파라미터 수학 (30분)**
- 전위 시 변경되는 파라미터:
  - 이끝원: d_a = m(z + 2 + 2x)
  - 이뿌리원: d_f = m(z - 2.5 + 2x)
  - 이두께: s = m(pi/2 + 2x tan(alpha_0))
- 물림 압력각: inv(alpha_w) = inv(alpha_0) + 2(x1+x2)tan(alpha_0)/(z1+z2)
- 물림 중심 거리: a_w = a * cos(alpha_0)/cos(alpha_w)
- 전위 계수 합 (x1 + x2)의 배분 전략
- 소스: R1 S2.5, R1 S2.6

**S4.3 전위 한계와 에지 케이스 (25분)**
- 최소 전위 계수: x_min (언더컷 방지)
  - x_min = (z_min - z) / z_min = (17 - z) / 17 (alpha_0=20도)
- 최대 전위 계수: x_max (이끝 뾰족 방지)
  - 이끝 이두께 s_a -> 0 조건으로부터 계산
  - pointed_tooth_check(): s_a < 0.3m 이면 경고
- 극소 잇수 처리 (z < 5)
  - 파라미터 계산 가능 여부 판정
  - validate_tooth_count() 구현
- profile_shift_limits(z, alpha_0) 함수
- 소스: R4 SA, R4 SA.3

**S4.4 수치 안전 함수 (25분)**
- safe_inv(alpha): 특이점 방지
  - alpha ~ 0 부근: 테일러 전개 inv(alpha) ~ alpha^3/3 + ...
  - alpha ~ pi/2 부근: tan(alpha) 오버플로 방지
- inv_involute(target_inv): inv() 함수의 역함수 수치 해법
  - Newton-Raphson: alpha_{n+1} = alpha_n - (inv(alpha_n) - target) / tan^2(alpha_n)
  - Brent 폴백: Newton이 수렴 실패 시 scipy.optimize.brentq 사용
  - 수렴 판정: |inv(alpha) - target| < 1e-12
- 소스: R4 SB

**S4.5 검증 알고리즘 (20분)**
- 인벌류트 좌표 검증: verify_involute_points()
  - 모든 점이 기초원 접선 조건 만족하는지 확인
- 물림률 계산: compute_contact_ratio()
  - epsilon = (sqrt(r_a1^2 - r_b1^2) + sqrt(r_a2^2 - r_b2^2) - a*sin(alpha_w)) / (pi*m*cos(alpha_0))
  - epsilon >= 1.2 권장
- 언더컷 검증: check_undercut()
- 이끝 간섭 검증: check_tip_interference()
- 공액 작용 검증: conjugate action 확인
- full_gear_parameter_check() 통합 검증 함수
- 소스: R4 SD, R4 SE, R1 S2.1

**S4.6 단위 변환 (10분)**
- Module(mm) <-> Diametral Pitch(1/inch) 변환
- UnitConverter 클래스 구현
- 혼용 주의사항
- 소스: R4 SC

#### 소스 매핑
| 섹션 | 소스 문서 | 소스 섹션 |
|------|-----------|-----------|
| S4.1 | 01-involute-gear-fundamentals.md, _shared-facts.md | S2.5, Fact-3 |
| S4.2 | 01-involute-gear-fundamentals.md | S2.5-S2.6 |
| S4.3 | 04-implementation-supplement.md | SA |
| S4.4 | 04-implementation-supplement.md | SB |
| S4.5 | 04-implementation-supplement.md, 01-involute-gear-fundamentals.md | SD-SE, S2.1-S2.2 |
| S4.6 | 04-implementation-supplement.md | SC |

#### Python 시각화 목록
- [VIZ-M04-1] 언더컷 치형 vs 전위 치형 비교 (z=12)
- [VIZ-M04-2] 전위 계수에 따른 이끝 이두께 변화 그래프
- [VIZ-M04-3] inv() 함수와 역함수 Newton-Raphson 수렴 과정
- [VIZ-M04-4] 물림률 계산 도해 (작용선 위 물림 구간)
- [VIZ-M04-5] x_min ~ x_max 전위 범위 시각화 (잇수별)

#### 포함 코드
- safe_inv(alpha)
- inv_involute(target_inv)
- validate_tooth_count(z)
- profile_shift_limits(z, alpha_0)
- compute_contact_ratio(z1, z2, m, alpha_0, x1, x2)
- full_gear_parameter_check(params)

---

### M05: 스퍼 기어 3D 모델링

**난이도**: 중급
**예상 시간**: 1.5시간
**학습 목표**: 2D 치형 프로파일을 3D 솔리드 모델로 확장하는 방법을 이해하고, STL/STEP 출력을 위한 메시 생성을 구현할 수 있다.

#### 섹션 구성

**S5.1 스퍼 기어 3D 확장: 압출 (20분)**
- 2D 프로파일의 z축 압출 (extrusion)
- 3D 좌표 변환: (x, y) -> (x, y, z) (z: 0 ~ face_width)
- 축 구멍(bore) 처리
- [Python 시각화] 스퍼 기어 3D 와이어프레임
- 소스: R2 S2

**S5.2 3D 솔리드 모델링 기법 (25분)**
- 압출(Extrusion): 단면을 직선으로 밀어냄
- 스위프(Sweep): 단면을 경로를 따라 이동
- 로프트(Loft): 여러 단면 사이를 보간
- CSG(Constructive Solid Geometry): 합집합, 차집합, 교집합
- 각 기법의 적용 시나리오
- 소스: R2 S7

**S5.3 메시 생성과 법선 벡터 (25분)**
- 삼각형 메시 분할 전략
  - 치면: 인벌류트 방향 + 축 방향 그리드
  - 상면/하면: 팬(fan) 또는 폴리곤 삼각분할
  - 이뿌리 필렛: 곡률에 비례한 세분화
- 법선 벡터 계산
  - 외향 법선: 인벌류트 곡면의 해석적 법선
  - 삼각형별 법선: cross product (v1-v0) x (v2-v0)
  - 정점 법선: 인접 삼각형 법선의 면적 가중 평균
- [Python 시각화] 메시 분할 결과 (법선 화살표 표시)
- 소스: R2 S8

**S5.4 출력 포맷 (20분)**
- STL 포맷: ASCII / Binary, 삼각형 + 법선
- STEP 포맷: B-Rep 기반, 곡면 정밀도 유지
- Three.js 렌더링 연동 (WebGL 기반 프리뷰)
- [Python 코드] STL 출력 함수
- 소스: R2 S9, R2 S10

#### 소스 매핑
| 섹션 | 소스 문서 | 소스 섹션 |
|------|-----------|-----------|
| S5.1 | 02-gear-types-3d-geometry.md | S2 |
| S5.2 | 02-gear-types-3d-geometry.md | S7 |
| S5.3 | 02-gear-types-3d-geometry.md | S8 |
| S5.4 | 02-gear-types-3d-geometry.md | S9, S10 |

#### Python 시각화 목록
- [VIZ-M05-1] 스퍼 기어 3D 렌더링 (matplotlib 3D 또는 plotly)
- [VIZ-M05-2] 메시 분할 결과 와이어프레임 + 법선 화살표
- [VIZ-M05-3] CSG 연산 과정 시각화 (기어 블랭크 - 이 홈)

---

### M06: 헬리컬 기어 수학

**난이도**: 중급
**예상 시간**: 1.5시간
**학습 목표**: 헬리컬 기어의 모듈 변환, 비틀림 좌표 변환, 상당 잇수를 이해하고 3D 치형을 생성할 수 있다.

#### 섹션 구성

**S6.1 헬리컬 기어 기본 개념 (20분)**
- 비틀림각(helix angle) beta의 정의
- 횡단면(transverse) vs 법선(normal) 단면
- 헬리컬 기어의 장점: 점진적 물림, 저소음
- 소스: R2 S3

**S6.2 모듈 변환 (25분)**
- 법선 모듈과 횡단면 모듈: m_t = m_n / cos(beta)
- 법선 압력각과 횡단면 압력각: tan(alpha_t) = tan(alpha_n) / cos(beta)
- 기준원 지름: d_0 = m_t * z = m_n * z / cos(beta)
- 기초원 지름: d_b = d_0 * cos(alpha_t)
- 축직각(axial) 피치: p_x = pi * m_n / sin(beta)
- 소스: R2 S3.1

**S6.3 상당 잇수 (15분)**
- 상당 잇수: z_v = z / cos^3(beta)
- 물리적 의미: 법선 단면의 곡률 반지름이 등가 스퍼 기어와 같아지는 잇수
- 언더컷 판정에 z_v 사용: z_v >= 17이면 언더컷 없음
- 소스: R2 S3.1, _shared-facts.md Fact-5

**S6.4 3D 비틀림 좌표 변환 (25분)**
- 비틀림 변환:
  - x_3d = x_2d * cos(theta_z) - y_2d * sin(theta_z)
  - y_3d = x_2d * sin(theta_z) + y_2d * cos(theta_z)
  - z_3d = z_pos
  - 여기서 theta_z = z_pos * tan(beta) / r_0
- 총 비틀림 각도: Delta_theta = face_width * tan(beta) / r_0
- 축방향 슬라이스 수 결정 (곡률 기반)
- [Python 시각화] 헬리컬 기어 3D 렌더링
- 소스: R2 S3.2, R2 S3.3

**S6.5 겹침률(face contact ratio) (15분)**
- 정면 물림률: epsilon_alpha (스퍼와 동일)
- 축방향 물림률: epsilon_beta = b * sin(beta) / (pi * m_n)
- 총 물림률: epsilon_gamma = epsilon_alpha + epsilon_beta
- [Python 시각화] 정면/축방향 물림률 합성 도해
- 소스: R2 S3 (보충 계산)

#### 소스 매핑
| 섹션 | 소스 문서 | 소스 섹션 |
|------|-----------|-----------|
| S6.1 | 02-gear-types-3d-geometry.md | S3 도입 |
| S6.2 | 02-gear-types-3d-geometry.md | S3.1 |
| S6.3 | 02-gear-types-3d-geometry.md, _shared-facts.md | S3.1, Fact-5 |
| S6.4 | 02-gear-types-3d-geometry.md | S3.2-S3.3 |
| S6.5 | 02-gear-types-3d-geometry.md | S3 보충 |

#### Python 시각화 목록
- [VIZ-M06-1] 횡단면 vs 법선 단면 도해
- [VIZ-M06-2] 헬리컬 기어 3D 렌더링 (비틀림 시각화)
- [VIZ-M06-3] 비틀림각에 따른 겹침률 변화 그래프
- [VIZ-M06-4] 상당 잇수 개념 도해 (법선 단면 곡률)

---

### M07: 베벨/내접/랙 기어

**난이도**: 중급-고급
**예상 시간**: 2.0시간
**학습 목표**: 베벨, 내접, 랙 기어의 고유 수학을 이해하고 3D 모델을 생성할 수 있다.

#### 섹션 구성

**S7.1 직선 베벨 기어 기초 (25분)**
- 피치 원추(pitch cone)와 원추각(delta)
  - tan(delta_1) = z_1/z_2 (직교 축 기준: delta_1 + delta_2 = 90도)
- Tredgold 근사
  - 등가 잇수: z_v = z / cos(delta)
  - 뒷면(back cone)에서의 등가 스퍼 기어
  - 등가 기어의 인벌류트 치형을 사용
- 원추면 매핑:
  - 평면 치형 -> 원추면 투영
  - [확인 필요] R2 S4.4의 원통 오프셋 오류 -> R4에서 수정된 cone projection 사용
- 소스: R2 S4, _shared-facts.md Fact-6, R4 SF.2

**S7.2 베벨 기어 3D 좌표 (25분)**
- straight_bevel_tooth_3d_corrected() 구현:
  - 원추면 위 좌표 변환
  - 이폭 방향(R_back -> R_front) 스케일링
  - 치형 크기가 원추 꼭짓점 방향으로 선형 축소
- 구면 인벌류트(spherical involute) 접근법
  - 정밀 해석용 (수치 비용 높음)
  - spherical_involute_bevel() 함수 개요
- [Python 시각화] 베벨 기어 3D 렌더링
- 소스: R2 S4.3-4.4, R4 SF.2

**S7.3 스파이럴 베벨 기어 (10분)**
- Gleason 시스템의 복잡성 (~100개 파라미터)
- 본 프로젝트 범위 외 (직선 베벨까지만)
- 참고 사항으로만 언급
- 소스: 00-synthesis.md (unexpected finding)

**S7.4 내접(Internal) 기어 (25분)**
- 외접 기어와의 차이점:
  - 어덴덤/디덴덤 역전: d_a = m(z - 2), d_f = m(z + 2.5)
  - 이가 안쪽을 향함
- 중심 거리: a = m(z_2 - z_1)/2 (외접: z_1 + z_2)
- 간섭 조건 (3종):
  - 인벌류트 간섭
  - 트로코이드 간섭
  - 조립 간섭 (이가 통과 가능해야 조립 가능)
- [Python 시각화] 내접 기어 쌍 물림 도해
- 소스: R2 S5

**S7.5 랙 앤 피니언 (20분)**
- 랙의 치형: 직선(압력각 alpha_0의 경사)
- 무한 잇수 기어의 극한: r -> infinity에서 인벌류트 -> 직선
- 랙 좌표:
  - 인벌류트 구간: 직선 경사면
  - 이끝/이뿌리: 수평선
  - 필렛: 원호
- 피니언과의 물림 관계
- [Python 시각화] 랙-피니언 물림 도해
- 소스: R2 S6

**S7.6 3D 모델링 통합 (15분)**
- 베벨: cone surface sweep
- 내접: 내부 보어 + 외부 링 형상
- 랙: 직선 압출 (유한 길이)
- 소스: R2 S7

#### 소스 매핑
| 섹션 | 소스 문서 | 소스 섹션 |
|------|-----------|-----------|
| S7.1 | 02-gear-types-3d-geometry.md, _shared-facts.md, 04-implementation-supplement.md | S4, Fact-6, SF.2 |
| S7.2 | 02-gear-types-3d-geometry.md, 04-implementation-supplement.md | S4.3-4.4, SF.2 |
| S7.3 | 00-synthesis.md | unexpected finding |
| S7.4 | 02-gear-types-3d-geometry.md | S5 |
| S7.5 | 02-gear-types-3d-geometry.md | S6 |
| S7.6 | 02-gear-types-3d-geometry.md | S7 |

#### Python 시각화 목록
- [VIZ-M07-1] 베벨 기어 피치 원추와 Tredgold 등가 도해
- [VIZ-M07-2] 베벨 기어 3D 렌더링
- [VIZ-M07-3] 내접 기어 쌍 물림 2D 도해
- [VIZ-M07-4] 랙-피니언 물림 도해 (랙 이동 애니메이션)
- [VIZ-M07-5] 베벨 기어 이폭 방향 스케일링 시각화

#### 포함 코드
- straight_bevel_tooth_3d_corrected() 함수 (R4 SF.2 수정판)
- internal_gear_profile() 함수

---

### M08: 기어 절삭 공구 설계

**난이도**: 고급
**예상 시간**: 2.0시간
**학습 목표**: 엔벨로프 이론을 이해하고, 호브/피니언 커터/랙 커터의 치형 수학과 절삭 시뮬레이션을 구현할 수 있다.

#### 섹션 구성

**S8.1 엔벨로프 이론 (25분)**
- 엔벨로프 정의: 운동하는 곡선/곡면 가족이 만드는 포락선
- 물림 조건(meshing equation): N_2 . v_rel = 0
  - N_2: 커터 곡면의 법선 벡터
  - v_rel: 커터와 기어의 상대 속도
- 이산화 시뮬레이션:
  - 커터의 회전 위치를 이산화 (phi_c 스텝)
  - 각 위치에서 커터 형상을 기어 좌표계로 변환
  - boolean 차집합으로 기어 블랭크에서 절삭
- [Python 시각화] 엔벨로프 생성 과정 (커터 궤적의 포락선)
- 소스: R3 S4

**S8.2 호브(Hob) 설계 (25분)**
- 호브의 기본 구조: 웜의 절삭 공구화
- 리드각: gamma_0 = arctan(m / (2 * r_h0)) 또는 간이 근사
- 기준 프로파일: 랙 치형 (직선 경사면 + 원호 필렛)
- 호브 3D 좌표:
  - 헬리컬 홈의 파라미터 방정식
  - 축방향 위치에 따른 회전 (리드에 의한)
- 호브 설치각(swivel angle): eta = beta +/- gamma_0
- 인덱싱 조건: 호브 회전당 기어 1이 절삭
- [Python 시각화] 호브 3D 형상 렌더링
- 소스: R3 S1, _shared-facts.md Fact-8

**S8.3 피니언 커터 (Fetvaci 6-영역 모델) (30분)**
- Fetvaci (2010) 모델: 커터 치형을 6개 영역으로 분할
  1. 이끝면 (tip face)
  2. 이끝 모따기 (tip chamfer)
  3. 인벌류트 치면 (involute flank) - 좌측
  4. 이뿌리 필렛 (root fillet) - primary trochoid
  5. 이뿌리원호 (root circle arc)
  6. 인벌류트 치면 (involute flank) - 우측 (대칭)
- 좌표 변환 행렬 M_gc:
  - M_gc = 기어 좌표계 <- 커터 좌표계 변환
  - 기어-커터 중심 거리, 회전 연동
- 물림 방정식: f(phi_c) = 0 에서 접촉점 추적
- 에피트로코이드 필렛 생성: 커터 이끝 코너 궤적
- [Python 시각화] Fetvaci 6영역 도해 + M_gc 변환 과정
- 소스: R3 S2, _shared-facts.md Fact-7

**S8.4 피니언 커터에 의한 기어 프로파일 생성 (20분)**
- pinion_cutter_generate_gear_profile() 알고리즘:
  - 커터 회전 스캔 (phi_c: 0 ~ 2*pi)
  - 각 위치에서 커터 형상을 M_gc로 기어 좌표계 변환
  - 포락선 추출: 기어 블랭크 반지름 범위 내 점 수집
- 이산화 엔벨로프 엔진: envelope_generate()
  - 범용 절삭 시뮬레이션
  - 레이 캐스팅 기반 형상 추출
- [Python 시각화] 피니언 커터 절삭 시뮬레이션 애니메이션
- 소스: R4 SF.1, R3 S2.4

**S8.5 랙 커터 (20분)**
- 랙 커터 프로파일: 직선 경사면 + 원호 필렛
- 창성 운동(generating motion):
  - 랙 직선 이동 + 기어 회전
  - 전위 = 랙의 기준선 이동량
- 전위 절삭의 수학적 의미: 랙 커터 위치 오프셋
- [Python 시각화] 랙 커터 창성 과정 도해
- 소스: R3 S3

#### 소스 매핑
| 섹션 | 소스 문서 | 소스 섹션 |
|------|-----------|-----------|
| S8.1 | 03-gear-cutting-tool-design.md | S4 |
| S8.2 | 03-gear-cutting-tool-design.md, _shared-facts.md | S1, Fact-8 |
| S8.3 | 03-gear-cutting-tool-design.md, _shared-facts.md | S2, Fact-7 |
| S8.4 | 04-implementation-supplement.md, 03-gear-cutting-tool-design.md | SF.1, S2.4 |
| S8.5 | 03-gear-cutting-tool-design.md | S3 |

#### Python 시각화 목록
- [VIZ-M08-1] 엔벨로프 생성 과정 (운동 궤적 + 포락선)
- [VIZ-M08-2] 호브 3D 형상 (헬리컬 홈 포함)
- [VIZ-M08-3] Fetvaci 6영역 커터 프로파일 (영역별 색상)
- [VIZ-M08-4] M_gc 좌표 변환 도해 (커터 -> 기어 좌표계)
- [VIZ-M08-5] 피니언 커터 절삭 시뮬레이션 (에피트로코이드 필렛 생성)
- [VIZ-M08-6] 랙 커터 창성 운동 도해

#### 포함 코드
- M_gc() 좌표 변환 함수
- pinion_cutter_generate_gear_profile() 함수
- envelope_generate() 범용 엔벨로프 엔진

---

### M09: 웜 기어 수학

**난이도**: 고급
**예상 시간**: 2.0시간
**학습 목표**: 웜 기어의 4가지 타입(ZA/ZI/ZN/ZK)의 수학적 차이를 이해하고, 웜 휠 엔벨로프 생성 및 효율 계산을 구현할 수 있다.

#### 섹션 구성

**S9.1 웜 기어 기본 파라미터 (20분)**
- 웜 기어 고유 파라미터:
  - 축직각 모듈: m_x
  - 법선 모듈: m_n = m_x * cos(gamma)
  - 직경 계수: q = d_1 / m_x
  - 리드각: tan(gamma) = z_1 / q (= z_1 * m_x / d_1)
  - 리드: L = pi * m_x * z_1
  - 중심 거리: a = m_x(q + z_2) / 2
- 압력각 변환: tan(alpha_x) = tan(alpha_n) / cos(gamma)
- WormGearPair 데이터클래스 구조
- 소스: R5 S1

**S9.2 웜 타입별 수학 (30분)**
- ZA (아르키메데스): 축단면 직선 치형
  - 3D 파라미터 방정식: 축 방향 직선 프로파일의 회전
  - generate_za_worm_surface()
- ZI (인벌류트): 인벌류트 헬리코이드
  - 기초원 기반 인벌류트 나선면
  - generate_zi_worm_surface() (R6에서 완성)
- ZN (법선 직선): 법선 단면 직선
  - 치직각 단면에서의 직선 프로파일
  - 소스 신뢰도 향상 (R6에서 ★★☆로 업그레이드)
- ZK (원추 디스크): 연삭 공구 프로파일
  - 원추형 연삭 디스크에 의한 형상
  - generate_zk_worm_surface() 이산화 시뮬레이션 (R6)
- [Python 시각화] 4가지 웜 타입 단면 비교
- 소스: R5 S2, R6 SA-SC

**S9.3 웜 휠 엔벨로프 생성 (30분)**
- 좌표 변환 M_21: 웜 좌표계 -> 웜 휠 좌표계
  - 회전 연동 관계: phi_2 = (z_1/z_2) * phi_1
  - 축 교차(90도) 변환 포함
- 물림 조건:
  - f(phi_1) = n_1^T * (dM_21/dphi_1) * r_1h = 0
  - n_1: 웜 곡면 법선 벡터
  - r_1h: 웜 치면 위의 점 (동차 좌표)
- 수치 해법:
  - 간이법: 포인트 클라우드 근사 (R5)
  - 정밀법: Brent 방법으로 f=0의 정확한 해 (R6)
    - generate_worm_wheel_precise()
    - theta 그리드의 각 점에서 phi_1 탐색
- [Python 시각화] 웜 휠 엔벨로프 생성 과정 (절삭면 궤적)
- 소스: R5 S3, R6 SA

**S9.4 효율과 자기 잠금 (20분)**
- 웜 기어 효율:
  - eta = tan(gamma) / tan(gamma + phi')
  - phi': 등가 마찰각, phi' = arctan(mu / cos(alpha_n))
  - mu: 마찰 계수 (통상 0.02~0.15)
- 자기 잠금 조건: gamma < phi'
  - 리드각이 마찰각보다 작으면 역구동 불가
  - 안전 장치 용도 (리프트, 호이스트)
- 효율 최적화: gamma = 45도 - phi'/2 부근에서 최대
- [Python 시각화] 리드각 vs 효율 그래프 (마찰계수별 패밀리)
- 소스: R5 S4, _shared-facts.md (관련 계산)

**S9.5 웜 기어 전위 (20분)**
- 웜 휠 전위 계수: xt2
  - 중심 거리 조정: a = m_x(q + z_2 + 2*xt2) / 2
  - 웜 휠 이끝원: d_a2 = m_x(z_2 + 2 + 2*xt2)
  - 웜 휠 이뿌리원: d_f2 = m_x(z_2 - 2.5 + 2*xt2)
- 전위 한계:
  - |xt2| <= 1.0 권장
  - 이끝 뾰족 방지 검증
- 업데이트된 WormGearPair with xt2
- 소스: R6 SC

#### 소스 매핑
| 섹션 | 소스 문서 | 소스 섹션 |
|------|-----------|-----------|
| S9.1 | 05-worm-gear-mathematics.md | S1 |
| S9.2 | 05-worm-gear-mathematics.md, 06-worm-gear-supplement.md | S2, SA-SC |
| S9.3 | 05-worm-gear-mathematics.md, 06-worm-gear-supplement.md | S3, SA |
| S9.4 | 05-worm-gear-mathematics.md | S4 |
| S9.5 | 06-worm-gear-supplement.md | SC |

#### Python 시각화 목록
- [VIZ-M09-1] 웜 기어 기본 파라미터 도해 (리드각, 직경계수 등)
- [VIZ-M09-2] 4가지 웜 타입 축단면 비교 (ZA/ZI/ZN/ZK)
- [VIZ-M09-3] 웜 3D 곡면 렌더링 (ZA 타입)
- [VIZ-M09-4] 웜 휠 엔벨로프 생성 과정 (M_21 변환 + 물림 조건)
- [VIZ-M09-5] 리드각 vs 효율 그래프 (마찰계수별 패밀리)
- [VIZ-M09-6] 자기 잠금 영역 도해 (gamma vs phi')
- [VIZ-M09-7] ZI 웜 3D 렌더링
- [VIZ-M09-8] ZK 웜 이산화 시뮬레이션 결과

#### 포함 코드
- WormGearPair 데이터클래스
- generate_za_worm_surface()
- generate_zi_worm_surface()
- generate_worm_wheel_precise() (Brent 방법)
- plot_efficiency_vs_lead_angle()

---

### M10: 강도 해석, 측정, 통합 검증

**난이도**: 고급
**예상 시간**: 2.0시간
**학습 목표**: 기어 강도 해석(Lewis/Hertz), 이두께 측정 수학, 좌표계 통일 체계를 이해하고 KISSsoft 수준의 검증 파이프라인을 구축할 수 있다.

#### 섹션 구성

**S10.1 Lewis 굽힘 강도 (25분)**
- Lewis 방정식: sigma_b = W_t / (F * m * Y)
  - W_t: 접선 하중
  - F: 이폭
  - Y: Lewis 형상 계수
- Lewis 형상 계수 Y:
  - Y = (2 * x_f * t) / (3 * h_f * cos(alpha_L))
  - 잇수별 Y 값 테이블 (z=12: Y=0.245, z=20: Y=0.322, z=30: Y=0.359 등)
- AGMA 수정 계수:
  - 동하중 계수 K_v
  - 하중 분포 계수 K_m
  - 수명 계수 K_L
- [Python 시각화] 잇수별 Lewis Y 계수 그래프
- 소스: R1 S4.1, _shared-facts.md Fact-4

**S10.2 Hertz 접촉 응력 (20분)**
- 접촉 응력: sigma_H = Z_E * sqrt(W_t / (F * d_1) * (u+1)/u * 1/(cos(alpha_w)))
  - Z_E: 탄성 계수 (강-강: ~190 MPa^0.5)
  - u: 기어비 z_2/z_1
- 곡률 반지름:
  - rho_1 = r_1 * sin(alpha_w)
  - rho_2 = r_2 * sin(alpha_w)
  - 등가 곡률: 1/rho_eq = 1/rho_1 + 1/rho_2
- AGMA 접촉 응력 수식
- 소스: R1 S4.2

**S10.3 이두께 측정 수학 (25분)**
- 오버볼(over-pin) 측정:
  - M = d_b * cos(inv(alpha_0) + s_0/d_0 + pi/z - pi/(2z)) + d_ball
  - 홀수/짝수 잇수에 따른 수식 차이
  - d_ball: 볼/핀 직경 선택 기준
- 스팬(span) 측정:
  - W_k = m * cos(alpha_0) * (pi*(k-0.5) + z*inv(alpha_0))
  - k: 걸침 잇수
  - 최적 k 선택: k = z*alpha_0/180 + 0.5 (반올림)
- 전위 기어의 측정값 보정
- [Python 시각화] 오버볼/스팬 측정 도해
- 소스: R3 S5

**S10.4 좌표계 통일 체계 (20분)**
- 4대 좌표계:
  - S_g (기어): 기어 중심 원점, 기어와 함께 회전
  - S_c (커터): 커터 중심 원점, 커터와 함께 회전
  - S_h (호브): 호브 축 기준
  - S_global: 고정 좌표계
- 좌표 변환 행렬:
  - M_gc: 커터 -> 기어 (피니언 커터 절삭)
  - M_21: 웜 -> 웜 휠 (웜 기어 엔벨로프)
- 변환 행렬 통일 규칙: 모든 변환은 4x4 동차 변환 행렬
- 소스: R4 SC (coordinate systems)

**S10.5 통합 검증 파이프라인 (20분)**
- gear_pair_validation_suite() 구현:
  - 파라미터 범위 검증
  - 인벌류트 좌표 검증
  - 물림률 계산 및 판정
  - 언더컷 검증
  - 이끝 간섭 검증
  - 공액 작용 검증
- KISSsoft 비교 검증: 상용 소프트웨어 결과와의 대조
- 검증 리포트 자동 생성
- [Python 코드] 통합 검증 스위트
- 소스: R4 SE

**S10.6 SDF/GPU 확장 가능성 (10분)**
- Signed Distance Function(SDF) 기반 기어 형상 표현
- GPU 병렬 연산을 이용한 엔벨로프 시뮬레이션
- 향후 확장 방향 (본 프로젝트 범위 외)
- 소스: 00-synthesis.md (unexpected finding)

#### 소스 매핑
| 섹션 | 소스 문서 | 소스 섹션 |
|------|-----------|-----------|
| S10.1 | 01-involute-gear-fundamentals.md, _shared-facts.md | S4.1, Fact-4 |
| S10.2 | 01-involute-gear-fundamentals.md | S4.2 |
| S10.3 | 03-gear-cutting-tool-design.md | S5 |
| S10.4 | 04-implementation-supplement.md | SC (coordinates) |
| S10.5 | 04-implementation-supplement.md | SE |
| S10.6 | 00-synthesis.md | unexpected findings |

#### Python 시각화 목록
- [VIZ-M10-1] 잇수별 Lewis Y 계수 그래프
- [VIZ-M10-2] Hertz 접촉 응력 분포 (치면 접촉 타원)
- [VIZ-M10-3] 오버볼 측정 도해
- [VIZ-M10-4] 스팬 측정 도해
- [VIZ-M10-5] 4대 좌표계 관계 도해
- [VIZ-M10-6] 검증 파이프라인 흐름도

#### 포함 코드
- lewis_bending_stress(W_t, F, m, Y)
- hertz_contact_stress(W_t, F, d1, u, alpha_w)
- over_pin_measurement(m, z, alpha_0, x, d_ball)
- span_measurement(m, z, alpha_0, x, k)
- gear_pair_validation_suite()

---

## 3. 소스 문서 커버리지 체크리스트

### 3.1 _shared-facts.md

| Fact ID | 내용 | 매핑 모듈 | 상태 |
|---------|------|-----------|------|
| Fact-1 | 인벌류트 파라미터 방정식 | M01 S1.2 | COVERED |
| Fact-2 | 언더컷 z_min=17 (alpha=20도) | M04 S4.1 | COVERED |
| Fact-3 | 클리어런스 c=0.25m | M02 S2.2 | COVERED |
| Fact-4 | Lewis Y 값 테이블 | M10 S10.1 | COVERED |
| Fact-5 | 헬리컬 상당 잇수 z_v=z/cos^3(beta) | M06 S6.3 | COVERED |
| Fact-6 | Tredgold 근사 z_v=z/cos(delta) | M07 S7.1 | COVERED |
| Fact-7 | Fetvaci 6-영역 모델 | M08 S8.3 | COVERED |
| Fact-8 | 호브 리드각 | M08 S8.2 | COVERED |
| Fact-9 | 필렛 판정 기준 | M03 S3.4 | COVERED |

### 3.2 00-synthesis.md

| 섹션 | 내용 | 매핑 모듈 | 상태 |
|------|------|-----------|------|
| S1 | 기호 통일 테이블 | 전 모듈 공통 (1.3) | COVERED |
| S2 | 구현 로드맵 (11단계) | 커리큘럼 구조 반영 | COVERED |
| S3 | 핵심 수학 요약 | M01-M04 | COVERED |
| S4 | 기어 타입별 3D 확장 | M05-M07 | COVERED |
| S5 | 절삭 공구 설계 | M08 | COVERED |
| S6 | 웜 기어 | M09 | COVERED |
| S7 | 수치 구현 보충 | M04 | COVERED |
| S8 | 파라미터 검증 | M04, M10 | COVERED |
| S9 | 신뢰 매트릭스 | 각 모듈 소스 매핑에 반영 | COVERED |
| S10 | 갈등 해결 | 99-critic-review 반영 | COVERED |
| S11 | 예상 외 발견 | M07 S7.3, M10 S10.6 | COVERED |

### 3.3 01-involute-gear-fundamentals.md

| 섹션 | 내용 | 매핑 모듈 | 상태 |
|------|------|-----------|------|
| S1.1 | 인벌류트 곡선 수학 | M01 S1.2-S1.3 | COVERED |
| S1.2 | 기본 파라미터 | M02 S2.1-S2.3 | COVERED |
| S1.3 | 트로코이드 필렛 | M03 S3.4 | COVERED |
| S2.1 | 물림률 | M04 S4.5 | COVERED |
| S2.2 | 물림 기초 | M02 S2.4 | COVERED |
| S2.5 | 전위 | M04 S4.1-S4.2 | COVERED |
| S2.6 | 전위 기어 쌍 | M04 S4.2 | COVERED |
| S3.4 | 치형 생성 8단계 | M03 S3.1-S3.5 | COVERED |
| S3.5 | 전체 기어 조립 | M03 S3.6 | COVERED |
| S4.1 | Lewis 굽힘 강도 | M10 S10.1 | COVERED |
| S4.2 | Hertz 접촉 응력 | M10 S10.2 | COVERED |

### 3.4 02-gear-types-3d-geometry.md

| 섹션 | 내용 | 매핑 모듈 | 상태 |
|------|------|-----------|------|
| S2 | 스퍼 기어 3D | M05 S5.1 | COVERED |
| S3 | 헬리컬 기어 | M06 S6.1-S6.5 | COVERED |
| S3.1 | 모듈/압력각 변환 | M06 S6.2 | COVERED |
| S3.2-3.3 | 3D 비틀림 | M06 S6.4 | COVERED |
| S4 | 베벨 기어 | M07 S7.1-S7.2 | COVERED |
| S4.3-4.4 | 베벨 3D (오류 수정판) | M07 S7.2 | COVERED |
| S5 | 내접 기어 | M07 S7.4 | COVERED |
| S6 | 랙 | M07 S7.5 | COVERED |
| S7 | 3D 솔리드 모델링 | M05 S5.2, M07 S7.6 | COVERED |
| S8 | 메시 생성/법선 | M05 S5.3 | COVERED |
| S9 | STL/STEP 출력 | M05 S5.4 | COVERED |
| S10 | Three.js 렌더링 | M05 S5.4 | COVERED |

### 3.5 03-gear-cutting-tool-design.md

| 섹션 | 내용 | 매핑 모듈 | 상태 |
|------|------|-----------|------|
| S1 | 호브 설계 | M08 S8.2 | COVERED |
| S2 | 피니언 커터 (Fetvaci) | M08 S8.3 | COVERED |
| S2.3 | 중복 변환행렬 주의 | M08 S8.3 (주의사항 포함) | COVERED |
| S2.4 | 에피트로코이드 필렛 | M03 S3.4, M08 S8.3 | COVERED |
| S3 | 랙 커터 | M08 S8.5 | COVERED |
| S4 | 엔벨로프 이론 | M08 S8.1 | COVERED |
| S5 | 이두께 측정 | M10 S10.3 | COVERED |

### 3.6 04-implementation-supplement.md

| 섹션 | 내용 | 매핑 모듈 | 상태 |
|------|------|-----------|------|
| SA | 엣지 케이스 (잇수, 전위한계) | M04 S4.3 | COVERED |
| SA.3 | 이끝 뾰족 판정 | M04 S4.3 | COVERED |
| SB | safe_inv(), inv_involute() | M04 S4.4 | COVERED |
| SC | 좌표계 통일, 단위 변환 | M04 S4.6, M10 S10.4 | COVERED |
| SD | 인벌류트 검증 | M04 S4.5 | COVERED |
| SE | 검증 스위트 | M04 S4.5, M10 S10.5 | COVERED |
| SF.1 | 피니언 커터 생성 스캔 | M08 S8.4 | COVERED |
| SF.1 | 엔벨로프 이산화 엔진 | M08 S8.4 | COVERED |
| SF.2 | 베벨 기어 3D 수정 | M07 S7.2 | COVERED |

### 3.7 05-worm-gear-mathematics.md

| 섹션 | 내용 | 매핑 모듈 | 상태 |
|------|------|-----------|------|
| S1 | 웜 기어 기본 파라미터 | M09 S9.1 | COVERED |
| S2 | 웜 타입 (ZA/ZI/ZN/ZK) | M09 S9.2 | COVERED |
| S3 | 웜 휠 엔벨로프 | M09 S9.3 | COVERED |
| S4 | 효율/자기잠금 | M09 S9.4 | COVERED |

### 3.8 06-worm-gear-supplement.md

| 섹션 | 내용 | 매핑 모듈 | 상태 |
|------|------|-----------|------|
| SA | 정밀 엔벨로프 (Brent) | M09 S9.3 | COVERED |
| SB | ZI 완전 구현 | M09 S9.2 | COVERED |
| SB | ZK 이산화 시뮬레이션 | M09 S9.2 | COVERED |
| SB | ZN 소스 업그레이드 | M09 S9.2 | COVERED |
| SC | 웜 기어 전위 (xt2) | M09 S9.5 | COVERED |

### 3.9 99-critic-review.md

| 항목 | 내용 | 반영 위치 | 상태 |
|------|------|-----------|------|
| 기호 불일치 | R1/R2/R3 기호 통일 | 커리큘럼 공통 기호표 (1.3) | COVERED |
| 트로코이드 충돌 | Fetvaci 채택 결정 | M03 S3.4 (Fetvaci 표준) | COVERED |
| 베벨 코드 오류 | R2 S4.4 원통 오프셋 | M07 S7.1 [확인 필요] 태그 | COVERED |
| 중복 변환행렬 | R3 S2.3 Fetvaci Eq.12만 사용 | M08 S8.3 | COVERED |
| 15개 갭 해결 확인 | R4-R6으로 모두 해결 | 전체 커리큘럼 반영 | COVERED |

---

## 4. Python 시각화 필요 지점 통합 목록

### 4.1 2D 그래프/차트 (15개)

| ID | 설명 | 모듈 | 유형 |
|----|------|------|------|
| VIZ-M01-2 | inv(alpha) 함수 그래프 | M01 | 2D 함수 |
| VIZ-M01-3 | 압력각 도해 | M01 | 2D 기하 |
| VIZ-M02-1 | 4개 원 동심원 도해 | M02 | 2D 기하 |
| VIZ-M02-3 | 모듈별 기어 크기 비교 | M02 | 2D 비교 |
| VIZ-M03-2 | 이두께 반각 도해 | M03 | 2D 기하 |
| VIZ-M03-3 | Fetvaci 필렛 vs 원호 근사 | M03 | 2D 비교 |
| VIZ-M03-4 | 완성된 단일 이 프로파일 | M03 | 2D 프로파일 |
| VIZ-M03-5 | 전체 기어 2D 프로파일 | M03 | 2D 프로파일 |
| VIZ-M04-1 | 언더컷 vs 전위 비교 | M04 | 2D 비교 |
| VIZ-M04-2 | 전위 계수별 이끝 이두께 | M04 | 2D 그래프 |
| VIZ-M04-5 | x_min~x_max 전위 범위 | M04 | 2D 그래프 |
| VIZ-M06-3 | 겹침률 vs 비틀림각 | M06 | 2D 그래프 |
| VIZ-M09-5 | 리드각 vs 효율 | M09 | 2D 그래프 |
| VIZ-M09-6 | 자기잠금 영역 | M09 | 2D 영역 |
| VIZ-M10-1 | Lewis Y 계수 그래프 | M10 | 2D 그래프 |

### 4.2 2D 도해/메커니즘 (10개)

| ID | 설명 | 모듈 | 유형 |
|----|------|------|------|
| VIZ-M01-4 | 인벌류트 생성 애니메이션 | M01 | 2D 애니메이션 |
| VIZ-M02-2 | 기어 쌍 물림 도해 | M02 | 2D 메커니즘 |
| VIZ-M04-4 | 물림률 도해 (작용선) | M04 | 2D 메커니즘 |
| VIZ-M06-1 | 횡단면 vs 법선 단면 | M06 | 2D 절단 도해 |
| VIZ-M06-4 | 상당 잇수 개념 | M06 | 2D 개념 도해 |
| VIZ-M07-3 | 내접 기어 쌍 물림 | M07 | 2D 메커니즘 |
| VIZ-M07-4 | 랙-피니언 물림 | M07 | 2D 애니메이션 |
| VIZ-M08-1 | 엔벨로프 생성 과정 | M08 | 2D 애니메이션 |
| VIZ-M08-6 | 랙 커터 창성 운동 | M08 | 2D 애니메이션 |
| VIZ-M10-3/4 | 오버볼/스팬 측정 | M10 | 2D 기하 |

### 4.3 3D 렌더링 (10개)

| ID | 설명 | 모듈 | 유형 |
|----|------|------|------|
| VIZ-M01-1 | 인벌류트 곡선 패밀리 | M01 | 3D 곡선 |
| VIZ-M05-1 | 스퍼 기어 3D | M05 | 3D 솔리드 |
| VIZ-M05-2 | 메시 + 법선 와이어프레임 | M05 | 3D 와이어프레임 |
| VIZ-M05-3 | CSG 과정 | M05 | 3D 연산 |
| VIZ-M06-2 | 헬리컬 기어 3D | M06 | 3D 솔리드 |
| VIZ-M07-1 | 베벨 피치 원추 | M07 | 3D 기하 |
| VIZ-M07-2 | 베벨 기어 3D | M07 | 3D 솔리드 |
| VIZ-M08-2 | 호브 3D | M08 | 3D 솔리드 |
| VIZ-M09-3 | ZA 웜 3D | M09 | 3D 곡면 |
| VIZ-M09-7 | ZI 웜 3D | M09 | 3D 곡면 |

### 4.4 다이어그램 (3개)

| ID | 설명 | 모듈 | 유형 |
|----|------|------|------|
| VIZ-M08-3 | Fetvaci 6영역 | M08 | 구조 다이어그램 |
| VIZ-M08-4 | M_gc 변환 도해 | M08 | 좌표 변환 |
| VIZ-M10-5 | 4대 좌표계 관계 | M10 | 좌표계 다이어그램 |

---

## 5. 교차 참조 설계

### 5.1 전방 참조 (Forward Reference)

| 현재 모듈 | 언급 개념 | 상세 설명 위치 |
|-----------|----------|----------------|
| M01 S1.3 | inv() 역함수 수치해법 | -> M04 S4.4 |
| M02 S2.1 | 단위 변환 상세 | -> M04 S4.6 |
| M02 S2.4 | 물림률 수식 | -> M04 S4.5 |
| M03 S3.4 | Fetvaci 에피트로코이드 상세 | -> M08 S8.3 |
| M05 S5.2 | 스위프/로프트 활용 | -> M06 (헬리컬 스위프), M07 (베벨 로프트) |
| M07 S7.1 | cone projection 수정판 | -> R4 SF.2 참조 |

### 5.2 후방 참조 (Backward Reference)

| 현재 모듈 | 사용하는 선수 개념 | 원래 설명 위치 |
|-----------|-------------------|----------------|
| M04 S4.4 | inv(alpha) 정의 | <- M01 S1.3 |
| M04 S4.5 | 치형 좌표 | <- M03 |
| M06 S6.4 | 2D 프로파일 | <- M03 |
| M07 S7.1 | 인벌류트 치형 | <- M03 |
| M08 S8.1 | 기어-커터 물림 | <- M02 S2.4 |
| M08 S8.3 | 이뿌리 필렛 개념 | <- M03 S3.4 |
| M09 S9.3 | 엔벨로프 이론 | <- M08 S8.1 |
| M10 S10.4 | M_gc 변환 | <- M08 S8.3 |

### 5.3 병렬 학습 가능 그룹

아래 모듈들은 상호 의존성이 없어 병렬 학습 가능:

- 그룹 A: M06 (헬리컬) / M07 (베벨/내접/랙) -- 둘 다 M03, M05 이후
- 그룹 B: M08 (절삭 공구) / M09 (웜 기어) -- 서로 독립적 (다만 M09 S9.3은 M08 S8.1 엔벨로프 이론 이해 시 수월)

---

## 6. 소스 문서별 특이 사항

### 6.1 확인 필요 항목

| 항목 | 소스 | 설명 | 관련 모듈 |
|------|------|------|-----------|
| [확인 필요] 베벨 기어 원본 코드 오류 | R2 S4.4 | 원통 오프셋 사용 오류, R4 SF.2에서 수정됨. edu-writer는 수정판만 사용할 것 | M07 S7.2 |
| [확인 필요] R3 S2.3 중복 변환행렬 | R3 S2.3 | Fetvaci Eq.12만 사용, 다른 행렬은 무시. edu-writer는 Fetvaci Eq.12만 기술할 것 | M08 S8.3 |
| [확인 필요] ZN 웜 소스 신뢰도 | R6 SB | ★★☆로 업그레이드되었으나 여전히 추가 검증 권장 | M09 S9.2 |
| [확인 필요] 스파이럴 베벨 | 00-synthesis.md | ~100개 Gleason 파라미터, 본 프로젝트 범위 외 확인 필요 | M07 S7.3 |

### 6.2 충돌 해결 이력 (99-critic-review.md 기반)

| 충돌 | 해결 방식 | 적용 모듈 |
|------|-----------|-----------|
| 인벌류트 파라미터 기호 (t vs theta) | t로 통일 | 전 모듈 |
| 트로코이드 필렛 (R1 간이 vs R3 Fetvaci) | Fetvaci 채택 (원호 근사는 간이법으로 병기) | M03 |
| 기초원 반지름 기호 (r_b vs r_B) | r_b로 통일 | 전 모듈 |
| 전위 기호 (x vs xi) | x로 통일 | M04 |

---

## 7. edu-writer 에이전트를 위한 지침

### 7.1 집필 우선순위

1. M01 -> M02 -> M03: 기초 3부작 (다른 모든 모듈의 선수)
2. M04: 검증/수치 안전 (구현 시 반드시 필요)
3. M05 -> M06/M07: 3D 확장 (시각적 성과물)
4. M08, M09, M10: 고급 주제 (순서 유연)

### 7.2 각 모듈의 구조 패턴

```
1. 직관적 개요 (What & Why)
2. 핵심 수학 (수식 전개)
3. 파이썬 구현 (코드 + 실행 결과)
4. 시각화 (그래프/3D)
5. 검증 및 연습 문제
6. 다음 모듈 연결 (전방 참조)
```

### 7.3 코드 스타일 규약

- 모든 함수에 type hints 사용
- numpy/scipy 기반 수치 계산
- matplotlib/plotly 기반 시각화
- 단위: SI (mm, degree) 기본
- 변수명: 소스 문서 기호와 일치 (r_b, alpha_0, inv_alpha 등)

### 7.4 누락 방지 체크포인트

edu-writer는 각 모듈 집필 완료 후 아래 항목을 확인:
- [ ] 소스 매핑 테이블의 모든 섹션이 본문에 반영되었는가?
- [ ] Python 시각화 목록의 모든 항목이 코드로 구현되었는가?
- [ ] [확인 필요] 태그 항목이 적절히 처리되었는가?
- [ ] 전방/후방 참조가 정확한 모듈/섹션을 가리키는가?
- [ ] 기호 통일 규약(1.3)이 일관되게 적용되었는가?

---

## 부록: 구현 로드맵과 커리큘럼 매핑

00-synthesis.md의 11단계 구현 로드맵과 본 커리큘럼의 대응 관계:

| 로드맵 단계 | 설명 | 커리큘럼 모듈 |
|------------|------|--------------|
| Stage 1 | 스퍼 기어 2D 프로파일 | M01, M02, M03 |
| Stage 2 | 스퍼 기어 3D 압출 | M05 |
| Stage 3 | 전위 기어 | M04 |
| Stage 4 | 헬리컬 기어 | M06 |
| Stage 5 | 직선 베벨 기어 | M07 |
| Stage 6 | 내접 기어 | M07 |
| Stage 7 | 랙 앤 피니언 | M07 |
| Stage 8 | 절삭 공구 시뮬레이션 | M08 |
| Stage 9 | 웜 기어 | M09 |
| Stage 10 | 검증/측정 | M04, M10 |
| Stage 11 | 스파이럴 베벨 (범위 외) | M07 S7.3 (참고만) |

---

*이 문서는 Curriculum Planner 에이전트에 의해 자동 생성되었습니다.*
*edu-writer 에이전트는 이 문서를 입력으로 사용하여 각 모듈을 집필합니다.*
