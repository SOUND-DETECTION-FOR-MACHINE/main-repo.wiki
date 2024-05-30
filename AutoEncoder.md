# AutoEncoder(오토인코더)란?
신경망을 활용하여 입력 데이터를 압축하고 복원하는 비지도 학습 방법입니다. 이 방식은 입력 데이터를 최대한 압축하여 특징을 추출하고, 이를 바탕으로 원본 입력 형태로 복원합니다.

> 주요 구성 요소
* Encoder: 인지 네트워크(recognition network)라고도 하며, 입력 데이터를 내부 표현으로 변환합니다.
* Decoder: 생성 네트워크(generative network)라고도 하며, 내부 표현을 출력 데이터로 변환합니다.
<br>

압축 과정에서 추출된 의미 있는 데이터는 latent vector 또는 latent variable, feature라고 부릅니다. 입력 데이터가 들어오면, 이를 압축하여 특징을 추출하고, 원본 데이터를 재건합니다. 학습 과정에서는 원본 입력 데이터와 복원된 데이터의 차이를 최소화하는 방향으로 진행합니다.

> AutoEncoder의 활용
1. 차원 감소 (Dimensionality Reduction)
   * 인코더는 입력 데이터를 선형 및 비선형 방식으로 차원을 줄이기 위해 히든 레이어로 인코딩합니다.<br>
2. 추천 엔진 (Recommendation Engines)
   *  입력 데이터의 특징을 학습하여 추천 시스템에 활용할 수 있습니다.
3. 이상 탐지 (Anomaly Detection)<br>
   *  재구성 오류(reco nstruction error)를 최소화하는 학습 과정을 통해, 재구성 손실의 크기를 기준으로 이상치를 탐지할 수 있습니다.<br>
4. 이미지 잡음 제거 (Denoising Images)
   *  변질된 이미지를 원래 버전으로 복원할 수 있습니다.<br>
5. 이미지 인식 (Image Recognition)
   *  여러 층으로 쌓인 오토인코더는 이미지의 다양한 특성을 학습하여 이미지 인식에 사용됩니다.<br>
6. 이미지 생성 (Image Generation)
   *  변형 오토인코더(VAE, Variational Autoencoder)는 이미지 생성에 활용됩니다.<br>