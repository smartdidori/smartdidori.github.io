# 오디오 샘플 출처

BGM의 피아노·현악 레이어는 아래 **CC0 (퍼블릭 도메인)** 원본을 22.05 kHz 모노로
다운샘플해 사용합니다. 벨·패드는 같은 원본을 런타임에 재구성해 쓰고,
베이스·효과음은 기존 WebAudio 합성입니다.

| 파일 | 원본 | 저작자/출처 | 라이선스 |
|---|---|---|---|
| `piano-pp-c4.ogg` / `.m4a` | `INSPiano_Vel01_C4_01.ogg` (pp) | [Meta Open Sound](https://github.com/facebookincubator/Meta-open-sound) | CC0 1.0 |
| `piano-p-c4.ogg` / `.m4a` | `INSPiano_Vel02_C4_01.ogg` (p) | [Meta Open Sound](https://github.com/facebookincubator/Meta-open-sound) | CC0 1.0 |
| `piano-c4.ogg` / `.m4a` | `INSPiano_Vel03_C4_01.ogg` (mf) | [Meta Open Sound](https://github.com/facebookincubator/Meta-open-sound) | CC0 1.0 |
| `piano-f-c4.ogg` / `.m4a` | `INSPiano_Vel04_C4_01.ogg` (f) | [Meta Open Sound](https://github.com/facebookincubator/Meta-open-sound) | CC0 1.0 |
| `strings-c4.ogg` / `.m4a` | `VlnEns_susVib_C4_v1.wav` | [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE) | CC0 1.0 |

## 벨로시티 레이어

피아노는 **Vel01(pp) ~ Vel04(f) 4단**입니다. `src/game/sound.ts`의 `beatDynamic()`이
박자 인덱스로 레이어를 고릅니다(1박 f · 2박 p · 3박 mf · 4박 pp). 네 파일의 실효 피크는
**−20.7 / −16.2 / −11.7 / −7.0 dB**로 4.5 dB 간격을 두어, 같은 `gain`(0.5)에서도
강약이 살아납니다. 샘플을 끄거나 로딩에 실패하면 합성 폴백이 `PIANO_DYNAMIC_LEVEL`
(0.55 / 0.7 / 1 / 1.15)로 같은 윤곽을 유지합니다.

## 파생 음색 (벨·패드)

새 파일을 받지 않고 같은 샘플을 피치·필터·엔벨로프로 재구성합니다(`src/game/sound.ts`의 `DERIVED_VOICES`).

| 음색 | 원본 | 가공 |
|---|---|---|
| 벨 | 피아노 | 높은 음역으로 전조 + 하이패스 320 Hz, 짧은 어택 |
| 패드 | 현악 | 낮은 음역으로 전조 + 로우패스 1200 Hz, 0.85초 어택 |

- 음높이는 `playbackRate = 목표주파수 / 261.63`으로 정확히 유지하고, 재생 길이는 버퍼 길이를
  넘지 않게 잘라 꼬리 클릭을 막습니다.
- 샘플이 없으면 기존 합성 벨(사인 2개)·패드(사인 2개)가 그대로 대신합니다.

## 변환 명령

```bash
# 1차: 22.05 kHz 모노, 앞 2.5초 (Ogg Vorbis — Chrome/Firefox/Edge)
ffmpeg -y -i <원본> -ac 1 -ar 22050 -t 2.5 -c:a libvorbis -q:a 3 <출력>.ogg

# 2차: AAC/MP4 폴백 (Safari는 Ogg Vorbis를 디코드하지 못함)
ffmpeg -y -i <출력>.ogg -ac 1 -ar 22050 -c:a aac -b:a 48k -movflags +faststart <출력>.m4a
```

- 세 샘플 모두 **C4(261.63 Hz)** 기준음이며, 재생 시 `playbackRate = 목표주파수 / 261.63`로
  피치 시프트합니다(`src/game/audio.ts`의 `sampleTone`).
- `piano-pp-c4`는 Vel01 원본(피크 −27.1 dB)을 2.5초로 자른 뒤 **+10.9 dB** 증폭해
  중간 레이어보다 4.5 dB 낮은 피크로 맞췄습니다.
- 파일은 `fetch`로 **지연 로딩**되며, 초기 JS 번들에는 포함되지 않습니다.
  Ogg 디코드가 실패하면 같은 음의 `.m4a`를 자동으로 시도하고, 둘 다 실패하거나
  오프라인이면 합성 음색으로 폴백합니다.
- 용량: Ogg 5개 ≈ 60 KB + AAC 5개 ≈ 61 KB = **≈ 128 KB** (배포 예산 1.2 MB 이내).
