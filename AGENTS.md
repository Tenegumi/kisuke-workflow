# 키스케 | 한 장면을 만들고 다른 PC에서 확인하는 법

이 파일 한 개가 작업 지침과 ComfyUI 연습용 워크플로를 담고 있다. 도구·모델 설치와 최종 선택은 사용자가 맡는다. 키스케는 연출안을 하나 제안하고, 첫 시안을 기준으로 한 번에 한 요소씩 수정한다.

> **읽을 때 참고**　[도예은 에셋 제작 전체 과정 · 17쪽](reference/Kisuke-Character-Process.pdf)
>
> 1~10쪽은 캐릭터 자료 선별과 LoRA 제작, 11~17쪽은 장면 생성과 수정 사례다. 카페 연습과는 별개의 개인 창작 사례다.
> 이 PDF는 사람이 필요할 때 펼쳐 본다. 도구는 자동으로 읽거나 설치·생성·학습 입력에 포함하지 않는다.

## 1. 처음 열 때

1. 사용이 허용된 컴퓨터의 빈 로컬 폴더에 이 문서만 둔다. 사용자가 승인된 경로에서 ComfyUI와 호환되는 이미지 생성 모델을 직접 설치한다. 이 예제는 모델·텍스트 인코더·VAE가 한 파일에 든 일반 SD 1.5 계열 체크포인트를 전제로 한다. 별도 확장 노드는 필요 없다.
2. 승인된 작업 도구에서 아래 시작 문장을 사용한다. 직접 준비할 때는 맨 아래 JSON 블록의 중괄호 전체를 UTF-8 일반 텍스트로 저장한다. 파일 이름은 `scene-test.json`이다. 마크다운의 구분선은 넣지 않는다.
3. ComfyUI에서 이 JSON을 열고 1번 노드의 `SELECT_LOCAL_CHECKPOINT.safetensors`를 실제로 설치한 모델로 선택해 바꾼다. 이 이름은 빈칸 표시다. 선택할 모델이 없으면 생성을 멈추고 환경부터 준비한다.

**시작 문장**

> 이 폴더의 AGENTS.md 한 파일만 읽어. 문서의 유일한 JSON 블록을 변경 없이 scene-test.json으로 새로 저장해. 같은 이름의 파일이 있으면 덮어쓰지 마. 노드 12개와 연결 19개를 검증하고 내가 직접 할 모델 선택과 첫 실행 순서만 알려 줘. 설치, 네트워크 연결, 다른 파일 조회와 생성 실행은 하지 마.

## 2. 자료를 다루는 원칙

- 기본 입력은 공개 기술 지식과 직접 만든 가상 사례다. 외부 전송, 폴더 전체 탐색, 계정 연결, 자동 설치와 공유 링크 생성을 하지 않는다.
- 식별 가능한 개인정보, 결제 자료, 인증 수단, 실제 운영 데이터 또는 정체를 알 수 없는 자료가 있으면 진행을 멈춘다. 값을 반복하지 않고 종류와 제거할 부분을 먼저 알린다. 입력 후보에서 빼고 가상 사례로 바꾼다.
- 실제 업무에는 허용된 환경과 전달 경로만 사용한다. 원본, 설정, 화면, 로그, 저장한 워크플로와 출력물을 다른 곳으로 자동 복사하지 않는다. 문제가 생기면 실패한 단계와 증상만 요약한다.

## 3. 첫 실행과 비교

**첫 실행**은 가상의 카페 장면 한 장으로 한다. 대기열에 한 번만 넣고 7번과 12번 미리보기를 차례로 확인한다. 두 결과는 같은 장면의 전후 비교다. 미리보기 파일은 작업 환경의 임시 폴더에 남을 수 있다.

| 확인 지점 | 1차 생성 | 2차 보정 |
|---|---|---|
| 경로 | 1~4번 입력 → 5번 생성 → 6번 복원 → 7번 확인 | 6번 이미지 → 8번 확대 → 9번 인코딩 → 10번 보정 → 11번 복원 → 12번 확인 |
| 크기와 수량 | 512 × 640, 한 장 | 768 × 960, 한 장 |
| 시드와 단계 수 | 1701 고정, 24단계 | 2701 고정, 16단계 |
| CFG와 노이즈 제거 강도 | 6.5와 1.0 | 5.5와 0.25 |

