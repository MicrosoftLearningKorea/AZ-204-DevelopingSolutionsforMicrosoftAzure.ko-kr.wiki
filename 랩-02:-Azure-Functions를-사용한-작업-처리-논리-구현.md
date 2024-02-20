# [랩 02: Azure Functions를 사용한 작업 처리 논리 구현](https://github.com/MicrosoftLearning/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/blob/main/Instructions/Labs/AZ-204_lab_02.md)

# 필수 사항
* 실습 가상머신에 반드시 최신 닷네버전과 
* Azure Function Core Tools(https://github.com/Azure/azure-functions-core-tools) 필히 설치하고 실습을 시작할 것.

![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/ee7e6a9d-0e01-4c3f-9eb8-1fc56fe6ab3a)
![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/afff0b84-65e9-4d7b-8f8a-be98efbdef41)



# 지시사항
* 클라우드셀
* 미국동부지역으로 생성
* 향후 필요한 리소스 그룹은 이미 만들어져 있으니,, 리소스 그룹 만드는것은 모두 무시해도 좋음. 기존에 생성된 것 사용할것
![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/2a5bfa4b-1ead-4def-8382-4d9e4ec559f8)

# 연습2 - 작업1 - 2번
* 해당 경로에서 윈도우 터미널 실행

![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/a51fc023-ac32-4b21-95e4-835b0f13afa3)



# 연습2 - 작업2 - 5번,6번
* 아래 처럼 수정

![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/4e30323f-c368-4f06-88dc-02a8de6c42b7)

# 연습3 - 작업2 - 5번
* 소스코드 일부가 깨져 있음. 아래 코드 쓸것.
* Echo.cs
```
using System.Net;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Extensions.Logging;

namespace func
{
    public class Echo
    {
        private readonly ILogger _logger;

        public Echo(ILoggerFactory loggerFactory)
        {
            _logger = loggerFactory.CreateLogger<Echo>();
        }

        [Function("Echo")]
        public HttpResponseData Run([HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequestData req)
        {
            _logger.LogInformation("C# HTTP trigger function processed a request.");

            var response = req.CreateResponse(HttpStatusCode.OK);
            response.Headers.Add("Content-Type", "text/plain; charset=utf-8");

            StreamReader reader = new StreamReader(req.Body);
            string requestBody = reader.ReadToEnd();
            response.WriteString(requestBody);

            return response;
        }
    }
}
```

# 연습3 - 작업3 - 5번이후에 curl 커맨드
* visual studio code에서 powershell 하나 더 열기

![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/27d62cbb-9001-4892-a918-b7429479ae0d)

* 또는 powershell말고 command창에서 실행할것
![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/c03cc462-6e45-4039-a25d-1239b272f24d)

# 연습 4 -- 작업 2 - 5번
* 소스코드 일부가 깨져 있음. 아래 코드 쓸것.
```
using System;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Extensions.Logging;

namespace func
{
    public class Recurring
    {
        private readonly ILogger _logger;

        public Recurring(ILoggerFactory loggerFactory)
        {
            _logger = loggerFactory.CreateLogger<Recurring>();
        }

        [Function("Recurring")]
        public void Run([TimerTrigger("0 */5 * * * *")] MyInfo myTimer)
        {
            _logger.LogInformation($"C# Timer trigger function executed at: {DateTime.Now}");
            _logger.LogInformation($"Next timer schedule at: {myTimer.ScheduleStatus.Next}");
        }
    }

    public class MyInfo
    {
        public MyScheduleStatus ScheduleStatus { get; set; }
        public bool IsPastDue { get; set; }
    }

    public class MyScheduleStatus
    {
        public DateTime Last { get; set; }
        public DateTime Next { get; set; }
        public DateTime LastUpdated { get; set; }
    }
}
```



# 연습 4 -- 작업 2 - 6번
* 샘플 코드가 애매한 아름 그림 참고
* "0 */2 * * * *"

![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/ca1d2f56-1171-498d-a129-e453d657b6c5)


# 연습5 - 작업3 - 5번
* 소스코드 일부가 깨져 있음. 아래 코드 쓸것.
```
using System.Net;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Extensions.Logging;

namespace func
{
    public class GetSettingInfo
    {
        private readonly ILogger _logger;

        public GetSettingInfo(ILoggerFactory loggerFactory)
        {
            _logger = loggerFactory.CreateLogger<GetSettingInfo>();
        }

        [Function("GetSettingInfo")]
        public HttpResponseData Run([HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequestData req,
            [BlobInput("content/settings.json", Connection = "AzureWebJobsStorage")] string blobContent
            )
        {
            _logger.LogInformation("C# HTTP trigger function processed a request.");
            _logger.LogInformation($"{blobContent}");

            var response = req.CreateResponse(HttpStatusCode.OK);
            response.Headers.Add("Content-Type", "text/plain; charset=utf-8");
            response.WriteString($"{blobContent}");

            return response;
        }
    }
}
```

# 연습5 - 작업5 - 2번
* func start --build  <-- 이거 실행시 아래와 같은 오류가 날때,
![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/27d29252-677e-4052-81b5-92264063a563)

* 최신 Azure Function Core Tools을 설치한다.
* <a href="https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local?tabs=windows%2Cisolated-process%2Cnode-v4%2Cpython-v2%2Chttp-trigger%2Ccontainer-apps&amp;pivots=programming-language-csharp">Develop Azure Functions locally using Core Tools | Microsoft Learn</a>
![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/98051f6f-425b-454d-aa67-f4bb2944c275)





# 연습5 - 작업5 - 5번
* 기존 Func실행한거는 실행한 체로 두고,,
* 별도의 윈도우 터미널을 띄워서 작업진행

![image](https://github.com/MicrosoftLearningKorea/AZ-204-DevelopingSolutionsforMicrosoftAzure.ko-kr/assets/24690076/462191e2-751f-462a-b7f4-ac19af7fc978)













