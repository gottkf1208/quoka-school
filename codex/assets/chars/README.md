# 쿼카봉봉 · 교실용 3D 캐릭터

두 캐릭터의 기본 자세는 정면을 바라보고 서 있는 모습입니다. 교실 안의 자리는 `root`로 정하고, 고개와 팔다리는 각 피벗을 회전해 움직입니다. GLB에는 스킨, 본, 고정된 애니메이션 클립이 없습니다. 함께 제공하는 `bongbong.mjs`로 관찰, 그림 그리기, 촬영, 발표, 실험, 타이핑을 실행할 수 있습니다.

| 파일 | 내용 | 삼각형 | 용량 |
| --- | --- | ---: | ---: |
| `quoka_teacher.glb` | 쿼카쌤 1종 · 가디건 4색 | 26,804 | 544,268 B |
| `quoka_jelly.glb` | 호박빛 젤리 쿼카 1종 | 17,948 | 339,916 B |
| `quoka_props.glb` | 개별 복제 가능한 소품 14개 | 20,518 | 513,776 B |
| **GLB 합계** | **외부 텍스처 없음** | **65,270** | **1,397,960 B** |

## 교실에 놓기

기존 Three.js 프로젝트에 `bongbong.mjs`를 가져오고, 세 GLB를 웹에서 접근할 수 있는 `/chars/` 경로에 둡니다. 아래 예제에서 `scene`은 교실의 기존 장면입니다. 프로젝트가 번들러를 쓰지 않는 경우 import map에 `three`와 `three/addons/` 경로가 필요합니다. 예제 모듈은 Three.js r180에서 검증했습니다.

```js
import { loadBongbong, makeResearcher, setCardigan, propCopy } from './bongbong.mjs';

const assets = await loadBongbong('/chars/');
const teacher = await makeResearcher(assets, 'observe', 'mint');
const jelly = await makeResearcher(assets, 'experiment');

teacher.root.position.set(0.5, 0, 0);
teacher.root.rotation.y = -0.20;
jelly.root.position.set(-0.48, 0, 0);
jelly.root.rotation.y = 0.30;
scene.add(teacher.root, jelly.root);

// 기존 렌더 루프에서 매 프레임 호출합니다. nowMs는 밀리초입니다.
function updateClassroom(nowMs) {
  const t = nowMs / 1000;
  teacher.update(t);
  jelly.update(t + 0.83);
}
```

| `makeResearcher(assets, action, color)`의 action | 캐릭터와 동작 | 기본 가디건 |
| --- | --- | --- |
| `observe` | 쿼카쌤이 돋보기를 눈에 대고 관찰 | 핑크 |
| `paint` | 양손에 붓과 팔레트를 들고 작업 | 민트 |
| `photo` | 양손으로 카메라를 들어 촬영 | 라벤더 |
| `present` | 마이크를 들고 지시봉으로 설명 | 하늘 |
| `experiment` | 젤리가 플라스크를 들고 실험 | 해당 없음 |
| `type` | 쿼카쌤이 양손을 번갈아 움직이며 타이핑 | 민트 |

`type`의 노트북 밑면은 캐릭터 발밑에서 0.429 m 위에 있습니다. 교실의 책상 상판 높이에 맞춰 조정하세요. 여러 명을 배치할 때는 `loadBongbong`을 한 번만 실행하고 캐릭터마다 `makeResearcher`를 호출합니다. 각자 다른 시간차로 `update`를 호출하면 자연스럽습니다. 직접 자세를 제어하려면 아래의 기본 자세 복제 방식을 쓰면 됩니다.

## 노드와 피벗

Blender에서 +Z가 위, −Y가 정면입니다. GLB와 Three.js에서는 +Y가 위, +Z가 정면입니다. 단위는 m이며 바닥부터 귀 끝까지 두 캐릭터 모두 1.200 m입니다. L과 R은 캐릭터 자신의 왼쪽과 오른쪽입니다. 정면에서 보는 사람의 오른쪽이 `arm_L`입니다.

| 노드 이름 | 부모 | 회전 또는 부착 기준 |
| --- | --- | --- |
| `root` | 장면 | 발밑 중앙 (0, 0, 0) |
| `body` | `root` | 골반 중심 |
| `head` | `body` | 목 |
| `arm_L`, `arm_R` | `body` | 각 어깨 |
| `leg_L`, `leg_R` | `body` | 좌우 고관절 |
| `hand_L`, `hand_R` | 같은 쪽 `arm_L`, `arm_R` | 손끝의 빈 부착 노드 |

각 피벗 아래의 모양 노드는 `body_geo`, `head_geo`, `arm_L_geo`, `arm_R_geo`, `leg_L_geo`, `leg_R_geo`입니다. 피벗을 회전하면 연결된 모양과 소품이 함께 움직입니다.

기본 자세의 좌표는 `root` 기준 (X, Y, Z)입니다. ±의 첫 번째 값은 L입니다.