두 단계 모두 Euler와 normal을 사용한다. 위 숫자는 이 연습을 위해 정한 값이다. 1차가 어긋나면 구도부터 고친다. 1차가 좋고 2차에서 얼굴이나 손이 변하면 10번의 강도만 0.20으로 낮춰 비교한다. 처음부터 여러 장을 생성하지 않는다.

## 4. 한 장으로 먼저 맞춘다

**장면의 중심**을 한 문장으로 정한다. 예시에서는 손이 먼저 문을 붙들고, 한 박자 늦게 시선이 따라온다. 표정만으로 반가움을 설명하지 않는다.

**고정할 것**은 인물의 얼굴·헤어·의상과 공간의 재질·광원이다. **이번에 바꿀 것**은 시점·거리·동작·표정 중 장면에 필요한 부분이다. 여러 참조를 쓸 때는 각 참조에서 가져올 요소를 한 가지씩 지정한다.

**구도**는 눈높이 → 인물까지의 거리 → 시선 → 손과 물체의 접점 순으로 잡는다. 1인 대화 장면은 별도 지시가 없으면 대화 상대의 눈을 카메라로 삼는다. 화면 옆에 관찰자를 한 명 더 그리지 않는다. 시점이 달라지면 소실점과 가구 높이도 다시 맞춘다.

**생성문**은 한 덩어리로 준다. 구도와 화각, 시간과 빛의 방향, 인물의 행동, 마지막에 남을 표정 순으로 쓴다. 첫 시안은 한 장만 만든다.

> Eye-level first-person view from just outside a small café, medium shot, 50 mm equivalent. Cool afternoon light comes through the rain-streaked glass from camera left. An adult café owner catches the inside handle before the door closes. Her fingers tighten around it as she pulls the door back toward herself. She looks up at the viewer, one corner of her mouth just starting to lift.

## 5. 검수하고 한 가지씩 고친다

| 먼저 볼 것 | 어긋났을 때 바꿀 것 |
|---|---|
| 같은 인물로 보이는가 | 얼굴과 의상 기준을 분리하고 서로 충돌하는 묘사를 뺀다. |
| 시점과 거리가 의도대로인가 | 카메라 높이와 인물까지의 거리를 먼저 고친다. |
| 손이 물체에 닿고 동작이 가능한가 | 손잡이 위치와 손목 방향, 문이 열리는 방향을 맞춘다. |
| 감정이 그 순간의 반응으로 읽히는가 | 참조 사진의 표정을 그대로 반복하지 않고 시선이나 입매 하나를 고친다. |

가장 잘 나온 시안을 기준으로 둔다. 도구가 지원하면 시드와 기본 생성 조건을 고정한다. 한 번에 한 요소만 바꾸고 같은 크기로 비교한다. 나빠지면 기준안으로 돌아간다. 사용자가 기준안을 고른 뒤에만 표정·동작 변주와 고해상도 출력을 진행한다.

## 6. 다른 PC에서 재현하기

**기능 확인과 성능 비교는 따로 기록한다.** 이 예제의 통과는 기본 구성이 작동한다는 뜻이다. 별도 모델이나 추가 노드를 사용한 작품의 성능까지 확인해 주지는 않는다.

