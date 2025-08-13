# vits와 mms가 무엇인가
###  vits
- 이거는 영어 GB 전용 음성 생성 모델
- 이거는 가볍고 빠름
- 이거는 발음 기호 단위로 변환
### MMS
- vits를 확장하여 1100개 이상의 다국어를 지원 
- 이거는 문장을 글자 단위로 나눔
---
# 영어가 아닌 MMS를 사용하는 언어는 다 로마자로 변환을 한다
- uroman을 설치하면 되다
--- 
# 학습 자료
- https://github.com/ylacombe/finetune-hf-vits
---
# 실행 방법
```
conda activate ahn_voice

cd D:\AHN\Codng\python\2025_make_ahn_voice\finetune-hf-vits

set UROMAN=C:\Users\USER\uroman

$env:UROMAN = "C:\Users\USER\uroman"

accelerate launch run_vits_finetuning.py ./training_config_examples/finetune_korean.json
```
# 씨밤 너무 옛날이라 모듈이 호환이 안된다고 함 fuck you
