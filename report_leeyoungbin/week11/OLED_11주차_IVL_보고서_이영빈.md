# OLED 실험 11주차 결과보고서: OLED 소자 특성 평가 (I-V-L)

이영빈 / 2023101942

## Ⅰ. 실험 목적

OLED 소자의 전류-전압-휘도(I-V-L)와 EL 스펙트럼을 측정하여 전류 효율, 전력 효율, 외부 양자 효율과 색좌표를 구하고 소자 특성을 분석한다.

## Ⅱ. 실험 원리

### A. OLED 구동 원리

전압을 걸면 양극에서 정공이 HOMO로, 음극에서 전자가 LUMO로 주입된다. 두 전하는 발광층에서 만나 exciton을 만들고, exciton이 바닥상태로 돌아가며 빛을 낸다. 따라서 전류가 흐르기 시작하는 전압 이후에 발광이 시작되고, 휘도는 전류 밀도에 거의 비례해 증가한다.

### B. 발광 효율

| 효율 | 단위 | 정의 |
|---|---|---|
| 전류 효율 (CE) | cd/A | 정면 휘도 / 전류 밀도 |
| 전력 효율 (PE) | lm/W | 전체 광속 / 입력 전력 |
| 외부 양자 효율 (EQE) | % | 외부로 방출된 광자 수 / 주입 전자 수 |

> CE = L / J

> PE = Φ / (I·V) = π·L·A / (I·V) = π·CE / V   (Lambertian 가정)

> EQE = η<sub>int</sub> × η<sub>out</sub> = N<sub>out</sub> / N<sub>in</sub>

L은 정면 휘도(cd/m<sup>2</sup>), A는 발광 면적, Φ는 전체 광속이다. 휘도계는 정면 한 방향만 측정하므로, PE와 EQE를 구할 때는 Lambertian 분포를 가정해 Φ = π·L·A로 전체 광속을 환산한다.

### C. 색좌표 변환

CIE 1931 (x, y)는 녹색 영역이 지나치게 넓어 같은 거리라도 지각되는 색 차이가 다르다. CIE 1976 (u′, v′)는 이를 보정해 거리와 지각 색 차이가 비례하도록 만든 색좌표계이다.

> u′ = 4x / (−2x + 12y + 3),   v′ = 9y / (−2x + 12y + 3)

## Ⅲ. 실험 방법

### A. 기구 및 재료

OLED sample, Power supply (Source meter), Current meter, Luminance meter, Spectroradiometer (PR-650)

### B. 실험 과정

1. 측정 장비를 켜서 충분히 안정화한다.
2. OLED 소자의 발광 면적을 확인하고 양극과 음극을 source meter에 연결한다.
3. PR-650을 발광부 정면에 두고 암실 조건을 만든다.
4. 전압을 −4 V에서 7 V까지 올리며 전류, 휘도, EL 스펙트럼을 측정한다 (−4 ~ 2 V는 0.5 V, 2 ~ 7 V는 0.25 V 간격).
5. 측정값으로 전류 밀도, 발광 효율, 색좌표를 계산한다.

## Ⅳ. 결과 및 고찰

### 1. Lambertian Correction Factor (LCF)가 필요한 이유를 설명하고, CE, PE 및 EQE 중 LCF 보정이 필요한 효율을 구분하여 그 이유를 고찰하시오.

휘도계는 정면(0°) 휘도만 측정하므로, 장비는 발광이 Lambertian 분포(I(θ) = I<sub>0</sub> cos θ)를 따른다고 가정하고 Φ = π·L·A로 전체 광량을 환산한다. 실제 소자는 microcavity 효과와 쌍극자 배향 때문에 각도 분포가 Lambertian과 다르고, 빛이 정면에 몰리면 환산값이 실제보다 커진다. LCF는 이 차이를 보정하는 비율이다.

> LCF = (실제 각도 분포로 적분한 광량) / (Lambertian 가정 광량 π·L·A)

