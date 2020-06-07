AHB Bus matrix는 burst access가 1 Kbyte를 초과하지 못하도록 금지한다. 또한 LTDC는 64 byte씩 burst read 동작을 수행하고 있다. 화면 라인의 픽셀 수에 대한 데이터 용량이 64byte의 배수가 되지 않으면 1 Kbyte가 경계에서 딱 떨어지지 않게되어 burst read 동작이 여러 번의 single access로 분할되게 된다. 
여러 번의 single access는 CPU나 다른 master의 bus 접속을 허용하게 하여 결과적으로 LTDC 대역폭을 감소시키게 되고 실행이 지연되게 한다. 
이 문제를 해결하기 위해서는 다음과 같은 방법을 사용해야 한다. 
> * 화면의 가로 길이를 줄이거나 color depth를 조정
> * line 마다 dummy byte를 추가하여 64byte의 배수가 되게 조정 

----- add example of 480x272 display with 24 bpp ------
-------------------------------------------------------

**Using two separate banks in SDRAM**
SDRAM은 여러개의 bank로 구성되어 있다.
만약 bank에 무작위로 접속하게 하면 메모리접속 지연이 발생할 수 있으므로 LTDC만 접속할 수 있는 bank를 설정하여야 한다. 
이중 버퍼를 사용한다면 각 버퍼를 별개의 독립적인 bank에 할당하는 것을 추천한다. 
![](https://user-images.githubusercontent.com/16447626/83958565-3f6b6480-a8ae-11ea-826c-2a956dd3cc9a.jpg)