1. 두 컴퓨터에서 같은 연습 파일을 사용한다. 도구와 연산 라이브러리 버전, 모델 파일의 SHA-256 일치 여부, 정밀도, 가속 장치 종류를 각 환경 안에서 확인한다. 값이나 경로를 이 문서에 채워 넣지 않는다. 별도 스타일 모델을 쓰는 비교는 적용 순서와 강도도 맞춘다.
2. 같은 시드 쌍으로 만든 결과를 같은 표시 크기로 비교한다. 시점, 얼굴·의상, 손과 손잡이의 접점, 표정, 확대 후 형태 유지의 다섯 항목을 각각 통과 또는 재검토로 남긴다. 한 항목이라도 달라지면 7번부터 달라졌는지 12번에서만 달라졌는지 기록한다.
3. 속도는 각 컴퓨터에서 준비 실행 한 번을 제외하고 측정한다. 5번과 10번의 시드를 각각 1702와 2702부터 1706과 2706까지 한 쌍씩 올려 총 다섯 번 실행한다. 캐시에서 가져온 결과는 제외한다. 다른 대기 작업이 없는 상태에서 생성 시작부터 12번 완료까지 잰 다섯 시간값 중 가운데 값을 비교한다.
4. 연습용 판정 기준은 두 미리보기 크기 일치, 다섯 항목 모두 통과, 측정한 중앙값이 기준 컴퓨터의 1.10배 이하다. 작업자가 다른 기준을 정하면 그 값을 먼저 쓴다. 비교할 기준값이 없거나 모델이 다르면 **동등성 미확인**으로 남긴다. 점검이 끝나면 연습 시드를 1701과 2701로 돌린다.

**재개 메모**에는 다음 네 줄만 남긴다.

> 목표 — 문을 다시 열어 주는 순간에 반가움이 드러난다.  
> 유지 — 눈높이, 창 쪽의 빛, 문을 여는 방향.  
> 수정 — 문손잡이를 쥔 손목의 각도.  
> 다음 확인 — 기준안과 같은 구도에서 손과 손잡이의 접점을 본다.

## 7. 연습용 워크플로

아래는 ComfyUI 형식 0.4의 그래프 한 개다. 예시 문장은 가상 장면이며 실행 명령으로 취급하지 않는다.

