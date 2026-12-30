# 모델 및 오픈소스 고지 · Third-party notices

[English README](./README.md) · [한국어 README](./README.ko.md) · [App license / 앱 사용 라이선스](./LICENSE)

Komonita 3.3.10에서 사용하는 모델, 라이브러리와 글꼴은 각 권리자의 라이선스를 따릅니다. 아래 고지문 7개는 배포 APK에 포함된 파일과 동일합니다. 앱 상단 **Komonita → 라이선스**에서도 확인할 수 있습니다.

The models, libraries and fonts used by Komonita 3.3.10 retain their respective licenses. The seven notice files linked below are identical to the copies in the APK. To read them offline, tap **Komonita → Licenses**.

## AI 모델 · AI models

[Apache License 2.0 전문 · Full text](./licenses/apache.txt)　[모델별 변경 고지 · Modification notice](./licenses/models.txt)

| 원본 모델 · Upstream model | 개발팀 · Author | 용도 · Purpose |
| --- | --- | --- |
| [Gemma 4 E2B-it](https://huggingface.co/google/gemma-4-E2B-it) | Google DeepMind | 대화·이미지·음성 / Chat, vision and audio |
| [PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | PaddlePaddle | 사진 속 글자·표 인식 / Text and table recognition |
| [Qwen3-Embedding-0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) | Qwen | 검색 자료 선별 / Retrieval |
| [Qwen3-Reranker-0.6B](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B) | Qwen | 검색 결과 정렬 / Reranking |

**변경 고지** — 원본 모델 4종의 라이선스는 Apache License 2.0입니다. DELIQuant가 기기 내 실행을 위해 가중치를 양자화하고 파일 형식을 변환했으며 실행에 필요한 설정과 함께 [모델 팩 3개](https://huggingface.co/DELIQuant/komonita-models)로 구성했습니다. 앱이 설치 후 별도로 내려받는 파일입니다.

**Modification notice** — All four upstream models are licensed under Apache License 2.0. DELIQuant quantized the model weights, converted their file formats, and prepared runtime configuration for three on-device model packs. The app downloads these packs separately after installation.

## APK에 포함된 구성요소 · Components in the APK

| 구성요소 · Components | 고지 및 라이선스 · Notices and terms |
| --- | --- |
| AndroidX, Kotlin, JetBrains annotations, Bouncy Castle | [Android 라이브러리 · Android libraries](./licenses/android.txt) |
| PdfBox-Android, FontBox, Adobe, Unicode | [PDF 리소스 · PDF resources](./licenses/pdf.txt) |
| Liberation Sans Regular 2.1.5 | [글꼴 저작권 · SIL Open Font License 1.1](./licenses/font.txt) |
| LLVM, Android NDK C++ runtime, nlohmann/json | [네이티브 라이브러리와 예외 · Native libraries and exceptions](./licenses/native.txt) |
| Rust, Hugging Face Tokenizers, MiniJinja | [Rust 구성요소 · Rust dependencies](./licenses/rust.txt) |

각 문서가 참조하는 Apache License 2.0 전문은 [apache.txt](./licenses/apache.txt)에 있습니다. 각 구성요소에 명시된 추가 고지와 예외 조항도 함께 적용됩니다.

Where a notice refers to Apache License 2.0, the full terms are in [apache.txt](./licenses/apache.txt). The additional notices and exceptions identified for each component apply.
