개념 정리

# CNN (Convolutional Neural Network)
Convolutional Neural Network (CNN)은 주로 이미지 처리에 사용되는 딥러닝 알고리즘입니다. 이미지 분류, 객체 감지, 얼굴 인식 등 다양한 컴퓨터 비전 작업에 적합하며, 입력 이미지의 공간적 구조를 잘 이해하여 성능이 우수합니다.

**CNN 구조** <br>
- **Convolutional(합성곱) Layer** <br>
입력 이미지에 여러 개의 필터를 적용하여 특징 맵을 생성. <br>
각 필터는 입력 이미지의 특정 패턴을 감지하도록 학습. <br>
합성곱 연산을 통해 입력 이미지를 필터와 곱하고 결과를 더해 특징 맵을 생성.

- **Pooling(풀링) Layer** <br>
공간 차원을 줄이고, 특정 feature를 강조하기 위해 사용됩니다. <br>
주로 Max Pooling이 사용되며, 각 영역에서 가장 큰 값만 추출하여 다음 층으로 전달합니다. 

- **FUlly Connected Layer** <br>
이미지 특징을 추출하여 이것이 무엇을 의미하는 데이터 인지를 분류 작업하는 것이다.
	- Flatten Layer : 데이터 타입을 Fully Connected 네트워크 형태로 변경. 입력 데이터의 shape 변경만 수행<br>
	- Softmax Layer : Classification 수행