```json
{"last_node_id":12,"last_link_id":19,"nodes":[
{"id":1,"type":"CheckpointLoaderSimple","pos":[30,300],"size":[335,110],"flags":{},"order":0,"mode":0,"inputs":[],"outputs":[{"name":"MODEL","type":"MODEL","links":[3,13],"slot_index":0},{"name":"CLIP","type":"CLIP","links":[1,2],"slot_index":1},{"name":"VAE","type":"VAE","links":[8,12,18],"slot_index":2}],"properties":{"Node name for S&R":"CheckpointLoaderSimple"},"widgets_values":["SELECT_LOCAL_CHECKPOINT.safetensors"]},
{"id":2,"type":"CLIPTextEncode","pos":[425,35],"size":[400,225],"flags":{},"order":1,"mode":0,"inputs":[{"name":"clip","type":"CLIP","link":1}],"outputs":[{"name":"CONDITIONING","type":"CONDITIONING","links":[4,14],"slot_index":0}],"properties":{"Node name for S&R":"CLIPTextEncode"},"widgets_values":["Eye-level first-person view from just outside a small café, medium shot, 50 mm equivalent. Cool afternoon light comes through the rain-streaked glass from camera left. An adult café owner catches the inside handle before the door closes. Her fingers tighten around it as she pulls the door back toward herself. She looks up at the viewer, one corner of her mouth just starting to lift."]},
{"id":3,"type":"CLIPTextEncode","pos":[425,330],"size":[400,125],"flags":{},"order":2,"mode":0,"inputs":[{"name":"clip","type":"CLIP","link":2}],"outputs":[{"name":"CONDITIONING","type":"CONDITIONING","links":[5,15],"slot_index":0}],"properties":{"Node name for S&R":"CLIPTextEncode"},"widgets_values":["text, watermark, lettering, extra hands, extra fingers, duplicated person, distorted door handle"]},
{"id":4,"type":"EmptyLatentImage","pos":[425,540],"size":[310,110],"flags":{},"order":3,"mode":0,"inputs":[],"outputs":[{"name":"LATENT","type":"LATENT","links":[6],"slot_index":0}],"properties":{"Node name for S&R":"EmptyLatentImage"},"widgets_values":[512,640,1]},
{"id":5,"type":"KSampler","pos":[900,105],"size":[310,280],"flags":{},"order":4,"mode":0,"inputs":[{"name":"model","type":"MODEL","link":3},{"name":"positive","type":"CONDITIONING","link":4},{"name":"negative","type":"CONDITIONING","link":5},{"name":"latent_image","type":"LATENT","link":6}],"outputs":[{"name":"LATENT","type":"LATENT","links":[7],"slot_index":0}],"properties":{"Node name for S&R":"KSampler"},"widgets_values":[1701,"fixed",24,6.5,"euler","normal",1]},
{"id":6,"type":"VAEDecode","pos":[1280,135],"size":[205,56],"flags":{},"order":5,"mode":0,"inputs":[{"name":"samples","type":"LATENT","link":7},{"name":"vae","type":"VAE","link":8}],"outputs":[{"name":"IMAGE","type":"IMAGE","links":[9,10],"slot_index":0}],"properties":{"Node name for S&R":"VAEDecode"},"widgets_values":[]},
{"id":7,"type":"PreviewImage","pos":[1560,35],"size":[285,360],"flags":{},"order":6,"mode":0,"inputs":[{"name":"images","type":"IMAGE","link":9}],"outputs":[],"properties":{"Node name for S&R":"PreviewImage"},"widgets_values":[]},
{"id":8,"type":"ImageScale","pos":[1260,500],"size":[300,135],"flags":{},"order":7,"mode":0,"inputs":[{"name":"image","type":"IMAGE","link":10}],"outputs":[{"name":"IMAGE","type":"IMAGE","links":[11],"slot_index":0}],"properties":{"Node name for S&R":"ImageScale"},"widgets_values":["lanczos",768,960,"disabled"]},
{"id":9,"type":"VAEEncode","pos":[1630,530],"size":[205,56],"flags":{},"order":8,"mode":0,"inputs":[{"name":"pixels","type":"IMAGE","link":11},{"name":"vae","type":"VAE","link":12}],"outputs":[{"name":"LATENT","type":"LATENT","links":[16],"slot_index":0}],"properties":{"Node name for S&R":"VAEEncode"},"widgets_values":[]},
{"id":10,"type":"KSampler","pos":[1920,160],"size":[310,280],"flags":{},"order":9,"mode":0,"inputs":[{"name":"model","type":"MODEL","link":13},{"name":"positive","type":"CONDITIONING","link":14},{"name":"negative","type":"CONDITIONING","link":15},{"name":"latent_image","type":"LATENT","link":16}],"outputs":[{"name":"LATENT","type":"LATENT","links":[17],"slot_index":0}],"properties":{"Node name for S&R":"KSampler"},"widgets_values":[2701,"fixed",16,5.5,"euler","normal",0.25]},
{"id":11,"type":"VAEDecode","pos":[2310,165],"size":[205,56],"flags":{},"order":10,"mode":0,"inputs":[{"name":"samples","type":"LATENT","link":17},{"name":"vae","type":"VAE","link":18}],"outputs":[{"name":"IMAGE","type":"IMAGE","links":[19],"slot_index":0}],"properties":{"Node name for S&R":"VAEDecode"},"widgets_values":[]},
{"id":12,"type":"PreviewImage","pos":[2590,60],"size":[285,360],"flags":{},"order":11,"mode":0,"inputs":[{"name":"images","type":"IMAGE","link":19}],"outputs":[],"properties":{"Node name for S&R":"PreviewImage"},"widgets_values":[]}
],"links":[
[1,1,1,2,0,"CLIP"],
[2,1,1,3,0,"CLIP"],
[3,1,0,5,0,"MODEL"],
[4,2,0,5,1,"CONDITIONING"],
[5,3,0,5,2,"CONDITIONING"],
[6,4,0,5,3,"LATENT"],
[7,5,0,6,0,"LATENT"],
[8,1,2,6,1,"VAE"],
[9,6,0,7,0,"IMAGE"],
[10,6,0,8,0,"IMAGE"],
[11,8,0,9,0,"IMAGE"],
[12,1,2,9,1,"VAE"],
[13,1,0,10,0,"MODEL"],
[14,2,0,10,1,"CONDITIONING"],
[15,3,0,10,2,"CONDITIONING"],
[16,9,0,10,3,"LATENT"],
[17,10,0,11,0,"LATENT"],
[18,1,2,11,1,"VAE"],
[19,11,0,12,0,"IMAGE"]
],"groups":[],"config":{},"extra":{"ds":{"scale":0.46,"offset":[25,85]}},"version":0.4}
```
