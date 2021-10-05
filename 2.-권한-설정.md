## 권한 보기 
`ls -l`
## 권한 정의
`drwxr-xr--` 

`d` : directory, `-`인 경우 파일을 의미   
`rwx` : read, write, execute 권한을 의미  
`d`를 제외한 9개의 letter 3개씩 각각 사용자,그룹,그외(user,group,others)의 권한을 의미   
`drwx`: 디렉토리 이며 사용자는 r,w,x 권한을 모두 가짐  
`r-x` : 그룹의 권한은 r,x만을 가짐  
`r--` : 그 외 권한은 r만을 가짐  

## 권한 설정 
#### :one: `symbolic` 방식  
ⓐ `chmod (u,g,o,a)(+,-,=)(r,w,x)(파일명,dir명)`   
ⓑ `chmod u-r 파일명` : user read 권한 삭제   
ⓒ `chmod g+w 파일명` : group write 권한 부여   
ⓓ `chmod go-r 파일명` : group & others read 권한 삭제    
ⓔ `chmod a+x 파일명` : 모든 접근자에 대해 execute 권한 부여  
#### :two: `Absolute` 방식 
ⓐ `chmod (ugo)(r=4,w=2,x=1)(파일명, dir명)` : 3bit 표현, 차례로 user, group, others 를 의미   
ⓑ `chmod 777 파일명` : u,g,o 모든권한 부여 (4 + 2 + 1=7)(7,7,7)      
ⓒ `chmod 754 파일명` : user = 모든권한, group = r-x , others = r--    
ⓓ `chmod 650 파일명` : user = rw-, group = r-x, others = ---  