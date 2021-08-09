
## 1️⃣ Cache 사용  

🟢 **이유**  
　🎈 **반복적** 호출시   
　🎈 **정적** **자료** 요청시  
　🎈 **Heavy** **연산** 필요시     

🟢 **사용처**  
　 **🎈프론트** : 인증, 정적 자료 요청시  
　 **🎈백엔드** : 다수    
　 **🎈하드웨어** : CPU Cache [🔗](https://github.com/minchjung/CSstudy/wiki/CH02-%EC%BB%B4%ED%93%A8%ED%84%B0%EC%9D%98-%EA%B5%AC%EC%A1%B0%EC%99%80-%EC%84%B1%EB%8A%A5-%ED%96%A5%EC%83%81#%EC%BA%90%EC%8B%9C-)   

## 2️⃣ Cache Write Policy 
🟢 **1. Write** **through**   
　 🏁 Update **both** (Cache & DB)   
　 🎈 Cache 1st -> DB 2nd -> Response  
　 🍒 Consistency   
　 🍂 Latency   
　 📢 facebook feed , Youtube Comments   

🟢 **2. Write** **Back**   
　🏁 Update **Respectively**   
　🎈 Cache 1st -> Response -> DB last  
　🍒 Latency  
　🍂 Consistency    
　📢 blog update  
　
## 3️⃣ 다중 서버 환경의 Cache    
　🅰️ Write Through : 🍂Lantency 문제 (적합x)  
　🅱️ **Write** **Back** : **🍂Consistency**  문제   
　　　👉 All Servers **Cache** **공유**등으로 (해결 가능)  

## 4️⃣ Cache Eviction 
💡 `Eviction` : `Data 삭제`   
>🎈 `Cache Server Memory issue`  
>🎈대부분 메모리 저장 (for 속도)  
>🎈데이터 공간 확보 중요  

🟢 **Least** **Recently** **Used** (LRU)   
　🏁 _선입 선삭_   
　🎈 **Queue** _like_  

🟢 **Least Frequently Used** (LFU)  
　🏁 `key` 값(=`freq`) 낮은 순으로 삭제 (Eviction 필요시)  
　🎈 `Frequency` : `key`-`val` retrieve 횟수  

## 5️⃣ Load Balancer 
🟢 **Forward Proxy**  
　🏁 **VPN**  
　🎈 **Client** _like_   
　⏯️ _**Client**_ `Source` : `Clent-IP` => _**FP**_  `Source` : `FP-IP` => _**Server**_   
　🍒 Minimize web environment   

🟢 **Reverse Proxy**  
　🏁 **DNS**  
　🎈 **Server** _like_   
　⏯️ _**Client**_ `Dest` : `DNS-IP` => _**DNS**_ `Dest` : `RP-IP`  => _**RP**_ `Dest` : `Server-IP` =>  _**Server**_   
　🍒 Scalability  , Security  

## 6️⃣ 스케줄링 알고리즘 
💡 `서버 부하의 분산 처리 방식`  
🟢 **Round Robin**  
　🏁 `Req`순차적 분배   
　🍒 서버 추가, 삭제 용이

🟢 **Weighted Round Robin**   
　🏁 `Req` 가중치 적용 분배    
　🍒 효율성  

[🔗 CPU 스케쥴링 알고리즘 ](https://github.com/minchjung/CSstudy/wiki/CH04.-CPU-%EC%8A%A4%EC%BC%80%EC%A5%B4%EB%A7%81)  
## #️⃣ Symbol  
　🏁 대표 or 정의 
　⏯️ 순서 or 방향 
　🍒장점 🍂단점 
　📢 예제
　🎈 열거

## #️⃣ 원출저 J2KB 4기-System Design  
　💡 모모님 명강의
　를 정리한 하연님 [정리본 🔗 ](https://hayeon17kim.notion.site/System-Design-Lecture-3-c0e10e8c2fba4592a32824e98a7749a0)