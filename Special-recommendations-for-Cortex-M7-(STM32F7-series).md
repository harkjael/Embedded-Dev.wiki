### Cortex®-M7은 일반 메모리 영역에 대한 추론적(speculative) 읽기 액세스를 수행 
이러한 추론적 읽기 액세스는 SDRAM 또는 Quad-SPI와 같은 외부 메모리에서 수행 될 때 높은 대기 시간 또는 시스템 오류를 유발할 수 있다.
### Cortex-M7 CPU embeds an L1-Cache
부적절한 캐시 설정으로 인해 일부 그래픽 문제가 발생할 수 있다. 캐시 유지 관리가 제대로 수행되지 않으면 그래픽이 제대로 표시되지 않을 수 있어 그래픽 성능에 영향을 줄 수 있다.

## Disable FMC bank1 if not used


## Configure the memory protection unit (MPU)


## MPU attributes configuration