![2024-09-21 12 32 16](https://github.com/user-attachments/assets/fa942b74-3f0e-435b-8968-7b0985f95645)

- 예금이라는 공유자원에 사용자가 동시에 예금을 입금하고 출금하는 트랜잭션이 발생하면 데이터가 불일치될 수 있다.
- 위 그림을 살펴보면 통장잔고에 100만원이 있었고 사용자1이 100만원을 입금했다.
- 사용자2도 50만원을 입금했으니 250만원이 되어야 하는데 레이스 컨디션이 발생했기 때문에 200만원이 되었다.
- 이는 각 트랜잭션을 격리하지 못해서 발생하는 동시성이슈다.

![2024-09-21 12 40 34](https://github.com/user-attachments/assets/a62b7d3e-13cb-4cec-a2d8-a9ad79318970)

- 100명의 유저가 동시에 좋아요 버튼을 눌렀을 때 위처럼 100이 아닌 8이 나온 것을 확인할 수 있다.
- 공유된 자원을 동일한 시점에 접근하여 레이스 컨디션이 발생했다.

![2024-09-21 14 42 38](https://github.com/user-attachments/assets/98244e2b-0a4d-49c7-9f2c-8c34d0e2f635)
- 위 문제를 해결하기 위해 Redis를 통해 분산락을 구현한다.
  - RDB의 Lock 기능 대신에 레디스를 선택한 이유는 In-Memory 기반의 빠른 속도와 간편한 라이브러리 사용을 지원하기 때문이다.

![2024-09-21 14 43 32](https://github.com/user-attachments/assets/a50110fa-6d91-4fb7-a82d-86f6fb2ab7ae)
- 첫번째로 Redis의 Lettuce 라이브러리를 사용하여 스핀락 방식 사용을 고려했다.
  - 하지만 timeout이 지정되어 있지 않아 획득한 Lock을 무한 점유할 가능성이 있다.
  - Lock을 획득 할 때까지 반복요청을 지속하기에 Redis에 부하가 걸릴 수 있다.
- 이에 스핀락 방식대신 Pub-sub 방식을 사용하는 Redisson을 사용하기로 결정했다.


![2024-09-21 14 46 56](https://github.com/user-attachments/assets/dc213751-e4be-4c15-b770-dcd8f6dbe9b2)
- 해당 방식은 Thread가 Lock을 획득한 후 사용을 마치면 Channel에 알린다.
- 다른 스레드들은 채널만 Subscribe 상태를 유지한다면 Lock을 계속 요청하지 않아도 된다.
- 레디스의 부하가 줄어들고 효율적으로 분산락 구현이 가능하다.

![2024-09-21 15 30 39](https://github.com/user-attachments/assets/50100432-9970-41f3-9313-3cd1e2024a16)
- 기존 postService 인스턴스에서 redissonLockFacade 인스턴스로 변경했다.
  - redssonLock을 사용했기에 100명의 사용자가 임의의 스레드로 구현되어 동시에 좋아요를 눌러도 스핀락 방식 덕분에 정합성이 보장된다.




