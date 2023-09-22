# [랩 09: Event Grid 이벤트 게시 및 구독](https://github.com/MicrosoftLearning/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/blob/main/Instructions/Labs/AZ-204_lab_09.md)

# 지시사항
* 클라우드셀
* 미국동부지역으로 생성
* 향후 필요한 리소스 그룹은 이미 만들어져 있으니,, 리소스 그룹 만드는것은 모두 무시해도 좋음. 기존에 생성된 것 사용할것

![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/741de40f-cb3c-4c99-9a50-ff381e6034ad)

# 연습1 - 작업4 - 2번
* Event Grid 토픽 --> Event Grid 항목(topic)

![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/6dd6b540-0545-46c6-8d5e-3010cd3e5259)


# 연습2 - 작업2 - 5번
* 포탈에서 실패할 경우 아래 구문으로 구독 등록(적절히 수정할것)
```
myResourceGroup="PubSubEvents-lod34106389"
myTopicName="hrtopicwaglcom"
endpoint="https://eventviewerwaglcom.azurewebsites.net/api/updates"
subId=$(az account show --subscription "" | jq -r '.id')

az eventgrid event-subscription create \
--source-resource-id "/subscriptions/$subId/resourceGroups/$myResourceGroup/providers/Microsoft.EventGrid/topics/$myTopicName" \
--name basicsub \
--endpoint $endpoint

```

# 연습2 - 작업4 - 4번

![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/88b34cc5-bee6-40be-a1e7-731ee4296a3d)