- **CE (cd/A)**: 정면 휘도 / 전류 밀도로, 정의 자체가 정면 기준이므로 보정하지 않는다.
- **PE (lm/W)**: 전체 광속이 필요하다. 데이터에서 PE = π·CE/V가 성립하므로(2.5 V: π × 258.95 / 2.5 = 325.4 lm/W) Lambertian 환산이 들어가 있어 보정이 필요하다.
- **EQE (%)**: 전체 광자 수를 정면 휘도와 스펙트럼에서 같은 방식으로 환산하므로 보정이 필요하다.

보정 전 EQE 최대값 62.9 %는 η<sub>out</sub>이 20 ~ 30 %인 일반 OLED에서 나올 수 없는 값이다. LCF 0.3을 적용하면 18.9 %로 타당한 범위가 되며, 이 소자의 발광이 정면에 집중되어 있음을 뜻한다.

### 2. 제공된 데이터를 이용하여 J-V-L, L-CE, L-PE, L-EQE 그래프를 작성하고, OLED 소자의 주요 파라미터를 표로 정리하시오 (LCF: 0.3).

![](figures/fig1_jvl.png)

**Fig. 1** J-V-L 특성

![](figures/fig2_ce.png)

**Fig. 2** 휘도에 따른 전류 효율

![](figures/fig3_pe.png)

**Fig. 3** 휘도에 따른 전력 효율 (LCF 보정 전·후)

![](figures/fig4_eqe.png)

**Fig. 4** 휘도에 따른 외부 양자 효율 (LCF 보정 전·후)

**Table 1** OLED 소자의 주요 파라미터

| 파라미터 | LCF 보정 전 | LCF 보정 후 |
|---|---|---|
| V<sub>on</sub> (V) (@1 nit) | 2.25 | 2.25 |
| J (mA/cm<sup>2</sup>) (@1,000 nit) | 0.37 | 0.37 |
| Luminance (cd/m<sup>2</sup>) (@MAX) | 146,988 | 146,988 |
| C.E. (cd/A) Max / 1,000 nit | 278.9 / 270.2 | 278.9 / 270.2 |
| P.E. (lm/W) Max / 1,000 nit | 325.4 / 293.9 | 97.6 / 88.2 |
| E.Q.E. (%) Max / 1,000 nit | 62.9 / 60.8 | 18.9 / 18.3 |
| λ<sub>max</sub> (nm) | 531 | 531 |
| FWHM (nm) | 14.9 | 14.9 |
| CIE (1931) | (0.191, 0.773) | (0.191, 0.773) |

1,000 nit 값은 2.75 V(543 cd/m<sup>2</sup>)와 3.00 V(1,584 cd/m<sup>2</sup>) 사이를 보간했고, LCF는 PE와 EQE에만 곱했다.

Fig. 1에서 음전압 전류는 10<sup>−4</sup> mA/cm<sup>2</sup> 이하로 다이오드 특성을 보이고, 2.0 V 이후 전류와 휘도가 함께 급증한다. Turn-on 전압은 2.25 V, 1,000 cd/m<sup>2</sup>에서의 driving voltage는 2.89 V로, 광자 에너지(2.33 eV)에 가까운 낮은 전압에서 켜져 전하 주입이 원활하다.

CE와 EQE는 전하 균형이 맞아가며 증가해 1.1 × 10<sup>4</sup> cd/m<sup>2</sup>(3.75 V)에서 최대가 된다. PE는 2.5 V에서 최대 후 계속 감소하는데, PE = π·CE/V이므로 CE가 거의 일정해도 전압이 오르는 만큼 줄어든다.

### 3. 휘도 증가에 따른 CE roll-off를 분석하고, pTSF 소자의 발광 메커니즘이 roll-off 완화에 기여할 수 있는 이유를 고찰하시오.

**Table 2** 휘도에 따른 CE 변화

| 휘도 (cd/m<sup>2</sup>) | 1,000 | 10,932 (최대) | 100,000 | 146,988 |
|---|---|---|---|---|
| CE (cd/A) | 270.2 | 278.9 | 257.7 | 253.0 |
| 최대 대비 | 96.9 % | 100 % | 92.4 % | 90.7 % |

