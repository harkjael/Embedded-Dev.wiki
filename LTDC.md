DMA2D는 AHB matrix의 master이다. 
CPU를 디스플레이 관련 작업에서 쉬게 하려면 DMA2D를 사용하는 것이 효과적이다. 

DMA2D는 다음 4가지 기본적인 작업을 한다. 
> * 사각영역에 색상을 채움
> * 메모리에서 다른 메모리또는 peripheral로 frame이나 frame내의 사각영역을 복사
> * 어떤 메모리에서 다른 메모리로 프레임을 전송할 때 프레임의 픽셀 포맷이나 프레임의 사각영역을 변환(무엇으로 변환한다는 거지?)
> * 픽셀 포맷이나 크기가 서로 다른 두 개의 이미지를 혼합하고 결과물을 메모리에 저장

LTDC와 DMA2D/CPU synchronization
오직 하나의 frame buffer만 사용할 경우 frame 연산 시간이 화면 표시에 반영될 수 있는 위험이 있다. 그래서 보통 double buffer를 사용하여 frame 연산 시간이 화면에 반영되는 것을 피한다. 
![tearing effect](![tearing_effect_img](https://user-images.githubusercontent.com/16447626/83957823-ebf51880-a8a5-11ea-9d46-d63de20060da.jpg))
double buffer를 사용하더라도 tearing effect가 표시될 수 있다. LTDC와 frame buffer update (CPU 또는 DMA2D에 의해 업데이트)간 동기가 틀어졌기 때문이다. 이럴 때는 vsync 신호를 사용하여 LTDC와 CPU 또는 LTDC와 DMA2D간에 동기를 맞춰야 한다. 

LTDC가 front buffer에서 그래픽 데이터를 추출하는 동안 DMA2D는 back buffer에 다음 frame을 준비한다. VSYNC 주기는 실제 표시되는 frame이 종료되는 것을 의미하고 두 buffer는 서로 교대로 화면에 표시되어야 한다. 

