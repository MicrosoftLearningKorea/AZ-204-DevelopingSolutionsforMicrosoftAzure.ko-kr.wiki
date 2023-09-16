# [랩 12: Azure Content Delivery Network를 사용하여 웹 애플리케이션 향상](https://github.com/MicrosoftLearning/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/blob/main/Instructions/Labs/AZ-204_lab_12.md)

# 지시사항
* 클라우드셀
* 미국동부지역으로 생성
* 향후 필요한 리소스 그룹은 이미 만들어져 있으니,, 리소스 그룹 만드는것은 모두 무시해도 좋음. 기존에 생성된 것 사용할것.

![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/fe3bc712-7dd5-4b7a-ad15-fbbf7e92748d)

# 연습2 - 작업2 - 1번
* 아래 둘 다 이미 등록되어 있음.(CDN은 등록권한없음.)
* 기존에 등록된거 확인만.


```
az provider show --namespace Microsoft.CDN --query "registrationState“   
az provider register --namespace Microsoft.CDN
```