CE는 최대값 이후 휘도가 약 13배 오르는 동안 9.3 %만 감소하여, 10<sup>5</sup> cd/m<sup>2</sup>에서도 최대의 92 %를 유지한다. 일반 인광·TADF 소자는 고휘도에서 triplet 밀도가 커져 TTA, STA, TPA가 늘고 효율이 크게 떨어지며, 이 소멸은 triplet 수명이 길수록 심해진다.

pTSF(phosphor-assisted TADF-sensitized fluorescence)는 인광 sensitizer, TADF sensitizer, 형광 terminal emitter를 함께 쓴다. 인광 sensitizer의 큰 spin-orbit coupling이 triplet을 빠르게 소모하고 TADF의 RISC를 도와 singlet으로 바꾼다. 이 singlet 에너지는 FRET으로 terminal emitter에 넘어가 수 ns 수명으로 발광한다. Triplet이 오래 머무는 단계가 사라져 exciton 수명이 sub-μs로 짧아지고 triplet 밀도가 낮아지므로, 100 % exciton 이용과 작은 roll-off를 함께 얻는다.

### 4. EL spectrum의 최대 발광 파장 및 FWHM을 분석하고, CIE 1931 (x, y) 색좌표를 CIE 1976 (u′, v′) 색좌표로 변환하시오.

![](figures/fig5_el.png)

**Fig. 5** 3.0 V (1,584 cd/m<sup>2</sup>)에서의 정규화 EL 스펙트럼

1,000 cd/m<sup>2</sup>에 가장 가까운 3.0 V 스펙트럼에서 λ<sub>max</sub>는 531 nm, FWHM은 14.9 nm인 녹색 발광이다. 일반 인광 녹색(60 ~ 80 nm)보다 매우 좁아 형광 terminal emitter에서 발광함을 알 수 있다. 2.75 ~ 7.0 V 전 구간에서 λ<sub>max</sub>와 FWHM이 변하지 않아, host나 sensitizer 발광이 섞이지 않고 색이 안정하다.

3.0 V에서의 CIE 1931 색좌표 (x, y) = (0.1909, 0.7734)를 변환하면 다음과 같다.

> −2x + 12y + 3 = −2(0.1909) + 12(0.7734) + 3 = 11.899

> u′ = 4(0.1909) / 11.899 = 0.0642,   v′ = 9(0.7734) / 11.899 = 0.5850

따라서 CIE 1976 색좌표는 (u′, v′) = (0.064, 0.585)이다.

![](figures/fig6_cie.png)

**Fig. 6** CIE 1931과 CIE 1976 색도도에 나타낸 소자의 색좌표

소자의 좌표는 두 색도도 모두에서 스펙트럼 궤적의 녹색 가장자리, NTSC 삼각형 바깥에 있어 색순도가 높다.

**Table 3** 표준 녹색과의 색좌표 거리

| 기준 | CIE 1931 Δxy | CIE 1976 Δu′v′ |
|---|---|---|
| BT.2020 G (0.170, 0.797) | 0.032 | 0.009 |
| NTSC G (0.21, 0.71) | 0.066 | 0.015 |

같은 두 색의 거리가 CIE 1931에서 3.6 ~ 4.5배 크게 나타나는데, 녹색 영역이 과장되어 있기 때문이다. 따라서 녹색의 색 차이는 Δu′v′로 비교하는 것이 적절하며, Δu′v′ = 0.009로 BT.2020 녹색과 거의 같은 색이다.

## 참고문헌

1. 이준엽, 『OLED 소재 및 소자의 기초와 응용』.
2. "Ultra-low power-consumption OLEDs via phosphor-assisted thermally-activated-delayed-fluorescence-sensitized narrowband emission," Nat. Commun. 16, 30 (2025).
3. "Phosphor-Assisted TADF-Sensitized Fluorescence (pTSF) OLEDs: Faster Excitons, Brighter Futures," PubMed ID 40393923 (2025).