| 피벗 | 쿼카쌤 | 젤리 |
| --- | --- | --- |
| 골반 | (0, 0.291, 0) | (0, 0.160, 0) |
| 목 | (0, 0.631, 0) | (0, 0.539, 0) |
| 어깨 | (±0.171, 0.555, 0) | (±0.249, 0.465, 0.098) |
| 고관절 | (±0.102, 0.286, 0) | (±0.191, 0.145, 0) |
| 손끝 | (±0.265, 0.389, 0.146) | (±0.278, 0.330, 0.311) |

## 가디건 색과 소품을 직접 바꾸기

```js
const avatar = assets.teacher.scene.getObjectByName('root').clone(true);
await setCardigan(assets.teacher, avatar, 'cardigan_lavender');
const pointer = propCopy(assets.props, 'pointer');
avatar.getObjectByName('hand_L').add(pointer);
avatar.getObjectByName('arm_L').rotation.z = 0.42;
avatar.getObjectByName('head').rotation.y = 0.18;
scene.add(avatar);
```

가디건은 `KHR_materials_variants`에 아래 네 재질을 담았습니다. 색을 바꾸면 몸판·주머니·양쪽 소매가 함께 바뀝니다. 별도의 변형 선택 기능이 없는 뷰어는 기본 핑크를 표시합니다. Three.js에서 기본 장면을 순회할 때는 사용 중인 재질만 보이므로, 다른 색은 `setCardigan`이 GLTFLoader의 파서에서 이름으로 찾아 적용합니다.

| 핑크 · 기본 | 민트 | 라벤더 | 하늘 |
| --- | --- | --- | --- |
| `cardigan_pink` | `cardigan_mint` | `cardigan_lavender` | `cardigan_sky` |
| #F6A3B4 | #9EDEC1 | #C8B0EB | #96C4F5 |

소품 GLB 안에는 둘러보기 쉽도록 각 소품이 두 줄로 배치돼 있습니다. 각 이름의 부모 노드와 그 아래의 `이름_geometry`가 한 쌍입니다. `propCopy`는 부모 노드를 복제하고 배치 좌표를 (0, 0, 0)으로 초기화합니다. 직접 복제할 경우에도 `copy.position.set(0, 0, 0)`으로 초기화한 후 붙이세요.

| 노드 이름 | 소품 | 원점 |
| --- | --- | --- |
| `laptop` | 열린 노트북 · 화면 발광 | 밑면 중앙 |
| `book` | 펼친 책 | 밑면 중앙 |
| `magnifier` | 돋보기 | 손잡이 |
| `brush` | 붓 | 손잡이 |
| `palette` | 팔레트 | 엄지 구멍 |
| `pointer` | 지시봉 | 손잡이 |
| `camera` | 카메라 | 밑면 중앙 |
| `microphone` | 마이크 | 손잡이 |
| `flask` | 플라스크 | 밑면 중앙 |
| `clipboard` | 클립보드 | 판 중앙 |
| `coffee` | 커피컵 | 밑면 중앙 |
| `tablet` | 태블릿 | 판 중앙 |
| `pencil` | 큰 연필 | 자루 중앙부 |
| `bulb` | 전구 | 소켓 |

## 젤리 재질과 조명

`jelly_amber`는 투과율 0.51, 클리어코트 0.86, 굴절률 1.4입니다. 등과 한쪽 귀는 `jelly_caramel`, 배는 `jelly_cream`입니다. `KHR_materials_transmission`, `KHR_materials_clearcoat`, `KHR_materials_ior`, `KHR_materials_volume`을 사용합니다. Three.js의 GLTFLoader가 불러온 물리 재질을 유지하고, 교실의 환경 맵을 `scene.environment`에 지정하면 표면 반사와 투명감이 잘 드러납니다. 젤리 뒤에는 투과해 보일 불투명한 교실 배경을 배치하세요. PNG는 Blender Cycles의 스튜디오 조명으로 렌더해 교실 조명과 반사 모양이 다를 수 있습니다.

## 미리보기와 검증

- `preview_front.png`와 `preview_three_quarter.png`는 기본 자세의 정면과 35도 시점입니다.
- `preview_cardigans.png`는 관찰·미술·촬영·발표의 네 가지 가디건입니다.
- `preview_research.png`는 젤리와 쿼카쌤이 함께 실험을 관찰하는 연출 예입니다.
- `preview_props.png`는 소품 14개를 모두 보여줍니다.

Blender 4.5.17에서 제작해 glTF 2.0으로 내보내고 다시 불러와 정면과 사선에서 확인했습니다. r01과 r33을 기준으로 쿼카쌤의 눈·리본·구두와 젤리의 색·몸통을 조정했습니다. 젤리는 원본의 짧은 다리와 큰 얼굴을 살려 쿼카쌤보다 머리 비중이 큽니다.

세 GLB 모두 Khronos glTF Validator 오류 0건, 경고 0건입니다. 캐릭터별 빈 노드 안내 두 건은 소품 부착용 양손입니다. Three.js r180에서 세 파일 로딩, 가디건 4색 교체, 손과 소품의 동시 이동, 화면 발광, 젤리의 투과·코팅 값을 확인했습니다. 예제 여섯 동작은 각각 180프레임 동안 변환 행렬과 소품 위치를 검사했습니다.
